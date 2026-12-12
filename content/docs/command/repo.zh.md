---
title: "sow repo"
linkTitle: "repo"
description: "创建、列出、查看、迁移和删除标准仓库；每个仓库都有自己的包池、索引和构建历史。"
categories: [Command]
tags: [cli, repository, standard-repository]
url: "/zh/docs/command/repo/"
aliases: ["/docs/reference/cli/repo/"]
weight: 400
icon: fa-solid fa-box-archive
---

[标准仓库](/zh/docs/start/concepts/#plain-or-managed)是工作区里的一棵目录树，有自己的包池（`pool/`）、索引（`dists/`）、数据库和构建历史。
仓库内的各个 Dist 共用包池，所以多个 Dist 用到的同一个包只存一份。`sow repo` 负责创建、列出、查看、升级和删除这类仓库。
需要不同的签名、删除保护或发布目标时，把软件包分到不同仓库；否则就在同一个仓库里用 [`sow dist`](/zh/docs/command/dist/) 增加 Dist。

## 语法 {#synopsis}

```text
sow repo ls [-C DIR] [--json]
sow repo new NAME [-C DIR] [-T DUR | -N] [--json] [--passfile PATH]
sow repo show [NAME] [-C DIR] [-r NAME] [--json]
sow repo migrate [NAME] [--abort] [-j N] [-C DIR] [-r NAME] [-T DUR | -N] [--json] [--passfile PATH]
sow repo rm NAME [-f|--force] [-C DIR] [-T DUR | -N] [--json] [--passfile PATH]
```

`repo new`、`repo migrate`、`repo rm` 接受 [`--passfile`](/zh/docs/command/#passfile)，用于签名检查、签名或恢复中断的操作。
`repo ls` 与 `repo show` 不读取口令文件。

## 示例 {#examples}

为两层结构创建仓库：

```bash
sow repo new infra
sow repo new pgsql
```

创建仓库时不等待已被占用的锁：

```bash
sow repo new nightly -N
```

逐行显示仓库名称、状态与构建快照编号：

```bash
sow repo ls --json | jq -r '.result.repositories[] | "\(.name)\t\(.status)\tgen=\(.generation)"'
```

## 命名 {#naming}

仓库名必须匹配 `[a-z0-9][a-z0-9._-]*`，不能是 `.`、`..`、`.sow`、`pool`、`dists`，也不能与工作区保留文件冲突。
SOW 在 `<workspace>/<NAME>/` 创建仓库。

```console
sow repo new .sow
operation rejected: managed: operation rejected: name ".sow" must match [a-z0-9][a-z0-9._-]*
```

## sow repo ls {#sow-repo-ls}

列出工作区里的全部仓库，只读。

```console
sow repo ls
NAME	PROTECTED	DISTS	GENERATION	STATUS	PACKAGES	MEMBERSHIPS
infra	true	1	1	clean	0	0
pgsql	false	2	2	clean	0	0
```

| 参数 | 说明 | 默认 |
|---|---|---|
| `-C, --workdir DIR` | 工作区发现的起始目录 | 当前目录 |
| `--json` | 输出 JSON | false |
{.wide .expand}

`STATUS` 取值为 `clean`、`dirty`、`recovering` 或 `error`。各状态对客户端意味着什么，见[事务与恢复](/zh/docs/feature/transactions/)。

## sow repo new {#sow-repo-new}

先把仓库写入 `sow.yml`，再创建 `<workspace>/<NAME>/{pool,dists}`、SQLite 数据库和私有状态。新仓库从构建快照 0 开始，状态为 clean。

```console
sow repo new pigsty
created pigsty: path=/srv/repo/pigsty protected=false dists=0 generation=0 status=clean packages=0 memberships=0
```

| 参数 | 说明 | 默认 |
|---|---|---|
| `-C, --workdir DIR` | 工作区发现的起始目录 | 当前目录 |
| `-T, --timeout DUR` | 等待锁的最长时间；`0` 无限等待 | `0` |
| `-N, --no-wait` | 锁被占用时立即失败 | false |
| `--passfile PATH` | [本次签名的口令文件](/zh/docs/reference/config/#passfile) | 单个密钥配置，然后 `SOW_GPG_PASSFILE` |
| `--json` | 输出 JSON | false |
{.wide .expand}

对已存在的仓库再次运行时，只打印当前状态，不会新建任何东西。

## sow repo show {#sow-repo-show}

查看单个仓库的详细信息，只读。省略 `NAME` 时按一般的[仓库选择](/zh/docs/command/#repository-selection)规则处理。

```console
sow repo show pigsty
repository pigsty:
  path: /srv/repo/pigsty
  protected: false
  dists: 2
  generation: 6
  desired_revision: 6
  status: clean
  packages: 5
  memberships: 8
  config: {"protected":false,"signing":{"rpm":{"packages":{"mode":"never"}}},"dists":{"el9":{"format":"rpm","architectures":["x86_64","aarch64"],"limit":1,"exclude":[{"kind":["debuginfo","debugsource"]}]},"trixie":{"format":"deb","architectures":["x86_64","aarch64"],"limit":0,"exclude":null}}}
  dirty_reasons: []
  recent_operation: id=4142220455201181493 kind=add state=done error_class= created_at=2026-08-04T04:09:24.995538Z updated_at=2026-08-04T04:09:25.332772Z
```

| 参数 | 说明 | 默认 |
|---|---|---|
| `-C, --workdir DIR` | 工作区发现的起始目录 | 当前目录 |
| `-r, --repo NAME` | 省略 `NAME` 时选择仓库 | 按选择规则 |
| `--json` | 输出 JSON | false |
{.wide .expand}

同时给出 `NAME` 和 `-r` 时，两者必须指向同一个仓库：

```console
sow repo show demo -r empty
operation rejected: repo show NAME "demo" and --repo "empty" select different repositories
```

## sow repo rm {#sow-repo-rm}

彻底删除一个仓库：`sow.yml` 中的条目、数据库、`pool/` 中的包文件、`dists/` 中的索引以及私有状态。
不加 `-f` 时只能删除空仓库，即没有 Dist、没有成员关系、也没有软件包对象的仓库：

```console
sow repo rm infra
removed repository infra
```

```console
sow repo rm pgsql
operation rejected: managed: operation rejected: repository "pgsql" is not empty; use --force

sow repo rm pgsql -f
removed repository pgsql
```

| 参数 | 说明 | 默认 |
|---|---|---|
| `-f, --force` | 删除非空的、未受保护的仓库 | false |
| `-C, --workdir DIR` | 工作区发现的起始目录 | 当前目录 |
| `-T, --timeout DUR` | 等待锁的最长时间；`0` 无限等待 | `0` |
| `-N, --no-wait` | 锁被占用时立即失败 | false |
| `--passfile PATH` | [本次签名的口令文件](/zh/docs/reference/config/#passfile) | 单个密钥配置，然后 `SOW_GPG_PASSFILE` |
| `--json` | 输出 JSON | false |
{.wide .expand}

<span id="-f-到底降级了什么" data-td-print-local></span>

### 强制删除 {#what--f-actually-downgrades}

`-f` 只解除“必须为空”这一项检查，不会越过 `protected`。

## protected {#protected}

`sow.yml` 中的 `protected: true` 直接禁止删除仓库，加 `-f` 也不行：

```console
sow repo rm alpha -f
operation rejected: managed: operation rejected: repository "alpha" is protected
```

要删除受保护的仓库，先在 `sow.yml` 中设置 `protected: false`，运行 [`sow config check`](/zh/docs/command/config/)，再重试。
保护只针对仓库删除，`add`、`rm`、`build` 和 `dist rm` 照常工作：

```console
sow dist rm el9 -r alpha -f
removed dist el9 from alpha
```

## sow repo migrate {#sow-repo-migrate}

`repo migrate` 把仓库的数据库和布局升级到当前 schema（v13），并继续或放弃一次尚未完成的布局转换。
只有早期版本创建的工作区才需要它，具体是哪些见[升级指南](/zh/docs/start/install/#upgrade-from-04-to-05)。
0.10.0 的 `sow status` 可以读取 schema v12，读取 v8 或 v10 时返回 `5`。对这三种 schema 运行 `sow build` 都会返回 `6`，提示先迁移。见[升级后的故障处理](/zh/docs/reference/troubleshooting/#after-upgrading)。

1. 停止工作区的所有写操作。
2. 备份整个工作区，并保留硬链接。
3. 逐个迁移已配置的仓库。
4. 对每个仓库运行 `build` 与 `check`。
{.steps .td-steps-compact}

```bash
rsync -aH /srv/sow/ /srv/sow.backup-before-0.10.0/
sow repo migrate pigsty -C /srv/sow
sow build -r pigsty -C /srv/sow
sow check -r pigsty -C /srv/sow
```

对其他仓库重复后三条命令。结果会报告迁移前后的布局与 schema（JSON 中为 `schema_from` 与 `schema_to`）；
对已经是最新的仓库运行时，什么也不会改变：

```console
sow repo migrate pigsty -C /srv/sow
migrated repository pigsty: single-payload-v1 -> single-payload-v1 schema=13->13 generation=00000000000000000007 phase=done complete=true
```

迁移还会顺带完成旧布局需要的状态与发布记录修复。C2 布局迁移完成后，SOW 把迁移锚点绑定到迁移后的构建快照，
因此之后的 `build`、`add`、`check`、`gc` 和 `repo rm` 不会报告锚点不匹配。要回到使用旧 schema 的版本，恢复备份即可。

已完成的迁移如果留下了 SOW 无法证明归属的暂存文件，它会把这些文件保留在 `.sow/<repo>/abandoned/` 下并报告路径。
重新运行 `sow repo migrate NAME` 可以清除这一状态、让本地 GC 继续执行；删除这些文件之前先检查一遍。

| 参数 | 含义 | 默认值 |
|---|---|---|
| `-j, --jobs N` | 并行校验/渲染工作线程 | 逻辑 CPU 数 |
| `--abort` | 在提交决策前放弃维护尝试 | false |
| `-C, --workdir DIR` | 工作区发现起点 | 当前目录 |
| `-r, --repo NAME` | 省略 `NAME` 时选择仓库 | 选择规则 |
| `-T, --timeout DUR` | 最长锁等待；`0` 无限等待 | `0` |
| `-N, --no-wait` | 锁被占用时立即失败 | false |
| `--passfile PATH` | [本次签名的口令文件](/zh/docs/reference/config/#passfile) | 单个密钥配置，然后 `SOW_GPG_PASSFILE` |
| `--json` | 输出 JSON | false |
{.wide .expand}

### 用 --abort 放弃转换 {#abort}

`--abort` 在提交决策之前放弃一份未完成的布局计划；一旦记录了提交意图，就只能继续向前恢复。
它从不撤销已完成的 schema 迁移，公开目录也保持不变。没有可继续的转换时，它以退出码 `6` 失败。

- 对于早期的 C2 转换，SOW 核对仓库身份，以及现有的日志和数据库控制记录。记录相互冲突时停止中止；
  已绑定日志的计划还要求其记录的基准清单存在。
- 只要可信的转换标记已经存在，即使首份日志或基准清单还没写入，中止也能完成。SOW 会保留这个标记，
  让之后的 `sow repo migrate NAME` 可以重新规划并继续转换。
- 非空的临时暂存目录会原样移入 `.sow/<repo>/abandoned/`。保留的路径和清理问题会写到 stderr，并列在 JSON 的 `warnings` 中；
  清理告警不会妨碍中止。删除任何东西之前，先检查报告的路径。

尚未启动迁移的开发期 C2 仓库不能直接迁移。如果之前的某次中止已经移除了可信标记，请恢复一份完整且匹配的备份，
或者把原始软件包导入一个新工作区。

## 退出码 {#exit-codes}

| 码 | 触发条件 |
|---|---|
| `0` | 列出、创建、显示、迁移、放弃提交前的布局转换或删除成功；或 `repo new` 报告已存在的仓库 |
| `1` | 创建或删除目录树时的运行时 I/O 错误 |
| `2` | 用法错误（包括对 `repo ls`、`repo new`、`repo rm` 使用 `-r`）、工作区未找到，或仓库选择有歧义 |
| `4` | 工作区锁被占用，且给了 `--no-wait` 或 `--timeout` 到期 |
| `5` | 工作区日志的完整性或恢复错误 |
| `6` | 名称非法或为保留名、仓库不存在、非空但未给 `-f`、`protected`、`NAME` 与 `-r` 冲突、写操作要求先迁移旧 schema，或 `--abort` 没有可放弃的转换 |
{.wide .expand}

## 参见 {#see-also}

- [sow dist](/zh/docs/command/dist/) —— 下一层
- [标准仓库](/zh/docs/feature/managed/) —— 三层模型与发现规则
- [事务与恢复](/zh/docs/feature/transactions/) —— 锁作用域与 `recovering` 状态
- [sow.yml 配置参考](/zh/docs/reference/config/) —— `protected` 与仓库级签名配置
- [仓库布局](/zh/docs/reference/layout/) —— 固定目录结构
