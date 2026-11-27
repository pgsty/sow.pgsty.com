---
title: "sow ls"
linkTitle: "ls"
description: "列出 Dist 应当包含的软件包，附带精确引用以及每个包的构建位置。"
categories: [Command]
tags: [cli, standard-repository]
url: "/zh/docs/command/ls/"
weight: 800
icon: fa-solid fa-list
---

`sow ls` 列出所选 Dist 的期望成员，并对每个包说明哪些 Dist 想要它、哪些 Dist 在当前构建快照中已经包含它。
需要为 [`show`](/zh/docs/command/show/) 或 [`rm`](/zh/docs/command/rm/) 复制精确引用，或者想找出还在等待构建的包时，就用它。
要在整个工作区里查找某个包，用 [`sow where`](/zh/docs/command/where/)。

## 语法 {#synopsis}

```text
sow ls [-C|--workdir DIR] [-r|--repo NAME] [-d|--dist NAME]... [--json]
```

| 参数 | 含义 | 默认值 |
|---|---|---|
| `-C, --workdir DIR` | 工作区发现起点 | 当前目录 |
| `-r, --repo NAME` | 选择仓库 | [选择规则](/zh/docs/command/#repository-selection) |
| `-d, --dist NAME` | 选择 Dist；可重复 | [选择规则](/zh/docs/command/#dist-selection) |
| `--json` | 输出 JSON | false |
{.wide .expand}

## 输出 {#output}

```console
sow ls -r pigsty -d el9
repository=pigsty dists=el9 dirty=false
SHA256	COORDINATE	DISTS	BUILT_DISTS	POOL_PATH
sha256:d6f332ed157de1d42058ec785b392a1cc4b5836c27830af8fbf083cce29ef0ab	rpm:epel-release-0:7-5.noarch	el9	el9	pool/e/epel-release/epel-release-7-5.noarch.rpm
```

首行说明所选 Dist 是否为 dirty；即使成员没变，配置变化也可能让它们变脏。之后每个包输出一行：

| 列 | 含义 |
|---|---|
| `SHA256` | 包内容的唯一标识，可直接传给 `show` 或 `rm` |
| `COORDINATE` | 规范的 `rpm:` 或 `deb:` 包引用 |
| `DISTS` | 整个仓库内的期望成员位置 |
| `BUILT_DISTS` | 当前构建快照中的成员关系 |
| `POOL_PATH` | 包文件相对于仓库的路径 |
{.wide .expand}

`-d` 按期望成员决定列出哪些包；`DISTS` 与 `BUILT_DISTS` 两列随后显示该包在整个仓库中出现的所有位置，用逗号分隔。
`BUILT_DISTS` 为空表示目前还没有本地已构建的 Dist 包含这个包。用 `rm --skip` 移除的包已经不在列表里，即使旧的已构建索引仍然包含它。
空 Dist 也会成功返回，只是没有软件包行。加上 `--json` 后，这些行位于 `result.packages` 中。

## 示例 {#examples}

列出尚未构建对象的精确引用：

```bash
sow ls -r pgsql -d el9 --json |
  jq -r '.result.packages[] | select(.built_dists | length == 0) | "sha256:" + .sha256'
```

按确定的顺序列出包池路径：

```bash
sow ls -r pgsql -d el9 --json | jq -r '.result.packages[].pool_path' | sort
```

## 选择范围 {#selection}

`ls` 需要一组明确的 Dist。仓库里有多个 Dist 时，传入一个或多个 `-d`，或者在 `<repo>/dists/<dist>/` 内运行：

```console
sow ls -r pigsty
workspace discovery error: managed: workspace discovery error: repository "pigsty" has multiple Dists (el9, trixie); select one or more with --dist
```

## 退出码 {#exit-codes}

| 代码 | 触发条件 |
|---|---|
| `0` | 已输出成员列表，包括空列表 |
| `1` | 运行时 I/O 错误 |
| `2` | 用法错误、未发现工作区或隐式仓库/Dist 选择有歧义 |
| `5` | 仓库状态库不可读或不一致 |
| `6` | 显式指定的仓库或 Dist 未配置 |
{.wide .expand}

## 参见 {#see-also}

- [`sow show`](/zh/docs/command/show/) —— 查看一个已列出的对象
- [`sow where`](/zh/docs/command/where/) —— 在工作区中定位对象
- [`sow rm`](/zh/docs/command/rm/) —— 从期望成员集中移除引用
- [包引用](/zh/docs/reference/package-ref/) —— 包引用的写法
