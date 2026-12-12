---
title: "仓库布局"
linkTitle: "仓库布局"
description: "包文件、索引、私有状态和发布输出各在哪里，以及哪些需要对外服务。"
categories: [Reference]
tags: [repository, pool, dist]
url: "/zh/docs/reference/layout/"
weight: 400
icon: fa-solid fa-folder-tree
---

这一页列出 SOW 在[简易仓库](/zh/docs/start/concepts/#plain-or-managed)和标准仓库所在工作区中读写的所有路径。配置 Web 服务器、
编写备份或同步规则，或者要找诊断信息里提到的某个文件时，查这一页。对标准仓库来说，最重要的一条规则是：对外服务 `<workspace>/<repo>/`
（其中是 `pool/` 和 `dists/`），`sow.yml` 和 `.sow/` 放在 Web 服务器的文档根目录之外。

<span id="plain-模式" data-td-print-local></span>

## 简易仓库 {#plain-directory}

```filetree
/srv/offline/
  example-1.0-1.x86_64.rpm
  example_1.0-1_amd64.deb
  repodata/
    <sha256>-primary.xml.gz
    <sha256>-filelists.xml.gz
    <sha256>-other.xml.gz
    repomd.xml
  Packages
  Packages.gz
  repo_complete # 使用 --pigsty 时
```

`sow create` 把索引写在软件包旁边：目录里有 RPM 才生成 RPM 元数据，有 DEB 才生成 DEB 元数据。
索引条目使用相对路径（RPM 为文件名，DEB 为 `./<文件名>`），所以目录放在任何 URL 下都能用。
[`sow prune`](/zh/docs/command/prune/) 从同一目录中删除较旧的 RPM，并且只重写 RPM 索引。

SOW 还会在简易仓库中保留几个私有文件：

| 路径 | 用途 | 对外服务或复制时 |
|---|---|---|
| `.sow-plain-stage-*/` | `create` 运行期间的暂存目录；之后的 `create` 会清理残留 | 排除 |
| `.sow-prune-repo-complete` | `prune` 运行期间跟踪完成标记 | 排除 |
| `.sow-plain-rpm-history.json` | 当前与上一轮 RPM 元数据引用 | 复制出的目录还要执行 `create` 或 `prune` 时，一并保留 |
{.wide .expand}

历史文件不属于任何客户端索引，也不是恢复日志。

## 工作区与标准仓库 {#managed-workspace}

```filetree
<workspace>/
  sow.yml # 工作区配置
  .sow/ # 私有状态
    workspace.lock
    workspace-ops/
    repo-locks/<repo>.lock
    <repo>.db
    <repo>/
      abandoned/ # 中止迁移时保留的暂存文件
      stage/ # 活动暂存文件与 retain-remove-* 移除计划/墓碑
      recovery/ # 活动本地 GC 计划（<operation-id>/plan.json）与待清理包体
      retained/ # 构建快照保留记录
      transitions/
      pending/
  <repo>/ # 公开仓库根
    pool/
    dists/
```

| `.sow/` 下的路径 | 内容 |
|---|---|
| `workspace.lock`、`repo-locks/<repo>.lock` | 建议锁；SOW 通过这些固定路径协调进程，不要删除 |
| `workspace-ops/` | `init`、`repo new`、`repo rm` 的工作区生命周期日志 |
| `<repo>.db` | 仓库数据库：成员关系、构建、操作日志、发布状态。旁边可能有 SQLite WAL 与共享内存文件 |
| `<repo>/pending/` | 尚未构建、等待构建移入包池的新包文件 |
| `<repo>/stage/`、`recovery/`、`transitions/`、`abandoned/` | 构建、GC、`retain rm` 与布局迁移的进行中文件和恢复材料 |
| `<repo>/retained/` | 用 [`retain`](/zh/docs/command/retain/) 保留的构建快照（Generation）记录 |
{.wide .expand}

`.sow/` 与 pending 目录是私有的（`0700`）。待构建的包文件权限为 `0644`，构建把它们移入公开路径时无需改变权限。

SOW 0.10.0 使用数据库 schema v13 和配置 schema `sow/v3`（写在 `sow.yml` 或 `sow.yaml` 中），两个版本号互相独立。
数据库只有与它描述的私有文件、公开文件放在一起才有意义，所以请把工作区作为整体备份和恢复，
并在执行 [`repo migrate`](/zh/docs/command/repo/#sow-repo-migrate) 之前先备份。不要手工修改 schema 版本或可重建的缓存。

<span id="规范包池" data-td-print-local></span>

## 包池 {#package-pool}

```text
pool/<prefix>/<source>/<filename>
```

每个仓库有自己的包池，每个软件包只存一份。所有 Dist、所有架构的索引都指向这同一个文件，
所以一个被五个视图共用的 `noarch` 包仍然只有一份副本。

`source` 来自 RPM `SOURCERPM` 或 DEB `Source` 字段，规范化为源码包名；字段缺失时使用二进制包名。
前缀是首字符的小写形式；源码名以小写 `lib` 开头时，改用前四个字符（不足四个则用全名），同样转为小写。

| 源码名 | 示例路径 |
|---|---|
| `postgresql-18` | `pool/p/postgresql-18/libpq5_18.3-1_amd64.deb` |
| `example` | `pool/e/example/example-1.0-1.x86_64.rpm` |
| `libfoo` | `pool/libf/libfoo/libfoo1_1.0-1_amd64.deb` |
{.wide .expand}

包池文件不可变。从 Dist 中移除一个包不会删除它的字节，因为已构建、保留、恢复和发布记录可能仍在引用它们；
没有任何记录引用之后，[`gc`](/zh/docs/command/gc/) 才会删除。

<span id="rpm-纯元数据视图" data-td-print-local></span>

## RPM Dist {#rpm-dist}

```filetree
dists/el9/
  x86_64/repodata/
    <sha256>-primary.xml.gz
    <sha256>-filelists.xml.gz
    <sha256>-other.xml.gz
    repomd.xml
    repomd.xml.asc # 配置元数据签名时
  aarch64/repodata/
```

架构视图只包含元数据，每个包位置都指回包池：

```xml
<location href="../../../pool/e/example/example-1.0-1.x86_64.rpm"/>
```

原生架构的包只出现在对应架构的视图中，`noarch` 包出现在所有配置的视图中。旧的校验和命名元数据文件可能与当前文件并存，
由 `repomd.xml` 决定哪一组生效。需要包路径都在目录内的自包含副本时，使用 [`export rpm-leaf`](/zh/docs/command/export/)。

<span id="deb-视图" data-td-print-local></span>

## DEB Dist {#deb-dist}

```filetree
dists/trixie/
  Release
  InRelease # 配置元数据签名时
  Release.gpg # 配置元数据签名时
  main/
    binary-amd64/
      Packages
      Packages.gz
      by-hash/SHA256/<digest>
    binary-arm64/
```

`Packages` 中的条目使用相对于仓库根的路径，例如 `Filename: pool/e/example/example_1.0-1_amd64.deb`。
`Release` 列出 SHA-256 校验和，并设置 `Acquire-By-Hash: yes`。架构为 `all` 的包出现在每个适用的索引中。

<span id="发布目标" data-td-print-local></span>

## 发布路径 {#publication-paths}

两种发布 Provider 在目标前缀下收到的公开布局相同：

```filetree
<prefix>/
  pool/
  dists/
```

导出则不同：它有自己的包文件、元数据、清单和 `.sow-export.json` 完成标记，是独立的交付制品，不是另一个标准仓库。

<span id="名称与服务边界" data-td-print-local></span>

## 名称与大小写 {#names-and-case-sensitivity}

仓库、Dist 和发布目标的名称会成为路径的一部分，因此遵循配置参考中的[命名规则](/zh/docs/reference/config/#repository)；
`.sow`、`pool`、`dists`、`sow.yml` 等保留名称保证它们不会与上述路径冲突。

SOW 拒绝与已有路径仅大小写不同的新包池路径，即使字节相同也不例外。在大小写不敏感的文件系统上，仅大小写不同的源码目录也会冲突；
在大小写敏感的文件系统上它们可以共存，因此把仓库迁到大小写不敏感的卷之前，应先检查。

继续阅读[包池与元数据视图](/zh/docs/feature/views/)、[服务与发布](/zh/docs/tutorial/serving/)和[平台与集成](/zh/docs/reference/compatibility/)。

<span id="延伸阅读" data-td-print-local></span>
