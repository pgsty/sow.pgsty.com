---
title: "SOW v0.9.1"
linkTitle: "SOW v0.9.1"
date: 2026-12-09T22:10:13+08:00
authors: [Vonng]
description: "Go 1.27.5、S3 客户端与 SQLite 驱动更新，以及从 0.9.0 升级的步骤。"
categories: [Release]
tags: [release, s3, sqlite]
weight: -71
url: "/zh/release/sow-v0.9.1/"
release_url: https://github.com/pgsty/sow/releases/tag/v0.9.1
---

{{< release-card >}}

SOW 0.9.1 是维护版本。官方二进制使用 Go 1.27.5 构建，自行编译也需要 Go 1.27.5 或更新版本。

- R2 和 S3 发布使用 AWS SDK for Go v2（核心模块 v1.49.1、S3 模块 v1.117.2、Smithy v1.29.0）。集成测试使用 12 月 7 日发布的 Silo，覆盖上传、条件删除和重新发布。
- 标准仓库使用的 SQLite 驱动 `modernc.org/sqlite` 升至 v1.64.0，加密依赖 `golang.org/x/crypto` 升至 v0.60.0。
- Linux 和 macOS 的 amd64、arm64 归档及 Linux 安装包由 GoReleaser v2.20.5 构建。

## 升级与下载 {#upgrade}

从 0.9.0 升级，等待正在运行的 SOW 写操作完成，再替换二进制或安装包。运行 `sow version` 确认版本。工作区继续使用数据库 schema v13，无需迁移。更早的版本请参阅[安装与升级指南](/zh/docs/start/install/#upgrade-to-090)。

下载与平台对应的制品，并用同一版本的 `SHA256SUMS` 核对文件。[GitHub 发布页](https://github.com/pgsty/sow/releases/tag/v0.9.1) · [与 v0.9.0 的差异](https://github.com/pgsty/sow/compare/v0.9.0...v0.9.1)

{{< release-assets src="release/sow-v0.9.1-checksums.txt" group="auto" >}}{{< /release-assets >}}
