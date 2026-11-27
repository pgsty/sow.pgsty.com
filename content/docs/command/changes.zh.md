---
title: "sow changes"
linkTitle: "changes"
description: "列出两个构建快照之间有差异的文件，并按安全更新的顺序分组。"
categories: [Command]
tags: [cli, publish, generation]
url: "/zh/docs/command/changes/"
weight: 1400
icon: fa-solid fa-code-compare
---

`sow changes` 列出两个构建快照（Generation）之间有差异的文件，并按安全更新的顺序分阶段排列：先是软件包，再是元数据，
然后是入口文件，最后是删除。发布前用它审查一次构建改了什么，或者驱动你自己的同步脚本；以 `0` 为基准时，
它给出完整的交付清单。它只读取构建状态，需要包含尚未构建的变更时，先运行 `sow build`。要把结果交付到
已配置的目标，用 [`sow publish`](/zh/docs/command/publish/)，它会替你按同样的阶段执行。

## 语法 {#synopsis}

```text
sow changes [BASE_GENERATION] [-C|--workdir DIR] [-r|--repo NAME] [--json]
```

| 参数 | 含义 | 默认值 |
|---|---|---|
| `-C, --workdir DIR` | [工作区发现](/zh/docs/command/#workspace-discovery)起点 | 当前目录 |
| `-r, --repo NAME` | 选择仓库 | [选择规则](/zh/docs/command/#repository-selection) |
| `--json` | 输出 JSON | false |
{.wide .expand}

`BASE_GENERATION` 默认为当前构建快照的前一个，见[基准构建快照](#base-generation)。计划总是覆盖整个仓库，
因此不接受 `-d/--dist`。

在列出任何内容之前，`changes` 会对仓库的所有 Dist 执行完整的 [`sow check`](/zh/docs/command/check/) 校验，
并使用全部 CPU（没有 `-j` 选项）。它要重新计算每个包文件的哈希，开销与一次 check 相同；任何校验层失败时，
它返回 `5`，不输出计划。尚未构建的期望变更不算失败，见 [dirty 与恢复状态](#dirty-and-recovery-states)。

## 输出 {#output}

```console
sow changes
base=4 generation=5 dirty=false
add	payload	pool/c/centos-release/centos-release-6-0.el6.centos.5.x86_64.rpm	19776	ffd9e7bd...
add	metadata	dists/el9/x86_64/repodata/5bc463cb...-primary.xml.gz	1460	5bc463cb...
update	pointer	dists/el9/x86_64/repodata/repomd.xml	1514	05d3d5bf...
delete	delete	dists/el9/x86_64/repodata/0df96f0b...-primary.xml.gz	0	
```

首行给出比较的两个构建快照。之后每行有五个以制表符分隔的列：操作、阶段、相对仓库根目录的路径、大小、SHA-256。

| 字段 | 取值 |
|---|---|
| 操作 | `add`、`update`、`delete` |
| 阶段 | `payload`、`metadata`、`pointer`、`delete` |
{.wide .expand}

不借助 SOW 的发布功能交付时，按上述顺序逐阶段复制文件，或者先暂存完整副本，再切换服务目录。

## 基准构建快照 {#base-generation}

`BASE_GENERATION` 是 `0..当前编号` 范围内的十进制整数，“当前编号”指当前构建快照的编号。

- 基准为 `0` 时，当前构建快照的每个文件都列为新增，即完整交付清单，但不含私有的 `sow.yml` 与 `.sow/`。
- 基准等于当前编号时输出空计划；从未构建过的仓库输出空的 `0 -> 0` 计划。
- 基准超出范围时命令拒绝执行：

```console
sow changes 99
operation rejected: managed: operation rejected: base generation 99 is outside 0..2
```

## 示例 {#examples}

保存当前构建快照的完整清单：

```bash
sow changes 0 -r pgsql --json > pgsql-current.json
```

只看某个 Dist 下的变化：

```bash
sow changes -r pgsql --json |
  jq '.result.changes[] | select(.path | startswith("dists/el9/"))'
```

## 细节 {#details}

### dirty 与恢复状态 {#dirty-and-recovery-states}

期望状态中有尚未构建的变更时，首行显示 `dirty=true`，但计划仍以当前构建快照为终点。待构建的包文件在构建
把它们移入包池之前都是私有的，所以不会出现在计划中。

仓库处于 `recovering` 或 `error`、有未完成的操作或工作区操作、正在进行布局迁移，或磁盘文件与当前构建快照的
清单不一致时，`changes` 返回 `5`。按诊断信息恢复或修复仓库后再运行。例如某个公开文件权限被改坏时，它报告的
错误与 `check` 相同：

```console
sow changes
integrity or recovery error: managed: integrity or recovery failure: changes are unavailable because delivery integrity check failed: managed: integrity or recovery failure: public file /srv/sow/demo/dists/el9/x86_64/repodata/repomd.xml mode 0600 is not world-readable or is world-writable
```

基准编号在有效范围内、但其清单已不再保存时，命令拒绝执行，返回 `6`。

## 退出码 {#exit-codes}

| 代码 | 触发条件 |
|---|---|
| `0` | 已输出计划，包括空计划 |
| `1` | 运行时 I/O 错误 |
| `2` | 用法错误、传入 `-d`、未发现工作区或隐式仓库选择有歧义 |
| `5` | 某个校验层失败、仓库处于 `recovering` 或 `error` 或有未完成的操作，或状态证据不一致 |
| `6` | 显式指定的仓库未配置，或基准编号超出有效范围、已不再保存 |
{.wide .expand}

## 参见 {#see-also}

- [`sow build`](/zh/docs/command/build/) —— 生成下一个构建快照
- [`sow publish`](/zh/docs/command/publish/) —— 把构建快照交付到已配置的目标
- [`sow log`](/zh/docs/command/log/) —— 操作记录及其文件变化
- [仓库布局](/zh/docs/reference/layout/) —— 公开与私有路径边界
