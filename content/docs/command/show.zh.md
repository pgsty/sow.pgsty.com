---
title: "sow show"
linkTitle: "show"
description: "查看一个软件包：精确身份、包池路径，以及哪些 Dist 收录了它。"
categories: [Command]
tags: [cli, standard-repository, signing]
url: "/zh/docs/command/show/"
weight: 900
icon: fa-solid fa-file-lines
---

`sow show` 输出 SOW 对仓库中某个软件包所掌握的信息：精确坐标与 SHA-256、包文件在包池中的位置，
以及哪些 Dist 在期望状态和当前构建中收录了它。手里只有包名、需要精确引用时用它；想弄清某个包为什么
在（或不在）索引里，也用它。要一次搜索全部仓库，用 [`sow where`](/zh/docs/command/where/)；要列出
整个 Dist，用 [`sow ls`](/zh/docs/command/ls/)。

## 语法 {#synopsis}

```text
sow show PACKAGE [-C|--workdir DIR] [-r|--repo NAME] [-d|--dist NAME]... [--json]
```

`PACKAGE` 必须恰好解析到一个软件包，见[包引用](#package-reference)。

| 参数 | 含义 | 默认值 |
|---|---|---|
| `-C, --workdir DIR` | [工作区发现](/zh/docs/command/#workspace-discovery)起点 | 当前目录 |
| `-r, --repo NAME` | 要查找的仓库 | [选择规则](/zh/docs/command/#repository-selection) |
| `-d, --dist NAME` | 只考虑该 Dist 的期望成员；可重复 | 整个仓库 |
| `--json` | 输出完整软件包记录 | false |
{.wide .expand}

不带 `-d` 时，查找范围还包括已经没有任何 Dist 收录、但仍在存储中的软件包；把包从所有 Dist 移除后，
可以这样查看它。带 `-d` 时，候选包必须是所选 Dist 的期望成员。

## 输出 {#output}

```console
sow show centos-release-6-0.el6.centos.5.x86_64.rpm -r demo -d el9
package repository=demo coordinate="centos-release-0:6-0.el6.centos.5.x86_64" sha256:ffd9e7bdaa4884831a6c055ada01dac96b84c50a8d518dac409b445af5dadc16 format=rpm architecture=x86_64 size=19776 storage=pool
pool=pool/c/centos-release/centos-release-6-0.el6.centos.5.x86_64.rpm
dists=el9 built_dists=el9
```

三行依次是包身份、包池路径，以及期望状态中收录它的 Dist（`dists`）和当前构建快照（Generation）中收录它的 Dist
（`built_dists`）。即使用 `-d` 收窄了查找范围，这两个列表仍覆盖整个仓库。

`--json` 在[标准信封](/zh/docs/reference/json/)的 `result.package` 中返回完整软件包记录。除包头字段外，
还包含以下规范化字段：

| 字段 | 含义 |
|---|---|
| `canonical_arch` | `x86_64`、`aarch64`，或 RPM `noarch` / DEB `all` 对应的 `neutral` |
| `kind` | 策略分类：`main`、`debuginfo`、`debugsource`、`llvmjit`、`dbgsym`、`dbg` |
| `source` | 规范化的源码包名 |
| `payload_sha256` | 不含签名部分的 RPM 摘要，重新签名同一个包时据此保持幂等 |
| `signature_key` | 包内签名的密钥 ID（如有）：RPM v6 原生 `RPMSIGTAG_OPENPGP`（标签 278）、标签 267 中的 RSA/DSA/ECDSA/EdDSA，或旧版 PGP 标签 |
| `storage` | 尚未构建时为 `pending`；进入本地包池后为 `pool` |
| `dists` / `built_dists` | 期望成员与当前构建中的成员 |
{.wide .expand}

## 包引用 {#package-reference}

`PACKAGE` 可以是 `sha256:<hex>` 内容身份、规范的 `rpm:<NEVRA>` 或 `deb:<name>=<version>:<arch>`
坐标、完整包文件名，或裸二进制包名。完整格式见[包引用](/zh/docs/reference/package-ref/)。

裸包名在所选范围内必须只匹配一个包。`sow rm foo` 会移除所有匹配版本，而 `show` 只描述一个对象，
所以遇到歧义会拒绝并列出候选项：

```console
sow show libpq5 -r pgsql -d trixie
operation rejected: managed: operation rejected: package reference "libpq5" is ambiguous: deb:libpq5=18.2-1:amd64 sha256:fa84dc64..., deb:libpq5=18.3-1:amd64 sha256:491992c5..., deb:libpq5=18.3-1:arm64 sha256:3a2f7ef7...
```

从错误信息或 [`sow ls`](/zh/docs/command/ls/) 中复制精确坐标或 SHA-256 后重试。

## 退出码 {#exit-codes}

| 代码 | 触发条件 |
|---|---|
| `0` | 已输出一个软件包 |
| `1` | 运行时 I/O 错误 |
| `2` | 用法错误、未发现工作区或隐式仓库选择有歧义 |
| `5` | 仓库状态库不可读或不一致 |
| `6` | 显式指定的仓库或 Dist 未配置，或引用没有匹配、匹配到多个包 |
{.wide .expand}

## 参见 {#see-also}

- [`sow ls`](/zh/docs/command/ls/) —— 获取 Dist 中每个成员的精确身份
- [`sow where`](/zh/docs/command/where/) —— 跨仓库搜索
- [`sow rm`](/zh/docs/command/rm/) —— 移除匹配的期望成员
- [JSON 输出](/zh/docs/reference/json/) —— 完整结果结构
