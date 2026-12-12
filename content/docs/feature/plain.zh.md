---
title: "简易仓库"
linkTitle: "简易仓库"
description: "简易仓库就是一个由 sow create 原地生成索引的 RPM 与 DEB 目录，不要配置文件、不要数据库：如何创建，如何重跑一条命令保持更新，以及清理旧版 RPM、为 RPM 签名。"
categories: [Feature]
tags: [simple-repository, rpm, deb]
url: "/zh/docs/feature/plain/"
weight: 200
icon: fa-solid fa-folder-open
---

很多时候软件包早就放在一个目录里了：CI 任务的产物、给断网主机准备的离线包，或者一个用 `createrepo_c` 维护了好几年的仓库。
你要的只是让 `dnf` 和 `apt` 能从这里安装，而不想为此引入配置文件、数据库或新的目录结构。

**简易仓库** 正是为此而设：它就是一个由 `sow create` 原地生成索引的 RPM 与 DEB 目录。SOW 把每个包读一遍，在包旁边写出 YUM 与 APT 索引，
除此之外不保存任何状态，所以目录就是仓库的全部。索引只取决于包的内容和你传入的选项，所以再跑一遍永远是对的：
目录没变，它什么也不改；增删了文件，它把索引更新到位；中途被打断，它把没写完的部分重建出来。
它与标准仓库的对比见[核心概念](/zh/docs/start/concepts/#plain-or-managed)。

<span id="单遍流水线" data-td-print-local></span>
<span id="最终-stat-校验保证什么" data-td-print-local></span>
<span id="确定性与-no-op" data-td-print-local></span>
<span id="构建与重复运行" data-td-print-local></span>

## 创建与更新 {#build-and-repeat}

把 `sow create` 指向这个目录：

```console
sow create /srv/offline
created /srv/offline: rpm=3 deb=1 signed=0 removed=0 marker=false noop=false recovered=false
```

现在目录里多了 RPM 用的 `repodata/`，以及 DEB 用的 `Packages` 和 `Packages.gz`，都和包文件放在一起。
可以通过 HTTP 对外提供，也可以作为本地 `file://` 源使用。

要更新仓库，改动目录里的文件，再跑一遍同样的命令。如果什么都没变，新索引与旧索引逐字节相同，SOW 就保留现有文件，并报告 `noop=true`：

```console
sow create /srv/offline
created /srv/offline: rpm=3 deb=1 signed=0 removed=0 marker=false noop=true recovered=false
```

这种确定性是有意为之。默认情况下索引里不带构建时间（`repomd.xml` 的 revision 和 data timestamp 都是 `0`），gzip 输出也可复现，
所以没有新内容时重跑一遍，rsync、镜像站和 CDN 缓存都不会有任何东西需要传输。

每个包只读一遍：同一遍读取既计算写入索引的 SHA-256，又解析包头。`--jobs` 设置并行数，默认为逻辑 CPU 数。
替换任何索引之前，SOW 会再次核对包文件列表、文件身份、权限、大小和修改时间。构建期间如果有其他程序改动了包文件，
命令以退出码 `5` 停止，什么都不替换。所以 `sow create` 运行时，不要让别的程序往目录里写东西。

## 清理旧版 RPM {#prune-superseded-rpms}

每次 CI 构建都往里放的目录会留下所有版本，而 `sow create` 会把它们全部收进索引。
[`sow prune`](/zh/docs/command/prune/) 对每个 RPM 包名加架构只保留最高版本，删掉其余的。先预览：

```console
sow prune /srv/offline --dry-run
would remove centos-release-6-0.el6.centos.5.x86_64.rpm (keep centos-release-7-2.1511.el7.centos.2.10.x86_64.rpm)
preview /srv/offline: kept=2 candidates=1 removed=0 index_updated=false noop=false
warning: directory also contains DEB packages; prune operates on RPM packages only

sow prune /srv/offline
removed centos-release-6-0.el6.centos.5.x86_64.rpm (keep centos-release-7-2.1511.el7.centos.2.10.x86_64.rpm)
pruned /srv/offline: kept=2 candidates=1 removed=1 index_updated=true noop=false
warning: directory also contains DEB packages; prune operates on RPM packages only
```

版本比较遵循 RPM 自己的规则（epoch、version、release，包括 `~` 预发布与 `^` 快照版本），RPM v4 与 v6 包都支持。
`--protect NAME` 保留某个包名的全部版本（名称须完全一致）。在 RPM 与 DEB 混放的目录里，prune 只处理 RPM，DEB 索引原样保留。

`prune` 先发布只引用保留包的新索引，再删除被取代的文件。持有旧索引的客户端仍可能请求这些文件。在线上提供仓库时，在发布源目录执行 `prune`，让服务器保留旧文件直到客户端缓存过期。

prune 对仓库的要求比 `create` 更严：已签名的 `repodata/`，或者登记了 SOW 不生成的元数据（例如 `group`）的 `repomd.xml`，
非预览的 prune 都会拒绝处理。见[支持的仓库](/zh/docs/command/prune/#supported-repositories)。

<span id="契约" data-td-print-local></span>
<span id="扫描与输出规则" data-td-print-local></span>
<span id="输入与输出" data-td-print-local></span>

## 输入与输出 {#inputs-and-outputs}

SOW 只读取目录顶层以 `.rpm` 或 `.deb` 结尾的文件（指向包文件的符号链接也算），不进入子目录；
包名、版本和架构取自包头，而不是文件名。所有有效版本都会进入索引，只想保留最新版就用 `sow prune`。

| 输入 | 生成文件 |
|---|---|
| RPM | `repodata/repomd.xml` 和 gzip 压缩的 `primary`、`filelists`、`other` XML |
| DEB | `Packages` 和 `Packages.gz` |
| 两种格式 | 两组索引 |
{.wide .expand}

索引用相对路径指向包文件：RPM 的 location 就是文件名，DEB 的 `Filename` 是 `./<文件名>`。
因此只要索引和包放在一起，目录挂在哪个 URL 下都能用。YUM 的 `baseurl` 直接指向这个目录；
APT 这边则是 flat 格式的 APT 仓库，即没有 `dists/` 层级的扁平布局，源配置写成 `deb URL ./` 的形式。

某种格式的最后一个包离开目录后，SOW 会删除该格式的索引。
不带选项的 `sow create` 从不改动包文件和无关文件；只有 `--pigsty` 会删除包，只有 `--sign-with` 会替换 RPM。
生成的目录权限为 `0755`，生成的文件为 `0644`。

## 面向 EL7 客户端的发布时间 {#publication-time}

让输出可复现的零时间戳，在一种情况下会出问题：EL7 YUM 会拒绝 data timestamp 比本地缓存更旧的元数据。
如果 SOW 接手的仓库已经被 EL7 客户端以正时间戳缓存，就要传入一个以 Unix 秒计的发布时间，不小于此前发布过的值，并在每次内容变化时继续递增：

```bash
sow create /srv/offline --metadata-timestamp 1791849600
```

这个值只改变 `repomd.xml`，压缩 XML、包文件和 DEB 索引都不受影响。之后每次运行都要带上它，因为省略这个选项会把时间戳重置为 `0`。
起始值怎么选，见[迁移已有 YUM 仓库](/zh/docs/tutorial/yum-migration/)。

<span id="--pigsty-marker-门禁" data-td-print-local></span>
<span id="pigsty-清理与完成标记" data-td-print-local></span>

## Pigsty 清理与完成标记 {#pigsty-cleanup-and-completion-marker}

`--pigsty` 用于构建 Pigsty 使用的简易仓库。它在普通构建之外增加一套固定的清理规则，以及一个可供使用方等待的完成标记：

```bash
sow create /srv/offline --pigsty
```

- **基础清理** 删除 i386 DEB、3.0.4 版 `patroni` 的 RPM 和 DEB，以及 3.0.4 版 `patroni-etcd` 的 RPM。32 位 RPM 与文档包照常保留。
- **可选裁剪** 在单仓库打包时加 [`--trim`](/zh/docs/command/create/#trim)，可一并裁剪 EL9 及以上的可选 PROJ 数据包和 DEB 中未使用的 pinentry 前端及其专属依赖。
- **标记**：索引就位后，SOW 写入 `repo_complete`，每个保留的包一行，格式为 `<sha256>  <文件名>`（两个空格），按文件名排序。

SOW 在替换任何公开文件之前先删掉旧标记，最后才写入新标记。所以目录里没有 `repo_complete` 就说明它不完整：
使用方应等待标记出现，维护者应重跑同样的 `--pigsty` 命令。目录一旦有了标记，不带 `--pigsty` 的 `sow create` 会拒绝重建（退出码 `6`），
避免一次普通运行悄悄把标记弄丢。不再使用标记时，先把它移出目录。

<span id="显式-rpm-签名" data-td-print-local></span>
<span id="rpm-包签名" data-td-print-local></span>

## RPM 包签名 {#rpm-package-signing}

CI 构建出来的包常常没有签名，而开启了 `gpgcheck=1` 的客户端会拒绝安装。`--sign-with KEY` 在构建时顺带完成签名：

```bash
sow create /srv/offline --sign-with 6D5C5A26C36B1F73
```

默认只为没有可解析内嵌签名的 RPM 签名，上游已签名的包字节不变；加上 `--overwrite` 则重签所有保留的 RPM。
签名需要主机上的 `rpm` 命令，私钥也要在本地 GPG 环境中可用。SOW 先对临时副本签名，验证新签名、确认包身份与内容没变，
再替换原文件，然后才写索引，所以索引描述的始终是签名后的文件。这条路径会多次读取包字节。

密钥有口令时，传入 `--passfile PATH` 或设置 `SOW_GPG_PASSFILE`；两者都不会自行开启签名，仍需 `--sign-with`。
文件格式见[口令文件](/zh/docs/reference/config/#passfile)。

简易仓库没有元数据签名，`sow create` 也不会动已有的 `repodata/repomd.xml.asc`。如果客户端校验这个签名，每次运行后要自己为新的 `repomd.xml` 签名。
需要元数据签名和包签名策略时，使用标准仓库，见[签名模型](/zh/docs/feature/signing/)。

<span id="发布与中断语义" data-td-print-local></span>
<span id="构建中断" data-td-print-local></span>

## 构建中断 {#interrupted-builds}

SOW 会先在暂存目录里生成并检查全部索引，然后才动公开文件；但替换是逐个文件进行的，并不构成横跨所有 RPM 和 DEB 索引的单个事务。
中途被打断，索引可能新旧混杂或者不完整。

恢复办法就是同一条命令：重跑一遍，SOW 会清掉自己留下的临时文件，按目录里当前的包重建索引。
简易仓库没有操作日志，结果字段 `recovered` 始终为 `false`。如果重建期间有客户端在读这个目录，
就在另一个目录里构建，完成后把整个目录切换上线。需要日志式恢复、成员记录和构建历史时，使用[标准仓库](/zh/docs/feature/managed/)。

## 细节 {#details}

### 跳过的包与 `--strict` {#skipped-packages-and-strict}

默认情况下，`sow create` 遇到无法收录的文件会告警并跳过：损坏或不可读的包、源码 RPM（`src` 与 `nosrc`），
以及坐标冲突，包括比较结果相等的 Debian 版本（例如 `1.0-1` 与 `1.00-1`）。其余的包照常进入索引。
传入 `--strict` 则改为在写入任何东西之前失败。

- 某种格式的候选包全部失败时，`create` 保留它的旧索引。使用 `--pigsty` 时，只有在该格式没有旧索引，或能沿用旧索引的标记条目时，才会更新另一种格式。否则 SOW 会告警并跳过本次更新。
- 移走某种格式的全部包后，下次普通构建会清理该格式的索引。全新空目录默认只产生告警，单独使用 `--strict` 时会失败。
- 文本输出把告警写到 stderr。成功的 `--json` 运行将诊断写入 stdout，存在告警或跳过的文件时分别返回 `result.warnings` 或 `result.skipped`。

### 已有的 `repomd.xml` 与被丢弃的元数据 {#dropped-metadata}

`sow create` 会替换已有的 `repomd.xml`，因此 SOW 不生成的元数据，例如 `group`（comps）、`updateinfo` 或 `modules`，会从索引中消失。
SOW 会在 stderr 告警中列出被丢弃的类型，使用 `--json` 时则写入 `dropped_metadata` 字段。不是 SOW 生成的文件，包括外部的 `repomd.xml.asc`，
会留在磁盘上，需要另行刷新。接手这类仓库之前，先看 [`sow create`](/zh/docs/command/create/)。

### RPM 索引历史 {#rpm-index-history}

SOW 保留当前与紧邻上一份 `repomd.xml` 所引用的、以校验和命名的 RPM 元数据，这样已经取到上一份索引的客户端在更新之后仍能下载对应的元数据文件；
更早的 SOW 元数据会被删除。隐藏文件 `.sow-plain-rpm-history.json` 记录这两组元数据，复制目录后还要继续构建时，把它一起带上。
包文件不在保留之列：为缓存了旧索引的客户端保留旧包，需要你自己负责。详见[保留上一轮 RPM 索引](/zh/docs/command/create/#keep-the-previous-rpm-indexes)。

### `sow create` 拒绝运行的情况 {#refusals}

以下两种情况都以退出码 `6` 结束：

- 目录位于工作区内，即它本身或某个上级目录同时含有 `.sow/` 和 `sow.yml`（或 `sow.yaml`）。
- 目录里有 `repo_complete`，或者被中断的 `sow prune` 留下的 `.sow-prune-repo-complete` 标记，而命令没有带 `--pigsty`。

<span id="锁与适用范围" data-td-print-local></span>
<span id="并发命令" data-td-print-local></span>

### 并发命令 {#concurrent-commands}

`sow create` 与 `sow prune` 会锁定目标目录，父目录的锁只在绑定目标时短暂持有，所以相邻的目录可以同时构建，互不阻塞。
同一目录上后来的命令默认会一直等锁；`-N` 立即失败，`-T 30s` 最多等 30 秒，拿不到锁时都返回退出码 `4`。

<span id="继续阅读" data-td-print-local></span>

全部选项、结果字段与退出码见 [`sow create`](/zh/docs/command/create/) 和 [`sow prune`](/zh/docs/command/prune/)。
