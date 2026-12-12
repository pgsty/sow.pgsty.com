---
title: Release Notes
linkTitle: Release
description: Changes and upgrade instructions for each SOW release.
url: "/release/"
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

The current documentation covers **SOW 0.10.0**. Releases with published binaries link to their downloads. Dates use China Standard Time (UTC+8).

> [!DETAILS] Compare versions and upgrade requirements
>
> | Version | Database schema | What changed | Upgrade and availability |
> |---|---|---|---|
> | [0.10.0](/release/sow-v0.10.0/) | v13 | Trim Pigsty bundles in one scan and select architectures for new Dists. | Upgrade the builder before enabling `--trim`. [Steps](/release/sow-v0.10.0/#upgrade) |
> | [0.9.1](/release/sow-v0.9.1/) | v13 | Go, S3 client, and SQLite driver updates. | Replace the 0.9.0 binary or package. [Steps](/release/sow-v0.9.1/#upgrade) |
> | [0.9.0](/release/sow-v0.9.0/) | v13 | RPM v6, tolerant package scans, and the two workspace configuration filenames. | Review `max_cache_ttl: 0s` before the first target GC. [Steps](/release/sow-v0.9.0/#upgrade) |
> | [0.8.0](/release/sow-v0.8.0/) | v13 | R2 conditional deletion with `gc TARGET --delete`. | Finish interrupted 0.7.1 local GC with 0.7.1 before installing 0.8.0. [Steps](/release/sow-v0.8.0/#upgrade) |
> | [0.7.1](/release/sow-v0.7.1/) | v13 | Recovery, package validation, and S3/R2 fixes. | Existing schema v13 workspaces need no migration. [Steps](/release/sow-v0.7.1/#upgrade) |
> | [0.7.0](/release/sow-v0.7.0/) | v13 | Flat RPM pruning and password files for signing. | A configuration containing `passfile` requires 0.7.0 or newer. [Steps](/release/sow-v0.7.0/#upgrade) |
> | [0.6.1](/release/sow-v0.6.1/) | v13 | Go 1.27.3 and clearer invalid-input diagnostics. | No schema migration from 0.5.0 or 0.6.0. [Steps](/release/sow-v0.6.1/#upgrade) |
> | [0.6.0](/release/sow-v0.6.0/) | v13 | Flat RPM index retention and recorded publication times for workspace builds. | No schema migration from 0.5.0. [Steps](/release/sow-v0.6.0/#upgrade-from-050) |
> | [0.5.0](/release/sow-v0.5.0/) | v13 | Schema v13 and configurable timestamps for existing flat YUM repositories. | Migrate each 0.3 or 0.4 repository, then build and check it. [Steps](/release/sow-v0.5.0/#upgrade-a-managed-workspace) |
> | [0.4.0](/release/sow-v0.4.0/) | v12 | Target rebinding and schema v12. | Back up the workspace before migrating from 0.3. [Steps](/release/sow-v0.4.0/#upgrade-from-03-to-04) |
> | [0.3.0](/release/sow-v0.3.0/) | v10 | Single-pass flat indexing and batched operations in workspaces. | Earliest binary release currently available on GitHub. [Upgrade from 0.2.0](/release/sow-v0.3.0/#upgrade-from-020) |
> {.wide .expand}
>
> **Early source tags.** [v0.2.0](/release/sow-docs-launch/) introduced simple repositories and workspace-managed repositories with SQLite schema v8. It is available as a public source tag. [v0.1.0](https://github.com/pgsty/sow/tree/v0.1.0) archived the original Git-ref and SHA-256 object store prototype. The [upstream changelog](https://github.com/pgsty/sow/blob/v0.9.0/CHANGELOG.md) dates that baseline to July 31, 2026.
