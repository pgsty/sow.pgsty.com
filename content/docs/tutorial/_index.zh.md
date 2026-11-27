---
title: "教程"
linkTitle: "教程"
description: "按你的场景找到对应教程：新建 YUM 或 APT 仓库、迁移 createrepo_c 仓库、签名、对外服务，或维护多频道仓库。"
categories: [Tutorial]
tags: [yum, apt, signing, publish]
url: "/zh/docs/tutorial/"
weight: 200
icon: fa-solid fa-graduation-cap
---

每篇教程都是一套完整流程：从软件包文件或现有仓库出发，最后让客户端从结果中装上一个包。
根据手上有什么、要达到什么，挑选对应的一篇。尚未安装 SOW 时，先看[安装](/zh/docs/start/install/)。

SOW 能构建两类仓库，二者的比较见[核心概念](/zh/docs/start/concepts/#plain-or-managed)。**简易仓库** 就是一个软件包目录，
由 `sow create` 原地生成索引；**标准仓库** 放在工作区里，由 SOW 维护它的包池、Dist、构建记录与发布。
迁移教程使用简易仓库，其余教程构建的都是标准仓库。

<span id="先看哪篇" data-td-print-local></span>
<span id="which-one-first" data-td-print-local></span>

## 我该看哪篇 {#which-tutorial}

| 你的情况 | 教程 |
|---|---|
| 手上有 RPM，想要一个供 `dnf` 主机安装、并且会持续更新的仓库 | [搭建 YUM 仓库](/zh/docs/tutorial/yum-repo/) |
| 手上有 DEB，想给 `apt` 主机做同样的事 | [搭建 APT 仓库](/zh/docs/tutorial/apt-repo/) |
| 已经有 `createrepo_c` 脚本在维护你的 RPM 仓库，想换成 SOW，又不能让缓存了旧索引的客户端出错 | [迁移已有 YUM 仓库](/zh/docs/tutorial/yum-migration/) |
| 客户端必须拒绝未经你签名的索引或软件包 | [仓库签名](/zh/docs/tutorial/signing/) |
| 要把仓库交给 Web 服务器、对象存储或离线网络 | [服务与发布](/zh/docs/tutorial/serving/) |
| 同时发布两种格式、两种架构，并且需要 latest、stable 与月度快照频道 | [构建 pigsty-infra 仓库](/zh/docs/tutorial/infra-repo/) |
{.wide .expand}

## 初次使用 SOW {#if-you-are-new}

按下面的顺序阅读。每一步都以前一步讲过的内容为基础，前两步只需几分钟：

1. [快速上手](/zh/docs/start/quickstart/)：把一个软件包目录变成简易仓库。
2. [第一个标准仓库](/zh/docs/start/workspace/)：工作区、共享包池与 Dist。
3. [YUM](/zh/docs/tutorial/yum-repo/) 或 [APT](/zh/docs/tutorial/apt-repo/)：成员策略、更新，以及真实的客户端。
4. 先[签名](/zh/docs/tutorial/signing/)，再[对外服务](/zh/docs/tutorial/serving/)：其他主机依赖这个仓库之前要做的事。
5. [pigsty-infra](/zh/docs/tutorial/infra-repo/)：接近生产形态、包含多个频道的仓库。
{.steps .td-steps-compact}

迁移教程自成一路：它不需要工作区。

<span id="本板块约定" data-td-print-local></span>
<span id="conventions-used-here" data-td-print-local></span>

## 使用示例 {#follow-the-examples}

按顺序执行命令，把大写占位符和 `/path/to/` 输入路径换成自己的值。`/srv` 下的示例需要当前用户可写的目录，
换成主目录下的路径也可以。

Dist 是标准仓库中一个有名字的软件包集合。`el9`、`trixie`、`rpm` 这类名称由你自己决定：Dist 名称会成为 `dists/` 下的索引目录名，
对 APT 来说还是客户端要填写的 `Suites` 值；它不改变软件包适用于哪个操作系统。

YUM 与 APT 教程各自从一个新工作区开始。想在同一个仓库里同时放两种格式，就在已有的 `pigsty` 仓库中创建第二个 Dist，
不要再次执行 `sow init`，并把它的策略合并进 `sow.yml`，保留两个 Dist 的定义。

每篇教程都以一项能证明结果的检查结尾。命令报错或操作中断时，参见[故障处理](/zh/docs/reference/troubleshooting/)。
