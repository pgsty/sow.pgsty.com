---
title: "sow check"
linkTitle: "check"
description: "交付仓库前校验包文件、索引、签名与状态。"
categories: [Command]
tags: [cli, audit, signing]
url: "/zh/docs/command/check/"
weight: 1300
icon: fa-solid fa-list-check
---

`sow check` 是复制或发布[标准仓库](/zh/docs/start/concepts/#plain-or-managed)前的最后一道关口。它重新计算每个包文件的哈希，验证所有已声明的签名，
确认每份索引与它声称的成员一致，并把构建快照（Generation）清单与磁盘上的文件逐一比对。`ready_to_copy` 对应本次校验的范围。要交付整个仓库，请运行 `sow check -r REPO`，省略 `-d`。只想快速查看状态、跳过包文件哈希校验时，用 [`sow status`](/zh/docs/command/status/)。

<span id="语法" data-td-print-local></span>

## 语法 {#synopsis}

```text
sow check [-j|--jobs N] [-C|--workdir DIR] [-r|--repo NAME] [-d|--dist NAME]... [--json]
```

| 参数 | 含义 | 默认值 |
|---|---|---|
| `-j, --jobs N` | 并行校验数，不得小于 `1` | 逻辑 CPU 数 |
| `-C, --workdir DIR` | [工作区发现](/zh/docs/command/#workspace-discovery)起点 | 当前目录 |
| `-r, --repo NAME` | 选择仓库 | [选择规则](/zh/docs/command/#repository-selection) |
| `-d, --dist NAME` | 校验所选 Dist 的成员与索引，可重复 | 全部 Dist |
| `--json` | 输出 JSON | false |
{.wide .expand}

加 `-d` 时，即使另一个 Dist 处于 `dirty` 状态，所选 Dist 仍可返回 `0` 和 `ready_to_copy=true`。数据库、公开目录树权限和当前构建快照清单仍按整个仓库校验。

## 输出 {#output}

第一行像 [`status`](/zh/docs/command/status/) 一样概括仓库状态，之后每行是一个校验层：

```console
sow check
repository=pigsty status=clean ready_to_copy=true revision=5 generation=5
config	ok=true	checked=5
state	ok=true	checked=1
public-modes	ok=true	checked=67
retained	ok=true	checked=0
package-bytes	ok=true	checked=8
desired-membership	ok=true	checked=8
index	ok=true	checked=2
signature	ok=true	checked=9
generation-manifest	ok=true	checked=1
```

## 校验层 {#verification-layers}

| 层 | 校验内容 | `checked` 计数 |
|---|---|---|
| `config` | `sow.yml` 能否针对该仓库解析并通过校验 | 配置对象 |
| `state` | SQLite `quick_check`、外键、日志与恢复证据 | 一个状态库 |
| `public-modes` | 服务目录中所有文件与目录的权限 | 已检查路径 |
| `retained` | 保留记录及其保存的构建快照清单 | 保留记录 |
| `package-bytes` | 包池与私有待构建包文件的 SHA-256 | 软件包 |
| `desired-membership` | 成员关系在当前策略下能否解析 | 成员关系 |
| `index` | 渲染出的索引是否与其声明的成员一致 | Dist |
| `signature` | 所有已声明的元数据与软件包签名是否有效 | 签名 |
| `generation-manifest` | 构建快照清单是否与磁盘文件一致 | 一个清单 |
{.wide .expand}

保留记录损坏时，`retained` 层会指出对应的构建快照；丢弃损坏记录的方法见
[`retain rm`](/zh/docs/command/retain/#retain-rm)。

<span id="dirty-不可交付" data-td-print-local></span>

## dirty 不可交付 {#dirty-is-not-deliverable}

整个仓库为 dirty 时，即使所有文件完好，省略 `-d` 的 `check` 也不会通过；上次构建后修改了 `sow.yml` 中 `limit` 或 `exclude`
策略的情况同样如此。旧构建快照和新的期望状态各自都可以自洽，但两者不一致，磁盘上的仓库不是你要的那一份：

```console
sow check
repository=pigsty status=dirty ready_to_copy=false revision=6 generation=5
...
integrity or recovery error: managed: repository is not ready to copy: repository status is dirty
```

此时退出码为 `5`。运行 [`sow build`](/zh/docs/command/build/)，然后再运行 `sow check`。

## 细节 {#details}

<span id="物理证据与-io-契约" data-td-print-local></span>

### 软件包校验 {#physical-evidence-and-io-contract}

每次运行都会重新计算包文件哈希；`checked` 统计的是软件包数，不是文件读取次数，指向同一物理文件的硬链接只
计算一次。带签名的 RPM 还要验证签名，包括 RPM v6 原生 `RPMSIGTAG_OPENPGP`（标签 278，含双签与多签 RPM），
以及签名头标签 267（`RPMSIGTAG_DSA`）中的 RSA、DSA、ECDSA 和 EdDSA 数据包。APT `by-hash` 文件的硬链接
因复制而断开时，改为按内容摘要校验。`.sow/` 下的 `.DS_Store` 文件不会被当作错误。

### 未完成的布局迁移 {#unfinished-layout-migration}

布局迁移尚未完成时，`check` 只报告 `config`、`state`、`public-modes` 与 `layout-transition`，随后停止。
按报告中的 [`repo migrate`](/zh/docs/command/repo/#sow-repo-migrate) 指令完成或中止迁移。

<span id="退出码" data-td-print-local></span>

## 退出码 {#exit-codes}

| 代码 | 触发条件 |
|---|---|
| `0` | 全部校验层通过，所选范围可交付 |
| `1` | 校验期间发生 I/O 错误 |
| `2` | 用法错误、未发现工作区或隐式仓库选择有歧义 |
| `5` | 某个校验层失败，或仓库不可交付 |
| `6` | 显式指定的仓库或 Dist 未配置 |
{.wide .expand}

## 参见 {#see-also}

- [`sow status`](/zh/docs/command/status/) —— 快速查询状态
- [`sow build`](/zh/docs/command/build/) —— 按期望状态构建索引
- [退出码](/zh/docs/reference/exit-codes/) —— dirty 为什么映射到 `5`
- [可观测与审计](/zh/docs/feature/audit/) —— 校验与日志配合使用
