---
title: "迁移已有 YUM 仓库"
linkTitle: "迁移 YUM 仓库"
description: "把 createrepo_c 维护的仓库切换为 SOW 简易仓库，同时不让缓存了旧索引或会验证签名的客户端出错。"
categories: [Tutorial]
tags: [yum, simple-repository, migration, signing]
url: "/zh/docs/tutorial/yum-migration/"
weight: 150
icon: fa-solid fa-arrows-rotate
---

换掉生成 `repodata/` 的工具，看上去只是改一行命令，但客户端手里已经有旧仓库留下的状态：
缓存了旧索引，可能会验证索引签名，还通过固定的 URL 和仓库 ID 访问它。新工具如果不管这些状态，
在全新的测试机上一切正常，到了每一台老客户端上都会出错。

本教程面向这样的仓库：RPM 与 `repodata/` 放在同一个目录，也就是 `createrepo_c` 生成的形态。
[`sow create`](/zh/docs/command/create/) 原地为这个目录生成索引，使它成为一个[简易仓库](/zh/docs/start/concepts/#plain-or-managed)：
没有工作区，没有配置文件，也没有数据库。做法是：选一个比客户端见过的都新的发布时间戳，构建并签署一份候选副本，用带着旧缓存的客户端测试，然后再切换。

需要准备：

- 构建主机上的 SOW 0.9.0，以及 GPG 与 Python 3。
- 线上仓库（下文为 `/srv/yum`），以及其软件包和元数据的备份。
- 客户端启用了 `repo_gpgcheck=1` 时，元数据签名密钥。
- 一台已经缓存过旧仓库、保留原有 `.repo` 文件的测试客户端。

## 现有客户端的预期 {#what-clients-expect}

| 客户端状态 | 草率切换后会出什么问题 | 本流程的对策 |
|---|---|---|
| 缓存的 `repomd.xml` | EL7 YUM 会拒绝最大 data 时间戳早于缓存的新索引，而 `sow create` 默认写入 `0` | 用 `--metadata-timestamp` 传入比所有已发布值都新的时间 |
| `repo_gpgcheck=1` | `sow create` 会重写 `repomd.xml`，却把旧的 `repomd.xml.asc` 原样留着，签名因此对不上 | 最后一次 `create` 之后再签署 `repomd.xml` |
| `gpgcheck=1` | 软件包必须带有客户端信任的签名 | 保留有效的上游签名，或者明确改用自己的密钥重签 |
| 固定的 URL 与仓库 ID | 改动任何一个，都会丢掉需要拿来测试的旧缓存 | 用原来的 URL 和 ID 测试候选仓库 |
{.wide .expand}

`sow create` 在几个地方生成的内容比 `createrepo_c` 少，开始之前先确认：

- 只索引顶层的普通 RPM 文件。嵌套目录布局需要单独规划。
- 生成 primary、filelists 与 other XML，不生成 SQLite 数据库，也不生成模块流或 profile。
  依赖模块过滤的客户端，继续保留原有的 `module_hotfixes=1` 设置。
- 如果当前 `repomd.xml` 中有 `comps`、`updateinfo`、`modules` 等独立元数据，`sow create` 生成的新索引不含这些条目，
  并在 stderr 输出告警（使用 `--json` 时写入 `dropped_metadata`）。客户端仍然需要这些记录时，继续用生成它们的工具维护该仓库。

<span id="1-明确迁移范围" data-td-print-local></span>

## 1. 准备工作副本 {#1-prepare-a-working-copy}

在独立的工作副本（下文为 `/srv/yum.candidate`）中完成迁移，切换之前线上仓库保持原样。计划重签的 RPM 要真正复制，不要用硬链接。然后检查二进制：

```bash
cp -a /srv/yum /srv/yum.candidate
SOW="$(command -v sow)"
"$SOW" version
```

版本必须是 0.9.0。

## 2. 选定发布时间戳 {#2-preserve-publication-history}

先找出客户端可能见过的最大 data 时间戳。从线上 `repomd.xml` 及所有保留副本中读取 `<data><timestamp>`，单个文件可以这样读：

```bash
grep -o '<timestamp>[0-9]*</timestamp>' /srv/yum/repodata/repomd.xml |
  tr -cd '0-9\n' | sort -n | tail -1
```

要用 data 时间戳，不要用 `<revision>` 或文件修改时间。如果之前某次运行把线上索引重置成了 `0`，从旧副本或发布记录中找回这个值。

内容有变化时，下一次发布时间为：

```text
下一次时间 = max(当前 Unix 秒, 已知的最大发布时间 + 1)
```

EL7 也接受相等的时间戳；`+1` 是为了让每次发布都能区分开。维护脚本要串行执行更新，并在服务目录之外保存已发布的最大时间戳。
切换公开索引之前先保存选定的值，这样发布失败只会在序列里留下一个无害的空号。恢复旧内容或把仓库挪到别的目录时，这份记录要一起保留。

内容没有变化时，沿用已保存的时间戳。此时 `create` 报告空操作，现有签名依然有效。如果每次都传入当前时间，
`repomd.xml` 每次都会变，永远不会出现空操作，每次都得重新签名。例外是为零或已倒退的时间戳：即使内容没变，也要换成新的时间戳。

## 3. 构建并签署候选仓库 {#3-build-and-sign-a-candidate}

将 `HISTORICAL_MAX` 设为第 2 步核实的最大值，`SIGN_KEY` 设为元数据签名密钥的完整指纹。示例中的 Python 单行命令负责选出严格更新的时间：

```bash
set -euo pipefail
: "${SOW:?Set the path to the tested SOW binary}"
: "${HISTORICAL_MAX:?Set the verified historical maximum Unix second}"
: "${SIGN_KEY:?Set the full metadata signing fingerprint}"
PUBLISH_TIME=$(python3 -c 'import sys,time; h=int(sys.argv[1]); assert 0 <= h < 253402300799; print(max(int(time.time()), h+1))' "$HISTORICAL_MAX")

"$SOW" create /srv/yum.candidate --metadata-timestamp "$PUBLISH_TIME"
gpg --batch --yes --armor --detach-sign --local-user "$SIGN_KEY" \
  --output /srv/yum.candidate/repodata/repomd.xml.asc \
  /srv/yum.candidate/repodata/repomd.xml
gpg --verify /srv/yum.candidate/repodata/repomd.xml.asc \
  /srv/yum.candidate/repodata/repomd.xml
```

发布候选目录之前，在维护系统中记下 `PUBLISH_TIME`，并核对 `gpg --verify` 显示的指纹正是客户端信任的那把密钥。

如果还要签署软件包，在 `create` 命令上加 `--sign-with KEY`。它会签署未签名的 RPM，保留已有签名（包括供应商签名）。
再加 `--overwrite` 会把所有包签名都换成你的密钥；这会改变包文件内容，所以只在候选副本上这样做。
`create` 依据签名后的结果生成索引，因此 `repomd.xml.asc` 一定要在最后一次 `create` 之后生成。

包签名密钥带口令时，传入 `--passfile PATH` 或设置 `SOW_GPG_PASSFILE`，详见[口令文件](/zh/docs/reference/config/#passfile)。
这些设置管不到单独执行的 `gpg` 命令。无人值守签署元数据时，在 `--batch` 之外再加
`--pinentry-mode loopback --passphrase-file PATH`，或者使用 GPG agent 已解锁的密钥。

<span id="4-切换前验收" data-td-print-local></span>

## 4. 测试候选仓库 {#4-test-the-candidate}

让测试客户端原来的仓库 URL 指向候选目录，保留它的旧缓存、仓库 ID 与签名设置。刷新索引，再下载并安装一个包。
刷新时没有时间戳或签名错误、包也装上了，测试就算通过：这一次同时验证了缓存兼容性、下载路径与签名。

如果迁移的是自动更新脚本，再检查两种情况：

1. 输入、选项与时间戳都不变时，重复构建报告 `noop=true`，已有的分离签名仍能通过验证。
2. 包内容变化后，脚本推进时间戳，同一台客户端能拿到新版软件包。

与 `createrepo_c` 的输出做比较时，比较依赖含义与客户端行为即可，XML 排版可以不同。详见[平台与集成](/zh/docs/reference/compatibility/)。

<span id="5-发布与恢复资料保留" data-td-print-local></span>

## 5. 发布仓库 {#5-publish-the-repository}

`sow create` 会原地替换多个文件，没法让整个目录原子切换。测试通过的候选目录，连同软件包与分离签名，
应由发布层整体切换上线，例如采用[交付到隔离主机](/zh/docs/tutorial/serving/#manual-and-air-gapped-delivery)中的发布目录切换方式。

SOW 保留当前与紧邻上一轮这两套以校验和命名的 RPM 元数据，所以读过上一版 `repomd.xml` 的客户端仍然能取到对应的 XML。
没有变化的运行沿用同一套上一轮元数据。复制目录以便继续构建时，一并保留 `.sow-plain-rpm-history.json`，这些元数据集合就记录在里面。
如果客户端的缓存会跨越多轮更新，在发布层继续保留它们需要的更早元数据与软件包。

保留原始备份和已保存的最大发布时间。回滚软件包内容时，把它当作一次更新的发布，重新建库并签名。
只把旧的 `repomd.xml` 放回去、旁边却是已经变化的 RPM，会让校验和与时间戳问题卷土重来。

## 迁移之后 {#after-the-migration}

以后每次更新都重复第 2 到第 5 步：选定下一个时间戳，在候选副本上执行 `create`，签名、测试、切换。

需要清理被取代的旧版 RPM 时，在签名之前按同样的时间戳规则执行 [`sow prune`](/zh/docs/command/prune/) 并传入 `--metadata-timestamp`。
它会拒绝仍带有外部元数据类型的索引；实际执行（非预览）时，`repodata/` 中存在 `repomd.xml.asc` 也会被拒绝。
所以先在候选副本里删掉旧签名，执行 prune，再重新签名。

简易仓库依靠上面的客户端检查验收；`sow check` 只适用于标准仓库。接下来可以看 [`sow create`](/zh/docs/command/create/) 的完整选项，
以及[仓库签名](/zh/docs/tutorial/signing/)中元数据签名与包签名如何配合。单个目录变得难以管理时，可以看看[第一个标准仓库](/zh/docs/start/workspace/)介绍的另一种做法。
