---
title: "sow gc"
linkTitle: "gc"
description: "回收本地不再需要的包文件，并在客户端缓存过期后删除发布目标上被替换的文件。"
categories: [Command]
tags: [cli, gc, retention, publish]
url: "/zh/docs/command/gc/"
weight: 1700
icon: fa-solid fa-recycle
---

SOW 不会在文件刚失去“当前”身份时就删除它。只要还有构建、保留的构建快照（Generation）、发布记录或恢复记录需要，旧包就留在
本地包池中；被替换的文件也会留在发布目标上，直到客户端缓存过期。`sow gc` 负责删除已经没有任何东西需要的文件：
不带参数时回收本地包池，带 `TARGET` 时清理该发布目标。

## 语法 {#synopsis}

```text
sow gc          [-C|--workdir DIR] [-r|--repo NAME] [-T|--timeout DUR | -N|--no-wait] [--json] [--passfile PATH]
sow gc TARGET [--delete] [-C|--workdir DIR]         [-T|--timeout DUR | -N|--no-wait] [--json] [--passfile PATH]
```

`sow help gc` 把这两种形式合并成一行：`sow gc [TARGET [--delete]] ...`。

| 参数 | 含义 | 默认值 |
|---|---|---|
| `-C, --workdir DIR` | [工作区发现](/zh/docs/command/#workspace-discovery)起点 | 当前目录 |
| `-r, --repo NAME` | 本地 GC 的仓库；发布目标已自带所属仓库 | [选择规则](/zh/docs/command/#repository-selection) |
| `--delete` | 删除 R2 目标上符合条件的对象，或继续被中断的 R2 删除 | false |
| `-T, --timeout DUR` | 最长[等锁](/zh/docs/command/#locking)时间；`0` 表示无限等待 | `0` |
| `-N, --no-wait` | 锁被占用时立即失败 | false |
| `--passfile PATH` | 签名口令文件，仅在 SOW 需要先恢复中断的本地操作时使用（[口令文件](/zh/docs/reference/config/#passfile)） | — |
| `--json` | 输出 JSON | false |
{.wide .expand}

`gc TARGET -r NAME` 以及不带 `TARGET` 的 `--delete` 都是用法错误（退出码 `2`）。两种形式都不接受 `--dist`。

## 本地 GC {#local-gc}

本地 GC 删除没有任何记录引用的包池文件。只要以下任意一项还需要某个包，它就会保留：

- 当前的期望成员或构建成员，以及为仍持有旧索引的客户端保留的上一次构建成员；
- 显式的 [`retain`](/zh/docs/command/retain/) 记录；
- 恢复记录与未结束的操作；
- 进行中的发布、当前发布以及缓存宽限期内新发布的软件包。其他包更新时，沿用的包不会重新计算宽限期。
- 进行中的维护工作。

在 clean 且最后一次构建已完成的仓库上运行。仓库为 dirty、待构建区有包，或存在未结束的操作时，命令返回 `5`；
先运行 `sow build`。

```console
sow gc
local gc demo: generation=00000000000000000006 objects=1 bytes=19776
sow gc
local gc demo: no unreachable payloads (noop)
```

`objects` 与 `bytes` 是删除的包文件数量和大小。`pool/` 属于对外服务的目录树，所以从中删除文件会让仓库推进到
新的构建快照。没有可回收的文件时，命令不做任何改动。

## 目标 GC {#target-gc}

### 缓存宽限期 {#cache-grace}

客户端或 CDN 可能仍缓存旧的 `repomd.xml` 或 `InRelease`，并继续请求其中引用的文件。[`sow publish`](/zh/docs/command/publish/) 在写入新的发布检查点时记录宽限截止时间。它从本次发布通过验证的时刻算起，加上目标的 `max_cache_ttl`，并沿用该目标已有的更晚期限。

目标 GC 同时检查已记录的截止时间、当前 TTL 和对象引用。重新绑定目标并提高 TTL，可以延长旧发布的实际保护期。使用 `max_cache_ttl: 0s` 时，如果此前的宽限期也已结束，且当前发布或其他受保护的发布都不再引用某个对象，它最早可在下次目标 GC 成为候选。文件系统目标会删除符合条件的文件，R2 默认只报告候选对象。

> [!NOTE]
> 要升级配置了 `max_cache_ttl: 0s` 的目标？请先阅读[升级说明](/zh/docs/start/install/#upgrade-to-090)：从 0.9.0
> 起记录的宽限期直接使用 `max_cache_ttl`，之前已记录的截止时间继续有效。

### 各存储类型的行为 {#what-each-provider-does}

| 存储类型 | 行为 |
|---|---|
| `filesystem` | 宽限期过后按条件删除符合条件的文件，确认公开 URL 已不再提供这些文件，并记录结果 |
| `r2` | 默认只保存候选报告，不删除任何对象。加 `--delete` 后，删除宽限期已过且符合条件的对象 |
{.wide .expand}

R2 删除可以在你审阅报告之后进行，也可以直接运行。每次调用 `DeleteObject` 之前，SOW 都会重新检查受保护的发布，
并核对对象的大小、SHA-256 元数据和 ETag。删除后，它确认存储中已没有该对象、公开 URL 返回 HTTP 404 或 410，
再写入与“替换该对象的那次发布”绑定的删除回执。目标前缀应只由本工作区写入。

```console
sow gc local
target gc demo/local (filesystem): phase=done candidates=3 deleted=3 retained=0 pending=0
sow gc local
target gc demo/local: no due maintenance (noop)
```

| 字段 | 含义 |
|---|---|
| `candidates` | 本次找到的可删除对象数 |
| `deleted` | 已删除并确认不存在的对象数 |
| `retained` | 未加 `--delete` 时写入报告的 R2 候选对象数 |
| `pending` | 宽限截止时间未到的发布数 |
{.wide .expand}

所有已记录的发布都还在宽限期内时，文本输出同样是 `no due maintenance (noop)`；`--json` 会显示
`"phase": "pending_grace"` 和 `pending_grace` 计数。

## 细节 {#details}

### 中断的 GC {#interrupted-gc}

- **本地 GC** 先重放被中断的 `retain-remove-*` 墓碑，再把操作写入日志，并在删除包池文件之前把计划保存到
  `.sow/<repo>/recovery/<operation-id>/plan.json`。积压很多时分批执行，每批计划不超过 64 MiB。如果删除了一部分
  文件后中断，下一次运行会重放保存的计划并完成新的构建快照。
- **R2 删除**：重新运行 `sow gc TARGET --delete`。不加 `--delete` 时，目标 GC 不会处理未完成的删除报告，并返回 `5`。
- R2 的身份核对与删除是两次独立的存储请求，并非一个原子操作。

### 其他前置条件 {#other-preconditions}

- 目标上有进行中的发布尝试时，目标 GC 拒绝执行（返回 `5`）；先用 `sow publish TARGET` 完成，或用 `--abort` 放弃。
- 文件系统目标路径的检查方式与 [`publish`](/zh/docs/command/publish/#filesystem-target-paths) 相同：共享同一父目录的
  相邻目标（如 `/srv/www/pgsql` 与 `/srv/www/pigsty`）不会互相阻塞。
- 两种形式都会先完成仓库中被中断的本地操作；如果恢复需要重新签名元数据，传入 `--passfile`。回收本身不签名任何文件。

## 退出行为 {#exit-behavior}

| 代码 | 触发条件 |
|---|---|
| `0` | GC 完成，或没有可回收的对象 |
| `1` | 文件系统、存储服务、网络或其他运行时错误 |
| `2` | 用法错误、工作区发现错误、`sow.yml` 无效或隐式仓库选择有歧义 |
| `4` | 仓库写锁不可用 |
| `5` | 不满足本地 GC 前提、需要先完成发布或删除，或恢复、状态、回执、清单证据不一致 |
| `6` | 显式指定的仓库或目标未配置、不安全，或删除被安全前置条件拒绝 |
{.wide .expand}

## 参见 {#see-also}

- [`sow retain`](/zh/docs/command/retain/) —— 保护某个构建快照的包文件不被本地 GC 回收
- [`sow publish`](/zh/docs/command/publish/) —— 创建目标检查点与宽限截止时间
- [发布与恢复](/zh/blog/design/publication/) —— 存储类型保证与缓存宽限期
