---
title: "包池与元数据视图"
linkTitle: "包池与视图"
description: "标准仓库如何让每个包只存一份，同时为每个 Dist、每种架构提供各自的索引，以及这对对外服务、复制和 dnf reposync 意味着什么。"
categories: [Feature]
tags: [pool, dist, rpm, deb]
url: "/zh/docs/feature/views/"
weight: 400
icon: fa-solid fa-layer-group
---

<span id="不变式" data-td-print-local></span>

同一个包经常要出现在好几个地方。一个发给 el8 和 el9、同时覆盖 x86_64 与 aarch64 的 `noarch` 工具包，
在传统目录结构里要放进四个架构目录。每处复制一份，存储和上传量都成倍增长；一旦只替换了其中一份，各份副本就开始走样。

[标准仓库](/zh/docs/feature/managed/)把每个包只在 `pool/` 下存一份，以文件内容的 SHA-256 标识。Dist 和架构视图只包含元数据：索引条目全部指回包池。
把一个包加入另一个 Dist，写入的只是索引条目，而不是又一份文件；所以包池只随不同的包增长，发布时每个包也只上传一次。

```mermaid
flowchart LR
  subgraph dists["dists/ — 只有元数据"]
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

包池里已经有的包，`sow add` 会报告为 `reused`，不会再存一份：

```console
sow add /srv/incoming/epel-release-7-5.noarch.rpm -r demo -d el8
add repository=demo operation=2410550866181340919 accepted=1 failed=0 memberships=+1/-0 revision=2 generation=4 dirty=false
item input="/srv/incoming/epel-release-7-5.noarch.rpm" status=reused format=rpm coordinate="epel-release-0:7-5.noarch" sha256:d6f332ed157de1d42058ec785b392a1cc4b5836c27830af8fbf083cce29ef0ab dists=el8:accepted
```

包池属于单个仓库。另一个仓库或者某个发布目标，会各自保存一份该包。包池路径的命名规则见[仓库布局](/zh/docs/reference/layout/#package-pool)。

<span id="构建完成的-repository" data-td-print-local></span>
<span id="rpm-view-使用计算出的父级相对-href" data-td-print-local></span>
<span id="为什么-view-只含元数据" data-td-print-local></span>
<span id="中性包只被选入不会复制" data-td-print-local></span>
<span id="rpm-视图" data-td-print-local></span>

## RPM 视图 {#rpm-views}

RPM Dist 为每个配置的架构生成一个元数据目录：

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

`x86_64` 视图列出 `x86_64` 和 `noarch` 包，`aarch64` 视图列出 `aarch64` 和 `noarch` 包，两者引用的是同一份 `noarch` 文件。
包的位置相对于架构目录，所以要一路回到仓库根：

```xml
<location href="../../../pool/e/epel-release/epel-release-7-5.noarch.rpm"/>
```

YUM 客户端以架构目录作为 base URL，例如 `baseurl=https://repo.example.com/demo/dists/el9/$basearch/`。
`sow check` 会检查每个索引位置都没有跑出仓库，并且指向预期的包对象。

<span id="apt-view" data-td-print-local></span>
<span id="apt-视图" data-td-print-local></span>

## APT 视图 {#apt-views}

APT 索引使用相对于仓库根的路径：

```text
Filename: pool/libp/libpqtypes/libpqtypes0_1.5.1-9.pgdg22.04+1_arm64.deb
```

每个配置的架构在 `dists/<dist>/main/binary-<arch>/` 下有 `Packages`、`Packages.gz` 和 SHA-256 by-hash 条目。
Dist 根目录放 `Release`，配置了元数据签名时还有 `InRelease` 和 `Release.gpg`。
因此 APT 源的 `URIs` 写仓库根，suite 写 Dist 名称。

架构为 `all` 的包出现在每个适用的架构索引中，文件本身仍然只是包池里的一个对象。SOW 不为视图复制包，也不生成按架构划分的 `Release` 文件。

<span id="复制与发布" data-td-print-local></span>
<span id="交付完整仓库" data-td-print-local></span>

## 交付完整仓库 {#deliver-the-complete-repository}

共享包池只带来一条规矩：客户端必须能按磁盘上相同的相对位置访问到 `pool/` 和 `dists/`。
RPM 的位置从架构目录往上走，APT 的 `Filename` 从仓库根开始算，所以只提供或只复制 `dists/el9/x86_64/`，甚至只复制 `dists/`，
所有包都会下载失败。要对外提供仓库目录本身，这里是 `demo/`，复制时也整个复制。

在线更新使用已配置的发布目标。`sow publish` 先上传软件包和不可变元数据，再切换客户端入口，旧文件的缓存宽限期也由它处理；
见[服务与发布](/zh/docs/tutorial/serving/)。

用其他方式传输时，把完整、已稳定的 `pool/` 和 `dists/` 复制到一个新的暂存目录，核对副本，再整体切换上线。
缓存中的索引所引用的包 URL 要一直可访问，直到这些缓存过期。`sow changes 0` 会列出当前构建的每个文件，包池里的每个包只列一次，
然后是元数据，最后是客户端入口，正好可以作为核对用的清单。完整流程见[交付到隔离主机](/zh/docs/tutorial/serving/#deliver-to-an-isolated-host)。

要移除某个目标已经发布过的 Dist 或架构，必须先下线该目标；见[移除已发布视图](/zh/docs/command/publish/#removing-a-published-view)。

<span id="普通客户端与-reposync-是两份契约" data-td-print-local></span>
<span id="为-dnf-reposync-导出" data-td-print-local></span>

## 为 `dnf reposync` 导出 {#export-for-dnf-reposync}

`dnf` 和 `apt` 能顺利跟随这些相对路径，但默认的 `dnf reposync` 不行：它把下载限制在每个仓库各自的目录里，拒绝任何往上跳出该目录的位置。
这种场景用 `sow export rpm-leaf` 为某个 RPM 视图写出一份独立副本，带有自己的 `pool/`，索引使用本地路径。目标目录的父目录必须事先存在：

```bash
mkdir -p /srv/exports
sow export rpm-leaf el9 x86_64 /srv/exports/el9-x86_64 -r demo
```

```console
exported RPM leaf el9/x86_64 generation=00000000000000000005 method=copy packages=2 to /srv/exports/el9-x86_64
```

```filetree
/srv/exports/el9-x86_64/
├── .sow-export.json   # 完成标记与来源信息
├── manifest.tsv
├── pool/
│   ├── c/centos-release/centos-release-7-2.1511.el7.centos.2.10.x86_64.rpm
│   └── e/epel-release/epel-release-7-5.noarch.rpm
└── repodata/          # 位置形如 pool/e/epel-release/epel-release-7-5.noarch.rpm
```

仓库必须已有完成的构建快照（Generation），没有未完成的操作，也没有等待构建的成员变更；导出读取的始终是最近一次构建。某个 RPM Dist 的最近一次构建即使早于当前构建快照，也照样可以导出，
因为 SOW 会把没有变化的视图沿用到每个新的构建快照中。目标目录必须不存在或为空，并且位于仓库、私有状态
以及所有已配置 filesystem 目标的预期根目录（`endpoint + prefix`）之外。全部前提条件与退出码见 [`sow export`](/zh/docs/command/export/)。

> [!WARNING]
> 导出默认复制文件。`--hardlink` 要求在同一文件系统上，导出的包会与源包共用 inode，因此要保持这些文件只读。
> 导出是一份独立的交付产物：它不会创建 Dist 成员关系或保留的构建快照，不会让源包免于 `gc` 回收，也不能作为 `sow publish` 的输入。

<span id="继续阅读" data-td-print-local></span>

文中提到的全部路径见[仓库布局](/zh/docs/reference/layout/)。
