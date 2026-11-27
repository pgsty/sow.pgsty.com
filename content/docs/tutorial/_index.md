---
title: "Tutorials"
linkTitle: "Tutorials"
description: "Find the walkthrough for your situation: a new YUM or APT repository, a createrepo_c migration, signing, serving, or a multi-channel repository."
categories: [Tutorial]
tags: [yum, apt, signing, publish]
url: "/docs/tutorial/"
weight: 200
icon: fa-solid fa-graduation-cap
---

Each tutorial is a complete procedure. It starts from package files or an existing
repository and ends with a client installing a package from the result. Pick the one that
matches what you have and what you need. If SOW is not installed yet, start with
[Installation](/docs/start/install/).

SOW builds two kinds of repository; [Core concepts](/docs/start/concepts/#plain-or-managed)
compares them. A **simple repository** is a directory of packages that `sow create` indexes
in place. A **standard repository** lives in a workspace, where SOW maintains its package
pool, Dists, recorded builds, and publication. The migration tutorial uses a simple
repository; the others build standard repositories.

<span id="which-one-first" data-td-print-local></span>

## Which tutorial do I need {#which-tutorial}

| Your situation | Tutorial |
|---|---|
| You have RPMs and want a repository that `dnf` hosts install from and that you keep updating | [Build a YUM repository](/docs/tutorial/yum-repo/) |
| You have DEBs and want the same for `apt` hosts | [Build an APT repository](/docs/tutorial/apt-repo/) |
| A `createrepo_c` script maintains your RPM repository, and SOW should take over without breaking clients that cached the old index | [Migrate an existing YUM repository](/docs/tutorial/yum-migration/) |
| Clients must reject indexes or packages that you did not sign | [Sign your repository](/docs/tutorial/signing/) |
| A web server, object storage, or an offline network must receive the repository | [Serve and publish](/docs/tutorial/serving/) |
| You ship both formats for two architectures and need latest, stable, and monthly snapshot channels | [Build the pigsty-infra repository](/docs/tutorial/infra-repo/) |
{.wide .expand}

## If you are new to SOW {#if-you-are-new}

Follow this order. Each step assumes what the one before it taught, and the first two take a few minutes:

1. [Quick start](/docs/start/quickstart/): turn a directory of packages into a simple repository.
2. [Your first standard repository](/docs/start/workspace/): a workspace, a shared package pool, and Dists.
3. [YUM](/docs/tutorial/yum-repo/) or [APT](/docs/tutorial/apt-repo/): membership policy, updates, and a real client.
4. [Signing](/docs/tutorial/signing/), then [serving](/docs/tutorial/serving/): what you need before other hosts depend on the repository.
5. [pigsty-infra](/docs/tutorial/infra-repo/): a production-shaped repository with several channels.
{.steps .td-steps-compact}

The migration tutorial stands apart: it needs no workspace.

<span id="conventions-used-here" data-td-print-local></span>

## Follow the examples

Run commands in order. Replace uppercase placeholders and `/path/to/` inputs with your
own values. Examples under `/srv` need a directory your user can write to; a path under
your home directory works as well.

A Dist is a named package set in a standard repository. Names such as `el9`, `trixie`,
or `rpm` are labels you choose: a Dist name becomes the index directory under `dists/`
and, for APT, the `Suites` value clients configure. It does not change which operating
systems the packages are built for.

The YUM and APT tutorials each start a new workspace. To keep both formats in one
repository, create the second Dist in the existing `pigsty` repository instead of running
`sow init` again, and merge its policy into `sow.yml` so both Dist definitions remain.

Each tutorial ends with a check that proves the result. For a command error or an
interrupted operation, see [Troubleshooting](/docs/reference/troubleshooting/).
