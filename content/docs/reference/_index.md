---
title: "Reference"
linkTitle: "Reference"
description: "Look up sow.yml fields, package references, file paths, exit codes, JSON fields, platform support, and fixes for common errors."
categories: [Reference]
tags: [config, cli]
url: "/docs/reference/"
weight: 400
icon: fa-solid fa-book-open
---

These pages hold the exact facts that the tutorials and feature pages summarize: every
`sow.yml` field and its default, every path SOW writes, every exit code and JSON field a
script can rely on, and what to do when a command fails. Come here when you need a
precise answer rather than an explanation. For a command's flags and output, see
[Commands](/docs/command/) or run `sow help COMMAND`.

- [**Configuration** — Every `sow.yml` field with its default and validation rule, including signing keys, password files, and publication targets.](/docs/reference/config/)
- [**Package references** — How to name a stored package on the command line, and what to do when a reference is ambiguous.](/docs/reference/package-ref/)
- [**Repository layout** — Where package files, indexes, and private state live, and which directory to serve.](/docs/reference/layout/)
- [**Exit codes** — What each code means and how a script should react to it.](/docs/reference/exit-codes/)
- [**JSON output** — The `sow.cli/v1` envelope and the result fields of every command.](/docs/reference/json/)
- [**Platforms and integrations** — Supported systems, filesystems, packages, and clients, how they are tested, and the known gaps.](/docs/reference/compatibility/)
- [**Troubleshooting** — Match an error, status, or client failure to its cause and fix.](/docs/reference/troubleshooting/)
{.cards}

<span id="conventions" data-td-print-local></span>

## Example conventions

Command blocks omit the shell prompt so you can copy them. In syntax descriptions,
uppercase words such as `NAME` and `DIR` are placeholders, square brackets mark optional
arguments, `...` marks a repeatable argument, and `|` separates alternatives.

Paths, IDs, hashes, timestamps, and counts in sample output depend on the workspace.
Treat operation and Generation IDs as strings; see [JSON output](/docs/reference/json/#identities).
