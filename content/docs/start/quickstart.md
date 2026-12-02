---
title: "Quick Start"
linkTitle: "Quick Start"
description: "Turn a directory of RPM and DEB files into a repository, serve it, and install a package from it in about five minutes."
categories: [Start]
tags: [simple-repository, rpm, deb, cli]
url: "/docs/start/quickstart/"
weight: 200
icon: fa-solid fa-bolt
search_keywords: [quick start, getting started, sow create, simple repository, flat repository, rpm, deb]
search_boost: 1.6
---

In about five minutes you will turn a directory of package files into a repository, serve
it over HTTP, and install a package from it with `dnf` or `apt`. The result is a
[simple repository](/docs/start/concepts/#plain-or-managed): no workspace, no configuration
file, no database. The directory is the repository.

You need:

- SOW, from [Installation](/docs/start/install/);
- at least one RPM or DEB file;
- Python 3, for a throwaway web server;
- a Linux host with `dnf` or `apt` for the final install step (on macOS you can still build and check the repository).

{{% steps %}}

## Prepare a directory {#1-prepare-a-directory}

Copy your packages into a new directory. Use whichever formats you have; one RPM or one DEB is enough.

```bash
mkdir -p "$HOME/sow-quickstart"
cp /path/to/example.rpm "$HOME/sow-quickstart/"
cp /path/to/example.deb "$HOME/sow-quickstart/"
```

Keep the files at the top level: `sow create` does not look into subdirectories.

## Generate metadata {#2-generate-metadata}

```bash
sow create "$HOME/sow-quickstart"
```

SOW reads every package, then writes the indexes for the formats it found. With one RPM and one DEB:

```text
created /home/you/sow-quickstart: rpm=1 deb=1 signed=0 removed=0 marker=false noop=false recovered=false
```

The indexes now sit next to your packages, which SOW leaves untouched:

```filetree
sow-quickstart/
├── example.rpm
├── example.deb
├── repodata/       # YUM/DNF metadata, read through repomd.xml
├── Packages        # flat APT index
└── Packages.gz
```

This is a complete repository. For DEBs it is a *flat* APT repository: `Packages` only, without
the `Release` file that signed APT repositories need. Use a [standard repository](/docs/start/workspace/)
when you want signed APT metadata.

## Start a local server {#3-serve-the-directory}

Run this in a separate terminal and leave it running:

```bash
python3 -m http.server --bind 127.0.0.1 --directory "$HOME/sow-quickstart" 8080
```

Check that the entry point for each format you added is reachable:

```bash
# RPM
curl --fail http://127.0.0.1:8080/repodata/repomd.xml >/dev/null

# DEB
curl --fail http://127.0.0.1:8080/Packages.gz >/dev/null
```

This server only listens on the local host. [Serve and publish](/docs/tutorial/serving/)
covers a real web server for other machines.

## Configure a local client {#4-configure-a-client}

On the Linux host running the server, add the repository to your package manager. The
repository is unsigned, so these examples turn signature checks off; [Sign your repository](/docs/tutorial/signing/)
shows how to turn them on.

Replace `PACKAGE_NAME` with an uninstalled package from your test repository that matches the client architecture. The commands enable only that repository, so its dependencies must already be installed or available there.

{{< tabs group="package-manager" default="dnf" label="Choose a package manager" >}}
{{< tab label="DNF / YUM" value="dnf" >}}
Save this as `/etc/yum.repos.d/sow-quickstart.repo`:

```ini {copy="all"}
[sow-quickstart]
name=SOW Quick Start
baseurl=http://127.0.0.1:8080/
enabled=1
gpgcheck=0
repo_gpgcheck=0
```

Load the index and install one of your packages:

```bash {copy="all"}
sudo dnf --disablerepo='*' --enablerepo=sow-quickstart makecache
sudo dnf --disablerepo='*' --enablerepo=sow-quickstart install PACKAGE_NAME
```
{{< /tab >}}
{{< tab label="APT" value="apt" >}}
Save this as `/etc/apt/sources.list.d/sow-quickstart.list`:

```text {copy="all"}
deb [trusted=yes] http://127.0.0.1:8080/ ./
```

The trailing `./` tells APT this is a flat repository. Load the index and install one of your packages:

```bash {copy="all"}
sudo apt-get -o Dir::Etc::sourcelist=/etc/apt/sources.list.d/sow-quickstart.list \
  -o Dir::Etc::sourceparts=- update
sudo apt-get -o Dir::Etc::sourcelist=/etc/apt/sources.list.d/sow-quickstart.list \
  -o Dir::Etc::sourceparts=- install PACKAGE_NAME
```
{{< /tab >}}
{{< /tabs >}}

A successful download and install verifies that the client can use the repository.

## Update the repository {#5-update-the-repository}

To change the repository, change the files and run `sow create` again:

```bash
sow create "$HOME/sow-quickstart"
```

The output depends only on the package files and options. If nothing changed, SOW reports
`noop=true` and leaves the metadata as it was, so the command is safe to run from cron or CI.

A directory you keep adding RPMs to will collect old versions. `sow prune` keeps the newest
version of each RPM name and architecture, rewrites `repodata/`, and only then deletes the
superseded files. Preview first:

```bash
sow prune "$HOME/sow-quickstart" --dry-run
sow prune "$HOME/sow-quickstart"
```

DEB files and indexes are left alone.

{{% /steps %}}

When you're done, stop the server with `Ctrl+C` and delete the source file you added to the client.

> [!NOTE]
> Replacing a repository that `createrepo_c` built and clients already use? Read
> [Migrate an existing YUM repository](/docs/tutorial/yum-migration/) first: clients with
> cached metadata need a metadata timestamp that never goes backwards.

<span id="when-to-use-managed-mode" data-td-print-local></span>

## Next {#next}

A simple repository is enough as long as the directory is the whole story. When you need several
distributions from one set of files, version limits, signed metadata, build history, or
publication to a remote target, continue with [Your first standard repository](/docs/start/workspace/).
All options for simple repositories are in [`sow create`](/docs/command/create/) and [`sow prune`](/docs/command/prune/).
