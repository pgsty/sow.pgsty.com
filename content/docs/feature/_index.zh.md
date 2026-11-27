---
title: "功能"
linkTitle: "功能"
description: "SOW 解决哪些仓库维护问题，简易仓库与标准仓库各自提供什么，以及每种机制该读哪一页。"
categories: [Feature]
tags: [simple-repository, standard-repository, policy, signing]
url: "/zh/docs/feature/"
aliases:
  - "/docs/feature/overview/"
weight: 300
icon: fa-solid fa-cubes
---

生成一次索引并不难，难的是在仓库不断变化时让它始终正确：每天都有新构建进来，旧版本和调试包越积越多，
同一个包要供好几个发行版使用，客户端要求签名，而且任何一次更新都不能让 `dnf` 或 `apt` 读到一份包还没到位的索引。
本节每一页对应其中一个问题，讲清 SOW 怎么处理、为什么这样设计。

<span id="按问题阅读" data-td-print-local></span>
<span id="按任务阅读" data-td-print-local></span>
<span id="read-by-question" data-td-print-local></span>

## 按问题找页面 {#learn-a-feature}

| 你遇到的问题 | 阅读 |
|---|---|
| 手上有一个软件包目录，想让 `dnf` 或 `apt` 直接安装，又不想引入配置文件或数据库 | [简易仓库](/zh/docs/feature/plain/) |
| 需要决定每个发行版收录哪些包、安全地移除包，并且随时知道客户端实际看到的是什么 | [标准仓库](/zh/docs/feature/managed/) |
| 同一个包要进多个 Dist、多种架构，复制多份既浪费空间又会各自走样 | [包池与视图](/zh/docs/feature/views/) |
| 旧版本、调试包和不需要的构建越堆越多 | [成员策略](/zh/docs/feature/policy/) |
| 客户端要校验包和索引，签名密钥还会更换 | [签名](/zh/docs/feature/signing/) |
| 命令或上传中途被打断 | [事务与恢复](/zh/docs/feature/transactions/) |
| 想知道改了什么、证明目录树完好，并查阅历史 | [可观测与审计](/zh/docs/feature/audit/) |
{.wide .expand}

<span id="能力矩阵" data-td-print-local></span>
<span id="功能对照" data-td-print-local></span>
<span id="capability-matrix" data-td-print-local></span>

## 简易仓库与标准仓库对照 {#capabilities}

SOW 能构建两种仓库。**简易仓库** 就是一个软件包目录，由 `sow create` 原地生成索引，不需要配置文件和数据库。
**标准仓库** 由 SOW 在工作区里维护，有具名的 Dist、构建记录、签名与发布。
按行看这张表：横线表示这种仓库完全不提供该项能力。只要你需要的某一行在简易仓库一列是横线，就该用标准仓库。
怎么选，见[核心概念](/zh/docs/start/concepts/#plain-or-managed)。

| 能力 | 简易仓库 | 标准仓库 |
|---|---|---|
| RPM 与 DEB 索引 | 一个目录，可包含任一种或两种格式 | 一个仓库，分别使用不同 Dist |
| 持久化成员与构建快照（Generation） | — | 支持 |
| 分架构视图 | — | 支持，包含架构无关包 |
| 包排除 | `--pigsty` 使用固定清理规则 | 按 Dist 配置 |
| 版本数量限制 | `sow prune` 清理旧版 RPM | 按 Dist 配置 |
| 元数据签名 | — | RPM 和 DEB |
| RPM 包签名 | `--sign-with` | `never`、`fill`、`always` |
| 中断恢复 | 重新运行 `create` 或 `prune` | 操作记录和发布尝试 |
| 操作日志与 JSONL 导出 | — | 支持 |
| 发布目标 | — | Filesystem 与 R2 |
{.matrix .wide .expand}

SOW 自己解析软件包、生成索引，所以不需要 `createrepo_c`、`dpkg-scanpackages` 或 `reprepro`。
只有签名会用到主机工具：RPM 包签名调用主机上的 `rpm` 命令及其 GPG 环境；元数据密钥引用解析为 GPG 密钥标识时，元数据签名会调用 `gpg`。

<span id="仓库格式" data-td-print-local></span>
<span id="生成格式" data-td-print-local></span>
<span id="repository-formats" data-td-print-local></span>

## 生成格式 {#generated-formats}

简易仓库一列是 `sow create` 在目录里写入的索引文件。标准仓库为每个架构视图写入同样的索引文件，再加上最后一列的内容。

| 格式 | 简易仓库 | 标准仓库增加的内容 |
|---|---|---|
| RPM | `primary`、`filelists`、`other` XML 和 `repomd.xml` | 架构视图，可选 `repomd.xml.asc` |
| DEB | `Packages`、`Packages.gz`（flat 格式的 APT 仓库，没有 `dists/` 层级） | `Release`、by-hash 索引，可选 `InRelease`、`Release.gpg` |
{.wide .expand}

RPM XML 使用 gzip 压缩。SOW 不生成 SQLite rpm-md、zchunk、modulemd 或源码包索引；
这对各类客户端意味着什么，见[平台与集成](/zh/docs/reference/compatibility/)。
SOW 只负责写文件，对外服务交给你自己的 HTTP 服务器或对象存储。
