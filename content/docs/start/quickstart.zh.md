---
title: "快速上手"
linkTitle: "快速上手"
description: "大约五分钟，把一个 RPM/DEB 目录变成软件仓库，对外提供服务，并从中安装一个软件包。"
categories: [Start]
tags: [simple-repository, rpm, deb, cli]
url: "/zh/docs/start/quickstart/"
weight: 200
icon: fa-solid fa-bolt
search_keywords: [快速上手, 入门, sow create, 简易仓库, 软件源, RPM, DEB]
search_boost: 1.6
---

用大约五分钟，把一个装着软件包的目录变成软件仓库，通过 HTTP 提供出去，再用 `dnf` 或 `apt` 从中安装一个包。
得到的是一个[简易仓库](/zh/docs/start/concepts/#plain-or-managed)：没有工作区，没有配置文件，没有数据库，目录本身就是仓库。

你需要：

- SOW，安装方法见[安装](/zh/docs/start/install/)；
- 至少一个 RPM 或 DEB 文件；
- Python 3，用来起一个临时 Web 服务器；
- 最后的安装步骤需要一台带 `dnf` 或 `apt` 的 Linux 主机（在 macOS 上也能构建和检查仓库）。

{{% steps %}}

<span id="1-准备目录" data-td-print-local></span>
## 准备目录 {#1-prepare-a-directory}

把软件包复制到一个新目录。手上有哪种格式就复制哪种，一个 RPM 或一个 DEB 就够了。

```bash
mkdir -p "$HOME/sow-quickstart"
cp /path/to/example.rpm "$HOME/sow-quickstart/"
cp /path/to/example.deb "$HOME/sow-quickstart/"
```

文件要放在目录顶层：`sow create` 不会进入子目录查找。

<span id="2-生成元数据" data-td-print-local></span>
## 生成元数据 {#2-generate-metadata}

```bash
sow create "$HOME/sow-quickstart"
```

SOW 逐个读取软件包，再为找到的每种格式写出索引。目录里有一个 RPM 和一个 DEB 时，输出如下：

```text
created /home/you/sow-quickstart: rpm=1 deb=1 signed=0 removed=0 marker=false noop=false recovered=false
```

索引就生成在软件包旁边，软件包本身不会被改动：

```filetree
sow-quickstart/
├── example.rpm
├── example.deb
├── repodata/       # YUM/DNF 元数据，入口是 repomd.xml
├── Packages        # flat 格式的 APT 索引
└── Packages.gz
```

到这里，仓库已经完整可用。对 DEB 来说，这是一个 flat 格式的 APT 仓库：没有 `dists/` 层级，只有 `Packages`，也没有签名 APT 仓库所需的 `Release` 文件。
需要签名的 APT 元数据时，使用[标准仓库](/zh/docs/start/workspace/)。

<span id="3-对外服务" data-td-print-local></span>
## 启动本地服务器 {#3-serve-the-directory}

在另一个终端执行下面的命令，并保持运行：

```bash
python3 -m http.server --bind 127.0.0.1 --directory "$HOME/sow-quickstart" 8080
```

确认你添加的每种格式的入口都能访问：

```bash
# RPM
curl --fail http://127.0.0.1:8080/repodata/repomd.xml >/dev/null

# DEB
curl --fail http://127.0.0.1:8080/Packages.gz >/dev/null
```

这个服务器只监听本机。要给其他机器提供服务，参见[服务与发布](/zh/docs/tutorial/serving/)。

<span id="4-配置客户端" data-td-print-local></span>
## 配置本机客户端 {#4-configure-a-client}

在运行服务器的 Linux 主机上，把仓库加到包管理器里。这个仓库没有签名，所以下面的示例关闭了签名检查；如何开启签名见[仓库签名](/zh/docs/tutorial/signing/)。

将 `PACKAGE_NAME` 换成测试源中适配该客户端、尚未安装的软件包名。下面的命令只启用测试源，因此依赖须已安装，或也能从该源获取。

{{< tabs group="package-manager" default="dnf" label="选择包管理器" >}}
{{< tab label="DNF / YUM" value="dnf" >}}
把以下内容保存为 `/etc/yum.repos.d/sow-quickstart.repo`：

```ini {copy="all"}
[sow-quickstart]
name=SOW Quick Start
baseurl=http://127.0.0.1:8080/
enabled=1
gpgcheck=0
repo_gpgcheck=0
```

加载索引并安装其中一个软件包：

```bash {copy="all"}
sudo dnf --disablerepo='*' --enablerepo=sow-quickstart makecache
sudo dnf --disablerepo='*' --enablerepo=sow-quickstart install PACKAGE_NAME
```
{{< /tab >}}
{{< tab label="APT" value="apt" >}}
把以下内容保存为 `/etc/apt/sources.list.d/sow-quickstart.list`：

```text {copy="all"}
deb [trusted=yes] http://127.0.0.1:8080/ ./
```

末尾的 `./` 告诉 APT 这是 flat 格式的仓库。加载索引并安装其中一个软件包：

```bash {copy="all"}
sudo apt-get -o Dir::Etc::sourcelist=/etc/apt/sources.list.d/sow-quickstart.list \
  -o Dir::Etc::sourceparts=- update
sudo apt-get -o Dir::Etc::sourcelist=/etc/apt/sources.list.d/sow-quickstart.list \
  -o Dir::Etc::sourceparts=- install PACKAGE_NAME
```
{{< /tab >}}
{{< /tabs >}}

软件包下载并安装成功，就验证了客户端可以使用这个仓库。

<span id="5-更新仓库" data-td-print-local></span>
## 更新仓库 {#5-update-the-repository}

要改变仓库，就改目录里的文件，再执行一次 `sow create`：

```bash
sow create "$HOME/sow-quickstart"
```

输出只取决于软件包文件和参数。没有变化时，SOW 报告 `noop=true`，元数据保持原样，所以这条命令可以放心地交给 cron 或 CI 反复执行。

不断往目录里加 RPM，旧版本就会越积越多。`sow prune` 为每个 RPM 名称和架构保留最新版本，先重写 `repodata/`，然后才删除被取代的文件。先预览：

```bash
sow prune "$HOME/sow-quickstart" --dry-run
sow prune "$HOME/sow-quickstart"
```

DEB 文件和索引不受影响。

{{% /steps %}}

用完之后，按 `Ctrl+C` 停止服务器，并删除刚才添加到客户端的源配置文件。

> [!NOTE]
> 要替换一个由 `createrepo_c` 构建、已有客户端在用的仓库？请先读[迁移已有 YUM 仓库](/zh/docs/tutorial/yum-migration/)：
> 缓存了元数据的客户端要求元数据时间戳永远不能倒退。

<span id="何时使用-managed-模式" data-td-print-local></span>
<span id="when-to-use-managed-mode" data-td-print-local></span>

## 下一步 {#next}

只要目录就是全部，简易仓库就够用。当你需要用同一批文件服务多个发行版、限制版本数、签名元数据、保留构建历史或发布到远端时，继续阅读[第一个标准仓库](/zh/docs/start/workspace/)。
简易仓库相关命令的全部参数见 [`sow create`](/zh/docs/command/create/) 与 [`sow prune`](/zh/docs/command/prune/)。
