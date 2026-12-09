---
title: "Pigsty 的 infra、pgsql 与 linux 三仓设计"
linkTitle: "Pigsty 三仓设计"
date: 2026-09-02
lastmod: 2026-12-06
description: "2026 年 9 月的三仓分工、Dist 命名、OSS 到 Pro 的晋升流程，以及 repo-v2 样例的验收结果与待定事项。"
categories: [Design]
tags: [repository, dist, pool, signing, publication]
url: "/zh/blog/design/pigsty-repo-v2/"
weight: 95
icon: fa-solid fa-warehouse
---

2026 年 9 月的方案用一个 SOW 工作区维护三个标准仓库。软件包的用途和平台依赖决定它进哪个仓库，仓库内的 Dist 决定哪些版本对客户端可见。社区版（OSS）提供滚动更新的包，企业版（Pro）累积通过验证的版本和配套调试包，供用户安装或钉住指定版本。

当时用 SOW 0.4.0 搭建的样例保存在 `~/pgsty/repo-v2`。`infra` 跑通了签名、双架构客户端读取和首次 stable 晋升。`pgsql` 与 `linux` 完成了输入包整理。Pro 的生产访问方式仍有两套候选方案。

## 软件包归属 {#repositories}

| 仓库 | 收录范围 | 归包示例 |
| --- | --- | --- |
| `infra` | 可跨 Linux 发行版大版本使用的基础设施工具。主要按包格式和 CPU 架构选包。 | Prometheus、Exporter、SOW 等工具。用 Go 编写只是常见特征，能否跨发行版运行才是判断依据。 |
| `pgsql` | PostgreSQL 扩展、内核分支、配套工具及其直接依赖。按 Linux 发行版选 Dist，按 PG 大版本选相应的扩展包。 | 同一个 EL9 Dist 可以同时提供 `pg_duckdb_17` 和 `pg_duckdb_18`。像 `scws` 这样为 `zhparser` 提供功能的库也归这里。 |
| `linux` | 随 Linux 发行版构建、可独立于 PG 使用的系统软件。从旧 `apt/pgsql`、`yum/pgsql` 中分出这些包。 | 自维护 Redis、Valkey、HAProxy、Nginx 四个包族，镜像 Docker Engine 的六个上游包，暂留 EL10 的 `ansible` 兼容元包。 |
{.wide .expand}

PGDG 是 PostgreSQL 官方软件包的上游。单独的 `pgdg` 仓库出现在 8 月的重建实验中。

## 工作区与客户端目录 {#workspace}

工作区共用一份 `sow.yml`。`.sow/` 保存各仓自己的 SQLite 数据库、锁和构建记录。对外托管的单位是单个仓库的完整目录，其中 `pool/` 保存包文件，`dists/` 保存指向这些文件的索引。去重的范围是同一个仓库。[SOW 工作区与标准仓库布局](/zh/docs/reference/layout/#managed-workspace)

```text
repo-v2/
├── sow.yml                         工作区配置，样例只登记了 infra
├── .sow/                           私有状态，包括 infra.db
├── infra/
│   ├── pool/                       RPM 与 DEB 共用的包池
│   └── dists/
│       ├── rpm/                    每个架构有自己的 repodata/
│       ├── rpm-stable/
│       ├── deb/                    Release、InRelease、main/binary-<arch>/
│       └── deb-stable/
├── pgsql/                          样例中为空，预留的仓库根
├── linux/                          样例中为空，预留的仓库根
├── pgsql-tmp/                      按系统归集的 PostgreSQL 输入包
└── linux-tmp/                      按系统归集的 Linux 输入包和来源清单
```

以 `infra` 为例，APT 客户端把 URI 指向仓库根 `/infra/`，选择 suite `deb` 或 `deb-stable` 和 component `main`。DNF 客户端把 baseurl 指向 `/infra/dists/rpm/$basearch/` 或 `/infra/dists/rpm-stable/$basearch/`。工作区配置、数据库和两个暂存目录都留在托管根之外。

## Dist 命名与保留策略 {#dists}

每个 Dist 只处理一种格式。RPM 在 Dist 下生成 `x86_64`、`aarch64` 索引，DEB 生成 `amd64`、`arm64` 索引。`noarch` 和 `all` 包只入池一次，各适用架构的索引都能引用它。

| 仓库 | 普通 RPM Dist | 普通 DEB Dist | stable 配对与进度 |
| --- | --- | --- | --- |
| `infra` | `rpm` | `deb` | `rpm-stable`、`deb-stable`。四个 Dist 已构建。 |
| `pgsql` | `el8`、`el9`、`el10` | `d12`、`d13`、`u22`、`u24`、`u26` | 样例按这 8 个系统备料。按 9 月方案各配一个 `-stable`，例如 `el9-stable`。正式 Dist 清单待确认。 |
| `linux` | `el7`、`el8`、`el9`、`el10` | `d11`、`d12`、`d13`、`u20`、`u22`、`u24`、`u26` | 方案列出 11 对、共 22 个 Dist，例如 `d12` 和 `d12-stable`。样例完成了这 11 个系统的备料。 |
{.wide .expand}

`el9`、`d12`、`u24` 分别代表 Enterprise Linux 9、Debian 12、Ubuntu 24.04。历史系统的覆盖因包而异。例如 `linux-tmp/el7` 收有两个架构的 Docker 包，自维护的核心包只有 x86_64。

- **普通 Dist（OSS）** 使用 `limit: 1`。每个包名、每种原生架构各保留一个最高版本，按 RPM 或 Debian 自身的版本规则比较。样例排除了 RPM 的 `debuginfo`、`debugsource`、`llvmjit`，以及 DEB 的 `dbgsym`、`dbg`。
- **稳定 Dist（Pro 全历史方案）** 使用 `limit: 0`，允许调试包。从首次建立基线起，后续每批通过验证的版本都追加到集合中。因此 stable 可以落后于 OSS，已晋升的旧版仍可钉选。只追加是运营约定，`limit: 0` 本身只取消版本数上限。

## OSS 软件包如何晋升到 Pro {#promotion}

晋升以已验证的一批包为单位。同仓方案只给已有包增加 stable 的成员关系。若生产采用独立 Pro 仓，则把同一批包文件导入目标仓，保留 RPM 包签名，按清单核对目标摘要，再由 Pro 仓构建、签署自己的索引。

1. **先进入 OSS。** 把普通包加入对应的滚动 Dist，构建并记录该仓的构建快照（Generation）。为这一批冻结一份晋升清单，记下源仓、源 Dist、Generation、目标 Dist，以及每个包的完整版本、架构、包池路径和 SHA-256。RPM 使用包签名完成后的摘要。
2. **验证清单上的这一批包。** 按承诺支持的架构检查依赖解析、安装和升级。同一套软件一起验收，例如 Docker 的 Engine、CLI、containerd、Buildx、Compose 与 Rootless Extras 六包一起晋升。验证失败时，stable 继续提供上一次通过的版本。即使 OSS 随后滚到新版，仍按原清单选择文件。
3. **把通过验证的包加入 stable。** 在共享包池中，按清单找到已有包池文件，用 `sow add --skip` 加入相应的稳定 Dist。与本次构建配套的调试包经校验后直接加入 stable。整批成员就绪后统一 `sow build`，已接纳的普通包继续使用原文件与签名。
4. **核对并保留结果。** 用 `sow check` 校验构建结果，对照晋升前后的 stable 清单，确认旧成员仍在、新成员摘要与清单相符。验证稳定频道的索引和包下载，记录目标 Generation，并用 `sow retain add` 保留它。地域发布另行记录。

`infra` 样例中的 SOW 0.4.0 同时提供两种格式和两种架构。下面是同仓方案的成员变更步骤，在工作区根目录执行，四个文件取自已经验过摘要的晋升清单。

```bash
sow add infra/pool/s/sow/sow-0.4.0-1PGSTY.x86_64.rpm \
        infra/pool/s/sow/sow-0.4.0-1PGSTY.aarch64.rpm -r infra -d rpm-stable --skip
sow add infra/pool/s/sow/sow_0.4.0-1PGSTY_amd64.deb \
        infra/pool/s/sow/sow_0.4.0-1PGSTY_arm64.deb -r infra -d deb-stable --skip
sow build -r infra -d rpm-stable -d deb-stable
sow check -r infra
```

样例的普通索引和稳定索引对这四个包逐一给出了相同的包池路径与 SHA-256。按清单晋升的完整操作见[构建 pigsty-infra 仓库](/zh/docs/tutorial/infra-repo/#10-promote-latest-into-stable)。

## 样例验收到哪一步 {#evidence}

| 范围 | 状态 | 可复核的结果 |
| --- | --- | --- |
| `infra` 构建与首次晋升 | 已跑通 | 186 个 RPM、186 个 DEB，共 372 个包对象、744 条 Dist 成员关系。保留了滚动基线 Generation 5 和首次 stable 基线 Generation 6。首次晋升后两档成员相同，这批输入中调试包为零。 |
| `infra` 签名与客户端 | 已跑通 | RPM 配置为 `mode: always`。9 月验收记录确认 186 个 RPM 包签名通过，APT、DNF 在双架构上验证了两个频道的签名索引和包下载。样例公钥仍能验证 4 份 RPM 的 `repomd.xml.asc` 和 4 份 APT 的 `InRelease` / `Release.gpg` 签名。APT 通过已签名的索引链校验 DEB 摘要。 |
| `pgsql` 包池准备 | 已备料，待建仓 | `pgsql-tmp/` 有 3,597 个文件，含 1,474 个 RPM、1,865 个 DEB、258 个 DDEB。工作区尚未为 `pgsql` 登记 Dist 或生成索引。 |
| `linux` 包池准备 | 已备料，待建仓 | `linux-tmp/` 的 333 个文件与清单对应，含 109 个 RPM、192 个 DEB、32 个 DDEB。其中 132 个是 Docker 上游包。计划中的 22 个 Dist 尚待构建和客户端验收。 |
| 地域发布 | 仅验证了目录复制 | 9 月记录确认 `infra` 已复制到一台服务器的暂存目录并核对，线上服务根未切换。样例配置为 `targets: {}`。双地域发布和 Pro 鉴权仍待验收。 |
{.wide .expand}

在样例根目录可查 `sow.yml`、`README.md`、`infra/dists/` 和 `.sow/infra/retained/`。Linux 逐包来源与摘要保存在 `linux-tmp/MANIFEST.tsv` 和 `linux-tmp/SHA256SUMS`，取舍理由在同目录的 `MAINTENANCE-REVIEW.md`、`DOCKER-MIRROR.md`。

调试包还有一项具体的入库缺口。SOW 0.4.0 的 `sow add` 扫描目录时只收集 `.rpm` 和 `.deb` 文件，会跳过 `.ddeb`。因此，即使对两个暂存目录做递归导入，其中 290 个 DDEB 调试包仍需另行处理，并在目标 stable 索引中逐项核对。[SOW 0.4.0 的输入文件选择逻辑](https://github.com/pgsty/sow/blob/v0.4.0/internal/v2/managed/ingest_facts.go#L120)

## 仍待决定的生产事项 {#open-decisions}

### Pro 的访问权限 {#pro-access}

若订阅权益是完整历史索引与服务，可以沿用样例的共享包池，按权限提供 stable 索引。公开 `pool/` 中的文件仍可按路径下载，需要保密的包另设私有仓。

另一份提案给 Pro 独立的包池、索引和受控发布根，客户只启用 Pro 即可安装已验证的整套包。这样可以控制包文件的下载权，代价是重叠的包需要跨仓各存一份。样例的 `protected: true` 用于防止整仓误删，客户端授权由托管服务负责。

### 双地域交付 {#regional-publication}

设想由 `repo.pigsty.io`（Cloudflare R2）和 `repo.pigsty.cc`（腾讯云 COS/CDN）提供同一仓库的同一代内容。9 月讨论过用 SOW 的 R2 目标发布全球站，从文件系统暂存区分批向 COS 同步中国站。先传包和索引引用的文件，最后切换 APT 的 `InRelease`、RPM 的 `repomd.xml` 等入口。各地域单独验收，发布失败时重试同一代。生产路径、鉴权方式和 COS 发布流程仍待确定。

### 晋升门槛与支持范围 {#release-policy}

候选包的观察期、所需的安装与升级测试组合、严重缺陷的 stable 撤回规则，均待定案。`pgsql` 的最终 Dist 清单及历史系统上各包族承诺支持的架构，也需在建仓前确认。

两种 Pro 拓扑分别见 2026 年 9 月初的项目讨论《盘点 apt/pgsql 与 yum/pgsql 非 PG 包》和《重新执行 Infra 全量构建》。三仓职责亦记录于伴生仓库文档 `repo.pgsty.com/content/docs/{infra,pgsql,linux}.zh.md`。
