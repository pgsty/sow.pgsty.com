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
blog_index: table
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

Read the changes and upgrade steps for each SOW release, with the newest version first.

[SOW 0.9.0](/release/sow-v0.9.0/) makes flat `create` and `prune` fault-tolerant by default with a `--strict` opt-in, adds RPM format v6 and native OPENPGP multi-signature verification, accepts both `sow.yml` and `sow.yaml`, supports ECDSA/DSA metadata keys and FIFO passfiles, and aligns target GC grace directly with `max_cache_ttl`. Workspaces on 0.5.0 through 0.8.0 keep schema v13; review any target with `max_cache_ttl: 0s` before upgrading. See the [0.9.0 upgrade guide](/docs/start/install/#upgrade-to-090).

[SOW 0.8.0](/release/sow-v0.8.0/) adds opt-in R2 conditional deletion (`sow gc TARGET --delete`), allows external secret and keyring symlinks outside the workspace, drops `.deb` `control.tar.lzma` support, hardens DEB/RPM verification, and accelerates large-repository publication and GC. Workspaces on 0.5.0 through 0.7.1 keep schema v13; complete any interrupted 0.7.1 local GC before upgrading. See the [0.8.0 upgrade guide](/docs/start/install/#upgrade-to-080).

[SOW 0.7.1](/release/sow-v0.7.1/) upgrades to Go 1.27.4, refreshes dependencies, and fixes recovery, input validation, and S3/R2 handling. Workspaces on 0.5.0 through 0.7.0 need no schema migration. See the [0.7.1 upgrade guide](/docs/start/install/#upgrade-to-071).

[SOW 0.7.0](/release/sow-v0.7.0/) adds flat RPM pruning and password-file signing, fixes migration and recovery defects, and updates dependencies. Workspaces on 0.5.0 through 0.6.1 need no schema migration. See the [0.7.0 upgrade guide](/docs/start/install/#upgrade-to-070).

[SOW 0.6.1](/release/sow-v0.6.1/) updates Go to 1.27.3, refreshes dependencies, and improves invalid-input diagnostics.
Workspaces already on 0.5.0 or 0.6.0 need no schema migration. See the [upgrade guide](/docs/start/install/#upgrade-to-061).
