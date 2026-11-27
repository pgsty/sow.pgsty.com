---
title: "sow log"
linkTitle: "log"
description: "查看仓库每次写操作的记录，导出为 JSONL 归档，并清理旧记录。"
categories: [Command]
tags: [cli, audit]
url: "/zh/docs/command/log/"
aliases: ["/docs/reference/cli/log/"]
weight: 1900
icon: fa-solid fa-clipboard-list
---

SOW 把每次仓库写操作（例如 `add`、`rm`、`build`、`dist new`、`dist rm`、本地 `gc` 或 `log prune`）作为一条操作记录
存进仓库的状态库：请求了什么、经过了哪些状态、改动了哪些文件。`sow log` 读取这些记录。想知道什么时候改了什么、
某条命令为什么失败、一次长时间构建进行到哪里，都可以用它。`log export` 把已结束的记录导出为 JSONL 归档，
`log prune` 从数据库中删除旧记录。

## 语法 {#synopsis}

```text
sow log [OPERATION] [-C|--workdir DIR] [-r|--repo NAME] [-d|--dist NAME] [--json]
sow log export [FILE] [-C|--workdir DIR] [-r|--repo NAME] [-d|--dist NAME]
sow log prune BEFORE [-C|--workdir DIR] [-r|--repo NAME] [-T|--timeout DUR | -N|--no-wait] [--json] [--passfile PATH]
```

| 参数 | 适用命令 | 含义 | 默认值 |
|---|---|---|---|
| `-C, --workdir DIR` | 全部 | [工作区发现](/zh/docs/command/#workspace-discovery)起点 | 当前目录 |
| `-r, --repo NAME` | 全部 | 选择仓库 | [选择规则](/zh/docs/command/#repository-selection) |
| `-d, --dist NAME` | `log`、`log export` | 只保留触及这一个 Dist 的操作记录 | 全部 |
| `-T, --timeout DUR` | `log prune` | 最长[等锁](/zh/docs/command/#locking)时间；`0` 表示无限等待 | `0` |
| `-N, --no-wait` | `log prune` | 锁被占用时立即失败 | false |
| `--passfile PATH` | `log prune` | 签名口令文件，仅在 SOW 需要先恢复中断的操作时使用（[口令文件](/zh/docs/reference/config/#passfile)） | — |
| `--json` | `log`、`log prune` | 输出 JSON | false |
{.wide .expand}

`log export` 直接输出 JSONL，不接受 `--json`。`log prune` 作用于整个仓库，不接受 `-d`。

## sow log {#sow-log}

不带参数时，`sow log` 按由新到旧列出最近 50 条操作记录：

```console
sow log
repository=demo operations=8
ID	KIND	STATE	CREATED	UPDATED
8814556690812580691	build	done	2026-11-27T08:38:00Z	2026-11-27T08:38:00Z
6831294293867956892	add	done_dirty	2026-11-27T08:37:53Z	2026-11-27T08:37:53Z
9208934936037009093	local.gc	done	2026-11-27T08:37:40Z	2026-11-27T08:37:40Z
4595017550548091657	add	done	2026-11-27T08:37:39Z	2026-11-27T08:37:40Z
8495969916600415110	rm	done	2026-11-27T08:37:32Z	2026-11-27T08:37:32Z
1171187774051474049	add	done	2026-11-27T08:37:31Z	2026-11-27T08:37:31Z
3035844290701018943	add	done	2026-11-27T08:37:29Z	2026-11-27T08:37:30Z
3830047518535999110	dist.new	done	2026-11-27T08:37:29Z	2026-11-27T08:37:29Z
```

加上 `--json` 后，`result.operations` 中每一项都包含请求与结果：

```json
{
  "id": "4262183287563704350",
  "kind": "build",
  "state": "done",
  "payload_json": "{\"version\":2,\"repository\":\"pigsty\",\"kind\":\"build\",\"config_sha256\":\"37eb6dcf...\",\"skip\":false,\"dists\":[\"el9\"],\"build_dists\":[\"el9\"],\"manifest_sha256\":\"678beeae...\"}",
  "result_json": "{\"dists\":1,\"dropped_pending\":[]}",
  "created_at": "2026-08-04T04:07:40.334787Z",
  "updated_at": "2026-08-04T04:07:40.907125Z"
}
```

`payload_json` 记录意图，包括当时生效配置的摘要 `config_sha256`，以及生成的构建快照（Generation）的 `manifest_sha256`。
构建元数据的操作还会记录 `publication_time`，这是精确到秒的 UTC 时间戳，恢复时用它生成相同时间的元数据与签名；
旧日志与布局迁移可能没有这个字段。`result_json` 记录结果。失败的操作还带有 `error_class` 与 `error_message`：

```json
{
  "id": "5995346754219751025",
  "kind": "add",
  "state": "failed",
  "result_json": "{\"accepted\":0,\"failed\":1}",
  "error_class": "rejected",
  "error_message": "no input package was accepted"
}
```

发布、目标 GC 和 `retain` 有各自的记录，不出现在这里。工作区操作 `init`、`repo new`、`repo rm` 使用独立的恢复记录，
同样不出现在这里。

### 查看单条操作记录 {#one-operation-in-detail}

传入操作记录 ID 查看摘要：

```console
sow log 8814556690812580691
operation=8814556690812580691 repository=demo kind=build state=done duration_ms=452 created=2026-11-27T08:38:00.520714000Z updated=2026-11-27T08:38:00.972937000Z
events=15 packages=0 memberships=0 files=12
```

加上 `--json`，可以在 `result.detail` 中读取状态变化、耗时、软件包、成员关系与文件记录。节选如下：

```json
{
  "duration_ms": 572,
  "events": [
    {"sequence": 0, "state": "planned",  "occurred_at": "2026-08-04T04:07:40.334787Z"},
    {"sequence": 1, "state": "staged",   "occurred_at": "2026-08-04T04:07:40.380963Z"},
    {"sequence": 2, "state": "applied",  "occurred_at": "2026-08-04T04:07:40.386186Z"},
    {"sequence": 3, "state": "built",    "occurred_at": "2026-08-04T04:07:40.904730Z"},
    {"sequence": 4, "state": "done",     "occurred_at": "2026-08-04T04:07:40.907125Z"}
  ],
  "packages": [],
  "memberships": [],
  "files": [
    {"sequence": 0, "action": "update", "phase": "pointer", "path": "dists/el9/aarch64/repodata/repomd.xml", "size": 1511, "sha256": "ef071821e06c9e86ab4f6d2a56906d82bb66df251e79d1086cfd44dc8395513e"},
    {"sequence": 1, "action": "update", "phase": "pointer", "path": "dists/el9/x86_64/repodata/repomd.xml",  "size": 1514, "sha256": "a31e90ec39169f0373b108458908333c96c5f600f3c63a50c44257856f0d2d55"}
  ]
}
```

`files` 数组的 `phase` 取值与 [`sow changes`](/zh/docs/command/changes/) 相同：`payload`、`metadata`、`pointer`、`delete`。

构建还会追加进度事件。这些事件保持当前 `state`，把带版本号的对象放在 `detail_json` 中，可用来跟踪长时间构建：

```json
{
  "state": "applied",
  "detail_json": "{\"version\":1,\"kind\":\"build_progress\",\"phase\":\"rendering\",\"completed\":1,\"total\":2,\"jobs\":8}"
}
```

阶段依次为 `rendering`、`promoting_payload`、`publishing_dists`、`normalizing_public_tree` 和 `finalizing`。

### 按 Dist 过滤 {#filtering-by-dist}

`-d` 只保留触及某个 Dist 的操作记录，一个仓库服务多个发行版时很有用。它只接受一个 Dist；给出两个不同的 `-d`
会返回 `6`。

```bash
sow log -d trixie -r pigsty
```

<span id="operation-生命周期" data-td-print-local></span>

## 操作状态 {#operation-lifecycle}

`state` 字段表示操作进行到了哪一步：

```text
planned → staged → applied → built → done
                        └────────→ done_dirty
   any nonterminal → recovering → built / done / done_dirty / rolled_back / failed
   pre-apply error  → failed
```

| 状态 | 含义 |
|---|---|
| `planned` | 命令、参数、目标与预期动作已持久化 |
| `staged` | 新包与元数据已写入临时位置并校验通过 |
| `applied` | 期望状态及其所需的私有待构建包文件已提交 |
| `built` | 完整的静态构建快照已切换生效 |
| `done` | 终态：命令成功 |
| `done_dirty` | 终态：命令成功，但仍有变更需要构建，通常出现在 `--skip` 之后 |
| `failed` | 终态：在 `applied` 之前失败，没有提交任何内容 |
| `rolled_back` | 终态：恢复在操作改变期望状态之前放弃了它，例如被中断命令留下的 `planned` 操作 |
| `recovering` | 非终态：下一条写命令必须先完成或回滚它 |
{.wide .expand}

## sow log export {#sow-log-export}

`log export` 把已结束的操作导出为 JSONL，每行一条完整的操作详情，可用于归档或送入日志管道：

```console
sow log export /srv/audit/pigsty-ops.jsonl -r pigsty
exported 12 operations to /srv/audit/pigsty-ops.jsonl
```

省略 `FILE` 或传 `-` 时写到 stdout：

```bash
sow log export - -r pigsty | gzip > pigsty-ops-$(date +%F).jsonl.gz
```

<span id="它拒绝覆盖" data-td-print-local></span>

### 输出路径 {#it-refuses-to-clobber}

在已存在的目录中指定一个新文件名。`log export` 从不覆盖文件：文件已存在时返回 `6`，父目录不存在时返回 `1`。
符号链接父目录（例如 macOS 的 `/tmp`）会先解析为真实目录，再原子创建文件并同步目录。

## sow log prune {#sow-log-prune}

`log prune` 删除早于 `BEFORE` 且符合条件的已结束操作记录，并回收数据库空间。它自身会记录一条 `log.prune` 操作。

```console
sow log prune 2027-01-01 -r pigsty
pruned log repository=pigsty operation=8150803833883584722 before=2026-12-31T16:00:00.000000000Z operations=1
```

文本输出以 UTC 显示截止时间（本例在 UTC+8 下运行），删除的记录数显示为 `operations`；`--json` 中对应字段为 `pruned`。
`operation` ID 同时出现在 JSON 信封顶层和 `result.operation` 中。

如果有其他读连接正在使用数据库，记录仍会删除，但空间回收会推迟。此时文本输出多一行
`log deletion committed; space reclamation deferred while the database is busy`，`--json` 在 `result` 中给出
`compaction_deferred: true`。关闭读连接后再运行一次 `prune` 即可回收空间。

### BEFORE 语法 {#before-syntax}

`BEFORE` 是 ISO 8601 日期 `YYYY-MM-DD`（按本地时区零点解释），或带时区的 RFC 3339 时间戳。其他写法都是用法错误：

```console
sow log prune yesterday -r pigsty
usage error: BEFORE must be YYYY-MM-DD or an RFC 3339 timestamp with timezone
```

<span id="prune-永不删除什么" data-td-print-local></span>

### prune 保留的记录 {#what-prune-never-deletes}

`prune` 从不删除：

- 非终态的操作；
- 恢复仍需要的记录；
- 当前软件包或成员状态所依赖的记录；
- 构建快照及其文件差异记录。

## 示例 {#examples}

查看最近一次写操作：

```bash
sow log -r pgsql --json | jq -r '.result.operations[0] | "\(.id)\t\(.kind)\t\(.state)"'
```

在最近 50 条记录中查找失败的操作：

```bash
sow log -r pgsql --json | jq -r '.result.operations[] | select(.state=="failed") | "\(.id)\t\(.error_class)\t\(.error_message)"'
```

先归档，再删除指定日期之前的记录：

```bash
sow log export /srv/audit/pgsql-$(date +%Y%m).jsonl -r pgsql
sow log prune 2026-05-01 -r pgsql
```

找出最后一次触及某个 Dist 的操作：

```bash
sow log -d el9 -r pgsql --json | jq -r '.result.operations[0].id'
```

## 退出码 {#exit-codes}

| 命令 | 代码 | 触发条件 |
|---|---|---|
| `log` | `0` | 已输出记录，包括空日志 |
| `log` | `2` | 用法错误（包括非数字的操作 ID）、未发现工作区或选择有歧义 |
| `log` | `5` | 状态库不可读 |
| `log` | `6` | 指定的操作 ID 不存在，或给出了两个不同的 `-d` |
| `log export` | `0` | 导出完成 |
| `log export` | `1` | 写入或同步文件时 I/O 失败，或父目录不存在 |
| `log export` | `2` | 用法错误或选择有歧义 |
| `log export` | `6` | 文件已存在 |
| `log prune` | `0` | 清理完成，包括没有可删除的记录 |
| `log prune` | `2` | `BEFORE` 格式错误、给出了 `-d`，或选择有歧义 |
| `log prune` | `4` | 仓库锁被占用，且给出了 `--no-wait` 或 `--timeout` 已到期 |
| `log prune` | `5` | 完整性或恢复错误 |
{.wide .expand}

## 参见 {#see-also}

- [可观测与审计](/zh/docs/feature/audit/) —— `log` 与 `status`、`check`、`changes` 的配合
- [事务与恢复](/zh/docs/feature/transactions/) —— 这些记录背后的操作日志
- [`sow changes`](/zh/docs/command/changes/) —— 比较两次构建之间的文件
- [JSON 输出](/zh/docs/reference/json/) —— 完整的日志结果结构
