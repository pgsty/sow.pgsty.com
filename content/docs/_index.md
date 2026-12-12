---
title: "SOW Docs"
linkTitle: "Docs"
description: "Build and maintain YUM and APT repositories from RPM and DEB files with one self-contained binary."
url: "/docs/"
weight: 1
type: docs
icon: fa-solid fa-book
sidebar_expanded: true
sidebar_root_for: self
sidebar_root_link_self: true
search_keywords: [sow, documentation, package repository, rpm, yum, deb, apt]
search_boost: 1.5
outputs: [HTML, RSS, print, markdown, LLMSFULL]
cascade:
  search_boost: 1.15
  sidebar_expanded: true
---

SOW builds YUM and APT repositories from RPM and DEB files. Point it at a directory of
packages and you get a repository that `dnf` and `apt` can install from. Or let SOW
maintain the repository for you over time: which packages each distribution gets, how many
versions to keep, signatures, build history, and incremental publication to a web server
or object storage.

These docs cover the [SOW 0.10.0 preview](/release/sow-v0.10.0/). The [download page](/download/) still offers the stable 0.9.1 release. See the [upgrade guide](/docs/start/install/#upgrade-to-0100) for existing workspaces.

## Why SOW {#why-sow}

Running your own package repository usually means one tool per format, such as
`createrepo_c` for RPM and `reprepro` or `aptly` for DEB, held together by scripts that
copy files, prune old versions, sign indexes, and upload the result. Those scripts tend to
break in the same three places:

- **Duplicated packages.** A `noarch` or `all` package is copied into every architecture
  directory of every distribution that needs it. Storage grows and the copies drift apart.
- **Broken updates.** Upload a new index before its packages arrive, or delete old packages
  while clients still cache the old index, and `dnf` or `apt` fails with 404s or checksum errors.
- **No history.** When an update breaks clients, nobody can say what the repository
  contained before, or which change caused it.

SOW replaces that toolchain with one executable for Linux and macOS:

- It parses RPM and DEB packages and writes YUM and APT metadata itself. It does not need
  `createrepo_c`, `dpkg-scanpackages`, or `reprepro`.
- It stores each package once per repository. Each distribution and architecture gets its
  own index, and all of them point at that one copy.
- It records every build, so you can list what changed, verify the whole tree, and publish
  only the changed files: packages first, indexes last, old files kept until client caches expire.

<span id="choose-a-path" data-td-print-local></span>

## Two kinds of repository {#two-modes}

A **simple repository** is a directory you already have. `sow create DIR` writes indexes
next to the packages, with no configuration file and no database. Use it to replace a
`createrepo_c` script or to make an offline package bundle installable.

```bash
sow create /srv/repo
```

A **standard repository** is one that SOW maintains for you. You create it in a workspace,
declare package sets (Dists) such as `el9` or `bookworm`, and add packages to them; SOW
applies filters and version limits, builds and signs the indexes, records each build, and
publishes updates. Use it for a repository you maintain for months.

```bash
sow init /srv/sow && cd /srv/sow
sow repo new local
sow dist new el9 --format rpm
sow add /path/to/packages/*.rpm
sow check
```

You can start with a simple repository and move to a standard one later;
[Core concepts](/docs/start/concepts/#plain-or-managed) compares the two in detail.

## Start here {#start-here}

| You want to | Read |
|---|---|
| Make a directory of packages installable now | [Quick start](/docs/start/quickstart/) |
| Replace an existing `createrepo_c` workflow | [Migrate an existing YUM repository](/docs/tutorial/yum-migration/) |
| Maintain a repository with several distributions | [Your first standard repository](/docs/start/workspace/) |
| Serve a repository to other hosts or a CDN | [Serve and publish](/docs/tutorial/serving/) |
| Fix an error or an interrupted command | [Troubleshooting](/docs/reference/troubleshooting/) |
{.wide .expand}

## How the docs are organized {#docs-map}

- [Get Started](/docs/start/) — Install SOW, build a repository in five minutes, and learn the model.
- [Tutorials](/docs/tutorial/) — Complete walkthroughs for YUM, APT, signing, serving, and migration.
- [Features](/docs/feature/) — How each mechanism works and why it is built that way.
- [Commands](/docs/command/) — Every command's options, output, and exit codes.
- [Reference](/docs/reference/) — `sow.yml` fields, file layout, JSON output, and compatibility.
- [Design Records](/blog/design/) — Architecture decisions and their history.
{.cards}
