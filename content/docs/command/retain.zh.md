---
title: "sow retain"
linkTitle: "retain"
description: "保留某个构建快照的包文件与清单，使本地 GC 不回收它们；也可以再次释放。"
categories: [Command]
tags: [cli, retention, generation]
url: "/zh/docs/command/retain/"
weight: 1600
icon: fa-solid fa-box-archive
---

每次构建都会替换当前构建快照（Generation）；一旦没有其他记录引用，[`sow gc`](/zh/docs/command/gc/) 就可能删除只被旧快照使用的
包。`sow retain` 把某个构建快照标记为保留：它校验该快照，在私有状态中保存其清单与元数据引用的冻结副本，并让本地
GC 保留它需要的所有包文件。软件包仍在共享包池里，保留不复制任何文件。它不会恢复或发布旧视图，只保住这些包文件，
以及该快照包含哪些内容的记录。

## 语法 {#synopsis}

```text
sow retain add GENERATION [-C|--workdir DIR] [-r|--repo NAME] [-T|--timeout DUR | -N|--no-wait] [--json]
sow retain ls             [-C|--workdir DIR] [-r|--repo NAME] [--json]
sow retain rm GENERATION  [-C|--workdir DIR] [-r|--repo NAME] [-T|--timeout DUR | -N|--no-wait] [--json]
```

`GENERATION` 是大于零的十进制整数。

## 参数 {#options}

| 参数 | 适用命令 | 含义 |
|---|---|---|
| `-C, --workdir DIR` | 全部 | [工作区发现](/zh/docs/command/#workspace-discovery)起点 |
| `-r, --repo NAME` | 全部 | 选择仓库（[选择规则](/zh/docs/command/#repository-selection)） |
| `-T, --timeout DUR` | `add`、`rm` | 最长[等锁](/zh/docs/command/#locking)时间；默认 `0`，表示无限等待 |
| `-N, --no-wait` | `add`、`rm` | 锁被占用时立即失败 |
| `--json` | 全部 | 输出 JSON |
{.wide .expand}

## retain add {#retain-add}

`retain add` 只接受当前构建快照，所以要在想保留的那次构建之后、下一次构建之前运行。编号可以从 `sow status`
或构建输出中获得：

```console
sow retain add 12 -r pgsql
retained generation 00000000000000000012: /srv/sow/.sow/pgsql/retained/00000000000000000012
```

指定其他构建快照会被拒绝，返回 `6`：

```console
sow retain add 5
operation rejected: managed: operation rejected: retained/v1 add requires the current Built Generation
```

重复添加同一个构建快照不产生变化，前提是它的保留记录仍能通过校验。

## retain ls {#retain-ls}

```console
sow retain ls -r pgsql
GENERATION	RECORD_IDENTITY	PATH
00000000000000000012	678beeae...	/srv/sow/.sow/pgsql/retained/00000000000000000012
```

空列表也是成功结果。

## retain rm {#retain-rm}

`retain rm` 删除保留记录，从而释放一个构建快照：

```console
sow retain rm 12 -r pgsql
removed retained generation 00000000000000000012
```

它不删除任何包文件；之后在没有其他记录或操作需要这些包时，本地 [`sow gc`](/zh/docs/command/gc/) 会回收它们。
指定的构建快照没有被保留时，命令成功返回，不做任何改动。

## 细节 {#details}

### 中断的移除 {#interrupted-removal}

删除记录之前，SOW 先写入移除计划（`.sow/<repo>/stage/retain-remove-<GENERATION>.plan.json`），并把记录移成墓碑
（`.sow/<repo>/stage/retain-remove-<GENERATION>`）。移除中途停止时，重新运行 `retain rm` 或运行本地 `sow gc`，
两者都会重放墓碑并完成清理。在此之前，`sow check` 的 `retained` 层会报告这次未完成的移除。

### 损坏的记录 {#damaged-records}

保留记录损坏时，`retain rm`、`retain ls`、本地 `gc` 与 `check` 都会报错，`check` 的 `retained` 层会指出对应的
构建快照。要丢弃这条损坏的记录：

1. 停止工作区的写操作。
2. 把 `.sow/<repo>/retained/<GENERATION>` 移到工作区之外的备份位置。
3. 再次运行 `sow check`。

移走记录后，它提供的 GC 保护也随之消失。

## 退出行为 {#exit-behavior}

| 代码 | 触发条件 |
|---|---|
| `0` | 操作完成，包括空列表或无改动的情况 |
| `1` | 文件系统或运行时 I/O 错误 |
| `2` | 构建快照编号格式无效、工作区发现错误或隐式仓库选择有歧义 |
| `4` | `add` 或 `rm` 无法获取写锁 |
| `5` | 构建快照清单或仓库状态不一致 |
| `6` | 显式仓库未配置、`retain add` 指定的不是当前构建快照，或其他安全规则拒绝请求 |
{.wide .expand}

## 参见 {#see-also}

- [`sow gc`](/zh/docs/command/gc/) —— 回收不再被保留快照需要的包
- [`sow changes`](/zh/docs/command/changes/) —— 将某个构建快照与更早的快照比较
- [仓库布局](/zh/docs/reference/layout/) —— 保留记录的位置
