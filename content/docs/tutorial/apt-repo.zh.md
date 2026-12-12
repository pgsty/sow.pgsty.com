---
title: "搭建 APT 仓库"
linkTitle: "搭建 APT 仓库"
description: "构建带 by-hash 索引的 APT 标准仓库，用 apt 从中安装软件包，并持续更新。"
categories: [Tutorial]
tags: [apt, deb, standard-repository, dist]
url: "/zh/docs/tutorial/apt-repo/"
weight: 200
icon: fa-solid fa-cube
---

你手上有给 Debian 或 Ubuntu 主机用的 DEB，希望 `apt install` 能从自己的仓库安装，更新时的表现也和公共软件源一样可靠。
本教程构建一个 APT [标准仓库](/zh/docs/start/concepts/#plain-or-managed)，由 SOW 在工作区中维护：一个名为 `trixie` 的 suite，带 `amd64` 与 `arm64` 两套索引，共用同一个包池；
以及一个从中安装软件包的 `apt` 客户端。

需要准备：

- SOW 0.10.0（见[安装](/zh/docs/start/install/)），以及用于预览服务的 Python 3。
- 为目标客户端构建的 DEB 文件，下文为 `/path/to/packages/`。
- 当前用户可创建、可写入的空目录 `/srv/sow`，或其他路径。
- 第 5 步需要一台装有 `apt` 的 Debian 或 Ubuntu 主机。预览服务只监听 `127.0.0.1`，所以客户端要在同一台主机上运行，否则先发布仓库。

{{% steps %}}

<span id="1-创建工作区" data-td-print-local></span>

## 创建工作区 {#1-create-the-workspace}

```bash
mkdir -p /srv/sow
cd /srv/sow
sow init .
sow repo new pigsty
sow dist new trixie --format deb -r pigsty
```

`sow init` 把 `/srv/sow` 变成工作区，里面放着 `sow.yml` 与私有状态。`pigsty` 是其中的标准仓库，也就是之后要对外提供的那棵目录树。
`trixie` 是一个 Dist，即一个有名字的软件包集合；它的名称会成为客户端源配置中的 `Suites` 值。

<span id="2-配置成员策略" data-td-print-local></span>

## 配置成员策略 {#2-set-membership-policy}

如果需要过滤或限制版本，编辑生成的 `sow.yml`。下面的配置按包名与架构各保留一个版本，并排除调试符号包：

```yaml
schema: sow/v3
architectures: [x86_64, aarch64]
repos:
  pigsty:
    dists:
      trixie:
        format: deb
        limit: 1
        exclude:
          - kind: [dbgsym, dbg]
targets: {}
```

然后校验：

```bash
sow config check
```

配置中使用规范架构名 `x86_64` 与 `aarch64`（也接受 `amd64`、`arm64` 作为别名），SOW 据此生成 Debian 的 `amd64` 与 `arm64` 索引。
架构无关的 `all` 包进入两个视图。

<span id="3-添加-deb" data-td-print-local></span>

## 添加 DEB {#3-add-debs}

```bash
sow add /path/to/packages/*.deb -r pigsty -d trixie
sow check -r pigsty
```

`add` 把每个被接受的软件包在包池中存一份，并构建索引。公开目录树如下：

```filetree
/srv/sow/pigsty/
├── pool/
└── dists/trixie/
    ├── Release
    └── main/
        ├── binary-amd64/
        │   ├── Packages
        │   ├── Packages.gz
        │   └── by-hash/SHA256/
        └── binary-arm64/
```

`Packages` 中的 `Filename` 路径相对于仓库根目录，所以要服务完整的 `pigsty/` 目录。`Release` 声明了 `Acquire-By-Hash: yes`，
每份索引也按内容哈希存放在 `by-hash/SHA256/` 下。更新期间，已经拿到上一版 `Release` 的客户端，仍能下载与之匹配的 `Packages`。

<span id="4-http-预览" data-td-print-local></span>

## HTTP 预览 {#4-preview-over-http}

在另一个终端执行以下命令，并保持运行：

```bash
python3 -m http.server --bind 127.0.0.1 --directory /srv/sow/pigsty 8080
```

预览服务提供仓库根目录，只有本机能访问。长期运行或供其他主机访问时，按[服务与发布](/zh/docs/tutorial/serving/)配置。

<span id="5-配置-apt" data-td-print-local></span>

## 配置 APT {#5-configure-apt}

在运行预览的主机上，把以下内容保存为 `/etc/apt/sources.list.d/pigsty.sources`。ARM64 客户端把 `Architectures` 改为 `arm64`。
远程客户端要先发布仓库，再换成其公共地址：

```ini
# /etc/apt/sources.list.d/pigsty.sources
Types: deb
URIs: http://127.0.0.1:8080
Suites: trixie
Components: main
Architectures: amd64
Trusted: yes
```

`URIs` 指向仓库根目录，而不是 `dists/`。`Trusted: yes` 用来接受本例这个未签名仓库；[仓库签名](/zh/docs/tutorial/signing/)会把它换成 `Signed-By`。

刷新并查询：

```bash
sudo apt update
apt-cache policy
```

`apt update` 顺利完成、`apt-cache policy` 列出 `trixie/main` 这个软件包来源，就说明仓库可用。预览结束后，删除测试源配置文件并停止 Python 服务。

<span id="6-安全发布" data-td-print-local></span>
<span id="6-发布仓库" data-td-print-local></span>

## 发布仓库 {#6-publish-the-repository}

要让其他主机访问，用 [`sow publish`](/zh/docs/tutorial/serving/) 发布到 filesystem 或 R2 类型的发布目标。它先上传软件包与索引，最后才更新 `Release` 及其签名。
向隔离主机手工交付的步骤也在该教程中。

{{% /steps %}}

<span id="更新仓库" data-td-print-local></span>

## 更新仓库 {#update-the-repository}

```bash
sow add /path/to/new.deb -r pigsty -d trixie
sow check -r pigsty
```

`add` 会自行构建更新。配置了 `limit: 1` 时，同包名、同架构的最新版本会替换此前的成员。修改 `sow.yml` 之后，
执行 `sow build -r pigsty` 让新策略生效。

撤下软件包时，先用 `sow rm PACKAGE_NAME -r pigsty -d trixie --check` 预览选择结果，再去掉 `--check` 执行。
包名会选中该包的全部版本与架构；只想选中一个包对象时，使用 SHA-256 引用。

## 下一步 {#next}

- [仓库签名](/zh/docs/tutorial/signing/)：让 `apt` 通过 `Signed-By` 验证仓库。
- [服务与发布](/zh/docs/tutorial/serving/)：把仓库提供给其他主机。
- [平台与集成](/zh/docs/reference/compatibility/)：已测试的客户端。
