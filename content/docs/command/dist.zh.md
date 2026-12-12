---
title: "sow dist"
linkTitle: "dist"
description: "创建、列出、查看和删除 Dist，也就是客户端用来安装的 RPM 或 DEB 软件包集合。"
categories: [Command]
tags: [cli, dist, standard-repository]
url: "/zh/docs/command/dist/"
aliases: ["/docs/reference/cli/dist/"]
weight: 500
icon: fa-solid fa-layer-group
---

Dist 是客户端眼中的一个发行版，例如 `el9` 或 `trixie`。它只能是 RPM 或 DEB 中的一种，有自己的架构视图、
策略（`limit`、`exclude`）和 `dists/` 下的索引，同时与同一个[标准仓库](/zh/docs/feature/managed/)中的其他 Dist 共用 `pool/`。`sow dist` 负责创建、列出、查看和删除 Dist。
要修改 Dist 的架构或策略，编辑 `sow.yml`，再运行 [`sow config check`](/zh/docs/command/config/) 和 [`sow build`](/zh/docs/command/build/)。

## 语法 {#synopsis}

```text
sow dist ls [-C DIR] [-r NAME] [--json]
sow dist new NAME --format rpm|deb [--arch ARCH]... [-C DIR] [-r NAME] [-T DUR | -N] [--json] [--passfile PATH]
sow dist show NAME [-C DIR] [-r NAME] [--json]
sow dist rm NAME [-f|--force] [-C DIR] [-r NAME] [-T DUR | -N] [--json] [--passfile PATH]
```

`dist new` 与 `dist rm` 接受 [`--passfile`](/zh/docs/command/#passfile)，用于签名检查、签名或恢复中断的操作。`dist ls` 与 `dist show` 不读取口令文件。

## 示例 {#examples}

在一个仓库中创建一个 RPM Dist 和一个 DEB Dist：

```bash
sow dist new el9 --format rpm -r pgsql
sow dist new trixie --format deb -r pgsql
```

创建 beta Dist，在 `sow.yml` 中设置保留策略，然后重建：

```bash
sow dist new el9-beta --format rpm -r pgsql
$EDITOR sow.yml          # el9-beta: { limit: 0 }
sow config check
sow build -r pgsql -d el9-beta
```

列出需要构建的 Dist：

```bash
sow dist ls -r pgsql --json | jq -r '.result.dists[] | select(.dirty) | .name'
```

## 命名 {#naming}

Dist 名与仓库名规则相同：`[a-z0-9][a-z0-9._-]*`，排除 `.`、`..`、`.sow`、`pool`、`dists`。
选择能说明发行版或渠道的名称，例如 `el9`、`trixie` 或 `el9-beta`；SOW 不会根据名称推断包格式或策略。

## sow dist ls {#sow-dist-ls}

列出所选仓库的 Dist，只读。

```console
sow dist ls -r pigsty
NAME	FORMAT	ARCHITECTURES	DESIRED	BUILT	GENERATION	DIRTY	DIRTY_REASONS
el9	rpm	x86_64,aarch64	0	0	1	false	[]
trixie	deb	x86_64,aarch64	0	0	2	false	[]
```

`DESIRED` 与 `BUILT` 是成员数。期望状态领先于上一次构建时，`DIRTY_REASONS` 会说明原因：

```console
sow dist ls -r demo
NAME	FORMAT	ARCHITECTURES	DESIRED	BUILT	GENERATION	DIRTY	DIRTY_REASONS
el9	rpm	x86_64,aarch64	2	1	4	true	["Desired and Built membership sets differ"]
```

即使成员数相同，待处理的仓库维护也可能让 Dist 变脏，所以在认定某个 Dist 可以交付之前，先看 `dirty_reasons` 和 [`sow status`](/zh/docs/command/status/)。

| 参数 | 说明 | 默认 |
|---|---|---|
| `-C, --workdir DIR` | 工作区发现的起始目录 | 当前目录 |
| `-r, --repo NAME` | 选择一个仓库 | 按选择规则 |
| `--json` | 输出 JSON | false |
{.wide .expand}

表格显示的是架构族名称；JSON 还会给出各软件包生态自己的架构名。下面是 `result.dists` 中某个 DEB Dist 条目的 `architectures` 字段，
它的视图目录是 `binary-amd64` 和 `binary-arm64`：

```json
{
  "architectures": [
    {"family": "x86_64", "ecosystem_arch": "amd64"},
    {"family": "aarch64", "ecosystem_arch": "arm64"}
  ]
}
```

## sow dist new {#sow-dist-new}

用 `--format rpm` 或 `--format deb` 创建 Dist：

```console
sow dist new el9 --format rpm -r pigsty
created el9: format=rpm architectures=x86_64,aarch64 members=0/0 generation=1 dirty=false
```

```console
sow dist new trixie --format deb -r pigsty
created trixie: format=deb architectures=x86_64,aarch64 members=0/0 generation=2 dirty=false
```

| 参数 | 说明 | 默认 |
|---|---|---|
| `--arch ARCH` | 选择工作区内的架构，可重复 | 全部 |
| `--format FORMAT` | 必填；`rpm` 或 `deb` | — |
| `-C, --workdir DIR` | 工作区发现的起始目录 | 当前目录 |
| `-r, --repo NAME` | 选择一个仓库 | 按选择规则 |
| `-T, --timeout DUR` | 等待锁的最长时间；`0` 无限等待 | `0` |
| `-N, --no-wait` | 锁被占用时立即失败 | false |
| `--passfile PATH` | [本次签名的口令文件](/zh/docs/reference/config/#passfile) | 单个密钥配置，然后 `SOW_GPG_PASSFILE` |
| `--json` | 输出 JSON | false |
{.wide .expand}

创建时默认继承工作区全部架构。若只需要 x86_64，可运行 `sow dist new el9 --format rpm --arch amd64`。建好后，不能通过编辑 `sow.yml` 移除已构建的架构。修改 `limit` 或 `exclude` 后，运行 `sow config check` 与 `sow build`。

同名同格式的 Dist 已存在时，重复运行会显示当前状态。显式指定的架构集合与现有配置不同，或格式不一致时，命令会失败。

```console
sow dist new el9 --format deb -r alpha
operation rejected: managed: operation rejected: dist "el9" already exists with format rpm
```

`--format` 必填，且只接受 `rpm` 或 `deb`：

```console
sow dist new x -r alpha
usage error: dist new requires --format rpm|deb

sow dist new x --format zip -r alpha
usage error: --format must be rpm or deb
```

<span id="三方事务" data-td-print-local></span>

### 创建与恢复 {#the-three-way-transaction}

`dist new` 在一次操作中更新 `sow.yml` 并构建新 Dist，所以 Dist 一创建就有合法的空索引：RPM 的每个架构视图里有空的 `repodata/`；
DEB 则有空的 `Packages` 与 `Packages.gz`、`by-hash/SHA256/` 条目和 `Release` 文件，配置了签名时还有 `InRelease` 与 `Release.gpg`。
命令被中断时，运行 `sow build` 恢复这次操作。

## sow dist show {#sow-dist-show}

查看单个 Dist 的详细信息，只读。

```console
sow dist show trixielim -r pgsql
dist trixielim:
  format: deb
  architectures: x86_64,aarch64
  desired_members: 3
  built_members: 3
  generation: 6
  status: clean
  dirty: false
  dirty_reasons: []
```

| 参数 | 说明 | 默认 |
|---|---|---|
| `-C, --workdir DIR` | 工作区发现的起始目录 | 当前目录 |
| `-r, --repo NAME` | 选择一个仓库 | 按选择规则 |
| `--json` | 输出 JSON | false |
{.wide .expand}

JSON 还包含 `effective_config_sha256`，即解析后 Dist 配置的摘要。修改 `limit`、`exclude` 或签名密钥都会改变这个摘要，
SOW 会把 Dist 标记为 dirty，直到你重新构建。

```console
sow dist show el9 -r pgsql --json
{"schema":"sow.cli/v1","command":"dist show","ok":true,"repository":"pgsql","operation":null,"result":{"name":"el9","format":"rpm","architectures":[{"family":"x86_64","ecosystem_arch":"x86_64"},{"family":"aarch64","ecosystem_arch":"aarch64"}],"desired_members":0,"built_members":0,"generation":"00000000000000000001","dirty":false,"status":"clean","effective_config_sha256":"a0b3ae2f943bc4fce951aaadda0fc8fb146ccf7944b0193a0dcc2b86ddc7ce7e","config":{"format":"rpm","architectures":["x86_64","aarch64"],"limit":1,"exclude":[{"kind":["debuginfo","debugsource"]}]}},"errors":[]}
```

```console
sow dist show nope -r demo
operation rejected: managed: operation rejected: dist "nope" does not exist
```

## sow dist rm {#sow-dist-rm}

删除 Dist 的配置、成员和索引。还有成员的 Dist 需要加 `-f`：

```console
sow dist rm el9 -r pgsql
operation rejected: managed: operation rejected: dist "el9" is not empty; use --force

sow dist rm el9 -r pgsql -f
removed dist el9 from pgsql
```

| 参数 | 说明 | 默认 |
|---|---|---|
| `-f, --force` | 删除成员与索引，但保留包池中的软件包 | false |
| `-C, --workdir DIR` | 工作区发现的起始目录 | 当前目录 |
| `-r, --repo NAME` | 选择一个仓库 | 按选择规则 |
| `-T, --timeout DUR` | 等待锁的最长时间；`0` 无限等待 | `0` |
| `-N, --no-wait` | 锁被占用时立即失败 | false |
| `--passfile PATH` | [本次签名的口令文件](/zh/docs/reference/config/#passfile) | 单个密钥配置，然后 `SOW_GPG_PASSFILE` |
| `--json` | 输出 JSON | false |
{.wide .expand}

如果某个已配置的目标已经发布了这个 Dist，删除会被拒绝，见[移除已发布视图](/zh/docs/command/publish/#removing-a-published-view)。
仓库的 `protected: true` 只阻止删除仓库，所以受保护仓库里的 `dist rm` 照常可用。

### 删除 Dist 不会删除包池文件 {#dist-removal-does-not-delete-pool-bytes}

其他 Dist 和被保留的构建快照可能仍在使用同样的包文件，所以 `dist rm` 不动 `pool/`：

```console
sow dist rm el9 -r pgsql -f
removed dist el9 from pgsql

find pgsql -type f
pgsql/pool/e/epel-release/epel-release-7-5.noarch.rpm
```

当前状态和保留状态都不再需要这些包文件时，运行 [`sow gc`](/zh/docs/command/gc/) 回收它们。

## 退出码 {#exit-codes}

| 码 | 触发条件 |
|---|---|
| `0` | 列出、创建、显示或删除成功；或 `dist new` 报告已存在的 Dist |
| `1` | 创建空索引时的运行时 I/O 或渲染错误 |
| `2` | 用法错误——`--format` 缺失或非法、工作区未找到、仓库选择有歧义 |
| `4` | 工作区或仓库锁被占用，且给了 `--no-wait` 或 `--timeout` 到期 |
| `5` | 操作日志的完整性或恢复错误 |
| `6` | 名称非法、Dist 不存在、同名不同格式冲突、非空但未给 `-f`，或该 Dist 已被某个已配置目标发布 |
{.wide .expand}

## 参见 {#see-also}

- [sow repo](/zh/docs/command/repo/) —— 上一层
- [包池与元数据视图](/zh/docs/feature/views/) —— 一个 Dist 如何变成多个客户端可见视图
- [成员策略](/zh/docs/feature/policy/) —— 配置 `limit` 与 `exclude`
- [sow build](/zh/docs/command/build/) —— 修改策略后重新构建
- [仓库布局](/zh/docs/reference/layout/) —— RPM 与 DEB 的 `dists/` 结构
