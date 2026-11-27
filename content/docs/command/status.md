---
title: "sow status"
linkTitle: "status"
description: "Check from recorded state whether a Repository needs a build, holds pending data, or is locked."
categories: [Command]
tags: [cli, managed, audit]
url: "/docs/command/status/"
weight: 1100
icon: fa-solid fa-gauge-high
---

`sow status` tells you whether a Repository needs a build, how much data waits in the pending area,
and whether a writer holds the lock. It reads only recorded state and never hashes package files, so
it is cheap enough to run before every build or from a monitoring loop. To verify the files
themselves, use [`sow check`](/docs/command/check/).

## Synopsis

```text
sow status [-C|--workdir DIR] [-r|--repo NAME] [-d|--dist NAME]... [--json]
```

| Flag | Meaning | Default |
|---|---|---|
| `-C, --workdir DIR` | [Workspace discovery](/docs/command/#workspace-discovery) start directory | current directory |
| `-r, --repo NAME` | Select a Repository | [selection rules](/docs/command/#repository-selection) |
| `-d, --dist NAME` | Report dirty and readiness state for these Dists only; repeatable | all Dists |
| `--json` | Output JSON | false |
{.wide .expand}

## Output

After an `add --skip`, the Repository has a change that is not built yet:

```console
sow status
repository=demo status=dirty ready_to_copy=false revision=2 generation=3 dirty_dists=el9 pending=1/23516 locked=false
```

| Field | Meaning |
|---|---|
| `status` | Repository state; see [Repository states](#repository-states) |
| `ready_to_copy` | `true` when the recorded state is deliverable; `check` still has to verify the files |
| `revision` | Desired revision, which increases with every change to Desired state |
| `generation` | Current Built Generation |
| `dirty_dists` | Dists whose Desired and Built state differ; empty when clean |
| `pending` | Count and bytes of packages waiting in the private pending area |
| `locked` | Whether a writer holds the Repository lock |
{.wide .expand}

`--json` adds `dirty_reasons`, which explains a `false` `ready_to_copy`, and the most recent
Operation. The `result` object for the same state:

```json
{
  "repository": "demo",
  "status": "dirty",
  "ready_to_copy": false,
  "desired_revision": 2,
  "built_generation": "00000000000000000003",
  "dirty_dists": ["el9"],
  "dirty_reasons": [
    "dist el9 Desired and Built membership sets differ",
    "one or more dists differ from their built projections"
  ],
  "pending": {"count": 1, "bytes": 23516},
  "recent_operation": {
    "id": "8690093128362517253",
    "kind": "add",
    "state": "done_dirty",
    "created_at": "2026-11-27T08:36:31.271314Z",
    "updated_at": "2026-11-27T08:36:31.561629Z"
  },
  "repository_locked": false
}
```

## Repository states

SOW records the package set you asked for as Desired state and the result of the last build as a
Built Generation. `status` compares the two:

| State | Meaning | Next step |
|---|---|---|
| `clean` | Desired state matches Built state | Run `check` before copying the Repository |
| `dirty` | Desired and Built state differ, commonly after `--skip` or a config change | Run `build` to apply the changes |
| `recovering` | A local Repository operation was interrupted | Run `build` to recover it |
| `error` | State, files, or recovery records need attention | Read `dirty_reasons`, then run `check` and `log` |
{.wide .expand}

## Exit behavior

`status` exits `0` for every readable state, including `dirty`, `recovering`, and `error`. Scripts
should read the reported state rather than treat those conditions as command failures.

| Code | Trigger |
|---|---|
| `0` | Repository state is readable |
| `1` | Runtime I/O failure |
| `2` | Usage error, Workspace not found, or implicit Repository selection is ambiguous |
| `5` | State database unreadable or inconsistent |
| `6` | Explicit Repository or Dist is not configured |
{.wide .expand}

## Details

### Unfinished operations

An unfinished maintenance operation makes the affected Dists dirty even when their Desired and Built
membership match; `dist ls` and `dist show` report the same condition. Read `dirty_reasons` and the
pending operation, then run the recovery command it names. SOW finds the unfinished operation by its
pending state, not by timestamp order, so a clock step cannot hide it behind an older completed
record.

### Reading older workspaces {#read-only-contract}

`status` never migrates or repairs state. It reads database schemas v6, v12, and the current v13;
unsupported or unreadable state exits `5`. Before writing to an older Workspace, back it up and run
[`sow repo migrate`](/docs/command/repo/#sow-repo-migrate) for each Repository.

## See also

- [`sow build`](/docs/command/build/) — build pending Repository changes
- [`sow check`](/docs/command/check/) — verify the files before delivery
- [`sow log`](/docs/command/log/) — inspect the Operation reported here
- [Transactions & Recovery](/docs/feature/transactions/) — state transitions and recovery
