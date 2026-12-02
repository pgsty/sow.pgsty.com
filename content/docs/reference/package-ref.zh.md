---
title: "包引用"
linkTitle: "包引用"
description: "用摘要、坐标、文件名或裸包名指定已存储的软件包，并处理歧义或匹配不到的情况。"
categories: [Reference]
tags: [cli, rpm, deb]
url: "/zh/docs/reference/package-ref/"
weight: 300
icon: fa-solid fa-fingerprint
---

`rm`、`show` 和 `where` 接受包引用：一个字符串，指定标准仓库中已存储的一个软件包，或者一次指定某个包的所有版本。
命令报告引用有歧义或匹配不到，或者脚本需要一个永远只选中一个对象的引用时，查这一页。
`add` 不同，它接受的是文件或目录路径。

获取精确引用最简单的办法，是从 `sow ls` 的输出中复制：

```bash
sow ls -r demo -d el9
sow show 'rpm:example-0:1.0-1.x86_64' -r demo
```

<span id="五种形态" data-td-print-local></span>
<span id="内容摘要" data-td-print-local></span>
<span id="rpm-坐标" data-td-print-local></span>
<span id="deb-坐标" data-td-print-local></span>
<span id="完整文件名" data-td-print-local></span>
<span id="哪些写法不成立" data-td-print-local></span>

## 支持的形式 {#accepted-forms}

| 形式 | 语法 | 匹配对象 |
|---|---|---|
| SHA-256 | `sha256:<64 位小写十六进制数字>` | 已存储的包字节 |
| RPM 坐标 | `rpm:<name>-<epoch>:<version>-<release>.<arch>` | 包含 epoch 的完整 RPM 身份 |
| DEB 坐标 | `deb:<name>=<version>:<arch>` | 完整 DEB 身份 |
| 文件名 | `example-1.0-1.x86_64.rpm` | 已存储的包文件名 |
| 裸包名 | `example` | 该二进制包名的所有包 |
{.wide .expand}

脚本中请使用坐标或完整摘要。文件名只是方便输入，不保证唯一；裸包名则有意匹配多个版本。
包引用不支持路径、通配符、正则表达式或版本范围。

**SHA-256。** 64 位必须写全且为小写；缩写或大写的摘要会被拒绝，退出码为 `6`。
摘要对应已存储的字节，RPM 包签名可能使它与输入文件的摘要不同。

**坐标。** 坐标的每个部分都必须写出，因为 SOW 按完整的存储坐标匹配。RPM 坐标始终包含 epoch，包没有 epoch 时写 `0`。
DEB 坐标包含完整的 Debian 版本，含 epoch 和 revision。架构使用包自身的写法：RPM 为 `x86_64`、`aarch64` 或 `noarch`；
DEB 为 `amd64`、`arm64` 或 `all`。`sow.yml` 中的架构别名在这里不适用。

```bash
sow where 'rpm:example-0:1.0-1.noarch'
sow where 'deb:example=2:1.0-1:amd64'
```

<span id="裸包名" data-td-print-local></span>

## 包名匹配与歧义 {#name-matching-and-ambiguity}

裸包名可能匹配多个版本或架构，各命令的处理方式不同：

| 命令 | 裸包名匹配多个包时 |
|---|---|
| `rm` | 从所选 Dist 中移除全部匹配项 |
| `show` | 拒绝该引用并列出候选 |
| `where` | 要求唯一的包身份，然后返回它在各仓库中的全部位置 |
{.wide .expand}

按包名移除前，先预览：

```bash
sow rm example -r demo -d el9 --check
```

`show` 或 `where` 遇到歧义时，从候选列表中选一个坐标或摘要。多个仓库保存了相同格式、坐标和 SHA-256 的包时，
`where` 可以返回多个仓库；各仓库中的版本或字节不同时，用 `-r` 或更精确的引用缩小范围。
其他引用形式在单个仓库中必须确定唯一对象。匹配不到或存在歧义时，退出码为 `6`。

用于简易仓库的 `sow prune DIR --protect NAME` 同样只接受精确的二进制 RPM 包名，不接受坐标、摘要或文件名。

<span id="作用域" data-td-print-local></span>

## 搜索范围 {#search-scope}

| 命令 | 搜索对象 | 选择方式 |
|---|---|---|
| `rm` | 一个仓库中所选 Dist 的期望成员 | `-r`；可重复的 `-d`，或推断出的 Dist |
| `show` | 一个仓库中所有已记录的包对象，包括已不属于任何 Dist 的包 | `-r`；`-d` 限定为这些 Dist 的期望成员 |
| `where` | 工作区所有仓库中的期望成员 | 可选 `-r`、`-d` |
{.wide .expand}

SOW 未记录的文件不会出现在查询结果中。`rm` 无法推断 Dist 且仓库中有多个 Dist 时，需要指定 `-d`。
不带 `-r` 时，`where -d NAME` 搜索含有同名 Dist 的仓库；所有仓库都没有这个 Dist 时命令报错。

<span id="坐标与身份" data-td-print-local></span>

## 坐标冲突 {#coordinate-conflicts}

一个仓库内，一个坐标最多对应一个内容对象，这样引用才不会有歧义。已有坐标下再加入内容不同的包时，SOW 会拒绝，而不是悄悄替换；
仅签名不同也算字节不同。

启用 RPM 包签名时，如果坐标、去掉签名后的包体摘要和签名策略都一致，SOW 可以复用已有的已签名对象。
其他情况下，字节有变化就应作为新的发行版本、使用新的文件名发布。详见[签名模型](/zh/docs/feature/signing/)。

命令选项见 [`rm`](/zh/docs/command/rm/)、[`show`](/zh/docs/command/show/) 和 [`where`](/zh/docs/command/where/) 页面。

<span id="延伸阅读" data-td-print-local></span>
