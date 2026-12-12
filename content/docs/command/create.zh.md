---
title: "sow create"
linkTitle: "create"
description: "把一个装着 RPM 与 DEB 的目录变成 YUM/APT 仓库：参数、扫描规则、Pigsty 清理、RPM 签名与退出码。"
categories: [Command]
tags: [cli, simple-repository, rpm, deb]
url: "/zh/docs/command/create/"
aliases: ["/docs/reference/cli/create/"]
weight: 100
icon: fa-solid fa-folder-tree
---

`sow create` 在一个目录里、紧挨着软件包生成 YUM 与 APT 索引，把这个目录变成 `dnf` 和 `apt` 可以直接安装的[简易仓库](/zh/docs/start/concepts/#plain-or-managed)。
目录本身就是仓库的场景都适合用它：离线安装包、用别的方式同步来的镜像，或者替换一段 `createrepo_c` 脚本。
它会收录找到的每个有效版本，也不保留构建历史；要清掉被取代的 RPM 用 [`sow prune`](/zh/docs/command/prune/)，
需要多个 Dist、版本上限、构建历史或发布能力时，改用[标准仓库](/zh/docs/feature/managed/)。

## 语法 {#synopsis}

```text
sow create [DIR] [-j N] [--metadata-timestamp SECONDS] [--pigsty [--trim [--protect PATTERN]...]] [--strict] [-S KEY [--overwrite] [--passfile PATH]] [-T DUR | -N] [--json]
```

`DIR` 默认为当前目录。`--passfile` 必须与 `--sign-with` 一起使用，单独设置 `SOW_GPG_PASSFILE` 不会开启签名；
文件格式见[口令文件](/zh/docs/reference/config/#passfile)。

## 参数 {#options}

| 参数 | 说明 | 默认 |
|---|---|---|
| `-j, --jobs N` | 处理软件包的并发工作线程数 | 逻辑 CPU 数 |
| `--metadata-timestamp SECONDS` | RPM repomd 的 data 时间戳，取值 `0` 至 `253402300799` 的 Unix 秒；不影响 DEB、包时间或 gzip 头 | `0` |
| `--pigsty` | 启用 Pigsty 兼容清理与 `repo_complete` 门禁 | 关闭 |
| `--trim` | 打包单个离线仓库时原地裁剪可选包，需要 `--pigsty` | 关闭 |
| `--protect PATTERN` | 保护包名、DEB 虚拟包名或 `./文件名`，可重复，仅用于 `--trim` | 无 |
| `--strict` | 遇到损坏、不可读、源码、冲突包（或非 `--pigsty` 空目录）时以非零退出失败，而不是跳过并告警 | 关闭 |
| `-S, --sign-with KEY` | 用 GPG 密钥 ID 或指纹为未签名 RPM 补签 | 关闭 |
| `--passfile PATH` | 为 `--sign-with` 提供口令文件 | `SOW_GPG_PASSFILE`，再沿用 RPM/GPG 行为 |
| `--overwrite` | 重签全部 RPM；必须与 `--sign-with` 同用 | 关闭 |
| `-T, --timeout DUR` | 等待锁的最长时间；`0` 表示无限等待 | `0` |
| `-N, --no-wait` | 锁被占用时立即失败 | false |
| `--json` | 输出 JSON | false |
| `-h, --help` | 显示帮助 | — |
{.wide .expand}

## 示例 {#examples}

给一个同时装着 RPM 和 DEB 的目录建索引：

```console
sow create /srv/flat
created /srv/flat: rpm=3 deb=1 signed=0 removed=0 marker=false noop=false recovered=false
```

```console
ls /srv/flat
centos-release-6-0.el6.centos.5.x86_64.rpm
centos-release-7-2.1511.el7.centos.2.10.x86_64.rpm
epel-release-7-5.noarch.rpm
libpq5_18.3-1_amd64.deb
Packages
Packages.gz
repodata
```

软件包有变化就再跑一次。目录没变时，它什么也不写：

```console
sow create /srv/flat
created /srv/flat: rpm=3 deb=1 signed=0 removed=0 marker=false noop=true recovered=false
```

给脚本用的同一份结果：

```console
sow create /srv/flat --json
{"schema":"sow.cli/v1","command":"create","ok":true,"repository":null,"operation":null,"result":{"dir":"/srv/flat","rpm":3,"deb":1,"kept":["centos-release-6-0.el6.centos.5.x86_64.rpm","centos-release-7-2.1511.el7.centos.2.10.x86_64.rpm","epel-release-7-5.noarch.rpm","libpq5_18.3-1_amd64.deb"],"removed":[],"marker":false,"noop":true,"recovered":false},"errors":[]}
```

用八个工作线程重建 Pigsty 离线仓库，发布时间根据该仓库的发布历史选定：

```bash
sow create /www/pigsty -j 8 --pigsty --metadata-timestamp "${PUBLISH_TIME:?Set the verified publication time}"
```

`PUBLISH_TIME` 由你自己记录；客户端要求时，还要为生成的 `repomd.xml` 签名，见[发布时间](#publication-time-for-existing-yum-repositories)。

<span id="description" data-td-print-local></span>

## 输入与输出 {#scan-rules}

`create` 只读取 `DIR` 顶层以 `.rpm` 或 `.deb` 结尾、且目标是普通文件的条目。指向软件包文件的符号链接也算在内；
子目录和 `sow.yml` 一概不看，在工作区内运行会被拒绝。格式和架构都从包头读取，找到的每种架构都会进入索引。

| 找到的软件包 | 生成的索引 |
|---|---|
| RPM | `repodata/` |
| DEB | `Packages` 与 `Packages.gz` |
| 两者都有 | 两套都生成 |
{.wide .expand}

索引用相对路径引用软件包：RPM 用文件名，DEB 用 `./<文件名>`。因此这个目录可以原样通过 HTTP 提供，也可以作为 `file://` 软件源。
DEB 部分是 flat 格式的 APT 仓库，也就是没有 `dists/` 层级、也没有 `Release` 文件的 APT 仓库，所以 APT 客户端用 `deb [trusted=yes] URL ./` 引用它。
软件包文件保持不动，只有两个例外：`--pigsty` 会删除命中规则的包，`--sign-with` 会用签名后的副本替换 RPM。

`create` 默认跳过损坏、不可读的软件包和源码 RPM（`src`、`nosrc`），并发出告警。`--pigsty` 的基础清理先于包坐标检查执行，`--trim` 在处理完冲突后执行。

同一包名、架构和版本出现多次时，`create` 按文件名排序，索引采用首个有效文件。例如，DEB 的 `1.0-1` 和 `1.00-1` 版本相等。后续文件如果 SHA-256 不同，会被跳过并告警。如果字节相同，两个文件都计入 `kept`，使用 `--pigsty` 时也都写入完成标记，索引里只有一条记录。

某种格式的候选包全部失败时，SOW 保留该格式的旧索引，仍可发布另一种格式。在 `--pigsty` 模式下，保留旧索引还需要能从原有的 `repo_complete` 读出对应格式的条目。如果无法沿用这些条目，SOW 会告警并跳过整次更新。新目录没有需要沿用的旧索引。

如果把某种格式的包全部移走，再次构建会清理该格式原有的索引。全新的空目录默认只产生告警。加上 `--pigsty` 时，空目录会得到一份空的 `repo_complete`。

文本模式把告警写到 stderr。成功的 `--json` 运行将诊断写到 stdout，存在告警或跳过的文件时才分别返回 `result.warnings` 或 `result.skipped`。

加上 `--strict` 后，任何被跳过的包、坐标冲突或空目录（未加 `--pigsty` 时）都会在写入之前失败。损坏或不可读的包以退出码 `1` 结束；
源码 RPM、坐标冲突或空目录以退出码 `6` 结束：

```console
sow create /srv/empty --strict
plain: scan /srv/empty: no supported top-level RPM or DEB packages
```

## 确定性输出与幂等 {#deterministic-output-and-idempotence}

同样的软件包、同样的时间戳，`create` 渲染出的元数据逐字节相同（用 `--overwrite` 重签软件包时除外）。gzip 输出是确定的，
`repomd.xml` 中的 `<revision>` 为 `0`，data 时间戳也默认为 `0`，除非用 `--metadata-timestamp` 指定。
正因如此，对未变化的目录重跑时不会改写任何文件，并报告 `noop=true`。

## 保留上一轮 RPM 索引 {#keep-the-previous-rpm-indexes}

客户端如果恰好在更新前拿到了 `repomd.xml`，仍然需要它引用的那些以校验和命名的元数据文件。所以 SOW 会保留当前和紧邻上一版
`repomd.xml` 引用的 RPM 元数据；没有变化的运行不会推进这个保留窗口。隐藏文件 `.sow-plain-rpm-history.json` 记录这些引用，
把目录复制到别处继续构建时要一并带上。它只是保留记录，不是恢复日志。

窗口只覆盖上一版索引，也从不保留已删除的包文件。如果客户端缓存跨越多轮更新，请在发布层保留它们需要的软件包和元数据。

## 已有 YUM 仓库的发布时间 {#publication-time-for-existing-yum-repositories}

`--metadata-timestamp` 只设置 `repomd.xml` 里的 data 时间戳，软件包、压缩 XML 和 DEB 索引都不受影响。默认值为 `0`，
取值范围为 `0..253402300799` Unix 秒。

SOW 接手一个已有的 YUM 仓库时，这个值就很关键：EL7 YUM 会拒收最大 data 时间戳早于本地缓存的元数据。
选择一个不低于历史已发布最大值的时间，并且每次内容变化都至少增加一秒：

```bash
sow create /srv/flat --metadata-timestamp "${PUBLISH_TIME:?Set the publication time}"
```

把这个时间记下来，每次更新都传入；省略此选项会重新变回 `0`。恢复旧的包集合也算一次新发布，时间戳仍要递增。
使用秒值，不要传毫秒值，也不要用未来时间。`create` 不签署 `repomd.xml`，也不会更新或删除旧的 `repomd.xml.asc`；
客户端校验这个签名时，每次变化后都要重新生成。完整流程见[迁移已有 YUM 仓库](/zh/docs/tutorial/yum-migration/)。

## RPM 包签名 {#signing-rpms}

`-S/--sign-with KEY` 通过本机的 RPM/GPG 环境为 RPM 签名。`KEY` 是 16 位十六进制密钥 ID，或 40/64 位十六进制指纹，
可以带 `0x` 或 `0X` 前缀。`PATH` 中要有 `rpm` 和 `gpg`，私钥也要对它们可用；密钥带口令时，传入 `--passfile PATH`
或设置 `SOW_GPG_PASSFILE`。

- 默认只给没有可解析嵌入 OpenPGP 签名（原生 RPM 6 `RPMSIGTAG_OPENPGP` 标签 278、签名头标签 267 中的 RSA/DSA/ECDSA/EdDSA，
  或旧版 PGP 标签）的 RPM 签名；已有签名的包保持原字节。
- `--overwrite` 对全部保留下来的 RPM 执行 `rpm --resign`，必须与 `--sign-with` 同用。
- SOW 先给私有副本签名，对新签名做 OpenPGP 密码学验证（支持 RPM v4，以及 RPM v6 标签 278，含多签 RPM），
  确认包身份和内容没变，然后才替换原文件。索引描述的是签名后的最终文件。
- 需要签名的 RPM 如果是符号链接或不是普通文件，SOW 拒绝执行，而不会就地签名。
- `--pigsty` 清理后一个 RPM 都不剩时，`--sign-with` 只给出告警；加了 `--strict` 则直接失败。

```console
sow create /srv/flat --overwrite
usage error: --overwrite requires --sign-with

sow create /srv/flat -S ZZZZ
usage error: --sign-with must be a 16, 40, or 64 hexadecimal GPG key ID/fingerprint

sow create /srv/flat -S 0123456789ABCDEF --overwrite
plain: sign rpm epel-release-7-5.noarch.rpm: rpm executable is required for --sign-with

sow create /srv/deb-only -S 0123456789ABCDEF --strict
plain: sign rpm: --sign-with requires at least one retained top-level RPM package
```

<span id="--pigsty" data-td-print-local></span>

## --pigsty {#pigsty}

`--pigsty` 按 Pigsty 的清理规则处理包文件，并写入完成标记：

1. 删除解析架构为 `i386` 的 DEB；RPM 不会仅因为架构是 `i386/i486/i586/i686` 而被删除。
2. 删除上游版本恰为 `3.0.4` 的 `patroni` RPM 和 DEB。自 0.10.0 起，也删除同版本的 `patroni-etcd` RPM。SOW 读取包内元数据，文件改名不影响判断。RPM 比较 `VERSION`，DEB 去掉 epoch 与 Debian revision 后再比。
3. 在 `repo_complete` 中按文件名字节序写入保留包的摘要，格式为 `<sha256><两个空格><basename>`。本轮跳过的新输入会留在磁盘上，没有新条目。如果沿用某种格式的旧索引，也沿用该格式原有的标记条目。

```console
sow create /srv/pigsty --pigsty
created /srv/pigsty: rpm=2 deb=0 signed=0 removed=2 marker=true noop=false recovered=false
```

```console
cat /srv/pigsty/repo_complete
b4111ef2a51542eacc9bd1ebd080da02e53d400f9d172530c75a1e4ac06e7ead  centos-release-7-2.1511.el7.centos.2.10.x86_64.rpm
d6f332ed157de1d42058ec785b392a1cc4b5836c27830af8fbf083cce29ef0ab  epel-release-7-5.noarch.rpm
```

清理只处理解析成功且命中规则的顶层普通包文件；`annobin-docs` 这类文档包除非命中规则，否则保留。
SOW 先撤下旧的 `repo_complete`，再替换索引、删除命中规则的包，最后写入新标记。所以标记缺失就说明构建还没完成：
等 `repo_complete` 出现后再对外提供仓库。

### 裁剪单个离线仓库 {#trim}

从 0.10.0 起，打包机可以在生成索引时一并裁剪可选包。**这会从目录里删除文件。** 如果有其他仓库依赖这里的软件包，请省略 `--trim`。

```bash
sow create --pigsty --trim /www/pigsty
```

- 对带 EL9 及以上发行标记的 RPM，SOW 裁剪可选的 `proj-data` 与 `proj-data-*`，保留其他包硬依赖的数据包。DEB 的 `proj-data` 保留。
- 对 DEB，只有 `gpg-agent` 依赖 `pinentry-curses | pinentry`，且每个目标架构都有适用的 `pinentry-curses` 时，SOW 才移除其他提供者和专属依赖。共享依赖和需要与保留包版本一致的关联包会保留。

如果明确需要 Qt 前端，首次打包就指定 `--protect pinentry-qt`。文件名模式以 `./` 开头，如 `--protect './custom-*.deb'`。给通配符加引号。文件模式未匹配时，SOW 会告警并跳过本轮可选裁剪。`--protect` 不改变基础清理规则。变更保留清单时，从完整目录重新打包。

<span id="repo_complete-门禁" data-td-print-local></span>

## repo_complete 门禁 {#the-repo_complete-gate}

目录里有 `repo_complete`，或者有 `sow prune` 中断后留下的 `.sow-prune-repo-complete`，就说明它属于 Pigsty 流程。
不带 `--pigsty` 时，`create` 拒绝重建这样的目录，否则标记描述的就是旧的包集合：

```console
sow create /srv/pigsty
plain: marker gate /srv/pigsty/repo_complete: repo_complete exists; use --pigsty or remove it explicitly before rebuilding
```

需要继续使用标记时，加上 `--pigsty` 重跑；不再使用时，先把标记移出目录。

## 来自其他工具的元数据 {#metadata-from-other-tools}

`create` 会替换已有的 `repomd.xml`，SOW 不生成的独立元数据，例如软件包组（`comps`）、updateinfo 或 modules，不会带入新索引。
被丢弃的数据类型在文本模式下以告警写到 stderr，使用 `--json` 时列在结果的 `dropped_metadata` 字段中。
包索引的其他编码（`*_db`、`*_zck`）会被丢弃，但不会列出。这样已有的仓库都能重建，包括 Pigsty v4.4.0 在 EL8/9 上生成、
带有旧版 modules 元数据的仓库。客户端仍然需要被丢弃的记录时，继续用原来的工具维护该仓库；
[`sow prune`](/zh/docs/command/prune/) 遇到这类索引会直接拒绝。

要列出被丢弃的类型，旧索引必须可读、格式有效且不超过 16 MiB。超过上限或格式错误的旧索引，`create` 仍会替换，只是列不出类型。

<span id="package-io-and-final-validation" data-td-print-local></span>
<span id="锁staging-与覆盖重建" data-td-print-local></span>

## 锁与中断恢复 {#locking-staging-and-overwrite-rebuild}

`create` 在更新索引期间锁定目标目录。绑定目标之后（在等待繁忙目标之前）它就释放父目录锁，所以相邻目录上的运行互不阻塞。
用 `--timeout` 或 `--no-wait` 控制等锁方式。

`create` 运行期间不要改动目录。SOW 扫描完后、替换索引前会再次检查软件包，发现变化就以退出码 `5` 停止。

中断可能让索引只更新了一部分。用同样的选项重跑 `sow create` 即可：简易仓库总是按当前软件包从头重建，
所以结果字段 `recovered` 始终为 `false`。需要基于操作日志的恢复时，使用标准仓库。

## 退出码 {#exit-codes}

| 码 | 触发条件 |
|---|---|
| `0` | 索引写出成功，或输入未变化产生 no-op |
| `1` | 目录不可读或不存在、渲染失败、签名工具失败（包括缺少 `rpm` 或 `gpg`）、签名需要的口令文件不存在、不可读或格式错误，或在 `--strict` 模式下遇到损坏或不可读的包（包括失效的符号链接） |
| `2` | 用法错误——时间戳非法、`--overwrite` 或 `--passfile` 未配 `--sign-with`、`--passfile` 路径非法/为空、密钥格式非法、`--no-wait` 与非零 `--timeout` 同用 |
| `4` | 目录写锁被占用，且给了 `--no-wait` 或 `--timeout` 到期 |
| `5` | 发布前输入文件发生变化，或受控输出路径未通过完整性检查 |
| `6` | 目录位于工作区内（上层有 `.sow`）、已有 `repo_complete` / `.sow-prune-repo-complete` 但未使用 `--pigsty`、需要签名的 RPM 是符号链接或非普通文件，或在 `--strict` 模式下遇到空目录、源码 RPM、坐标冲突，或 `--sign-with` 没有可签的 RPM |
{.wide .expand}

失败时加 `--json` 仍会输出封装，`ok` 为 false，并给出错误类别：

```console
sow create /srv/empty --strict --json
{"schema":"sow.cli/v1","command":"create","ok":false,"repository":null,"operation":null,"result":null,"errors":[{"code":6,"class":"rejected","message":"operation rejected: plain: scan /srv/empty: no supported top-level RPM or DEB packages"}]}
```

## 参见 {#see-also}

- [简易仓库](/zh/docs/feature/plain/) —— `create` 背后的设计
- [快速上手](/zh/docs/start/quickstart/) —— 五分钟建好一个简易仓库
- [仓库布局](/zh/docs/reference/layout/) —— 简易仓库在磁盘上长什么样
- [仓库签名](/zh/docs/tutorial/signing/) —— 生成与使用签名密钥
- [迁移已有 YUM 仓库](/zh/docs/tutorial/yum-migration/) —— 替换已有的元数据生成流程
