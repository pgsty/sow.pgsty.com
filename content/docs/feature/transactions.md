---
title: "Transactions & Recovery"
linkTitle: "Transactions & Recovery"
description: "Find out what state a repository is in after an interruption, finish the update with one command, and see why clients never read a half-written repository."
categories: [Feature]
tags: [transaction, generation, audit]
url: "/docs/feature/transactions/"
weight: 700
icon: fa-solid fa-shield-halved
---

A repository update rewrites many files: package files, per-architecture indexes, signatures,
and the pointer files (`repomd.xml`, `InRelease`) that clients read first. If an update stops
halfway, through Ctrl-C, a crash, or a full disk, or if two writers run at once, a copy-and-index
script can leave indexes that name packages that are not there, and nobody knows what state the
repository is in. In a [standard repository](/docs/start/concepts/#plain-or-managed), SOW
records each change in a journal before applying it, installs files in an order that clients
cannot observe half-done, and lets one writer at a time change the repository. After an
interruption, recovery is usually a single command.

<span id="crash-recovery" data-td-print-local></span>

## Recover an interrupted operation {#recover-an-interrupted-operation}

Start with the recorded state:

```bash
sow status -r demo
sow log -r demo
```

| `status` | Meaning | Next step |
|---|---|---|
| `clean` | The built state matches the desired state; nothing is pending | Run `sow check` before delivery |
| `dirty` | Committed membership or configuration changes wait for a build | Run `sow build` |
| `recovering` | An operation stopped before it finished | Run the recovery command for that operation, listed below |
| `error` | Recorded state or files need attention | Read the diagnostic, then inspect `sow check` and `sow log` |
{.wide .expand}

| Interrupted operation | Recovery command |
|---|---|
| `add`, `rm`, `dist new`, `dist rm`, or `build` | `sow build -r demo` |
| `init`, `repo new`, or `repo rm` | Rerun the same lifecycle command |
| Publication | `sow publish TARGET` |
| Local or target garbage collection | `sow gc -r demo` or `sow gc TARGET`; an interrupted R2 conditional delete resumes with `sow gc TARGET --delete` |
| Retained Generation removal | `sow retain rm GENERATION -r demo` |
| `sow create` or `sow prune` on a simple repository | Rerun it with the original options |
{.wide .expand}

Repository writers such as `add`, `rm`, `build`, and `gc` first settle whatever the journal
left pending, so the recovery command is usually what you would run next anyway. An operation
stopped while it was only `planned` is rolled back; once its inputs are staged, recovery
completes it. Local or target `gc` and `retain rm` keep their frozen plan, so rerunning them
finishes the cleanup. Afterwards `sow log` shows which way it went. Here an `add` was killed
right after it was planned:

```console
sow status -r demo
repository=demo status=recovering ready_to_copy=false revision=3 generation=5 dirty_dists= pending=0/0 locked=false

sow build -r demo
build repository=demo dists=el9 already current (noop) revision=3 generation=00000000000000000005 dirty=false

sow log -r demo
repository=demo operations=7
ID	KIND	STATE	CREATED	UPDATED
7292569097943274424	build	done	2026-11-27T08:38:25Z	2026-11-27T08:38:25Z
5457885375845821029	add	rolled_back	2026-11-27T08:38:20Z	2026-11-27T08:38:25Z
...
```

A `rolled_back` or `failed` operation committed nothing, so run it again. `done` or
`done_dirty` means it took effect; for `done_dirty`, run `sow build`.

First correct whatever stopped the command, such as a bad input, a configuration error, or a
full disk, and keep the workspace configuration, database, and `.sow/` state together. If
recovery has to sign metadata, it needs the key's password again, because SOW never stores
passwords in its journals: pass `--passfile PATH`, rely on the key's configured `passfile`, or
set `SOW_GPG_PASSFILE` (see [Password files](/docs/reference/config/#passfile)). For a pending
`init`, `repo new`, or `repo rm`, supply the password through the command line or the
environment and leave `sow.yml` as it is, because recovery compares it with the journal.

After a local recovery, run `sow check -r demo`. See [Troubleshooting](/docs/reference/troubleshooting/#a-command-was-interrupted)
for common causes and [`publish`](/docs/command/publish/#abort-and-recovery) for publication recovery.

<span id="the-invariant" data-td-print-local></span>
<span id="the-commit-order" data-td-print-local></span>

## Build order: packages first, pointers last {#local-build-order}

Clients read a repository from the top down: a pointer file names the metadata files, and the
metadata names the package files and their checksums. SOW stages and validates the new tree on
the same filesystem, then installs it from the bottom up:

```text
package bytes → metadata → client pointers → obsolete metadata cleanup
```

1. Put package bytes in the canonical `pool/` path.
2. Install checksum-named RPM metadata and APT direct and by-hash indexes.
3. Install RPM `repomd.xml` and its configured signature, or APT `Release`, `InRelease`, and
   `Release.gpg` as applicable.
4. Remove obsolete metadata after the replacement is durable.
{.steps .td-steps-compact}

Until step 3, clients read the old pointer, which names old metadata and old packages that are
all still present. After step 3, the new pointer names files that are already in place. So a
client never follows a pointer to a file that does not exist yet, wherever the build stops.
The build also keeps the previous build's immutable RPM metadata and APT by-hash files, so a
client that fetched the old pointer just before the switch can finish reading. Keeping older
builds is a separate, explicit feature; see [`retain`](/docs/command/retain/).

A dirty repository keeps serving its last built Generation, the most recent completed build.
When an operation touches several Dists (package sets such as `el9`), each Dist's view can
switch at a different moment. This order protects the local tree. Remote HTTP
requests and caches have their own lifetimes, so use `sow publish` to update a live target;
`sow changes` only lists the local file changes.

<span id="two-durable-journals" data-td-print-local></span>
<span id="the-operation-lifecycle" data-td-print-local></span>

## What SOW records {#what-sow-records}

| Record | Location | Purpose |
|---|---|---|
| Workspace lifecycle journal | `.sow/workspace-ops/active.json` | Coordinates configuration with repository creation or removal |
| Repository operation journal | `.sow/<repo>.db` | Records local membership changes, builds, and maintenance |
| Publication state | `.sow/<repo>.db` | Records target bindings, frozen publication plans, and progress |
{.wide .expand}

Each repository operation writes its intended scope to the journal before touching anything,
then records its progress as it moves through `planned → staged → applied → built → done`.
That record is what lets recovery decide between rolling back and finishing, and it is what
`sow log` shows. Read one operation's transitions and timestamps with
`sow log OPERATION -r demo`.

<span id="the-lock-model" data-td-print-local></span>

## Locks and waiting {#locks-and-waiting}

Two writers on one repository would interleave their files, so SOW lets only one writer at a
time change a repository; a second writer waits for the lock. The wait is unbounded by
default, which scripts usually want to limit:

| Option | Behavior |
|---|---|
| `-T 30s` | Wait up to 30 seconds for a write lock |
| `-T 0` | Wait until the lock is available; default |
| `-N` | Try once; exit immediately if another writer holds the lock |
{.wide .expand}

A failed lock attempt exits `4`. Combining `-N` with a nonzero `-T` exits `2`. Only write
commands accept these options. Read commands that need a consistent snapshot take a shared lock
and wait for the writer; `status` instead reports `locked=true` without waiting. See
[Exit codes](/docs/reference/exit-codes/) for scripted responses to interruption, lock
contention, and integrity errors.

## Details {#details}

### Operation states {#operation-states}

```text
planned → staged → applied → built → done
                       └────────────→ done_dirty
```

| State | Meaning |
|---|---|
| `planned` | SOW recorded the operation and its intended scope |
| `staged` | SOW prepared the inputs for the next stage |
| `applied` | SOW committed the desired state; the previous Generation can still be the public one |
| `built` | SOW installed the generated public tree |
| `done` | The operation is complete |
| `done_dirty` | SOW committed the desired state and left a build pending |
{.wide .expand}

Other outcomes are `rolled_back` and `failed`, and an operation that recovery is finishing shows
`recovering`; [Operation lifecycle](/docs/command/log/#operation-lifecycle) defines each one.
`--skip` normally ends at `done_dirty`. A recognized signing-policy change, a configuration
change before a build plan freezes, or a supported contract upgrade can also leave a committed
operation dirty; the log records the reason. Correct the configuration if needed, then run
`build` again. SOW finds the active operation by its pending state, not its timestamp, so a
clock adjustment cannot hide an unfinished operation behind an older completed one.

### Errors after a committed change {#errors-after-a-committed-change}

Database commit and later maintenance are separate steps, so a checkpoint or cleanup error can
occur after package membership or a build has committed. SOW keeps the committed result in the
command output and does not report those items as rolled back. Read the result and
`sow status`, inspect the operation with `sow log`, and resume the command named in the
diagnostic. Keep the original input files until you have confirmed the result.

### Workspace lifecycle recovery {#workspace-lifecycle-recovery}

Recovery of `init`, `repo new`, or `repo rm` compares the current `sow.yml` digest with the old
and new configurations recorded in the journal. Which one matches decides whether SOW rolls the
change back or finishes it. A digest that matches neither is an integrity error.

### Lock files {#lock-files}

Workspace lifecycle commands use `.sow/workspace.lock`, and repository writes use
`.sow/repo-locks/<repo>.lock`. A command that needs both acquires the workspace lock first.
`sow create` and `sow prune` lock the simple repository's directory and release the parent
directory's lock as soon as that lock is held, so simple repositories in sibling directories
do not block each other.

<span id="fail-closed-path-safety" data-td-print-local></span>

### Filesystem requirements {#filesystem-requirements}

The ordering above relies on advisory locks, `fsync`, and atomic rename, so use a local POSIX
filesystem that provides them; on macOS, use APFS. Do not place a workspace on a network
filesystem. Keep public files and private staging on the same filesystem. SOW rejects
symlinked control paths, unexpected file types, and path escapes, and checks file identity
before it replaces or removes a controlled object.

<span id="next" data-td-print-local></span>
