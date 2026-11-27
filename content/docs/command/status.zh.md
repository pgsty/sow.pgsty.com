---
title: "sow status"
linkTitle: "status"
description: "根据已记录状态判断仓库是否需要构建、有多少待构建数据、是否被锁定。"
categories: [Command]
tags: [cli, standard-repository, audit]
url: "/zh/docs/command/status/"
weight: 1100
icon: fa-solid fa-gauge-high
---

`sow status` 告诉你仓库是否需要构建、待构建区里有多少数据，以及是否有写操作持有锁。它只读已记录的状态，
从不计算包文件哈希，开销很小，适合在每次构建前或监控循环里运行。需要校验文件本身时，用
[`sow check`](/zh/docs/command/check/)。

## 语法 {#synopsis}

```text
sow status [-C|--workdir DIR] [-r|--repo NAME] [-d|--dist NAME]... [--json]
```

| 参数 | 含义 | 默认值 |
|---|---|---|
| `-C, --workdir DIR` | [工作区发现](/zh/docs/command/#workspace-discovery)起点 | 当前目录 |
| `-r, --repo NAME` | 选择仓库 | [选择规则](/zh/docs/command/#repository-selection) |
| `-d, --dist NAME` | 只报告这些 Dist 的 dirty 与可交付状态；可重复 | 全部 Dist |
| `--json` | 输出 JSON | false |
{.wide .expand}

## 输出 {#output}

执行 `add --skip` 之后，仓库中有一项尚未构建的变更：

```console
sow status
repository=demo status=dirty ready_to_copy=false revision=2 generation=3 dirty_dists=el9 pending=1/23516 locked=false
```

| 字段 | 含义 |
|---|---|
| `status` | 仓库状态，见[仓库状态](#repository-states) |
| `ready_to_copy` | 已记录状态可交付时为 `true`；文件本身仍需 `check` 校验 |
| `revision` | 期望状态修订号，期望状态每变化一次就增加 |
| `generation` | 当前构建快照（Generation） |
| `dirty_dists` | 期望状态与构建状态不一致的 Dist；clean 时为空 |
| `pending` | 待构建区中软件包的数量与字节数 |
| `locked` | 是否有写操作持有仓库锁 |
{.wide .expand}

`--json` 还会给出 `dirty_reasons`（说明 `ready_to_copy` 为 `false` 的原因）和最近一次操作记录。
同一状态下的 `result` 对象：

```json
{
  "repository": "demo",
  "status": "dirty",
  "ready_to_copy": false,
  "desired_revision": 2,
  "built_generation": "00000000000000000003",
  "dirty_dists": ["el9"],
  "dirty_reasons": [
    "dist el9 Desired and Built membership sets differ",
    "one or more dists differ from their built projections"
  ],
  "pending": {"count": 1, "bytes": 23516},
  "recent_operation": {
    "id": "8690093128362517253",
    "kind": "add",
    "state": "done_dirty",
    "created_at": "2026-11-27T08:36:31.271314Z",
    "updated_at": "2026-11-27T08:36:31.561629Z"
  },
  "repository_locked": false
}
```

<span id="repository-状态" data-td-print-local></span>

## 仓库状态 {#repository-states}

SOW 把你要求的软件包集合记为期望状态，把上一次构建的结果记为构建快照。`status` 比较这两者：

| 状态 | 含义 | 下一步 |
|---|---|---|
| `clean` | 期望状态与构建状态一致 | 复制仓库前运行 `check` |
| `dirty` | 两者不一致，常见于 `--skip` 或修改配置之后 | 运行 `build` 应用变更 |
| `recovering` | 本地仓库操作被中断 | 运行 `build` 完成恢复 |
| `error` | 状态、文件或恢复记录需要处理 | 查看 `dirty_reasons`，再运行 `check` 与 `log` |
{.wide .expand}

## 退出行为 {#exit-behavior}

只要状态可读，`status` 就返回 `0`，`dirty`、`recovering`、`error` 也不例外。脚本应读取报告的状态，
而不是把这些情况当作命令失败。

| 代码 | 触发条件 |
|---|---|
| `0` | 仓库状态可读 |
| `1` | 运行时 I/O 错误 |
| `2` | 用法错误、未发现工作区或隐式仓库选择有歧义 |
| `5` | 状态库不可读或不一致 |
| `6` | 显式指定的仓库或 Dist 未配置 |
{.wide .expand}

## 细节 {#details}

### 未完成的操作 {#unfinished-operations}

存在未完成的维护操作时，即使期望成员与构建成员相同，受影响的 Dist 也会显示为 dirty；`dist ls` 和
`dist show` 报告同样的状态。查看 `dirty_reasons` 和待处理的操作，再运行它给出的恢复命令。SOW 按待处理
状态而不是时间戳顺序找出未完成的操作，因此系统时钟回拨也不会把它藏在更早完成的记录后面。

<span id="只读契约" data-td-print-local></span>

### 读取旧工作区 {#read-only-contract}

`status` 从不迁移或修复状态库。它能读取 schema v6、v12 和当前的 v13；不支持或无法读取时返回 `5`。
向旧工作区写入之前，先备份，再对每个仓库运行 [`sow repo migrate`](/zh/docs/command/repo/#sow-repo-migrate)。

## 参见 {#see-also}

- [`sow build`](/zh/docs/command/build/) —— 构建仓库中的待处理变更
- [`sow check`](/zh/docs/command/check/) —— 交付前校验文件
- [`sow log`](/zh/docs/command/log/) —— 查看这里报告的操作记录
- [事务与恢复](/zh/docs/feature/transactions/) —— 状态变化与恢复
