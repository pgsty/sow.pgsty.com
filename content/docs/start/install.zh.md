---
title: "安装"
linkTitle: "安装"
description: "通过 Pigsty 软件源、发布安装包、归档或源码安装 SOW，并升级已有工作区。"
categories: [Start]
tags: [install, rpm, deb]
url: "/zh/docs/start/install/"
weight: 100
icon: fa-solid fa-download
---

SOW 只是一个可执行文件。它不需要守护进程、数据库服务或语言运行时，软件包解析和元数据生成也都由它自己完成，所以同样不需要安装 `createrepo_c` 或 `dpkg`。
选择一种安装渠道：

| 渠道 | 平台 | 适用场景 |
|---|---|---|
| [Pigsty 软件源](#from-the-pigsty-repository) | Linux，`amd64` / `arm64` | 希望用 `apt` 或 `dnf` 安装和更新 SOW |
| [RPM 或 DEB 安装包](#install-a-linux-package) | Linux，`amd64` / `arm64` | 需要固定版本，或在离线主机上安装 |
| [归档](#install-an-archive) | Linux 与 macOS，`amd64` / `arm64` | 在 macOS 上使用，或不想安装系统软件包 |
| [源码](#build-from-source) | Linux 或 macOS（`amd64` 或 `arm64`） | 自行构建二进制 |
{.wide .expand}

SOW 0.10.0 的安装包、归档和 `SHA256SUMS` 见[下载页](/zh/download/)。

## 从 Pigsty 软件源安装 {#from-the-pigsty-repository}

SOW 收录在 Pigsty infra 软件源中。这是滚动渠道，安装版本取决于所配置的软件源。需要固定版本时，请下载对应版本的发布制品。

```bash
# Debian / Ubuntu
sudo tee /etc/apt/sources.list.d/pigsty-infra.list > /dev/null <<'EOF'
deb [trusted=yes] https://repo.pigsty.io/apt/infra generic main
EOF
sudo apt update && sudo apt install -y sow
```

```bash
# RHEL / Rocky / Alma 及兼容发行版
sudo tee /etc/yum.repos.d/pigsty-infra.repo > /dev/null <<'EOF'
[pigsty-infra]
name=Pigsty Infra for $basearch
baseurl=https://repo.pigsty.io/yum/infra/$basearch
enabled=1
gpgcheck=0
module_hotfixes=1
EOF
sudo dnf makecache && sudo dnf install -y sow
```

上面的示例对 Pigsty 软件源跳过了签名检查（`trusted=yes`、`gpgcheck=0`）。中国大陆用户可把 `repo.pigsty.io` 换成镜像 `repo.pigsty.cc`。

## 安装 Linux 软件包 {#install-a-linux-package}

下载对应架构的安装包和 `SHA256SUMS`，用 `SHA256SUMS` 中对应的那一行校验安装包，然后安装：

```bash
# RPM，x86_64
sudo rpm -Uvh ./sow-0.10.0-1PGSTY.x86_64.rpm

# Debian 或 Ubuntu，amd64
sudo apt install ./sow_0.10.0-1PGSTY_amd64.deb
```

ARM64 主机请使用以 `.aarch64.rpm` 结尾的 RPM 或以 `_arm64.deb` 结尾的 DEB。安装包会把可执行文件装到 `/usr/bin/sow`。

## 安装归档 {#install-an-archive}

把归档和 `SHA256SUMS` 下载到一个空目录。以 Linux amd64 为例：

```bash
set -euo pipefail
grep -F '  sow_0.10.0_linux_amd64.tar.gz' SHA256SUMS | sha256sum -c -
tar -xzf sow_0.10.0_linux_amd64.tar.gz
sudo install -m 0755 sow /usr/local/bin/sow
```

在 macOS 上，把归档名换成 `darwin_amd64` 或 `darwin_arm64`，校验命令换成 `shasum -a 256 -c -`。没有 root 权限时，改为安装到家目录：

```bash
mkdir -p "$HOME/.local/bin"
install -m 0755 sow "$HOME/.local/bin/sow"
export PATH="$HOME/.local/bin:$PATH"   # 同时把这一行加入 shell 配置文件
```

## 从源码构建 {#build-from-source}

需要 Go 1.27.5 或更新版本，以及 Git。SOW 以 `CGO_ENABLED=0` 构建，不需要 C 编译器。

```bash
set -euo pipefail
git clone --branch v0.10.0 https://github.com/pgsty/sow.git
cd sow
SOW_BUILD_DIR="$(mktemp -d)"
CGO_ENABLED=0 go build -trimpath \
  -ldflags='-s -w -X github.com/pgsty/sow/internal/v2cli.Version=0.10.0' \
  -o "$SOW_BUILD_DIR/sow" ./cmd/sow
sudo install -m 0755 "$SOW_BUILD_DIR/sow" /usr/local/bin/sow
```

<span id="校验" data-td-print-local></span>
<span id="verify" data-td-print-local></span>

## 验证安装 {#verify-the-installation}

```bash
sow version
sow help
```

`sow version` 输出版本、平台和 Go 工具链，例如 `sow 0.10.0 linux/amd64 go1.27.5`。`sow help` 列出全部命令，`sow help COMMAND` 显示当前这个二进制实际支持的命令参数。

<span id="权限与可选工具" data-td-print-local></span>
<span id="存储与可选工具" data-td-print-local></span>

## 存储与可选工具 {#storage-and-optional-tools}

运行 SOW 的用户需要能读取输入软件包、能写入仓库目录。工作区要放在本地 POSIX 文件系统上（macOS 上用 APFS）：
SOW 依赖文件锁、`fsync` 和原子重命名，而网络文件系统无法可靠地提供这些能力。

签名是可选的。根据签名方式，可能需要主机上的工具：

| 签名方式 | 所需工具 |
|---|---|
| 使用 OpenPGP 密钥文件或密钥内容签名元数据 | 无 |
| 使用 GPG 密钥 ID 或指纹签名元数据 | `gpg` 与 `gpg-agent` |
| RPM 软件包签名 | `rpm` 以及可用的 GPG 签名环境 |
{.wide .expand}

下一步：简易仓库看[快速上手](/zh/docs/start/quickstart/)，标准仓库看[第一个标准仓库](/zh/docs/start/workspace/)。

## 从 0.9.1 升级到 0.10.0 {#upgrade-to-0100}

等正在运行的 SOW 写操作完成，再替换可执行文件或安装新版软件包。运行 `sow version` 确认版本为 0.10.0。工作区仍使用数据库 schema v13，无需迁移。

使用 Pigsty 打包离线仓库时，先升级打包机上的 SOW。确认 `sow help create` 列出 [`--trim`](/zh/docs/command/create/#trim) 后再启用裁剪。该选项会原地删除文件。

## 从 0.9.0 升级到 0.9.1 {#upgrade-to-091}

等待正在运行的 SOW 写操作完成，再替换二进制或安装包。运行 `sow version` 确认版本为 0.9.1。工作区继续使用 schema v13，无需运行 `sow repo migrate`。

## 从更早的版本升级 {#upgrade-to-090}

SOW 0.5.0 到 0.8.0 创建的工作区已经在使用数据库 schema v13，不需要迁移：安装新版本、重新构建、再检查即可。原有的 `sow/v3` 配置和公开 URL 都保持不变。

> [!WARNING]
> **先检查配置了 `max_cache_ttl: 0s` 的发布目标。** 0.9.0 之前，无论 TTL 设成多少，目标 GC 都会把被取代的文件至少保留 30 天。
> 0.9.0 直接以 `max_cache_ttl` 作为宽限期。设为 `0s` 时，文件系统目标在下次 `sow gc TARGET` 就可能删除符合条件的文件。R2 默认只报告候选对象，删除需加 `--delete`。升级前已记录的截止时间继续有效。

1. 停止所有写入该工作区的任务。
2. 用保留硬链接的工具备份完整工作区，例如 `rsync -aH` 或 `tar`。
3. 对每个配置了 `max_cache_ttl: 0s` 的目标，判断客户端是否需要更长的保留窗口；如需延长，在下次发布前把所需时长写入 `sow.yml`。
4. 安装 SOW 0.10.0。
5. 对 `sow.yml` 中的每个仓库执行构建与检查：
{.steps .td-steps-compact}

```bash
sow version
sow build -r REPOSITORY -C /srv/sow
sow check -r REPOSITORY -C /srv/sow
```

`REPOSITORY` 是 `sow.yml` 中的仓库名。没有待处理变更的仓库会得到一次空构建，构建快照编号和元数据时间戳都保持不变，客户端不会看到任何变化。

如果改了已发布目标的 TTL，等构建检查通过、准备交付时，再用 `sow publish TARGET --rebind` 接受新设置。首次发布的目标直接运行 `sow publish TARGET` 即可。

在 0.7.1 下中断、且 `manifest` 数组为空的本地 GC 计划，可以直接由 0.9.0 恢复。回退时，按目标版本检查配置兼容性。0.8.0 及更早版本只识别 `sow.yml`，0.6.1 及更早版本还会拒绝 `passfile` 字段。

<span id="升级-03-managed-workspace" data-td-print-local></span>
<span id="upgrade-a-03-managed-workspace" data-td-print-local></span>
<span id="从-04-升级到-05" data-td-print-local></span>

### 从 0.2、0.3 或 0.4 升级 {#upgrade-from-04-to-05}

0.2.0、0.3.0、0.4.0 创建的仓库分别使用 SQLite schema v8、v10、v12。三种版本都可以由 0.10.0 直接迁移到 v13。停止写入并备份完整工作区，保留硬链接。安装 0.10.0 后，对每个仓库执行以下命令。

```bash
sow repo migrate REPOSITORY -C /srv/sow
sow build -r REPOSITORY -C /srv/sow
sow check -r REPOSITORY -C /srv/sow
```

`repo migrate` 会报告迁移前后的 schema。`build` 更新需要重建的视图，已经是最新的视图可能返回 `noop=true`。最后用 `check` 校验整个仓库。如果需要回到使用旧 schema 的版本，请恢复备份。
详见 [`sow repo migrate`](/zh/docs/command/repo/#sow-repo-migrate) 与 [0.9.0 发布注记](/zh/release/sow-v0.9.0/)。

### 对应版本的升级说明 {#earlier-upgrades}

| 目标版本 | 升级注意事项 |
|---|---|
| <span id="升级到-080" data-td-print-local></span><span id="upgrade-to-080" data-td-print-local></span>[0.8.0](/zh/release/sow-v0.8.0/#upgrade) | 从 0.7.1 升级时先处理未完成的本地 GC。 |
| <span id="升级到-071" data-td-print-local></span><span id="upgrade-to-071" data-td-print-local></span>[0.7.1](/zh/release/sow-v0.7.1/#upgrade) | 使用 schema v13 的工作区无需迁移。 |
| <span id="升级到-070" data-td-print-local></span><span id="upgrade-to-070" data-td-print-local></span>[0.7.0](/zh/release/sow-v0.7.0/#upgrade) | 回退到更早版本前检查 `passfile`。 |
| <span id="升级到-061" data-td-print-local></span><span id="upgrade-to-061" data-td-print-local></span>[0.6.1](/zh/release/sow-v0.6.1/#upgrade) | 从 0.5.0 或 0.6.0 升级无需迁移。 |
| <span id="升级到-060" data-td-print-local></span><span id="upgrade-to-060" data-td-print-local></span>[0.6.0](/zh/release/sow-v0.6.0/#upgrade-from-050) | 核对简易 YUM 仓库的发布时间。 |
| [0.5.0](/zh/release/sow-v0.5.0/#upgrade-a-managed-workspace) | 标准仓库迁移到 schema v13。 |
| [0.4.0](/zh/release/sow-v0.4.0/#upgrade-from-03-to-04) | 从 0.3 升级的迁移步骤。 |
| [0.3.0](/zh/release/sow-v0.3.0/#upgrade-from-020) | 将 0.2.0 工作区从 schema v8 迁移到 v10。 |
{.wide .expand}

## 升级简易仓库 {#upgrade-a-plain-repository}

简易仓库不保存数据库，升级只需安装新的二进制。如果要把一个现有 YUM 仓库从其他生成工具切换到 SOW，请按[迁移已有 YUM 仓库](/zh/docs/tutorial/yum-migration/)操作：
`--metadata-timestamp` 的默认值仍是 `0`，而缓存了元数据的客户端需要一个依据仓库发布历史得出的时间戳。
