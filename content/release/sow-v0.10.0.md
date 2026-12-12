---
title: "SOW v0.10.0"
linkTitle: "SOW v0.10.0"
date: 2026-12-12T18:32:46+08:00
authors: [Vonng]
description: "Trim Pigsty offline packages in one scan, select architectures for a new Dist, and check a changed public URL before rebinding."
categories: [Release]
tags: [release, rpm, deb, pigsty]
weight: -72
url: "/release/sow-v0.10.0/"
release_url: https://github.com/pgsty/sow/releases/tag/v0.10.0
---

{{< release-card >}}

## Smaller offline bundles

For a single offline repository, SOW can select packages to remove and generate indexes from one content scan.

```bash
sow create --pigsty --trim /www/pigsty
```

This command **deletes files in place**. It trims optional EL9+ PROJ grids and alternative DEB pinentry providers with their exclusive dependencies. Keep explicit requests with [`--protect`](/docs/command/create/#trim). Omit `--trim` for bundles that rely on dependencies in other repositories.

Ordinary `--pigsty` also removes `patroni-etcd` 3.0.4 RPMs. That EL9 subpackage requires the exact version of the main package that Pigsty already excludes.

## Repository changes

- Use [`sow dist new --arch`](/docs/command/dist/#sow-dist-new) to select one or more workspace architectures at creation.
- SOW verifies RPM digests during staging and reuses decoded DEB control data. An embedded RPM checksum mismatch stops `sow prune` before publication.
- Equivalent DEB versions for the same package and architecture in a Dist reject the batch before membership changes, even with `--skip`.
- Ordinary writes verify the Generation chain and latest change. Run `sow check` for a full history audit.
- Changing a public URL with `publish --rebind` verifies the published entry points. Carrying forward an unchanged package leaves its local GC grace deadline intact.

## Upgrade and downloads {#upgrade}

To upgrade from 0.9.1, let active SOW writers finish and replace the executable or package. Existing workspaces stay on database schema v13 and need no migration. [Upgrade the Pigsty builder](/docs/start/install/#upgrade-to-0100) before enabling trimming and run `sow version` to confirm 0.10.0.

Choose the file for your platform and verify it against this release’s `SHA256SUMS`. [GitHub release](https://github.com/pgsty/sow/releases/tag/v0.10.0) · [Changes since v0.9.1](https://github.com/pgsty/sow/compare/v0.9.1...v0.10.0)

{{< release-assets src="release/sow-v0.10.0-checksums.txt" group="auto" >}}{{< /release-assets >}}
