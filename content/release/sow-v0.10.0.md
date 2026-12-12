---
title: "SOW v0.10.0 preview"
linkTitle: "SOW v0.10.0 preview"
date: 2026-12-12T17:30:00+08:00
description: "Trim Pigsty offline packages in one scan, select architectures for a new Dist, and check a changed public URL before rebinding."
categories: [Release]
tags: [release, rpm, deb, pigsty]
weight: -72
url: "/release/sow-v0.10.0/"
---

**Release candidate.** [Downloads](/download/) still point to the stable 0.9.1 release.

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

[Upgrade the builder](/docs/start/install/#upgrade-to-0100) before enabling the new packaging workflow. Existing 0.9.1 workspaces stay on database schema v13.
