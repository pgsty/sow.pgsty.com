---
title: "JSON 输出"
linkTitle: "JSON 输出"
description: "sow.cli/v1 顶层封装、错误分类、ID 类型以及每条命令的结果字段。"
categories: [Reference]
tags: [cli, output, json]
url: "/zh/docs/reference/json/"
weight: 600
icon: fa-solid fa-code
---

加上 `--json` 后，SOW 命令输出一个带版本号的 JSON 文档，而不是给人读的文本，脚本因此能拿到稳定的字段名，不必解析日志行。
所有响应共用的顶层封装、错误和 ID 的类型，以及每条命令的 `result` 字段，都在这一页查。

<span id="stdout-与-stderr" data-td-print-local></span>

文档是 stdout 上以换行结束的单独一行，诊断写入 stderr。`create` 与 `prune` 成功时，告警和跳过记录放在 JSON 结果中，stderr 保持为空。
`log export` 例外：它输出 JSON Lines，不接受 `--json`。

```bash
sow status -r demo --json | jq '.result.status'
```

<span id="信封结构" data-td-print-local></span>
<span id="顶层封装" data-td-print-local></span>

## 顶层封装 {#envelope}

每个 JSON 响应都有这七个字段：

| 字段 | 类型 | 含义 |
|---|---|---|
| `schema` | 字符串 | `sow.cli/v1` |
| `command` | 字符串 | 包含子命令的命令名，如 `repo ls` |
| `ok` | 布尔值 | 成功时为 `true`；`errors` 非空时为 `false` |
| `repository` | 字符串或 null | 响应关联的所选仓库 |
| `operation` | 字符串或 null | 操作 ID 或发布尝试 ID，取值因命令而异（见下文） |
| `result` | 对象或 null | 命令数据；失败时也可能包含部分结果或诊断结果 |
| `errors` | 数组 | 包含 `code`、`class`、`message` 的错误对象 |
{.wide .expand}

配置检查成功时的输出（此处为便于阅读拆成多行）：

```json
{
  "schema": "sow.cli/v1",
  "command": "config check",
  "ok": true,
  "repository": null,
  "operation": null,
  "result": {"workspace": "/srv/repo", "repositories": 1, "dists": 2},
  "errors": []
}
```

还没做任何有意义的工作就失败的命令，通常返回 `result: null`。有些失败仍会返回有用的结果：失败的 `check`、部分成功的 `add`，
以及数据库提交之后发生的维护错误，后者会报告已经提交的内容。`ok` 为 `false` 时也要保留结果，重试前结合 `status` 和操作日志一起查看；
非零退出码不代表事务已经回滚。

<span id="错误" data-td-print-local></span>

### 错误 {#errors}

```json
{"code":3,"class":"partial","message":"managed: batch partially succeeded"}
```

按 `code` 或 `class` 判断，不要解析消息文本。分类有 `runtime`、`usage`、`discovery`、`config`、`partial`、`lock`、`integrity`、
`rejected`、`interrupted`；它们与退出码的对应关系和下一步操作见[退出码](/zh/docs/reference/exit-codes/)。

<span id="operation-id-是字符串" data-td-print-local></span>
<span id="generation-id-是固定宽度字符串" data-td-print-local></span>
<span id="身份标识" data-td-print-local></span>

### 身份标识 {#identities}

操作 ID 与构建快照（Generation）ID 一律按字符串处理。操作 ID 可能超出 JavaScript 能精确表示的整数范围。
构建快照 ID 是补零到 20 位的十进制字符串，因此按文本排序也是正确的顺序：

```json
{"operation":"8632724976452398569","built_generation":"00000000000000000004"}
```

此规则适用于 `generation`、`built_generation`、`base_generation`，以及表示构建快照的 `base`。期望状态修订号和各种计数仍是 JSON 数字。

顶层 `operation` 字段的取值：

| 命令 | 值 |
|---|---|
| `add`、非预览的 `rm`、`build`、本地 `gc`、`log prune` | 已分配的日志 ID |
| `publish`、`publish --abort` | 已有的发布尝试 ID |
| `log ID` | 请求的操作 ID |
| 其他命令（`create`、`prune`、`init`、`config`、`ls`、`show`、`where`、`retain`、`export`） | `null` |
{.wide .expand}

`operation` 为 null 并不表示命令是只读的。`create`、`prune`、`init`、`config check` 和 `repo ls` 的顶层 `repository` 为 null。
`where` 指定了 `-r`/`--repo` 时设置顶层 `repository`，跨所有仓库搜索时为 null；无论哪种情况，`result.locations` 中的每一项都带有自己的 `repository`。

<span id="各命令的-result-形态" data-td-print-local></span>
<span id="create" data-td-print-local></span>
<span id="prune" data-td-print-local></span>

## 简易仓库：`create` 与 `prune` {#plain-create-and-prune}

`sow create` 返回：

| 结果字段 | 含义 |
|---|---|
| `dir` | 已索引目录的绝对路径 |
| `rpm`、`deb` | 本轮扫描保留的 RPM、DEB 文件数。内容相同的副本分别计数，共用一条索引记录 |
| `kept` | 本轮扫描保留的文件名，按文件名排序 |
| `removed` | `--pigsty` 删除的文件 |
| `skipped` | 默认容错模式下跳过的包，每项为 `{path, reason}`，存在时返回 |
| `warnings` | 扫描或发布期间的告警字符串，存在时返回 |
| `marker` | 是否生成了完成标记 |
| `marker_sha256` | 标记的摘要，生成标记时存在 |
| `noop` | 没有任何公开文件需要改变 |
| `recovered` | 始终为 `false`，简易仓库没有可恢复的日志 |
| `signed`、`signer` | 已签名的文件名和签名者身份，有相应信息时返回 |
| `dropped_metadata` | `create` 替换 `repomd.xml` 时丢弃的不支持的数据类型（如 `group`、`updateinfo`、`modules`），存在时返回 |
{.wide .expand}

`sow prune` 返回：

| 结果字段 | 含义 |
|---|---|
| `dir` | 目标目录路径 |
| `dry_run` | 是否设置了 `--dry-run` |
| `kept` | 排序后的保留的顶层 RPM 文件名 |
| `candidates` | `{path, latest}` 对象数组：每个待删除候选及替代它的 RPM |
| `removed` | 已删除的 RPM 文件名 |
| `skipped` | 默认容错模式下跳过的 RPM，每项为 `{path, reason}`，存在时返回 |
| `warnings` | 告警字符串，如损坏的包、同版本冲突或未匹配的 `--protect` 名称，存在时返回 |
| `index_updated` | 是否重写了 `repodata/` |
| `marker` | 完成后是否存在 `repo_complete` |
| `noop` | 正式运行是否未作改动。预览只看删除候选和待恢复的完成标记，无法据此判断正式运行是否会更新索引 |
{.wide .expand}

<span id="init" data-td-print-local></span>
<span id="config-check-与-config-show" data-td-print-local></span>
<span id="初始化与配置" data-td-print-local></span>

## 初始化与配置 {#initialization-and-configuration}

| 命令 | 结果 |
|---|---|
| `init` | `workspace`、`config_created`、`repositories_initialized`、`dists_initialized`、`existing` |
| `config check` | `workspace`、`repositories`、`dists` |
| `config show` | 生效配置：`schema`、`architectures`、`repos`，存在时还有 `targets` |
{.wide .expand}

解析后的签名设置可能包含公钥指纹和证书快照摘要。指纹数组与摘要数组各自排序，不能按下标配对。
详见[检查签名设置](/zh/docs/reference/config/#check-signing-settings)。

<span id="repo-ls--repo-new--repo-show" data-td-print-local></span>
<span id="dist-ls--dist-new--dist-show" data-td-print-local></span>
<span id="仓库与-dist" data-td-print-local></span>

## 仓库与 Dist {#repositories-and-dists}

`repo ls` 返回 `result.repositories[]`；`repo new` 与 `repo show` 直接返回一个仓库对象。仓库对象的字段为 `name`、`path`、`protected`、
`dists`、`generation`、`desired_revision`、`status`、`packages`、`memberships`、`config`，有相应信息时还有 `dirty_reasons` 和 `recent_operation`。
`packages` 统计已存储的包对象，`memberships` 统计期望的 Dist 成员关系，所以一个对象属于两个 Dist 时，计为一个包、两条成员关系。

操作摘要包含 `id`、`kind`、`state`、`created_at`、`updated_at`，以及可选的 `error_class`。`status.pending_operation` 和
`status.recent_operation` 也使用这一结构。

`dist ls` 返回 `result.dists[]`；`dist new` 与 `dist show` 直接返回一个 Dist 对象，包含 `name`、`format`、`architectures`、
`desired_members`、`built_members`、`generation`、`dirty`、`status`、`effective_config_sha256`、`config`，以及可选的 `dirty_reasons`。
每个架构条目有 `family` 和 `ecosystem_arch`，例如架构族为 `x86_64` 的 DEB 视图，其生态名称为 `amd64`。

`repo rm` 和 `dist rm` 返回 `name`、`removed`、`noop`。

`repo migrate` 返回 `repository`、`repository_id`、`from_layout`、`to_layout`、`schema_from`、`schema_to`、`phase`、`generation`、
`grace_not_before`（没有宽限期截止时间时为 null）、`legacy_aliases`、`complete`，以及可选的 `warnings`。
迁移中止时的告警会指出保留的临时暂存目录或未完成的清理。仓库一旦选定，即使迁移失败，响应中也会保留该仓库。
各阶段含义见 [`repo migrate`](/zh/docs/command/repo/#sow-repo-migrate)。

<span id="add" data-td-print-local></span>
<span id="rm" data-td-print-local></span>
<span id="build" data-td-print-local></span>
<span id="addrm-与-build" data-td-print-local></span>

## `add`、`rm` 与 `build` {#add-rm-and-build}

三者都报告操作后的仓库状态：`repository`、`desired_revision`、`built_generation`、`dirty`。

`add` 还返回 `operation`、`accepted`、`failed`、`memberships_added`、`memberships_removed` 和 `items[]`。
每一项包含 `input` 和 `status`，已知时还包含 `format`、`coordinate`、`sha256`、各 Dist 的 `dists` 映射以及 `error`。

| 输入状态 | 含义 |
|---|---|
| `accepted` | 新包进入成员集合 |
| `reused` | 复用了已有的包对象，成员关系仍可能改变 |
| `excluded` | 策略使所有选中的 Dist 都没有收录该包 |
| `failed` | 输入失败，查看 `error` |
{.wide .expand}

`dists` 映射中每一项为 `accepted`、`excluded` 或 `limited`，所以同一个包在不同 Dist 中可以有不同结果。
`limit` 把旧版本挤出时，`memberships_removed` 会增加。

`rm` 返回可选的 `operation`、`removed[]`、所选的 `dists`、`changes[]` 和 `check`。每条 `removed` 记录包含 `dist`、`sha256`、`coordinate`、`name`。
预览时 `check: true`，只有 `prediction_complete: true` 才表示预测的文件列表完整。`rm` 从不删除包池字节。

`build` 返回 `operation`、本次考虑的 Dist 列表 `dists` 和 `noop`。无需变更的构建不会创建构建快照。

<span id="status" data-td-print-local></span>
<span id="check" data-td-print-local></span>
<span id="status-与-check" data-td-print-local></span>

## `status` 与 `check` {#status-and-check}

`status` 返回 `status`、`ready_to_copy`、`desired_revision`、`built_generation`、`dirty_dists`、`dirty_reasons`、`pending`、`repository_locked`，
适用时还有 `pending_operation`、`recent_operation`、`lock_holder`。`status` 为 `clean`、`dirty`、`recovering` 或 `error`，`pending` 包含 `count` 和 `bytes`。
成功的查询可以报告其中任何一种状态：`ok: true` 只表示查询成功，不表示仓库健康。发布或复制前运行 `check`。

`check` 返回 `repository`、`status`、`ready_to_copy`、`built_generation`、`desired_revision` 和 `layers[]`，每层有 `name`、`ok`、`checked`、`issues`。
正常的检查层依次为 `config`、`state`、`public-modes`、`retained`、`package-bytes`、`desired-membership`、`index`、`signature`、`generation-manifest`。
存在活动的布局转换时，前三层之后改为 `layout-transition`。全仓检查可能通过所有一致性校验，仍因存在待构建变更而返回 `5`。指定 `-d` 时，`status` 与 `check` 的 `ready_to_copy` 对应所选 Dist。交付整个仓库前，应省略 `-d`。

## `changes` {#changes}

结果包含 `repository`、`base`、`generation`、`dirty` 和 `changes[]`，每项变更包含：

| 字段 | 取值 |
|---|---|
| `op` | `add`、`update`、`delete` |
| `phase` | `payload`、`metadata`、`pointer`、`delete` |
| `path` | 相对仓库根的路径，以 `/` 分隔 |
| `size`、`sha256` | 新增和更新的文件才有，删除项省略 |
{.wide .expand}

`changes` 会先执行与 `check` 相同的校验。脏仓库可以正常使用它，但有操作挂起、仓库处于恢复中或校验失败时，返回退出码 `5`。

不指定基线时，与上一个已构建的构建快照比较；基线 `0` 列出当前完整目录树；数字基线则拿该已记录的构建快照与当前比较。
这些都是本地文件差异，远端变更由 `publish` 和目标端 `gc` 负责。

<span id="ls--show--where" data-td-print-local></span>
<span id="包查询" data-td-print-local></span>

## 包查询 {#package-queries}

| 命令 | 结果字段 |
|---|---|
| `ls` | `repository`、所选 `dists`、`dirty`、`packages[]` |
| `show` | `repository`、`package` |
| `where` | `reference`、`locations[]` |
{.wide .expand}

包对象包含 `sha256`、`format`、`coordinate`、`architecture`、`canonical_arch`、`pool_path`、`filename`、`size`、`name`、`source`、`version`、
`kind`、`storage`、`created_revision`、`dists`、`built_dists`，以及可选的 `epoch`、`release`、RPM 的 `payload_sha256` 和 `signature_key`、`warning`。

- `architecture` 是包自身的架构名（`noarch`、`amd64` 等）；`canonical_arch` 为 `x86_64`、`aarch64` 或 `neutral`。
- `storage` 为 `pool` 或 `pending`，描述的是本地工作区，与远端发布无关。
- `dists` 是期望成员，`built_dists` 是上次构建的成员。
- 包对象的 `coordinate` 不含格式前缀，加上 `format` 和 `:` 才是 CLI 引用；`where` 位置记录中的坐标已经带有前缀。

`where` 的每个位置包含 `repository`、`dists`、`built_dists`、`sha256` 和 `coordinate`。

<span id="publishretaingcexport" data-td-print-local></span>
<span id="发布与维护" data-td-print-local></span>

## 发布与维护 {#publication-and-maintenance}

| 命令 | 主要结果字段 |
|---|---|
| `publish` | `repository`、`target`、`provider`、`generation`、可选的 `attempt`/`checkpoint`、`phase`、`objects`、`noop` |
| `publish --abort` | `repository`、`target`、`provider`、`attempt`、`phase`、`objects` |
| `retain add/rm` | `repository`、`record`、`record_identity`、`path` |
| `retain ls` | `repository`、`generations[]` |
| 本地 `gc` | 可选的 `operation`、`repository`、`base_generation`、`generation`、`objects`、`bytes`、`noop` |
| 目标端 `gc` | `repository`、`target`、`provider`、`phase`、`reports`、`candidates`、`deleted_objects`、`deleted_bytes`、`retained_objects`、`pending_grace`、`completed_attempts`、`noop` |
| `export rpm-leaf` | `repository`、`repository_id`、`generation`、`dist`、`arch`、`directory`、`method`、`signed`、`signer_identity`、`packages`、`files`、`manifest_sha256` |
{.wide .expand}

`publish --rebind` 返回普通 `publish` 的结果结构。对 R2，默认的目标端 GC 报告与 `gc TARGET --delete` 共用目标端 GC 字段；
后者在 `deleted_objects` 和 `deleted_bytes` 中记录经过验证的删除量。

<span id="log" data-td-print-local></span>
<span id="log-export-不是信封" data-td-print-local></span>
<span id="操作日志" data-td-print-local></span>

## 操作日志 {#operation-logs}

`log` 返回 `repository` 和按新到旧排列的 `operations[]`。`log ID` 返回 `repository` 与 `detail`，
后者包含 `operation`、`duration_ms`、`events`、`packages`、`memberships` 和 `files`：

| 详情数组 | 记录字段 |
|---|---|
| `events` | `sequence`、`state`、`detail_json`、`occurred_at` |
| `packages` | `sequence`、`input_path`、`disposition`；可选 `package_sha256`、`coordinate`、`error_class`、`message`、`dists` |
| `memberships` | `sequence`、`dist`、`package_sha256`、`action` |
| `files` | `sequence`、`action`、`phase`、`path`；可选 `size`、`sha256` |
{.wide .expand}

`payload_json`、`result_json` 和事件的 `detail_json` 是内容为 JSON 的字符串，需要单独解码。
构建元数据的操作会在 `payload_json` 中记录 `publication_time`；布局迁移以及没有记录发布时间的日志不含该字段。

```bash
sow log -r demo --json \
  | jq '.result.operations[] | .payload_json | fromjson'
```

`log prune` 返回 `operation`、`repository`、`before`、`pruned`、`compaction_deferred`。只给日期的参数按本机时区解析，`before` 中是解析后的时间戳。

`log export` 每行输出一条完整的操作记录，没有顶层封装：

```bash
sow log export operations.jsonl -r demo
sow log export - -r demo
```

输出文件必须尚不存在。父目录是符号链接时（例如 macOS 上的 `/tmp`），会先解析为真实的物理目录，再原子创建文件并同步目录。

<span id="一个完整例子" data-td-print-local></span>
<span id="在脚本中使用检查结果" data-td-print-local></span>

## 在脚本中使用检查结果 {#use-a-validation-result-in-a-script}

```bash
#!/usr/bin/env bash
set -euo pipefail
sow check -r demo --json | jq -e '.ok' >/dev/null
sow changes 0 -r demo --json \
  | jq -r '.result.changes[] | [.phase, .op, .path] | @tsv'
```

本地仓库没有通过 `check` 时脚本失败，通过后输出当前的文件清单。需要发布时，对已配置的目标运行 `sow publish TARGET`。

<span id="延伸阅读" data-td-print-local></span>
