---
title: "第一个标准仓库"
linkTitle: "第一个标准仓库"
description: "搭建一个标准仓库，用同一棵目录树服务 EL9 与 Debian 客户端，并完成校验。"
categories: [Start]
tags: [standard-repository, repository, dist, generation]
url: "/zh/docs/start/workspace/"
weight: 300
icon: fa-solid fa-layer-group
---

本文搭建一个[标准仓库](/zh/docs/start/concepts/#plain-or-managed)，同时服务两类客户端：EL9 主机通过 YUM 索引访问，Debian 主机通过 APT 索引访问。
过程中你会看到标准仓库比简易仓库多出的三样东西：具名软件包集合（Dist）、共享包池，以及一份在任何人下载之前就能校验的构建记录。

你需要 SOW、一些 RPM 或 DEB 文件（每种格式一个就够），以及一个可写的空目录。示例使用 `/srv/sow`；如果没有 `/srv` 的写权限，换成家目录下的路径即可。

{{% steps %}}

<span id="1-初始化工作区" data-td-print-local></span>
## 初始化工作区 {#1-initialize-the-workspace}

```bash
sow init /srv/sow
cd /srv/sow
```

`init` 创建配置文件和私有状态目录：

```filetree
/srv/sow/
├── sow.yml   # 由你编辑的配置（schema: sow/v3）
└── .sow/     # 数据库、锁与恢复记录，由 SOW 管理
```

再次运行 `init` 可以初始化新声明的仓库和 Dist，也能补建缺失的单仓库锁。已有数据的工作区如果丢失 `.sow/workspace.lock`，请按[离线恢复步骤](/zh/docs/reference/troubleshooting/#a-command-waits-for-a-lock)处理。

<span id="2-创建-repository-与两个-dist" data-td-print-local></span>
## 创建仓库与两个 Dist {#2-create-a-repository-and-two-dists}

```bash
sow repo new local
sow dist new el9 --format rpm
sow dist new bookworm --format deb
```

`local` 是仓库，也就是你将要对外提供的目录。`el9` 和 `bookworm` 是 Dist：每个都是同一格式的具名软件包集合。
名字由你决定；对 APT 客户端来说，`bookworm` 同时也是 suite 名称。这些命令会自动把两个 Dist 写进 `sow.yml`。

每个 Dist 一创建就带有 `x86_64` 和 `aarch64` 两套有效的空索引，客户端现在就可以指向它：

```filetree
/srv/sow/local/
├── pool/                       # 软件包文件，所有 Dist 共用
└── dists/
    ├── el9/
    │   ├── x86_64/repodata/
    │   └── aarch64/repodata/
    └── bookworm/
        ├── Release
        └── main/
            ├── binary-amd64/   # Packages、Packages.gz、by-hash/
            └── binary-arm64/
```

<span id="3-添加软件包" data-td-print-local></span>
## 添加软件包 {#3-add-packages}

告诉 `add` 每批文件属于哪个 Dist：

```bash
sow add /path/to/packages/*.rpm -d el9
sow add /path/to/packages/*.deb -d bookworm
```

对每个文件，SOW 从包头读取名称、版本和架构，把文件复制进 `local/pool/`（只存一份），加入对应的 Dist，再重建这个 Dist 的索引。
第一行汇总结果，之后每个输入文件各有一行 `item`：

```text
add repository=local operation=3572843618681363018 accepted=2 failed=0 memberships=+2/-0 revision=1 generation=3 dirty=false
```

从这时起，SOW 只使用包池里的文件，原始文件可以删除或挪走。

<span id="4-查看与校验" data-td-print-local></span>
## 查看与校验 {#4-inspect-and-verify}

```bash
sow status
sow ls -d el9
sow check
```

`status` 应当显示 `status=clean ready_to_copy=true`：成员关系与已构建的文件一致，目录树可以对外提供。`ls` 列出 Dist 中的软件包及其包池路径。
`check` 重新读取每个软件包和索引，与构建记录逐一比对，只有全部一致才以 `0` 退出。每次交付构建之前都应该执行它。

<span id="5-对外服务-repository" data-td-print-local></span>
## 对外提供仓库 {#5-serve-the-repository}

对外提供的是仓库目录 `/srv/sow/local`，而不是工作区根目录：`sow.yml` 和 `.sow/` 绝不能通过 HTTP 访问到。
客户端需要同时访问 `dists/` 和 `pool/`，因为索引指向包池。

用 Nginx 提供服务的方法见[服务与发布](/zh/docs/tutorial/serving/)。客户端配置见 [YUM](/zh/docs/tutorial/yum-repo/) 与 [APT](/zh/docs/tutorial/apt-repo/) 教程。

{{% /steps %}}

## 批量更新 {#batch-later-updates}

每次 `add` 都会重建受影响的 Dist。要导入好几批文件时，每批都跳过构建，最后统一构建一次：

```bash
sow add /path/to/more/*.rpm -d el9 --skip
sow add /path/to/more/*.deb -d bookworm --skip
sow build
```

在 `--skip` 导入之后、构建之前，`sow status` 报告 `dirty` 和 `ready_to_copy=false`，而对外提供的目录树仍是上一次的构建结果。

## 选择规则 {#selection-rules}

上面的命令都没有指定工作区或仓库，因为 SOW 会自己找：它在当前目录及其上级目录中查找 `sow.yml` 或 `sow.yaml`，而只有一个仓库的工作区会自动选中这个仓库。
在其他目录下执行时，加上 `-C /srv/sow`；工作区里有多个仓库后，加上 `-r local`。`-d NAME` 选择 Dist，可以重复使用。
完整规则见[命令](/zh/docs/command/#repository-selection)。

## 下一步 {#next}

- [核心概念](/zh/docs/start/concepts/) — 为什么要把软件包、成员关系和构建分开。
- [搭建 YUM 仓库](/zh/docs/tutorial/yum-repo/) — 过滤规则、版本上限与 DNF 客户端。
- [搭建 APT 仓库](/zh/docs/tutorial/apt-repo/) — by-hash 索引与 APT 客户端。
- [`sow.yml` 参考](/zh/docs/reference/config/) — 全部配置字段。
