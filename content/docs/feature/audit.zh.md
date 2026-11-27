---
title: "可观测与审计"
linkTitle: "可观测与审计"
description: "弄清仓库能否交付、两次构建之间改了什么、什么时候发生了什么，并让旧构建的软件包免于被回收。"
categories: [Feature]
tags: [audit, transaction]
url: "/zh/docs/feature/audit/"
weight: 800
icon: fa-solid fa-magnifying-glass-chart
---

交付一个仓库之前，你想知道它是否一致、自上次交付以来改了什么、什么时候发生过什么。
有时你还需要某次旧构建的软件包在新构建不再使用之后继续留在磁盘上。对于[标准仓库](/zh/docs/start/concepts/#plain-or-managed)，SOW 为每个问题提供单独的命令，从低成本的状态查询到逐个文件重新计算哈希：

| 问题 | 命令 | 成本 | 何时运行 |
|---|---|---|---|
| 仓库需要构建或恢复吗？有写者在运行吗？ | `status` | 读取记录的状态，不计算哈希 | 随时可用，包括写操作前后和监控中 |
| 包字节、索引和签名是否一致、可以交付？ | `check` | 读取每个包文件并计算哈希 | 构建之后、发布或复制之前 |
| 两次构建之间有哪些本地文件变化？ | `changes` | 先像 `check` 一样校验当前目录树，再比较记录的清单 | 审阅一次交付，或把结果交给其他同步工具时 |
| 执行过哪些操作，何时执行，改了什么？ | `log` | 读取操作日志 | 调查某次变更或归档历史时 |
| 显式保留了哪些构建快照（Generation）？ | `retain ls` | 读取保留记录 | 回收无用包之前 |
{.wide .expand}

这些命令不修改仓库内容。

<span id="操作模式" data-td-print-local></span>

## 日常流程 {#workflow}

```bash
sow add ./incoming/*.rpm -r demo -d el9    # 导入并构建
sow status -r demo                          # status=clean：没有待处理的工作
sow check -r demo                           # 退出码 0：可以交付
sow changes -r demo                         # 这次构建改了什么
sow publish TARGET
```

`check` 是交付前的关卡。退出码 `0` 表示所有检查层都通过、仓库可以复制；退出码 `5` 表示还不能交付，诊断信息会指出失败的检查层或待处理的状态。
`log` 用于事后追查哪个操作改了什么。

<span id="status低成本状态" data-td-print-local></span>
<span id="查看状态" data-td-print-local></span>

## 查看状态 {#inspect-state}

```bash
sow status -r demo
```

`status` 报告期望状态修订号、构建快照编号、需要构建的 Dist（`el9` 这样的软件包集合）、待构建包的数量与字节数、是否有写者持有锁，以及 `ready_to_copy`。
只有状态为 `clean` 且没有写者活动时，`ready_to_copy` 才为真。

| 状态 | 含义 |
|---|---|
| `clean` | 期望状态与构建状态一致 |
| `dirty` | 成员或配置变化需要构建 |
| `recovering` | 已记录的工作需要恢复或清理 |
| `error` | 记录的状态或文件证据存在未解决的错误 |
{.wide .expand}

`dirty` 状态运行 `build`；`recovering` 或 `error` 状态按诊断信息和[恢复流程](/zh/docs/feature/transactions/#recover-an-interrupted-operation)处理。
只要能读出状态，`status` 的退出码就是 `0`，所以脚本应当读取状态字段而不是退出码。
由于不计算哈希，`ready_to_copy` 描述的是记录的状态，而不是文件本身；交付前请运行 `check`。

<span id="check交付证明" data-td-print-local></span>
<span id="校验仓库" data-td-print-local></span>

## 校验仓库 {#verify-the-repository}

```console
sow check -r demo
repository=demo status=clean ready_to_copy=true revision=4 generation=6
config	ok=true	checked=3
state	ok=true	checked=1
public-modes	ok=true	checked=25
retained	ok=true	checked=0
package-bytes	ok=true	checked=4
desired-membership	ok=true	checked=4
index	ok=true	checked=1
signature	ok=true	checked=10
generation-manifest	ok=true	checked=1
```

`check` 不使用缓存的指纹：它读取每份唯一的包文件并计算哈希，核对每个索引与它声明的成员是否一致，
验证已配置的元数据签名和 RPM 包签名，并把公开目录树与构建快照的文件清单逐一比对。它不修复任何东西。
脏仓库或恢复中的仓库即使上一次构建的目录树完好，也不能通过检查，因为那棵树不是你要求的结果；先运行 `build`，再检查一次。
各检查层的说明见 [`sow check`](/zh/docs/command/check/#verification-layers)。

<span id="changesgeneration-差异" data-td-print-local></span>
<span id="比较构建快照" data-td-print-local></span>

## 比较构建快照 {#compare-generations}

```bash
sow changes -r demo               # 当前构建与上一次构建比较
sow changes 0 -r demo             # 列出当前完整目录树
sow changes 42 -r demo --json     # 已记录的构建快照 42 与当前构建比较
```

```console
sow changes -r demo
base=5 generation=6 dirty=false
add	payload	pool/c/centos-release/centos-release-7-2.1511.el7.centos.2.10.x86_64.rpm	23516	b4111ef2...
add	metadata	dists/el9/x86_64/repodata/fbf323c7...-primary.xml.gz	1607	fbf323c7...
update	pointer	dists/el9/x86_64/repodata/repomd.xml	1541	8fef2510...
delete	delete	dists/el9/x86_64/repodata/b71da59c...-primary.xml.gz	0
```

每行依次是动作、阶段、仓库相对路径，以及适用时的大小和 SHA-256。阶段与[构建顺序](/zh/docs/feature/transactions/#local-build-order)一致：
`payload`、`metadata`、`pointer`、`delete`。`changes` 会先校验当前目录树，所以仓库处于恢复中或已损坏时，它以退出码 `5` 失败。

`changes` 比较的是本地构建，不检查发布目标。更新目标并续传中断的传输请运行 `sow publish TARGET`，回收远端对象请使用目标 GC。

<span id="generation-保留与-gc" data-td-print-local></span>
<span id="保留构建快照与回收无用包" data-td-print-local></span>

## 保留构建快照与回收无用包 {#retain-generations-and-collect-unused-packages}

软件包退出索引后仍留在包池里：上一次构建的客户端可能还要下载它们，而且在你运行 `sow gc` 之前什么都不会被删除，`sow gc` 也只删除没有任何引用的文件。
如果你需要完整保留某次构建的软件包和元数据，例如一个已经交付给客户的版本，就保留它。
SOW 会校验该构建快照，把它的元数据和文件清单保存到 `.sow/<repo>/retained/` 下，并让它的包文件不被 `gc` 回收。
保留不会提供或发布那次构建，只是把相关材料留在磁盘上。

`retain add` 只接受当前构建快照，所以要在下一次构建替换它之前保留。如果 `status` 显示 `generation=42`：

```bash
sow retain add 42 -r demo
sow retain ls -r demo
```

不再需要时，先用 `sow retain rm 42 -r demo` 移除保留记录，再运行 `sow gc -r demo` 回收无用字节。
`retain rm` 或 `gc` 中途停下时，重新运行同一条命令即可完成已记录的计划。

本地 `gc` 要求仓库处于 `clean` 状态，有待构建的变更时先构建。期望成员、已构建成员、为上一次构建的客户端保留的成员、保留的构建快照、恢复或发布状态仍需要的包，都会保留下来；
完整规则见 [`gc`](/zh/docs/command/gc/)。普通构建保留的上一次构建的元数据与显式保留相互独立。
发布目标使用 `sow gc TARGET` 清理：filesystem 目标在缓存宽限期过后有条件地删除符合条件的对象；R2 目标默认生成候选报告，`sow gc TARGET --delete` 回收符合条件的对象。

<span id="操作日志" data-td-print-local></span>
<span id="查看与导出日志" data-td-print-local></span>

## 查看与导出日志 {#read-and-export-the-log}

```bash
sow log -r demo
sow log OPERATION -r demo
sow log export operations.jsonl -r demo
sow log prune 2026-01-01 -r demo
```

日志就是操作完成后保留下来的[操作日志](/zh/docs/feature/transactions/#what-sow-records)。它记录每个操作的状态和时间，
以及适用时的包处理结果、成员变化和文件变化；单个操作的详情还可能包含构建进度事件。

`log export` 把已完成的操作以 JSON Lines 格式写入一个新文件或 stdout。`log prune` 接受日期或 RFC 3339 时间戳，删除早于该时间的、符合条件的终态记录。
恢复所需的记录和构建快照清单都会保留，所以对较早的构建快照运行 `changes` 仍然有效。

脚本接口见 [JSON 输出](/zh/docs/reference/json/)。

<span id="延伸阅读" data-td-print-local></span>
