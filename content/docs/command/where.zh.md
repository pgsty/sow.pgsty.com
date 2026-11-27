---
title: "sow where"
linkTitle: "where"
description: "在整个工作区中查找某个软件包位于哪些仓库和 Dist。"
categories: [Command]
tags: [cli, standard-repository]
url: "/zh/docs/command/where/"
weight: 1000
icon: fa-solid fa-location-dot
---

`sow where` 回答“这个包在工作区里的哪些仓库、哪些 Dist 中”。删除或替换一个被多个仓库共用的包之前，
或者想确认 `add` 是否放到了预期位置时，用它查一下。与 [`sow show`](/zh/docs/command/show/) 不同，
它默认搜索全部仓库，输出的是位置，而不是完整的软件包记录。

## 语法 {#synopsis}

```text
sow where PACKAGE [-C|--workdir DIR] [-r|--repo NAME] [-d|--dist NAME]... [--json]
```

| 参数 | 含义 | 默认值 |
|---|---|---|
| `-C, --workdir DIR` | [工作区发现](/zh/docs/command/#workspace-discovery)起点 | 当前目录 |
| `-r, --repo NAME` | 只搜索这个仓库 | 全部仓库 |
| `-d, --dist NAME` | 只搜索这些 Dist；可重复 | 全部 Dist |
| `--json` | 输出 JSON | false |
{.wide .expand}

## 输出 {#output}

第一行回显引用和位置数量，之后每行对应一个包含该包的仓库：

```console
sow where 'rpm:centos-release-0:6-0.el6.centos.5.x86_64'
reference="rpm:centos-release-0:6-0.el6.centos.5.x86_64" locations=1
repository=demo coordinate="rpm:centos-release-0:6-0.el6.centos.5.x86_64" sha256:ffd9e7bdaa4884831a6c055ada01dac96b84c50a8d518dac409b445af5dadc16 dists=el9 built_dists=el9
```

`dists` 列出该仓库中在期望状态里收录此包的 Dist，`built_dists` 列出当前构建中收录它的 Dist。

<span id="example" data-td-print-local></span>

加上 `--json` 后，位置列表在 `result.locations` 中。顶层 `repository` 字段是 `-r` 指定的仓库名，
跨整个工作区搜索时为 `null`。在脚本中列出所有“仓库/Dist”组合：

```bash
sow where 'rpm:patroni-0:3.0.4-1.noarch' --json |
  jq -r '.result.locations[] | "\(.repository)/\(.dists | join(","))"'
```

## 引用解析 {#reference-resolution}

`PACKAGE` 与 [`sow show`](/zh/docs/command/show/) 格式相同：SHA-256、规范 RPM/DEB 坐标、完整文件名
或裸包名。

引用必须确定一个软件包，即格式、坐标和 SHA-256 都相同。同一个包可以同时位于多个仓库。如果包名匹配到
不同的包，用 `-r` 或 `-d` 收窄范围，或者改用精确坐标、SHA-256。

`where` 通过期望成员查找候选包。包从所有选中的 Dist 移除后就查不到了，即使旧构建仍列着它。要查看这样
仍在存储中的包，运行 `sow show PACKAGE -r NAME`，不要加 `-d`。没有匹配时命令拒绝执行：

```console
sow where nosuchpkg
operation rejected: managed: operation rejected: package reference "nosuchpkg" was not found in the selected Workspace scope
```

## 退出码 {#exit-codes}

| 代码 | 触发条件 |
|---|---|
| `0` | 已输出一个软件包及其位置 |
| `1` | 运行时 I/O 错误 |
| `2` | 用法错误或未发现工作区 |
| `5` | 某个仓库状态库不可读或不一致 |
| `6` | 显式指定的仓库或 Dist 未配置，或引用没有匹配、有歧义 |
{.wide .expand}

## 参见 {#see-also}

- [`sow show`](/zh/docs/command/show/) —— 查看解析出的软件包
- [`sow ls`](/zh/docs/command/ls/) —— 列出一个 Dist
- [包引用](/zh/docs/reference/package-ref/) —— 完整格式与歧义规则
