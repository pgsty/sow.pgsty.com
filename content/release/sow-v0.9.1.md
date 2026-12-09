---
title: "SOW v0.9.1"
linkTitle: "SOW v0.9.1"
date: 2026-12-09T22:10:13+08:00
authors: [Vonng]
description: "Go 1.27.5, updated S3 and SQLite dependencies, and upgrade instructions for 0.9.0 workspaces."
categories: [Release]
tags: [release, s3, sqlite]
weight: -71
url: "/release/sow-v0.9.1/"
release_url: https://github.com/pgsty/sow/releases/tag/v0.9.1
---

{{< release-card >}}

SOW 0.9.1 is a maintenance release built with Go 1.27.5. Source builds require Go 1.27.5 or later.

- R2 and S3 publication now uses AWS SDK for Go v2 core v1.49.1, S3 v1.117.2, and Smithy v1.29.0. Integration tests exercise uploads, conditional deletion, and republication against the December 7 Silo release.
- Standard repositories use SQLite driver `modernc.org/sqlite` v1.64.0. The cryptography dependency `golang.org/x/crypto` moves to v0.60.0.
- GoReleaser v2.20.5 builds the Linux and macOS archives for amd64 and arm64, and the Linux packages.

## Upgrade and downloads {#upgrade}

From 0.9.0, let active SOW writers finish, then replace the executable or install the new package. Run `sow version` to confirm the upgrade. Workspaces already use database schema v13 and need no migration. For older versions, follow the [installation and upgrade guide](/docs/start/install/#upgrade-to-090).

Choose the asset for your platform and verify it against the same release’s `SHA256SUMS`. [GitHub release](https://github.com/pgsty/sow/releases/tag/v0.9.1) · [Changes since v0.9.0](https://github.com/pgsty/sow/compare/v0.9.0...v0.9.1)

{{< release-assets src="release/sow-v0.9.1-checksums.txt" group="auto" >}}{{< /release-assets >}}
