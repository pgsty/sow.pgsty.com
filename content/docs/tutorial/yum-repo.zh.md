---
title: "搭建 YUM 仓库"
linkTitle: "搭建 YUM 仓库"
description: "构建带版本策略的 YUM 标准仓库，用 dnf 从中安装软件包，并持续更新。"
categories: [Tutorial]
tags: [yum, rpm, standard-repository, dist]
url: "/zh/docs/tutorial/yum-repo/"
weight: 100
icon: fa-solid fa-box-open
---

你为 EL 主机构建或收集了一批 RPM，希望 `dnf install` 能从自己的仓库安装，并且以后每次更新之后也照样能用。
本教程构建一个 YUM [标准仓库](/zh/docs/start/concepts/#plain-or-managed)，由 SOW 在工作区中维护：一个名为 `el9` 的软件包集合，
带 `x86_64` 与 `aarch64` 两套索引，共用同一个包池；一条只保留最新版本、剔除调试包的策略；以及一个从中安装软件包的 `dnf` 客户端。

需要准备：

- SOW 0.10.0（见[安装](/zh/docs/start/install/)），以及用于预览服务的 Python 3。
- 为目标客户端构建的 RPM 文件，下文为 `/path/to/packages/`。
- 当前用户可创建、可写入的空目录 `/srv/sow`，或其他路径。
- 第 5 步需要一台装有 `dnf` 的 EL 主机。预览服务只监听 `127.0.0.1`，所以客户端要在同一台主机上运行，否则先发布仓库。

{{% steps %}}

<span id="1-创建工作区" data-td-print-local></span>

## 创建工作区 {#1-create-the-workspace}

```bash
mkdir -p /srv/sow
cd /srv/sow
sow init .
sow repo new pigsty
sow dist new el9 --format rpm -r pigsty
```

`sow init` 把 `/srv/sow` 变成工作区，里面放着 `sow.yml` 与私有状态。`pigsty` 是其中的标准仓库，也就是之后要对外提供的那棵目录树。
`el9` 是一个 Dist：一组 RPM 软件包，每个架构各有一套索引。

<span id="2-配置成员策略" data-td-print-local></span>

## 配置成员策略 {#2-set-membership-policy}

策略决定加进来的软件包里，哪些会真正出现在各个 Dist 中。编辑生成的 `sow.yml`；下面的配置按包名与架构各保留一个版本，
并排除调试包与 LLVM JIT 包：

```yaml
schema: sow/v3
architectures: [x86_64, aarch64]
repos:
  pigsty:
    dists:
      el9:
        format: rpm
        limit: 1
        exclude:
          - kind: [debuginfo, debugsource, llvmjit]
targets: {}
```

检查配置：

```bash
sow config check
```

策略先执行 `exclude`，再执行 `limit`。`noarch` 包会进入每个启用的架构视图；`architectures` 中只填写 CPU 架构名。
其他过滤条件见[成员策略](/zh/docs/feature/policy/)。

<span id="3-添加-rpm" data-td-print-local></span>

## 添加 RPM {#3-add-rpms}

```bash
sow add /path/to/packages/*.rpm -r pigsty -d el9
sow check -r pigsty
```

`add` 把每个被接受的软件包在包池中存一份，更新成员并构建索引。它逐包输出一行结果：被策略过滤掉的文件标记为 `excluded`，
不会让整条命令失败。

公开目录树如下：

```filetree
/srv/sow/pigsty/
├── pool/
└── dists/el9/
    ├── x86_64/repodata/
    └── aarch64/repodata/
```

每个 `repodata/` 都通过相对路径指向 `pool/` 中的软件包，所以要服务或复制完整的 `pigsty/` 目录树，不能只拿单个 `dists/` 目录。

<span id="4-http-预览" data-td-print-local></span>

## HTTP 预览 {#4-preview-over-http}

在另一个终端执行以下命令，并保持运行：

```bash
python3 -m http.server --bind 127.0.0.1 --directory /srv/sow/pigsty 8080
```

预览服务提供仓库根目录，只有本机能访问。长期运行或供其他主机访问时，按[服务与发布](/zh/docs/tutorial/serving/)配置。

<span id="5-配置-dnf" data-td-print-local></span>

## 配置 dnf {#5-configure-dnf}

在运行预览的主机上，把以下内容保存为 `/etc/yum.repos.d/pigsty.repo`。远程客户端要先发布仓库，再换成其公共地址：

```ini
# /etc/yum.repos.d/pigsty.repo
[pigsty-el9]
name=Pigsty EL9
baseurl=http://127.0.0.1:8080/dists/el9/$basearch/
enabled=1
gpgcheck=0
repo_gpgcheck=0
```

`dnf` 会把 `$basearch` 展开为 `x86_64` 或 `aarch64`，所以同一个文件在两种架构上都能用。目前还没有签名，因此关闭了验签。

刷新并查询仓库：

```bash
sudo dnf --disablerepo='*' --enablerepo=pigsty-el9 makecache --refresh
dnf --disablerepo='*' --enablerepo=pigsty-el9 list available
```

`makecache` 成功、`list available` 列出你添加的软件包，就说明仓库可用。预览结束后，删除这个源配置文件并停止 Python 服务。

<span id="6-发布或导出" data-td-print-local></span>

## 发布或导出 {#6-publish-or-export}

要让其他主机访问，用 [`sow publish`](/zh/docs/tutorial/serving/) 发布到 filesystem 或 R2 类型的发布目标。它按客户端需要的顺序上传软件包与元数据。
向隔离主机手工交付的步骤也在该教程中。

部分镜像工具（包括默认的 `dnf reposync`）会拒绝向上跳到共享包池的 rpm-md 包路径。遇到这类使用方时，
为某个 Dist 的某个架构导出一份自包含的 RPM 仓库：

```bash
mkdir -p /srv/export
sow export rpm-leaf el9 x86_64 /srv/export/pigsty-el9-x86_64 -r pigsty
```

目标目录必须不存在或为空，其父目录必须已经存在。导出读取的是最近一次构建，所以有待构建的成员变更时先执行 `sow build`，否则会以退出码 `5` 失败。
完整要求见 [`sow export`](/zh/docs/command/export/)。
导出默认复制软件包文件。`--hardlink` 只能在同一文件系统内使用，此时导出文件与包池共享存储，应保持只读。

{{% /steps %}}

<span id="更新仓库" data-td-print-local></span>

## 更新仓库 {#update-the-repository}

```bash
sow add /path/to/new.rpm -r pigsty -d el9
sow check -r pigsty
```

`add` 会自行构建更新。配置了 `limit: 1` 时，同包名、同架构的最新版本会替换此前的成员。修改 `sow.yml` 之后，
执行 `sow build -r pigsty` 让新策略生效。

撤下软件包时，先用 `sow rm PACKAGE_NAME -r pigsty -d el9 --check` 预览选择结果，再去掉 `--check` 执行。
包名会选中该包的全部版本与架构；只想选中一个包对象时，使用 SHA-256 引用。

## 下一步 {#next}

- [仓库签名](/zh/docs/tutorial/signing/)：让 `dnf` 能验证元数据与软件包。
- [服务与发布](/zh/docs/tutorial/serving/)：把仓库提供给其他主机。
- [平台与集成](/zh/docs/reference/compatibility/)：已测试的客户端。
