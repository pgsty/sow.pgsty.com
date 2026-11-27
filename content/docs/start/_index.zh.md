---
title: "上手"
linkTitle: "上手"
description: "安装 SOW，五分钟把一个目录变成简易仓库，再搭建一个标准仓库。"
categories: [Start]
tags: [install, simple-repository, standard-repository]
url: "/zh/docs/start/"
weight: 100
icon: fa-solid fa-rocket
---

这一部分带你从零开始，得到一个 `dnf` 和 `apt` 能直接安装的软件仓库。SOW 只是一个可执行文件，不需要常驻服务，安装只要一分钟。
装好以后，按你手头的情况选一条路：

- **手上有一个软件包目录**，想让它可以安装：跟着[快速上手](/zh/docs/start/quickstart/)把它变成简易仓库，一条命令，不用配置，大约五分钟。
- **要维护一个长期变化的仓库**，覆盖多个发行版，或者需要签名与发布：跟着[第一个标准仓库](/zh/docs/start/workspace/)走，然后读[核心概念](/zh/docs/start/concepts/)。

- [安装](/zh/docs/start/install/) — 从 Pigsty 软件源、发布安装包、归档或源码安装。
- [快速上手](/zh/docs/start/quickstart/) — 为一个 RPM/DEB 目录生成索引，并从中安装软件包。
- [第一个标准仓库](/zh/docs/start/workspace/) — 用一个仓库同时服务 EL9 与 Debian 客户端。
- [核心概念](/zh/docs/start/concepts/) — 简易仓库还是标准仓库，以及 Dist、包池、构建快照背后的模型。
{.cards}
