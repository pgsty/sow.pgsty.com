---
title: "平台与集成"
linkTitle: "平台"
description: "SOW 能在哪些系统上运行，支持哪些软件包与客户端，如何测试，以及哪些情况不支持。"
categories: [Reference]
tags: [rpm, deb, yum, apt, object-storage]
url: "/zh/docs/reference/compatibility/"
aliases:
  - "/docs/design/compatibility/"
weight: 700
icon: fa-solid fa-circle-check
---

部署 SOW 或让新客户端接入之前，先查这一页。前面几节列出受支持的范围：主机平台、工作区文件系统、输入软件包、客户端格式和发布 Provider。
[如何测试](#automated-coverage)列出支撑这些结论的自动化检查，[不支持的情况](#not-supported)列出缺口及替代做法。

<span id="release-目标" data-td-print-local></span>
<span id="平台" data-td-print-local></span>

## 平台 {#platforms}

| 操作系统 | `amd64` | `arm64` | 发布格式 |
|---|---:|---:|---|
| Linux | 是 | 是 | 归档、RPM、DEB |
| macOS | 是 | 是 | 归档 |
{.matrix}

发布二进制以 `CGO_ENABLED=0` 构建，不需要语言运行时。归档包含 `sow` 可执行文件与 Apache-2.0 `LICENSE`；
Linux 软件包安装 `/usr/bin/sow` 与许可证。从源码构建需要 Go 1.27.5 或更新版本。`sow version` 输出二进制的版本、平台和 Go 工具链。

<span id="工作区文件系统" data-td-print-local></span>

## 工作区文件系统 {#workspace-filesystem}

工作区需要本地 POSIX 文件系统，支持建议锁、`fsync` 以及同一文件系统内的原子重命名，因为每次构建和恢复都依赖这些能力。
macOS 上请使用 APFS：所需的原子目录交换不可用时，SOW 拒绝构建。公开目录树与私有暂存区放在同一文件系统上。

只对外服务 `<workspace>/<repo>/`。这棵 `pool/` 加 `dists/` 的目录树本身是完整的，可以直接复制到其他存储，不需要附带私有数据库或日志。

SOW 拒绝仅大小写不同的包池路径；在大小写不敏感的文件系统上，还会拒绝仅大小写不同的源码目录。
因此在大小写敏感卷上构建的仓库，可能包含大小写不敏感的目标位置无法容纳的源码目录；filesystem 发布会在开始前检查这一点。
详见[仓库布局](/zh/docs/reference/layout/#names-and-case-sensitivity)。

<span id="rpm-signatures" data-td-print-local></span>

## 输入软件包 {#package-inputs}

**RPM。** SOW 在所有读取软件包的地方都支持 RPM 格式 v4 和 v6，包括双签与多签的包：简易仓库的 `create`、`prune`，以及标准仓库的 `add`、`build`、`check`。
对 v6 而言，这包括 lead 主版本 3 至 6、不带 `PAYLOADSHA256ALGO` 的 `PAYLOADSHA256`，以及 `RPMSIGTAG_OPENPGP`（tag `278`）中原生的
OpenPGP v4、v6 签名数组。SOW 还会验证 `RPMSIGTAG_DSA`（tag `267`）与旧版 PGP 标签中的 RSA、DSA、ECDSA 和 EdDSA（Ed25519）签名；
存在 tag `278` 时以它为准。取值完全相同的重复主头标签（例如部分 EL10 包中重复的 `SOURCERPM`）可以接受；
取值冲突的主头标签和重复的签名头标签会被拒绝。

**DEB。** SOW 读取 `control.tar` 未压缩或以 gzip、bzip2、xz、zstd 压缩的二进制包，并把 `control` 文件中遗留的 Latin-1 字节（`>= 0x80`）规范化为 UTF-8。

**架构。** 标准仓库的 Dist 接受 `x86_64`、`aarch64` 与架构无关包：RPM 为 `x86_64`、`aarch64`、`noarch`，DEB 为 `amd64`、`arm64`、`all`。
`sow create` 则会为简易仓库中的任何架构生成索引。

元数据签名支持 RSA、EdDSA（Ed25519、Ed448）、ECDSA 与 DSA 密钥，详见[签名模型](/zh/docs/feature/signing/)。

<span id="仓库客户端契约" data-td-print-local></span>

## 仓库格式与客户端 {#repository-formats-and-clients}

| 仓库 | 客户端入口 | 包位置 |
|---|---|---|
| 简易仓库，RPM | `repodata/repomd.xml` | 与 `repodata/` 同级 |
| 简易仓库，DEB | `Packages` 或 `Packages.gz` | 与索引同级，即 flat 格式的 APT 仓库（`deb URL ./`，没有 `dists/` 层级） |
| 标准仓库，RPM | `dists/<dist>/<arch>/repodata/repomd.xml` | 通过相对路径回到根 `pool/` |
| 标准仓库，DEB | `dists/<dist>/Release`，签名后为 `InRelease` | 相对于仓库根的 `pool/` 路径 |
{.wide .expand}

标准仓库的 APT 索引使用 component `main` 与 SHA-256 by-hash 文件。元数据签名为 RPM 增加 `repomd.xml.asc`，为 APT 增加 `InRelease` 和 `Release.gpg`。
RPM 元数据是 gzip 压缩的 `primary`、`filelists`、`other` XML，DNF 和 YUM 都能直接读取。

<span id="发布时间" data-td-print-local></span>

### 发布时间 {#publication-times}

在标准仓库中，每个构建元数据的操作都会记录一个发布时间，APT `Release` 日期、RPM `repomd.xml` 的 data timestamp 和元数据签名都使用这个时间。
恢复时复用已记录的时间，没有实际变更的操作不会改动它；没有记录发布时间的旧日志保持原来的时间戳行为。
RPM `revision` 仍是构建快照（Generation）编号。`sow repo migrate` 例外，它有自己的时间戳规则，见下文。

<span id="迁移已有-plain-yum-仓库" data-td-print-local></span>

### 已有 EL7 缓存 {#existing-el7-caches}

EL7 YUM 会把元数据的 data timestamp 与已缓存的副本比较，所以时间戳倒退的仓库在已有客户端看来可能是过期的。
对简易仓库，`create --metadata-timestamp SECONDS` 和 `prune --metadata-timestamp SECONDS` 可以沿用已有的发布时间并向前推进，默认值为 `0`。

导出的 RPM 仓库，以及 `sow repo migrate` 生成的 RPM 元数据，使用时间戳 `0`，且没有覆盖选项；标准仓库之后的构建使用各自记录的发布时间。
如果客户端已经在当前仓库 ID 下缓存了正数时间戳，就给这些输出换一个新的仓库 ID，或清理该 ID 的元数据缓存；只改 base URL 不够。
需要保留旧 ID 和缓存时，继续以简易仓库提供服务，并按[迁移已有 YUM 仓库](/zh/docs/tutorial/yum-migration/)中的时间戳流程操作。

## 发布 Provider {#publication-providers}

| Provider | 发布 | 目标端 GC |
|---|---|---|
| `filesystem` | 写入已有的规范 `file://` endpoint 之下 | 缓存宽限期过后条件删除，再验证公开入口已取不到这些文件 |
| `r2` | 通过 S3 兼容的存储操作写入 | 默认只报告候选；`gc TARGET --delete` 复核合格对象、删除并验证已不可访问 |
{.wide .expand}

两种 Provider 都在配置的前缀下发布完整仓库。存储前面的 HTTP 服务、DNS、凭据、访问策略和缓存需要你自己配置：
`public_endpoint` 只告诉 SOW 去哪里验证已发布的内容，不会创建服务。R2 的公开 endpoint 必须使用 HTTP(S)，filesystem 目标还接受 `file://`。
字段规则见[发布目标](/zh/docs/reference/config/#publication-targets)。

<span id="自动化集成矩阵" data-td-print-local></span>
<span id="部署门禁" data-td-print-local></span>

## 如何测试 {#automated-coverage}

下表列出 v0.10.0 的自动化检查。可核对该版本的 [CI 结果](https://github.com/pgsty/sow/actions/runs/48960776485)、[集成测试结果](https://github.com/pgsty/sow/actions/runs/48960776494)和[发行构建结果](https://github.com/pgsty/sow/actions/runs/48960778881)。

| 检查 | 环境 | 验证内容 |
|---|---|---|
| 核心契约测试 | Linux 与 macOS | 仓库引擎、恢复、签名以及打过补丁的 RPM 解析器的单元与契约测试集 |
| CLI 干净环境流程 | Linux | 交付的二进制：同时含 RPM 与 DEB 的简易仓库、工作区初始化、RPM 与 DEB Dist、查询、构建与检查 |
| 简易仓库的 APT 客户端 | Ubuntu 22.04 | `apt` 对显式信任、未签名的 flat 格式 APT 仓库完成索引更新、包发现、下载与安装 |
| 已签名标准仓库的客户端 | Ubuntu 22.04、AlmaLinux 9 | APT 与 DNF 验证仓库元数据签名并安装一个包 |
| 使用口令文件的 RPM 签名 | AlmaLinux 8、9、10 | 原生 `rpm-sign` 与 GnuPG 使用受口令保护的密钥签名，口令来自口令文件 |
| 分离签名切换 | AlmaLinux 8、9、10 | `repomd.xml` 及其分离签名被替换期间，真实 DNF 客户端的行为 |
| S3 兼容发布 | 固定版本的 PGSTY Silo 容器 | 对象传输、目标端 GC 删除、重新发布相同字节，以及随后的空操作发布 |
| 发布打包 | Linux | 四个归档、两个 RPM、两个 DEB、校验和、安装路径与许可证文件 |
{.wide .expand}

S3 兼容检查并不针对 Cloudflare R2 本身运行。请在实际部署使用的 R2 端点上，另行验证条件式分段上传的完成操作。

切换生产客户端之前，运行 `sow check`，发布到目标位置，再用真实的客户端配置刷新索引并安装一个包。客户端配置见[服务与发布](/zh/docs/tutorial/serving/)。

## 不支持的情况 {#not-supported}

| 不支持 | 替代做法 |
|---|---|
| Windows 主机 | 在 Linux 或 macOS 上运行 SOW |
| 工作区位于 NFS 或其他网络文件系统 | 工作区放在本地 POSIX 文件系统上，再把公开目录树复制或发布到别处 |
| macOS 工作区所在卷不支持原子目录交换 | 使用 APFS |
| 标准仓库中其他 CPU 架构的包，例如 `i686`（`add` 会拒绝） | 用 `sow create` 把这样的目录做成简易仓库 |
| 使用 `control.tar.lzma` 的 DEB 包 | 用 gzip、bzip2、xz、zstd 或不压缩的控制归档重新打包 |
| SQLite（`primary_db`）、zchunk、modulemd 与源码包 RPM 索引 | 见 [RPM 的 XML 与 SQLite 元数据](#xml-and-sqlite-rpm-metadata) |
| 对标准仓库的 RPM 视图使用默认的 `dnf reposync` | 见 [`dnf reposync`](#dnf-reposync) |
{.wide .expand}

### RPM 的 XML 与 SQLite 元数据 {#xml-and-sqlite-rpm-metadata}

SOW 只生成 gzip 压缩的 XML，不生成 SQLite 格式的 `primary_db`、`filelists_db`、`other_db`。这不影响 YUM：
没有可用的 SQLite 索引时，上游 [YUM 元数据加载实现](https://github.com/rpm-software-management/yum/blob/master/yum/yumRepo.py)会读取 XML 并自行生成本地缓存。
只接受 `primary_db` 的工具需要增加 XML 输入支持或单独转换。由于 XML 使用 gzip 压缩，与其他仓库比较时，zstd 支持是另一个问题。

SOW 也不生成 zchunk、modulemd 或源码包索引。客户端需要模块 profile 或 `dnf module install` 时，应保留能提供模块元数据的工具。
要把模块化构建中的包当作普通 RPM 安装，请配置客户端的 `module_hotfixes` 策略，详见[迁移已有 YUM 仓库](/zh/docs/tutorial/yum-migration/)。

### `dnf reposync` {#dnf-reposync}

默认情况下 `dnf reposync` 按其[安全写入路径规则](https://dnf-plugins-core.readthedocs.io/en/latest/reposync.html)把下载限制在单个仓库目录内，
因此会拒绝标准仓库 RPM 视图中指向父目录的包路径。这种工作流请用 [`sow export rpm-leaf`](/zh/docs/command/export/) 生成自包含目录。
