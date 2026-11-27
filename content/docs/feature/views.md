---
title: "Pool & Metadata Views"
linkTitle: "Pool & Views"
description: "How a standard repository stores each package once and still gives every Dist and architecture its own index, and what that means for serving, copying, and dnf reposync."
categories: [Feature]
tags: [pool, dist, rpm, deb]
url: "/docs/feature/views/"
weight: 400
icon: fa-solid fa-layer-group
---

<span id="the-invariant" data-td-print-local></span>

The same package is often needed in several places. A `noarch` tool shipped to el8 and el9
on both x86_64 and aarch64 sits in four architecture directories of a conventional layout.
Copying it into each one multiplies storage and upload size, and the copies drift apart as
soon as one is replaced and the others are not.

A [standard repository](/docs/feature/managed/) stores each package once, under `pool/`,
identified by the SHA-256 of its contents. Dists and architecture views contain only metadata: indexes whose entries point
back into the pool. Adding a package to another Dist writes index entries, not another file,
so the pool grows only with distinct packages and a publication uploads each one once.

```mermaid
flowchart LR
  subgraph dists["dists/ — metadata only"]
    v1["el9/x86_64/repodata"]
    v2["el9/aarch64/repodata"]
    v3["el8/x86_64/repodata"]
    v4["el8/aarch64/repodata"]
  end
  pkg["pool/e/epel-release/<br/>epel-release-7-5.noarch.rpm"]
  v1 --> pkg
  v2 --> pkg
  v3 --> pkg
  v4 --> pkg
```

When the pool already holds a package, `sow add` reports it as `reused` and stores nothing new:

```console
sow add /srv/incoming/epel-release-7-5.noarch.rpm -r demo -d el8
add repository=demo operation=2410550866181340919 accepted=1 failed=0 memberships=+1/-0 revision=2 generation=4 dirty=false
item input="/srv/incoming/epel-release-7-5.noarch.rpm" status=reused format=rpm coordinate="epel-release-0:7-5.noarch" sha256:d6f332ed157de1d42058ec785b392a1cc4b5836c27830af8fbf083cce29ef0ab dists=el8:accepted
```

The pool belongs to one repository. Another repository, or a publication target, holds its
own copy of the package. [Repository layout](/docs/reference/layout/#package-pool)
explains how pool paths are named.

<span id="what-a-built-repository-looks-like" data-td-print-local></span>
<span id="rpm-views-use-computed-parent-relative-hrefs" data-td-print-local></span>
<span id="why-views-contain-metadata-only" data-td-print-local></span>
<span id="neutral-packages-are-selected-not-duplicated" data-td-print-local></span>

## RPM views

An RPM Dist has one metadata directory per configured architecture:

```filetree
demo/
├── pool/
│   ├── c/centos-release/centos-release-7-2.1511.el7.centos.2.10.x86_64.rpm
│   └── e/epel-release/epel-release-7-5.noarch.rpm
└── dists/el9/
    ├── x86_64/repodata/
    │   ├── <sha256>-primary.xml.gz
    │   ├── <sha256>-filelists.xml.gz
    │   ├── <sha256>-other.xml.gz
    │   └── repomd.xml
    └── aarch64/repodata/
        └── ...
```

The `x86_64` view lists the `x86_64` and `noarch` packages, and the `aarch64` view lists the
`aarch64` and `noarch` packages. Both refer to the same `noarch` file. Each location is
relative to the architecture directory, so it climbs back to the repository root:

```xml
<location href="../../../pool/e/epel-release/epel-release-7-5.noarch.rpm"/>
```

A YUM client uses the architecture directory as its base URL, for example
`baseurl=https://repo.example.com/demo/dists/el9/$basearch/`. `sow check` verifies that every
indexed location stays inside the repository and resolves to the expected package object.

## APT views

APT indexes use paths relative to the repository root:

```text
Filename: pool/libp/libpqtypes/libpqtypes0_1.5.1-9.pgdg22.04+1_arm64.deb
```

Each configured architecture has `Packages`, `Packages.gz`, and SHA-256 by-hash entries under
`dists/<dist>/main/binary-<arch>/`. The Dist root holds `Release` and, when metadata signing is
configured, `InRelease` and `Release.gpg`. An APT source therefore names the repository root as
its `URIs` value and the Dist as its suite.

Architecture `all` packages appear in each applicable architecture index while their file
stays one pool object. SOW creates no per-view package copies and no per-architecture
`Release` files.

<span id="copy-and-publication" data-td-print-local></span>

## Deliver the complete repository

The shared pool imposes one rule: clients must reach `pool/` and `dists/` at the same
relative positions they have on disk. RPM locations climb out of the architecture directory,
and APT `Filename` values start at the repository root, so serving or copying only
`dists/el9/x86_64/`, or only `dists/`, leaves every package download unresolved. Serve the
repository directory itself, here `demo/`, and copy it whole.

For live updates, use a configured publication target. `sow publish` uploads packages and
immutable metadata before it switches the client entry points, and handles the cache grace
for old files; see [Serve and publish](/docs/tutorial/serving/).

For any other transport, copy the complete, settled `pool/` and `dists/` tree into a new
staging directory, verify the copy, then switch it into service as a unit. Keep the package
URLs that cached indexes reference reachable until those caches expire. `sow changes 0` lists
every file of the current build, each pool package once, then metadata, then client entry
points, so it doubles as the manifest to verify against.
[Deliver to an isolated host](/docs/tutorial/serving/#deliver-to-an-isolated-host) has the
complete procedure.

Removing a Dist or architecture that a target has already published requires retiring that
target first; see [Removing a published view](/docs/command/publish/#removing-a-published-view).

<span id="ordinary-clients-and-reposync-are-different-contracts" data-td-print-local></span>

## Export for `dnf reposync`

`dnf` and `apt` follow those relative paths without trouble, but default `dnf reposync` does
not: it confines downloads to one directory per repository and rejects a location that climbs
above it. For that workflow, `sow export rpm-leaf` writes a standalone copy of one RPM view,
with its own `pool/` and an index that uses local paths. The destination's parent directory
must already exist:

```bash
mkdir -p /srv/exports
sow export rpm-leaf el9 x86_64 /srv/exports/el9-x86_64 -r demo
```

```console
exported RPM leaf el9/x86_64 generation=00000000000000000005 method=copy packages=2 to /srv/exports/el9-x86_64
```

```filetree
/srv/exports/el9-x86_64/
├── .sow-export.json   # completion marker and provenance
├── manifest.tsv
├── pool/
│   ├── c/centos-release/centos-release-7-2.1511.el7.centos.2.10.x86_64.rpm
│   └── e/epel-release/epel-release-7-5.noarch.rpm
└── repodata/          # locations such as pool/e/epel-release/epel-release-7-5.noarch.rpm
```

The repository needs a completed Generation, no unfinished operation, and no membership
changes waiting for a build; the export always reads the last build.
An RPM Dist whose last build is older than the current Generation still exports, because SOW
carries an unchanged view forward into each new Generation. The destination must be absent
or empty, and it must lie outside the repository, the private state, and the prospective root
(`endpoint + prefix`) of every configured filesystem target. [`sow export`](/docs/command/export/)
lists every condition and exit code.

> [!WARNING]
> Export copies files by default. `--hardlink` requires the same filesystem and makes the
> exported packages share the source inodes, so keep them read-only. An export is a separate
> delivery artifact: it creates no Dist membership or retained Generation, does not protect
> source packages from `gc`, and is not input to `sow publish`.

<span id="next" data-td-print-local></span>

Every path mentioned here is listed in [Repository layout](/docs/reference/layout/).
