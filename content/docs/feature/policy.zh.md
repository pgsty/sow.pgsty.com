---
title: "成员策略"
linkTitle: "成员策略"
description: "让调试包与 JIT 子包不进入索引，并限制每个 Dist 中每个软件包保留的版本数。"
categories: [Feature]
tags: [policy, standard-repository]
url: "/zh/docs/feature/policy/"
weight: 500
icon: fa-solid fa-filter
---

上游构建产物里通常有一些你并不想发布的包：`-debuginfo` 与 `-debugsource` RPM、PostgreSQL 的 `-llvmjit` 子包、
Debian 的 `-dbgsym` 包。另一方面，一个持续加包的仓库会把收到过的每个版本都留着，客户端每次下载的索引也就随着每次发版越来越大。
在[标准仓库](/zh/docs/start/concepts/#plain-or-managed)中，每个 Dist（`el9` 这样的具名软件包集合）都有两项设置解决这两个问题：`exclude` 剔除匹配规则的包，`limit` 让每个包只保留最新的几个版本。

```yaml
repos:
  demo:
    dists:
      el9:
        format: rpm
        limit: 2
        exclude:
          - kind: [debuginfo, debugsource, llvmjit]
```

配置这条策略后，`sow add` 不会把调试包和 JIT 子包放进 `el9`；某个包加入第三个版本时，最旧的版本会在同一次操作中退出索引。

<span id="两条规则与它们的顺序" data-td-print-local></span>
<span id="策略作用于完整候选集" data-td-print-local></span>

## SOW 如何应用策略 {#how-policy-is-applied}

凡是可能改变成员的命令，都会重新应用策略。`add`、`rm`、`build` 都以每个选中 Dist 的完整候选集合为输入，
也就是现有成员加上本次新输入的包，先执行 `exclude`，再对剩下的包执行 `limit`。
结果只取决于这个集合，与包到达的先后顺序无关。所以，向一个已经满额的分组加入更旧的版本不会改变任何东西：这个旧版本一到就被版本上限挡掉。

在 `sow.yml` 里修改策略会让 Dist 变脏，但在下一次构建之前不会改变任何成员：

```bash
sow config check
sow status -r demo    # status=dirty dirty_dists=el9
sow build -r demo     # 对现有成员应用新策略
```

构建只对当前成员应用策略，所以修改策略只会从索引中移除包，不会加入任何包。详见[放宽策略](#restore-a-removed-version)。

<span id="exclude" data-td-print-local></span>
<span id="排除软件包" data-td-print-local></span>

## 排除软件包 {#exclude-packages}

`exclude` 是一组规则。任一规则匹配，SOW 就排除该包；一条规则内的所有字段都匹配，规则才算匹配；一个字段内任一模式匹配，字段就算匹配。

```yaml
exclude:
  - kind: [debuginfo, debugsource, dbgsym, dbg, llvmjit]
  - name: ["test-*", "*-experimental"]
    arch: [aarch64]
```

第一条规则在所有架构上剔除调试包和 JIT 包；第二条剔除名称以 `test-` 开头或以 `-experimental` 结尾的 `aarch64` 包。

| 字段 | 匹配的包属性 |
|---|---|
| `name` | 二进制包名 |
| `source` | 规范化的源码包名 |
| `arch` | `x86_64`、`aarch64` 或 `neutral` |
| `kind` | 下表中的包类型 |
| `format` | `rpm` 或 `deb` |
{.wide .expand}

模式区分大小写，可以是精确字符串，也可以是 shell 通配符（`*`、`?`、`[...]`），不支持正则表达式、版本比较或取反。
`sow config check` 会拒绝空规则、空模式、首尾带空白的模式、同一字段内的重复模式以及非法通配符。

SOW 根据二进制包名的后缀确定 `kind`：

| 格式 | 包名后缀 | `kind` |
|---|---|---|
| RPM | `-debuginfo` | `debuginfo` |
| RPM | `-debugsource` | `debugsource` |
| RPM | `-llvmjit` | `llvmjit` |
| DEB | `-dbgsym` | `dbgsym` |
| DEB | `-dbg` | `dbg` |
| 任意 | 没有匹配的后缀 | `main` |
{.wide .expand}

SOW 不会拿这张表校验 `kind` 模式，所以 `kind: [debug]` 这样的笔误是合法配置，只是什么都匹配不到。
用 `sow show PACKAGE --json` 可以查看已入库包的 `kind`。

<span id="limit" data-td-print-local></span>
<span id="限制版本数量" data-td-print-local></span>

## 限制版本数量 {#limit-versions}

`limit: N` 让每个二进制包名在每个架构上保留最新的 `N` 个版本。`x86_64` 与 `aarch64` 分别计数；
架构无关包（`noarch` 或 `all`）自成一组，即使与某个架构相关包同名也一样。默认值 `0` 保留所有版本，负数是配置错误。

“最新”按各格式原生的版本规则排序，从不按字符串比较。RPM 用 `rpmvercmp` 比较 epoch、version 和 release，
支持 `~` 预发布与 `^` 快照版本（`2.0~rc1 < 2.0 < 2.0^20250611 < 2.0.1`）；DEB 使用 Debian 版本排序。
epoch 最先比较，这一点容易让人意外：CentOS 4 的 `centos-release` 包 epoch 为 6，因此排在 epoch 为 0 的 CentOS 7 同名包之前。

<span id="读取策略结果" data-td-print-local></span>

## 读取策略结果 {#read-policy-results}

`sow add` 为每个输入输出一行，并给出它在每个选中 Dist 中的结果。下例中，`el9` 配置了 `limit: 2` 和一条排除 `epel-*` 的规则，
并且已经收录了 `centos-release` 的 `0:6` 和 `0:7`：

```console
sow add rpms/centos-release-4-0.1.x86_64.rpm rpms/epel-release-7-5.noarch.rpm -r demo
add repository=demo operation=6919779572306201678 accepted=1 failed=0 memberships=+1/-1 revision=2 generation=4 dirty=false
item input="rpms/centos-release-4-0.1.x86_64.rpm" status=accepted format=rpm coordinate="centos-release-6:4-0.1.x86_64" sha256:7886102c... dists=el9:accepted
item input="rpms/epel-release-7-5.noarch.rpm" status=excluded format=rpm coordinate="epel-release-0:7-5.noarch" sha256:d6f332ed... dists=el9:excluded

sow add rpms/centos-release-6-0.el6.centos.5.x86_64.rpm -r demo
add repository=demo operation=2344830323726248547 accepted=0 failed=0 memberships=+0/-0 revision=2 generation=4 dirty=false
item input="rpms/centos-release-6-0.el6.centos.5.x86_64.rpm" status=excluded format=rpm coordinate="centos-release-0:6-0.el6.centos.5.x86_64" sha256:ffd9e7bd... dists=el9:limited
```

epoch 为 6 的包比两个现有成员都新，因此被接受，`0:6` 退出该 Dist（`memberships=+1/-1`）。
之后再把 `0:6` 加回来不会有任何效果，因为它已经比两个成员都旧。

没有任何选中 Dist 接受的输入，整体状态为 `excluded`；各 Dist 的结果说明原因：`excluded` 表示命中排除规则，
`limited` 表示超出版本数量限制。使用 `--json` 时，读取 `.result.items[].status` 与 `.result.items[].dists`。
策略结果不算失败：既不计入失败输入，也不影响退出码。选中多个 Dist 时，一个 Dist 可以接受另一个 Dist 排除的包。
没有任何 Dist 接受的新包不会存入包池。

<span id="放宽策略永远不会复活任何东西" data-td-print-local></span>
<span id="恢复已移除的版本" data-td-print-local></span>

## 放宽策略不会恢复软件包 {#restore-a-removed-version}

提高 `limit`、删除排除规则、移除某个包的最新版本，都不会让已被策略移除的版本回来。
策略只是过滤候选集合，而被移除的版本已经不在集合里了：SOW 记录的是当前成员，而不是“规则允许时本该是成员”的包。
好处是，修改配置本身永远不会把包放进索引，只有 `add` 才会。

要恢复某个版本，重新加入它的包文件：

```bash
sow add ./archive/example-1.0-1.x86_64.rpm -r demo -d el9
```

策略移除的是成员关系，不是包字节。如果某个已构建或已保留的构建快照（Generation）仍需要这个文件，它就还在包池里，`add` 会将其报告为 `reused`。
[`sow gc`](/zh/docs/command/gc/) 回收没有任何引用的包文件；发布目标使用 `sow gc TARGET`。

<span id="预览一次决策" data-td-print-local></span>
<span id="预览移除结果" data-td-print-local></span>

## 预览移除结果 {#preview-removal}

```bash
sow rm example -r demo -d el9 --check
```

预览会列出你的引用匹配到的成员，以及移除后本地文件的预期变化（包括策略连带引起的索引变化），不改变仓库状态。
在 JSON 中，先确认 `prediction_complete`，再把文件列表当作完整计划。预览可用的选项见 [`sow rm`](/zh/docs/command/rm/#preview-with-check)。

完整配置见[配置参考](/zh/docs/reference/config/#exclusion-rules)，所有输入结果见 [`sow add`](/zh/docs/command/add/)。

<span id="继续阅读" data-td-print-local></span>
