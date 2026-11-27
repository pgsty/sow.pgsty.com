---
title: "sow repo"
linkTitle: "repo"
description: "Create, list, inspect, migrate, and remove Repositories, the units that own a package pool, its indexes, and its history."
categories: [Command]
tags: [cli, repository, managed]
url: "/docs/command/repo/"
aliases: ["/docs/reference/cli/repo/"]
weight: 400
icon: fa-solid fa-box-archive
---

A Repository is one directory tree in the workspace with its own package pool (`pool/`),
indexes (`dists/`), database, and build history. Its Dists share the pool, so a package used by
several Dists is stored once. `sow repo` creates, lists, inspects, upgrades, and removes
Repositories. Put packages in separate Repositories when they need separate signing, deletion
protection, or publication targets; otherwise add Dists to one Repository with
[`sow dist`](/docs/command/dist/).

## Synopsis

```text
sow repo ls [-C DIR] [--json]
sow repo new NAME [-C DIR] [-T DUR | -N] [--json] [--passfile PATH]
sow repo show [NAME] [-C DIR] [-r NAME] [--json]
sow repo migrate [NAME] [--abort] [-j N] [-C DIR] [-r NAME] [-T DUR | -N] [--json] [--passfile PATH]
sow repo rm NAME [-f|--force] [-C DIR] [-T DUR | -N] [--json] [--passfile PATH]
```

`repo new`, `repo migrate`, and `repo rm` accept [`--passfile`](/docs/command/#passfile) for
signing checks, signing, or recovery of an interrupted operation. `repo ls` and `repo show` do not
read password files.

## Examples

Create the Repositories for a two-tier layout:

```bash
sow repo new infra
sow repo new pgsql
```

Create a Repository without waiting for a held lock:

```bash
sow repo new nightly -N
```

Print each Repository's name, state, and Generation:

```bash
sow repo ls --json | jq -r '.result.repositories[] | "\(.name)\t\(.status)\tgen=\(.generation)"'
```

## Naming

A Repository name must match `[a-z0-9][a-z0-9._-]*`. It may not be `.`, `..`, `.sow`, `pool`, or
`dists`, or collide with a reserved workspace file. SOW creates the Repository at
`<workspace>/<NAME>/`.

```console
sow repo new .sow
operation rejected: managed: operation rejected: name ".sow" must match [a-z0-9][a-z0-9._-]*
```

## sow repo ls

Lists every Repository in the workspace. Read-only.

```console
sow repo ls
NAME	PROTECTED	DISTS	GENERATION	STATUS	PACKAGES	MEMBERSHIPS
infra	true	1	1	clean	0	0
pgsql	false	2	2	clean	0	0
```

| Flag | Description | Default |
|---|---|---|
| `-C, --workdir DIR` | Workspace discovery start directory | current directory |
| `--json` | Output JSON | false |
{.wide .expand}

`STATUS` is `clean`, `dirty`, `recovering`, or `error`.
[Transactions & Recovery](/docs/feature/transactions/) explains what each means for clients.

## sow repo new

Adds the Repository to `sow.yml`, then creates `<workspace>/<NAME>/{pool,dists}`, its SQLite
database, and its private state. A new Repository starts at Generation 0, clean.

```console
sow repo new pigsty
created pigsty: path=/srv/repo/pigsty protected=false dists=0 generation=0 status=clean packages=0 memberships=0
```

| Flag | Description | Default |
|---|---|---|
| `-C, --workdir DIR` | Workspace discovery start directory | current directory |
| `-T, --timeout DUR` | Maximum lock wait; `0` waits indefinitely | `0` |
| `-N, --no-wait` | Fail immediately when the lock is held | false |
| `--passfile PATH` | [Password file for this invocation](/docs/reference/config/#passfile) | per-key config, then `SOW_GPG_PASSFILE` |
| `--json` | Output JSON | false |
{.wide .expand}

Running it again for an existing Repository prints the current state and creates nothing.

## sow repo show

Shows one Repository in detail. Read-only. Without `NAME`, the usual
[Repository selection](/docs/command/#repository-selection) applies.

```console
sow repo show pigsty
repository pigsty:
  path: /srv/repo/pigsty
  protected: false
  dists: 2
  generation: 6
  desired_revision: 6
  status: clean
  packages: 5
  memberships: 8
  config: {"protected":false,"signing":{"rpm":{"packages":{"mode":"never"}}},"dists":{"el9":{"format":"rpm","architectures":["x86_64","aarch64"],"limit":1,"exclude":[{"kind":["debuginfo","debugsource"]}]},"trixie":{"format":"deb","architectures":["x86_64","aarch64"],"limit":0,"exclude":null}}}
  dirty_reasons: []
  recent_operation: id=4142220455201181493 kind=add state=done error_class= created_at=2026-08-04T04:09:24.995538Z updated_at=2026-08-04T04:09:25.332772Z
```

| Flag | Description | Default |
|---|---|---|
| `-C, --workdir DIR` | Workspace discovery start directory | current directory |
| `-r, --repo NAME` | Select the repository when `NAME` is omitted | selection rules |
| `--json` | Output JSON | false |
{.wide .expand}

If you pass both `NAME` and `-r`, they must name the same Repository:

```console
sow repo show demo -r empty
operation rejected: repo show NAME "demo" and --repo "empty" select different repositories
```

## sow repo rm

Removes a Repository completely: its `sow.yml` entry, database, package files in `pool/`, indexes
in `dists/`, and private state. Without `-f`, only an empty Repository can be removed, one with no
Dists, no Memberships, and no Package Objects:

```console
sow repo rm infra
removed repository infra
```

```console
sow repo rm pgsql
operation rejected: managed: operation rejected: repository "pgsql" is not empty; use --force

sow repo rm pgsql -f
removed repository pgsql
```

| Flag | Description | Default |
|---|---|---|
| `-f, --force` | Remove a non-empty unprotected repository | false |
| `-C, --workdir DIR` | Workspace discovery start directory | current directory |
| `-T, --timeout DUR` | Maximum lock wait; `0` waits indefinitely | `0` |
| `-N, --no-wait` | Fail immediately when the lock is held | false |
| `--passfile PATH` | [Password file for this invocation](/docs/reference/config/#passfile) | per-key config, then `SOW_GPG_PASSFILE` |
| `--json` | Output JSON | false |
{.wide .expand}

### Force removal {#what--f-actually-downgrades}

`-f` lifts only the emptiness check. It does not override `protected`.

## protected

`protected: true` in `sow.yml` blocks Repository deletion outright, `-f` included:

```console
sow repo rm alpha -f
operation rejected: managed: operation rejected: repository "alpha" is protected
```

To remove a protected Repository, set `protected: false` in `sow.yml`, run
[`sow config check`](/docs/command/config/), and retry. Protection covers Repository deletion only;
`add`, `rm`, `build`, and `dist rm` keep working:

```console
sow dist rm el9 -r alpha -f
removed dist el9 from alpha
```

## sow repo migrate

`repo migrate` brings a Repository's database and layout up to the current schema (v13) and
resumes or abandons an unfinished layout transition. Only workspaces from early releases need it;
the [upgrade guide](/docs/start/install/#upgrade-to-090) says which. Write commands refuse an
unmigrated database (exit `6`), while compatible read-only commands can still inspect it.

1. Stop all workspace writers.
2. Back up the whole workspace, preserving hard links.
3. Migrate each configured Repository.
4. Run `build` and `check` for each Repository.
{.steps .td-steps-compact}

```bash
rsync -aH /srv/sow/ /srv/sow.backup-before-0.9.0/
sow repo migrate pigsty -C /srv/sow
sow build -r pigsty -C /srv/sow
sow check -r pigsty -C /srv/sow
```

Repeat the last three commands for each Repository. The result reports the layout and schema
before and after (`schema_from` and `schema_to` in JSON); on a Repository that is already current
it is a no-op:

```console
sow repo migrate pigsty -C /srv/sow
migrated repository pigsty: single-payload-v1 -> single-payload-v1 schema=13->13 generation=00000000000000000007 phase=done complete=true
```

Migration also applies the state and publication repairs that older layouts need. After a C2
layout migration, SOW binds the migration anchor to the newly migrated Generation, so later
`build`, `add`, `check`, `gc`, and `repo rm` commands do not report an anchor mismatch. To return
to a release that uses an older schema, restore the backup.

If a completed migration leaves stage files whose ownership SOW cannot prove, it keeps them under
`.sow/<repo>/abandoned/` and reports the path. Rerun `sow repo migrate NAME` to clear that state
and unblock local GC, and inspect the retained files before you delete them.

| Flag | Description | Default |
|---|---|---|
| `-j, --jobs N` | Parallel verification/render workers | logical CPUs |
| `--abort` | Abandon a maintenance attempt before its commit decision | false |
| `-C, --workdir DIR` | Workspace discovery start directory | current directory |
| `-r, --repo NAME` | Select the repository when `NAME` is omitted | selection rules |
| `-T, --timeout DUR` | Maximum lock wait; `0` waits indefinitely | `0` |
| `-N, --no-wait` | Fail immediately when the lock is held | false |
| `--passfile PATH` | [Password file for this invocation](/docs/reference/config/#passfile) | per-key config, then `SOW_GPG_PASSFILE` |
| `--json` | Output JSON | false |
{.wide .expand}

### Abandon a transition with --abort {#abort}

`--abort` abandons an unfinished layout plan before its commit decision; once commit intent is
recorded, only forward recovery is possible. It never undoes a completed schema migration, and
the public tree stays unchanged. Without a resumable transition it fails with exit `6`.

- For an earlier C2 transition, SOW checks the Repository identity and the journal and database
  control records that exist. Conflicting records stop the abort, and a journal-bound plan also
  needs its recorded base manifest.
- An abort can complete before the first journal or base manifest was written, as long as the
  trusted transition marker exists. SOW keeps that marker so a later `sow repo migrate NAME` can
  plan and resume the transition.
- A non-empty temporary stage is moved intact into `.sow/<repo>/abandoned/`. Retained paths and
  cleanup problems are printed to stderr and listed in JSON `warnings`; a cleanup warning does not
  prevent the abort. Inspect the reported paths before removing anything.

A fresh development-era C2 Repository cannot start a migration. If a previous abort removed the
trusted marker, restore a complete matching backup or import the original packages into a new
workspace.

## Exit codes

| Code | Trigger |
|---|---|
| `0` | Listed, created, shown, migrated, abandoned a pre-commit transition, or removed; or `repo new` reported an existing Repository |
| `1` | Runtime I/O error creating or removing the tree |
| `2` | Usage error (including `-r` on `repo ls`, `repo new`, or `repo rm`), Workspace not found, or an ambiguous Repository selection |
| `4` | Workspace lock held and `--no-wait` given or `--timeout` expired |
| `5` | Integrity or recovery error in the Workspace journal |
| `6` | Invalid or reserved name, unknown Repository, non-empty without `-f`, `protected`, `NAME` conflicting with `-r`, unmigrated database for a write, or `--abort` with nothing to abandon |
{.wide .expand}

## See also

- [sow dist](/docs/command/dist/) — the layer below
- [Managed Workspaces](/docs/feature/managed/) — the three-layer model and discovery rules
- [Transactions & Recovery](/docs/feature/transactions/) — lock scopes and the `recovering` state
- [sow.yml Reference](/docs/reference/config/) — `protected` and per-Repository signing
- [Repository Layout](/docs/reference/layout/) — the fixed directory structure
