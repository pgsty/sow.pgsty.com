---
title: "sow add"
linkTitle: "add"
description: "把 RPM 与 DEB 软件包加入 Dist：参数、逐项结果、策略结果、部分成功的批次与退出码。"
categories: [Command]
tags: [cli, standard-repository, policy]
url: "/zh/docs/command/add/"
aliases: ["/docs/reference/cli/add/"]
weight: 600
icon: fa-solid fa-plus
---

软件包通过 `sow add` 进入[标准仓库](/zh/docs/start/concepts/#plain-or-managed)。它从包头读取每个文件的格式和架构，把文件在仓库包池中只存一份，
加入所选 Dist 的期望成员，应用各 Dist 的 `exclude` 与 `limit` 策略，然后构建这些 Dist 的本地索引。
要分几批导入、最后统一构建，使用 `--skip`；之后运行 [`sow publish`](/zh/docs/command/publish/) 更新远程目标。
只想就地给一个软件包目录建索引、不需要工作区时，改用 [`sow create`](/zh/docs/command/create/)。

<span id="语法" data-td-print-local></span>

## 语法 {#synopsis}

```text
sow add PATH... [-R|--recursive] [--skip] [-j|--jobs N] [-C|--workdir DIR] [-r|--repo NAME] [-d|--dist NAME]... [-T|--timeout DUR | -N|--no-wait] [--json] [--passfile PATH]
```

`PATH` 是 RPM/DEB 文件或目录。RPM 包签名发生在导入阶段，`--skip` 并不能跳过它，所以签名仍可能需要[口令文件](/zh/docs/command/#passfile)。

<span id="参数" data-td-print-local></span>

## 参数 {#options}

| 参数 | 说明 | 默认 |
|---|---|---|
| `-R, --recursive` | 递归进入 `PATH` 目录的子目录 | 关闭（只扫顶层） |
| `--skip` | 只更新期望状态，不构建 | 关闭 |
| `-j, --jobs N` | 解析、哈希与渲染的并发工作线程数 | 逻辑 CPU 数 |
| `-C, --workdir DIR` | 工作区发现的起始目录 | 当前目录 |
| `-r, --repo NAME` | 选择一个仓库 | [按选择规则](/zh/docs/command/#repository-selection) |
| `-d, --dist NAME` | 选择一个 Dist；可重复 | [按选择规则](/zh/docs/command/#dist-selection) |
| `-T, --timeout DUR` | 等待锁的最长时间；`0` 无限等待 | `0` |
| `-N, --no-wait` | 锁被占用时立即失败 | false |
| `--passfile PATH` | [本次签名的口令文件](/zh/docs/reference/config/#passfile) | 单个密钥配置，然后 `SOW_GPG_PASSFILE` |
| `--json` | 输出 JSON | false |
{.wide .expand}

## 示例 {#examples}

把两个 RPM 加入 `el9`：

```console
sow add /srv/pkg/centos-release-7-2.1511.el7.centos.2.10.x86_64.rpm /srv/pkg/epel-release-7-5.noarch.rpm -r pigsty -d el9
add repository=pigsty operation=8677129233475584643 accepted=2 failed=0 memberships=+2/-0 revision=3 generation=3 dirty=false
item input="/srv/pkg/centos-release-7-2.1511.el7.centos.2.10.x86_64.rpm" status=accepted format=rpm coordinate="centos-release-0:7-2.1511.el7.centos.2.10.x86_64" sha256:b4111ef2a51542eacc9bd1ebd080da02e53d400f9d172530c75a1e4ac06e7ead dists=el9:accepted
item input="/srv/pkg/epel-release-7-5.noarch.rpm" status=accepted format=rpm coordinate="epel-release-0:7-5.noarch" sha256:d6f332ed157de1d42058ec785b392a1cc4b5836c27830af8fbf083cce29ef0ab dists=el9:accepted
```

汇总行给出操作记录 ID、进入至少一个 Dist 的输入数（`accepted`）与失败数、成员增减、新的期望状态修订号和构建快照，
以及仓库是否仍为 dirty。随后每个输入一行 `item`，顺序稳定。

一次导入整棵目录树，最后只构建一次：

```bash
sow add /srv/build/ -R -r pgsql -d el9 --skip
sow status -r pgsql
sow build -r pgsql -j 12
sow check -r pgsql
```

## 输入与目标 {#inputs-and-targets}

`PATH` 是目录时只扫描顶层，除非加上 `-R`。递归扫描会忽略不可读的非软件包文件，并跟随你显式指定的、或指向软件包的符号链接。

用 `-r` 和 `-d` 选择一个仓库和一个或多个 Dist，也可以按[当前目录自动选择](/zh/docs/command/#dist-selection)。
RPM 与 DEB 混在一批时，每个包只进入所选 Dist 中格式相同的那些；没有同格式 Dist 可去的包会失败。
SOW 只检查格式和架构，不检查操作系统或依赖是否兼容，所以要按软件包的目标发行版选择 Dist。

<span id="逐项状态" data-td-print-local></span>

## 逐项状态 {#item-statuses}

每行 `item` 带一个总体 `status`，以及 `dists=` 中针对每个 Dist 的判定。

| 状态 | 含义 |
|---|---|
| `accepted` | 新建软件包对象，且至少增加一条成员关系 |
| `reused` | 内容已存在于本仓库；可能只是新增了成员关系引用 |
| `excluded` | 策略把它从所有目标 Dist 中移除——看 `dists=` 区分是 `excluded` 还是 `limited` |
| `failed` | 该包被拒绝，`error=` 字段说明原因 |
{.wide .expand}

`reused` 表示按内容去重：同一个文件加两次，不会产生第二个对象或重复的成员关系；加到第二个 Dist，也只是给包池里那唯一一份副本多加一条成员关系。
重复执行 `add` 仍会构建所选 Dist。Dist 已是最新时，构建快照不变；如果之前的 `--skip` 或配置修改让它变脏，就会补做构建，构建快照可能前进：

```console
sow add /srv/pkg/epel-release-7-5.noarch.rpm -r pigsty -d el9
add repository=pigsty operation=656950149626836753 accepted=1 failed=0 memberships=+0/-0 revision=4 generation=4 dirty=false
item input="/srv/pkg/epel-release-7-5.noarch.rpm" status=reused format=rpm coordinate="epel-release-0:7-5.noarch" sha256:d6f332ed157de1d42058ec785b392a1cc4b5836c27830af8fbf083cce29ef0ab dists=el9:accepted
```

## 策略：exclude 与 limit {#policy-exclude-and-limit}

新包并入每个目标 Dist 之后，SOW 在该 Dist 的完整候选集合（而不只是这一批）上先执行 `exclude`，再执行 `limit`。
被策略移除的包会如实报告，不算失败。RPM 版本顺序遵循 RPM 规则，包括插入符快照版本，例如 `2.0^20250611 < 2.0.1`。

```console
sow add /srv/pkg/debs -r pgsql -d trixielim
add repository=pgsql operation=4142220455201181493 accepted=3 failed=0 memberships=+3/-0 revision=6 generation=6 dirty=false
item input="/srv/pkg/debs/libpq5-dbgsym_18.3-1_amd64.deb" status=excluded format=deb coordinate="libpq5-dbgsym=18.3-1:amd64" sha256:cf491b9d9b218fa49ad2b41b4740d62cd972e1b515bf33677c2c3ead75acc60a dists=trixielim:excluded
item input="/srv/pkg/debs/libpq5_18.2-1_amd64.deb" status=excluded format=deb coordinate="libpq5=18.2-1:amd64" sha256:fa84dc641b7c686be2f9b512311ad0b74eac03e2afc9eff7e9af75b82b68ff41 dists=trixielim:limited
item input="/srv/pkg/debs/libpq5_18.3-1_amd64.deb" status=reused format=deb coordinate="libpq5=18.3-1:amd64" sha256:491992c502113627d44d0d66a2b189cdaa8accff293ebaf84fe10ccbc9da574c dists=trixielim:accepted
item input="/srv/pkg/debs/libpq5_18.3-1_arm64.deb" status=reused format=deb coordinate="libpq5=18.3-1:arm64" sha256:3a2f7ef7cddfa3dc06280ef59eda1dab9724d57499931ee80758b11531c1f40c dists=trixielim:accepted
item input="/srv/pkg/debs/pg-sample_1.17-1_all.deb" status=reused format=deb coordinate="pg-sample=1.17-1:all" sha256:f23581c5164a143e5e902232589adf1d30b73ba3857a692a11da607f246aacc3 dists=trixielim:accepted
```

这里 `trixielim` 配了 `exclude: [{kind: [dbgsym]}]` 与 `limit: 1`。dbgsym 包命中了排除规则，`libpq5 18.2-1` 则在版本上限下输给了 `18.3-1`。
两者的 `status` 都是 `excluded`，靠 `dists=` 中的判定（`excluded` 或 `limited`）区分。

`limit` 按二进制包名和规范架构分组，所以 `18.3-1:amd64` 与 `18.3-1:arm64` 在 `limit: 1` 下都能留下。同一次运行中，
一个包可以被某个 Dist 接受、被另一个 Dist 剔除。策略作用于期望成员，而不是 `pool/` 里残留的文件：放宽 `exclude` 或 `limit` 后，
要想找回某个包，需要对它再运行一次 `sow add`。

<span id="--skip" data-td-print-local></span>

## --skip {#skip}

同一个 Dist 中，同名同架构的 DEB 若出现等价版本（如 `1.0-1` 和 `1.00-1`），SOW 会在修改成员前拒绝整批输入。`--skip` 也会执行这项检查。

`--skip` 只提交期望状态的变更，`pool/`、`dists/` 和当前构建快照都保持不动。新的包文件放在私有的待构建存储里，等构建需要时再取用。
期望状态与构建状态不同时，仓库变为 dirty；重新添加一个没有变化的成员，仓库可能仍是 clean。

```console
sow add /srv/pkg/tree -R --skip -r pgsql -d trixie
add repository=pgsql operation=8405631664133415270 accepted=6 failed=0 memberships=+4/-0 revision=4 generation=3 dirty=true
```

```console
sow status -r pgsql
repository=pgsql status=dirty ready_to_copy=false revision=4 generation=3 dirty_dists=trixie pending=4/2326 locked=false
```

`pending=4/2326` 表示私有存储里有 4 个对象、共 2326 字节在等待。它们不会出现在 [`sow changes`](/zh/docs/command/changes/) 中，
只有构建成功后才会进入可交付的目录树。

<span id="架构是读出来的不是猜的" data-td-print-local></span>

## 软件包架构 {#architecture-is-read-never-guessed}

`add` 从包头读取格式和原生架构，再对照工作区的架构列表检查。架构未知或不在列表中的包会被拒绝：

```console
sow add /srv/pkg/centos-release-3.1-1.i386.rpm -r pigsty -d el9
add repository=pigsty operation=2298405058049158821 accepted=0 failed=1 memberships=+0/-0 revision=1 generation=3 dirty=false
item input="/srv/pkg/centos-release-3.1-1.i386.rpm" status=failed error="managed: operation rejected: unknown rpm package architecture \"i386\"; supported rpm package architectures are [x86_64, aarch64, noarch] (canonical families [x86_64, aarch64, neutral]); use a supported package or update only supported architecture families in sow.yml"
operation rejected: managed: operation rejected: no input package was accepted
```

RPM 的 `noarch` 与 DEB 的 `all` 是架构中性的。每个这样的包只产生一个软件包对象和一条成员关系，会出现在目标 Dist 的每个有效架构视图中，
但只限于你选择的 Dist。

<span id="部分成功的批次" data-td-print-local></span>

## 部分成功的批次 {#partial-batches}

即使同一批里有输入失败，合法且无冲突的包照样提交。每个失败的输入各自带着错误信息，命令退出 `3`：

```console
sow add /srv/pkg/centos-release-3.1-1.i386.rpm /srv/pkg/centos-release-6-0.el6.centos.5.x86_64.rpm -r pigsty -d el9
add repository=pigsty operation=4623871845694427260 accepted=1 failed=1 memberships=+1/-0 revision=5 generation=5 dirty=false
item input="/srv/pkg/centos-release-3.1-1.i386.rpm" status=failed error="managed: operation rejected: unknown rpm package architecture \"i386\"; ..."
item input="/srv/pkg/centos-release-6-0.el6.centos.5.x86_64.rpm" status=accepted format=rpm coordinate="centos-release-0:6-0.el6.centos.5.x86_64" sha256:ffd9e7bdaa4884831a6c055ada01dac96b84c50a8d518dac409b445af5dadc16 dists=el9:accepted
managed: batch partially succeeded
```

如果所有输入都失败（就像上面的架构示例），命令退出 `6`，期望成员和公开内容都保持原样；文本输出仍会逐个列出失败的输入和原因，
JSON 则把它们放在 `result.items` 中。被策略排除不算失败，所以一批包即使全部被策略排除也会成功，向空 Dist 添加时也是如此。

用 SIGINT 或 SIGTERM 中断 `add` 时，它退出 `130`。用同样的输入文件重新运行即可，恢复过程会保留已经提交的成员变更。

已发布过的包池路径即使经过本地 GC 也仍然被占用，所以包内容变了就要换新的版本号和文件名。路径冲突的输入会被拒绝，其他有效输入仍可成功。
再次添加同一个包时，保持文件名大小写一致：只有大小写不同的路径会冲突；在大小写不敏感的文件系统上，源码包目录名也必须能够区分，
见[工作区文件系统](/zh/docs/reference/compatibility/#workspace-filesystem)。

<span id="处理顺序" data-td-print-local></span>

## 处理顺序 {#processing-order}

SOW 先检查软件包，按配置为新 RPM 签名，再执行 `exclude` 与 `limit`、记录最终成员；未设置 `--skip` 时接着构建。输入文件从不修改，签名在私有副本上完成。

<span id="rpm-签名模式" data-td-print-local></span>

## RPM 签名模式 {#rpm-signing-modes}

标准仓库的 RPM 包签名在 `sow.yml` 的 `signing.rpm.packages.mode` 中配置，命令行没有覆盖开关。

| 模式 | 行为 |
|---|---|
| `never` | 完整保留输入字节 |
| `fill` | 无签名或签名不受信任时用配置密钥签名；已有能被 `trusted_keys` 验证的签名则保持字节。配置了密钥时的默认值 |
| `always` | 确保最终包由配置密钥有效签名；否则对暂存副本重签 |
{.wide .expand}

没有配置密钥时只能用 `never`。签名验证同时支持 RPM v4 与 v6，包括原生 `RPMSIGTAG_OPENPGP` 标签 278（含双签与多签 RPM），
以及签名头标签 267（`RPMSIGTAG_DSA`）中的 RSA、DSA、ECDSA 和 EdDSA（Ed25519）OpenPGP 数据包。

重复导入时，内容相同的软件包会被复用。如果 RPM 只有签名不同，而已存的包满足当前签名策略，也可以复用。包内容改变或已存签名不符合策略时，
会产生坐标冲突。完整的匹配规则见[签名模型](/zh/docs/feature/signing/)。

## 退出码 {#exit-codes}

| 码 | 触发条件 |
|---|---|
| `0` | 输入处理完成，包括按策略排除的输入；构建完成或已跳过 |
| `1` | 运行时 I/O、解析器、渲染器或签名失败 |
| `2` | 用法错误、工作区未找到，或仓库/Dist 选择有歧义 |
| `3` | 部分批次——至少一项已提交，至少一项失败 |
| `4` | 仓库锁被占用，且给了 `--no-wait` 或 `--timeout` 到期 |
| `5` | 完整性或恢复错误，包括在 `applied` 之后构建失败 |
| `6` | 全部输入失败，或选择范围、签名、状态前提不允许执行操作 |
| `130` | 被 SIGINT 或 SIGTERM 中断；用相同输入重新运行 |
{.wide .expand}

<span id="参见" data-td-print-local></span>

## 参见 {#see-also}

- [sow rm](/zh/docs/command/rm/) —— 反向操作
- [sow build](/zh/docs/command/build/) —— `--skip` 之后构建
- [成员策略](/zh/docs/feature/policy/) —— `exclude` 规则与 `limit` 语义详解
- [签名模型](/zh/docs/feature/signing/) —— 两条信任链与密钥引用
- [包引用](/zh/docs/reference/package-ref/) —— item 行中坐标的写法
