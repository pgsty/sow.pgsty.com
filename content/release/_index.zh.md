---
title: 发布注记
linkTitle: 发布
description: 各版本 SOW 的主要变更与升级说明。
url: "/zh/release/"
weight: 40
type: blog
icon: fa-solid fa-tags
sidebar_root_for: self
sidebar_root_link_self: true
sidebar_expanded: true
blog_index_toggle: true
categories: [Release]
tags: [release]
images: [/images/blog/sow-release.webp]
featured_image: wash
cascade:
  type: blog
  # The purpose-made release banner, not the generic social card: it is the
  # image the index cards crop to 16:9 and the one every release note carries.
  images: [/images/blog/sow-release.webp]
  # OINK renders it behind the article header at a tenth of its opacity,
  # masked out before the text starts -- a post takes a colour from its subject
  # without spending any contrast on it.
  featured_image: wash
  share: [x, linkedin, reddit, hackernews, telegram, weibo, email, copy]
  reading_time: true
  sidebar_menu_foldable: false
  sidebar_menu_compact: false
  sidebar_expand_levels: 3
aliases: [/blog/release/]
---

当前文档对应 **SOW 0.10.0**。已发布二进制包的版本均在发布说明中附有下载链接。发布日期按北京时间显示。

> [!DETAILS] 对照各版本变化和升级条件
>
> | 版本 | 数据库 schema | 主要变化 | 升级与下载 |
> |---|---|---|---|
> | [0.10.0](/zh/release/sow-v0.10.0/) | v13 | 一次扫描完成 Pigsty 离线包裁剪和建仓，创建 Dist 时可指定架构。 | 先升级打包机，再启用 `--trim`。[步骤](/zh/release/sow-v0.10.0/#upgrade) |
> | [0.9.1](/zh/release/sow-v0.9.1/) | v13 | 升级 Go、S3 客户端和 SQLite 驱动。 | 从 0.9.0 升级只需替换程序。[步骤](/zh/release/sow-v0.9.1/#upgrade) |
> | [0.9.0](/zh/release/sow-v0.9.0/) | v13 | 支持 RPM v6，扫描时可跳过坏包，工作区可用两种配置文件名。 | 首次运行目标 GC 前核对 `max_cache_ttl: 0s`。 [步骤](/zh/release/sow-v0.9.0/#upgrade) |
> | [0.8.0](/zh/release/sow-v0.8.0/) | v13 | R2 支持通过 `gc TARGET --delete` 条件删除对象。 | 从 0.7.1 升到 0.8.0 时，先用 0.7.1 完成中断的本地 GC。 [步骤](/zh/release/sow-v0.8.0/#upgrade) |
> | [0.7.1](/zh/release/sow-v0.7.1/) | v13 | 修复恢复流程、包校验和 S3/R2 传输。 | 使用 schema v13 的工作区可直接升级。 [步骤](/zh/release/sow-v0.7.1/#upgrade) |
> | [0.7.0](/zh/release/sow-v0.7.0/) | v13 | 新增简易 RPM 仓库裁剪和签名口令文件。 | 配置中含 `passfile` 时，需要 0.7.0 或更新版本。 [步骤](/zh/release/sow-v0.7.0/#upgrade) |
> | [0.6.1](/zh/release/sow-v0.6.1/) | v13 | 更新至 Go 1.27.3，改进了无效输入的诊断。 | 从 0.5.0 或 0.6.0 升级无需迁移数据库。 [步骤](/zh/release/sow-v0.6.1/#upgrade) |
> | [0.6.0](/zh/release/sow-v0.6.0/) | v13 | 简易 RPM 仓库保留上一版索引，工作区构建记录发布时间。 | 从 0.5.0 升级无需迁移数据库。 [步骤](/zh/release/sow-v0.6.0/#upgrade-from-050) |
> | [0.5.0](/zh/release/sow-v0.5.0/) | v13 | 引入 schema v13，支持为已有的简易 YUM 仓库指定元数据时间戳。 | 从 0.3 或 0.4 升级时，先逐仓库迁移，再构建和检查。 [步骤](/zh/release/sow-v0.5.0/#upgrade-a-managed-workspace) |
> | [0.4.0](/zh/release/sow-v0.4.0/) | v12 | 引入发布目标重新绑定和 schema v12。 | 从 0.3 升级时，先备份工作区，再迁移。 [步骤](/zh/release/sow-v0.4.0/#upgrade-from-03-to-04) |
> | [0.3.0](/zh/release/sow-v0.3.0/) | v10 | 简易仓库单遍生成索引，工作区批量提交软件包。 | 目前最早可从 GitHub 下载二进制包的版本。[从 0.2.0 升级](/zh/release/sow-v0.3.0/#upgrade-from-020) |
> {.wide .expand}
>
> **早期源码版本。** [v0.2.0](/zh/release/sow-docs-launch/) 引入了简易仓库和使用 SQLite schema v8 的标准仓库，目前提供公开源码标签。更早的 [v0.1.0](https://github.com/pgsty/sow/tree/v0.1.0) 是 Git 引用与 SHA-256 对象存储原型，上游变更记录将其归档于 2026 年 7 月 31 日。[上游变更记录](https://github.com/pgsty/sow/blob/v0.9.0/CHANGELOG.md)
