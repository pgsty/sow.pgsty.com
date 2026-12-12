---
title: "SOW 文档"
linkTitle: "文档"
description: "用一个自包含的二进制，从 RPM 与 DEB 文件构建并长期维护 YUM 与 APT 软件仓库。"
url: "/zh/docs/"
weight: 1
type: docs
icon: fa-solid fa-book
sidebar_expanded: true
sidebar_root_for: self
sidebar_root_link_self: true
search_keywords: [SOW 文档, 软件仓库, RPM, YUM, DEB, APT]
search_boost: 1.5
outputs: [HTML, RSS, print, markdown, LLMSFULL]
cascade:
  search_boost: 1.15
  sidebar_expanded: true
---

SOW 用 RPM 与 DEB 文件构建 YUM 与 APT 软件仓库。把它指向一个装着软件包的目录，这个目录就成了 `dnf` 和 `apt` 可以直接安装的仓库；
也可以交给 SOW 长期维护这个仓库：每个发行版收录哪些包、每个包保留几个版本、签名、构建历史，以及向 Web 服务器或对象存储的增量发布。

本文档介绍 [SOW 0.10.0 候选版](/zh/release/sow-v0.10.0/)。[下载页](/zh/download/)仍提供正式版 0.9.1。已有工作区请参考[升级说明](/zh/docs/start/install/#upgrade-to-0100)。

<span id="为什么是-sow" data-td-print-local></span>

## 为什么需要 SOW {#why-sow}

自建软件仓库，通常意味着每种格式一套工具：RPM 用 `createrepo_c`，DEB 用 `reprepro` 或 `aptly`，再用一堆脚本把复制文件、清理旧版本、签名索引、上传结果这些步骤串起来。
这类脚本往往在同样三个地方出问题：

- **软件包重复存储。** 一个 `noarch` 或 `all` 包会被复制到每个发行版的每个架构目录里。存储越占越多，各份副本还会慢慢对不上。
- **更新过程把客户端搞坏。** 新索引先于软件包上传，或者旧包被删掉时客户端还缓存着旧索引，`dnf` 和 `apt` 就会报 404 或校验和错误。
- **没有历史可查。** 一次更新把客户端搞坏了，却没人说得清更新前仓库里有什么、是哪次改动引起的。

SOW 用一个可在 Linux 和 macOS 上运行的程序取代这套工具链：

- 自己解析 RPM 与 DEB 软件包、生成 YUM 与 APT 元数据，不依赖 `createrepo_c`、`dpkg-scanpackages` 或 `reprepro`。
- 每个仓库中每个软件包只存一份。每个发行版、每个架构都有自己的索引，全部指向这同一份文件。
- 记录每一次构建，所以能列出变化、校验整棵目录树，并且只发布变化的文件：先传软件包，最后换索引，旧文件保留到客户端缓存过期为止。

<span id="选择路径" data-td-print-local></span>
<span id="choose-a-path" data-td-print-local></span>

## 两种仓库 {#two-modes}

**简易仓库** 就是一个现成的目录。`sow create DIR` 直接在软件包旁边生成索引，不需要配置文件，也不需要数据库。
适合替换现有的 `createrepo_c` 脚本，或者让一份离线软件包可以直接安装。

```bash
sow create /srv/repo
```

**标准仓库** 由 SOW 替你维护。你在工作区里创建仓库，声明 `el9`、`bookworm` 这样的软件包集合（Dist），再把包加进去；
SOW 负责应用过滤规则与版本上限、构建并签名索引、记录每次构建、发布更新。适合需要长期维护的仓库。

```bash
sow init /srv/sow && cd /srv/sow
sow repo new local
sow dist new el9 --format rpm
sow add /path/to/packages/*.rpm
sow check
```

可以先用简易仓库，之后再迁到标准仓库；两者的详细对比见[核心概念](/zh/docs/start/concepts/#plain-or-managed)。

## 从哪里开始 {#start-here}

| 你想要 | 阅读 |
|---|---|
| 马上让一个软件包目录可以安装 | [快速上手](/zh/docs/start/quickstart/) |
| 替换现有的 `createrepo_c` 流程 | [迁移已有 YUM 仓库](/zh/docs/tutorial/yum-migration/) |
| 维护一个覆盖多个发行版的仓库 | [第一个标准仓库](/zh/docs/start/workspace/) |
| 把仓库提供给其他主机或 CDN | [服务与发布](/zh/docs/tutorial/serving/) |
| 处理报错或被中断的命令 | [故障处理](/zh/docs/reference/troubleshooting/) |
{.wide .expand}

## 文档结构 {#docs-map}

- [上手](/zh/docs/start/) — 安装 SOW，五分钟建好一个仓库，了解基本模型。
- [教程](/zh/docs/tutorial/) — YUM、APT、签名、对外服务与迁移的完整实战。
- [功能](/zh/docs/feature/) — 每种机制如何工作、为什么这样设计。
- [命令](/zh/docs/command/) — 每条命令的参数、输出与退出码。
- [参考](/zh/docs/reference/) — `sow.yml` 字段、目录布局、JSON 输出与兼容性。
- [设计归档](/zh/blog/design/) — 架构决策及其演变。
{.cards}
