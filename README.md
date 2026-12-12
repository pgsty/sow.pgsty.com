# SOW Docs

This repository contains the bilingual docs for **SOW 0.10.0**. Public packages,
archives, and installation examples use the published 0.10.0 release.
SOW is the self-contained APT / YUM package repository manager by [Pigsty](https://pigsty.io). This site uses
[Hugo](https://gohugo.io/) and the [OINK](https://github.com/pgsty/oink) docs
theme, with English at `/` and Simplified Chinese at `/zh/`.

- Site: <https://sow.pgsty.com>
- Project: <https://github.com/pgsty/sow>

## Layout

```
content/
  _index.md            # landing page metadata
  docs/                # docs, one .md (en) + one .zh.md (zh) per page
    start/             # Get Started
    tutorial/          # task-oriented walkthroughs
    feature/           # explanation: how SOW works
    command/           # complete command reference
    reference/         # sow.yml, layouts, exit codes, compatibility
  blog/design/         # dated architecture decisions and rationale
  release/             # release notes and announcements
data/home/{en,zh}.yaml # OINK landing-page structure and bilingual copy
data/download/sow.yaml            # install channels, assets, and release switch
data/landing/download/{en,zh}.yaml # bilingual download-page composition
layouts/_partials/                # narrow SOW-specific theme extensions
assets/css/project.css            # site-specific styles
```

OINK owns the common docs/blog shell, navigation, search, content blocks, and core
shortcodes. Keep site-level layouts limited to SOW-specific behavior; do not copy common
OINK or Docsy templates into this repository.

## Theme dependency

OINK 1.9.1 is imported as a Hugo Module in `hugo.yaml` and pinned in `go.mod`. The homepage is
composed by OINK from bilingual data. Docs and blog pages also render through the theme;
the site keeps only product-specific data and templates.

The intentional site-level template surface is:

- `data/home/{en,zh}.yaml` for the OINK landing page;
- `data/footer/{en,zh}.yaml` for the shared footer;
- `data/download/sow.yaml` and `data/landing/download/{en,zh}.yaml` for release
  assets and installation choices;
- `layouts/_partials/sow/content-section.html` and
  `layouts/_partials/page-meta-lastmod.html` for landing content and edit history;
- `layouts/_partials/hooks/head-end.html` to open the left navigation when a reader enters a docs page;
- `layouts/robots.txt` for the deployment-specific crawler policy.

All docs/blog base templates, navigation, table of contents, search, Markdown/LLMS and
print outputs, and content shortcodes resolve from OINK.

For local theme development, connect the sibling OINK checkout with the debug
shortcut. It sets an inline module replacement for that command and lets Hugo
select an available preview port without creating or changing a Go workspace:

```bash
make d
```

## Local development

Use Hugo 0.170 or newer, Go 1.27.5, and Git for the local checks. OINK 1.9.1 ships plain CSS and builds with the standard Hugo binary.

Start the local server with:

```bash
make s
```

Hugo prints the local site address on startup. On its default port, open
[the English homepage](http://localhost:1313/) or [the Chinese homepage](http://localhost:1313/zh/).
The Docs links on those pages open `/docs/` and `/zh/docs/`.

Build the static site with:

```bash
make b
```

Run the module verification and production build with:

```bash
make c
```

The GitHub Pages workflow requests Go 1.27.5 and the latest Hugo release, then runs `make check`.

The corresponding long targets are `debug`, `serve`, `build`, and `check`;
`make dev` uses the sibling OINK checkout while `make serve` retains the pinned-theme preview. Do not run `go mod tidy`: OINK is a Hugo
Module rather than an imported Go package, so `tidy` would remove the required theme pin.

The build is Hugo-only: OINK ships its styles, scripts, fonts, search, and content
runtimes with the theme, so this repository has no Node.js or CDN build dependency.

## Cloudflare Pages

For a Cloudflare Pages deployment, pin the Hugo version in both Production and Preview. `HUGO_VERSION=0.170.1` matches the locally tested build. Use `hugo` as the build command and `public` as the output directory. See the [Cloudflare Hugo guide](https://developers.cloudflare.com/pages/framework-guides/deploy-a-hugo-site/).

## Writing guide

The docs have two readers: an engineer deciding whether SOW fits their problem and learning
to run it, and a coding agent that will run the steps. Both need the same things: a reason
to read the page, the normal path first, commands that work as written, and a way to check
the result. A page that is accurate but never says why it exists fails both of them.

### Shape every page around the reader's problem

- **Open with the problem.** The first paragraph says what the page is for and what goes
  wrong without it, in the reader's terms. Then say how SOW handles it. Then show how to use it.
- **Lead with the common path.** The body covers what most readers need. Rare failure modes,
  legacy behavior, and corner cases go to a closing *Details* section, the command page, or
  the reference. A reader should reach a working result before meeting an edge case.
- **Explain choices.** Where the reader must choose (simple or standard repository, `fill` or `always`,
  copy or hard link), say what each option costs and when to pick it.
- **End procedures with a check:** the command to run and what success looks like.
- **Describe the current release.** Version history lives in release notes and the upgrade
  section. Keep "since 0.x" and "0.7.1 plans now resume" notes out of the body.

### Write like an engineer explaining to a colleague

- Connect ideas with *because*, *so*, and *but*. A paragraph should carry one argument,
  not a pile of unrelated facts.
- Keep sentences short where that helps, but do not chop every clause into its own
  sentence. Clarity matters more than a word count.
- State each limit once, next to the step it affects, and only if a reader is likely to hit
  it. Do not stack caveats or pre-empt every possible misreading.
- Do not narrate the page ("This page describes…"), restate the title, or end with a summary
  of what was just said.

### One fact, one home

| Kind of fact | Home |
|---|---|
| Why and how a mechanism works | Feature pages |
| End-to-end procedures | Tutorials |
| Flags, output, exit status | Command pages |
| `sow.yml` fields and defaults | Configuration reference |
| Paths and file names | Layout reference |

Other pages summarize in a sentence and link to the home instead of copying the paragraph.

### Make pages safe for agents

- Commands must run as written after placeholder substitution. Use uppercase placeholders
  (`REPO`, `TARGET`) and say once what each one means.
- State preconditions (paths, tools, permissions) before the steps and the expected output
  or exit status after them.
- Keep terms, headings, and anchors stable. Never drop an existing anchor: when a heading
  changes, keep the old ID with `<span id="old-id" data-td-print-local></span>` above it.
- Verify commands, defaults, and output against SOW source and `sow help` of the documented
  version. Use real output from that binary in transcripts.

### Terms

SOW builds two kinds of repository. Use these names, not "Plain" and "Managed" (those survive
only in CLI error prefixes such as `managed:`, which stay verbatim in transcripts):

| Concept | English | Chinese |
|---|---|---|
| A package directory that `sow create` indexes in place; no config, no database | simple repository | 简易仓库 |
| A repository SOW maintains in a workspace: pool, Dists, builds, signing, publication | standard repository | 标准仓库 |
| The directory with `sow.yml` and `.sow/` that holds standard repositories | workspace | 工作区 |
| A named package set of one format | Dist | Dist |
| One completed build | Generation | 构建快照（Generation） |
| Selected vs. built package sets | desired state, built state | 期望状态、构建状态 |
| Other terms | package pool, architecture view, publication target | 包池、架构视图、发布目标 |
{.wide .expand}

In English prose these are lowercase ("a standard repository"); only Dist and Generation are
capitalized. "Flat" is only the APT format term (a flat APT repository, `deb URL ./`). Keep
command and field names unchanged, and keep local builds, HTTP serving, and target
publication distinct.

### Chinese pages

Write Chinese for Chinese readers. Keep the English page's structure, facts, examples, and
anchors, but not its sentence shapes. Avoid translationese such as stacked passives,
"进行……操作", and "对……进行……". Use sentence case in English headings.

## Content maintenance

- Update English `.md` and Chinese `.zh.md` pages together. Set explicit `url:` values, with `/zh/` for Chinese.
- Preserve existing heading anchors when renaming sections. Keep historical release facts tied to their tags.
- Verify commands, defaults, configuration, and examples against SOW source and `sow help`.
  Use actual output from the matching binary for command transcripts.
- Set `params.version` to the documented version and update the homepage and bilingual release notes.
  `data/download/sow.yaml` has its own explicit `version`: keep it at the latest public release while the new release is a draft.
  After publication, advance that download version, update the bilingual download notes and installation examples,
  and copy the matching `SHA256SUMS` to `assets/release/sow-checksums.txt`. Check every filename and digest before
  setting `published: true`; a download version without public assets must use `published: false`.
  Keep a versioned checksum copy for each release note, such as `assets/release/sow-v0.10.0-checksums.txt`.
  Historical release pages must use their own checksum copy when the current download version advances.
  Remove the draft notices when the release becomes public. The Pigsty repository is a separate rolling channel.
- Keep whitespace around strong-emphasis delimiters next to Chinese prose.
  Run `make check` to check Markdown, modules, the production build, and internal links.

## License

Unless otherwise noted, the docs and original site content in this repository
are licensed under the [Creative Commons Attribution 4.0 International License][cc-by-4].
See [LICENSE](LICENSE) for the complete legal code. Third-party software and assets retain
their respective licenses; OINK itself is licensed under Apache License 2.0.

[cc-by-4]: https://creativecommons.org/licenses/by/4.0/

### Custom anchors in Print

Page-local HTML anchors declare `data-td-print-local`. OINK 1.9.1 preserves their ordinary HTML and single-page Print IDs, and namespaces them when chapters are aggregated for Print. Keep this marker on legacy heading aliases and package-profile headings so chapters do not share IDs. Use `make dev` with the sibling `../oink` checkout for local theme development; production builds use the published module pin.
