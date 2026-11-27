---
title: "核心概念"
linkTitle: "核心概念"
description: "在简易仓库与标准仓库之间做选择，并理解工作区、Dist、包池与构建快照背后的模型。"
categories: [Start]
tags: [simple-repository, standard-repository, repository, dist]
url: "/zh/docs/start/concepts/"
weight: 400
icon: fa-solid fa-diagram-project
---

SOW 能构建两种仓库，涉及的概念也只有少数几个。读完第一节就足以做出选择；后面几节解释标准仓库是怎么搭起来的，以及为什么这样设计。

<span id="选择模式" data-td-print-local></span>
<span id="plain-还是-managed" data-td-print-local></span>
<span id="choose-a-mode" data-td-print-local></span>

## 简易仓库还是标准仓库 {#plain-or-managed}

两种仓库的区别在于：仓库的"真相"保存在哪里。

**简易仓库** 就是一个软件包目录，目录本身就是状态。`sow create` 为目录里现有的软件包生成索引；想改变仓库，就改目录里的文件，再执行一次命令。
除此之外 SOW 什么也不记录，所以除了这个目录本身，没有任何需要备份、迁移或恢复的东西。

**标准仓库** 是 SOW 在工作区里替你维护的仓库。SOW 会单独记录每个软件包集合"应该包含什么"，与对外提供的文件分开保存。
正因为有这份记录，它才能执行版本上限、签名索引、比较两次构建、从中断中恢复，以及只发布变化的部分。

| 需求 | 简易仓库 | 标准仓库 |
|---|---|---|
| 为软件包生成索引 | `sow create DIR` | `sow add`，随后自动构建 |
| 状态保存在哪里 | 目录内容 | `sow.yml` 与私有 SQLite 数据库 |
| 组织软件包 | 一个目录，RPM 与 DEB 可以混放 | 具名 Dist，每个 Dist 一种格式 |
| 按架构拆分索引 | 不支持 | 支持 |
| 过滤与版本上限 | `sow prune DIR` 按名称和架构保留最新 RPM；`--pigsty` 清理 | 每个 Dist 配置 `exclude` 与 `limit` |
| 签名 RPM 软件包 | 支持 | 支持 |
| 签名仓库元数据 | 在 SOW 之外处理 | 在 `sow.yml` 中配置 |
| 构建历史与发布 | 在 SOW 之外处理 | 内置 |
{.matrix .wide .expand}

如果已经有别的东西（CI 任务、构建脚本）决定了目录里该放哪些文件，选简易仓库。
如果希望由 SOW 来做这些决定并记住它们，比如多个发行版、版本上限、签名元数据、构建历史、发布到远端，选标准仓库。
以后再切换也不麻烦，因为 `sow add` 接受的就是同样的软件包文件。

命令行沿用内部名称：`sow help` 把 `sow create` 生成的仓库称为 *flat repository*；`create` 和 `prune` 的报错以 `plain:` 开头，工作区命令的报错大多带有 `managed:`。

<span id="工作区repository-与-dist" data-td-print-local></span>
<span id="managed-层级" data-td-print-local></span>
<span id="workspace-repository-and-dist" data-td-print-local></span>

## 工作区、仓库与 Dist {#managed-hierarchy}

标准仓库放在工作区里。下面沿用[第一个标准仓库](/zh/docs/start/workspace/)中的名称：

```filetree
/srv/sow/                 # 工作区
├── sow.yml               # 你编辑的配置
├── .sow/                 # 数据库、锁、恢复记录（私有）
└── local/                # 标准仓库：客户端读取的目录树
    ├── pool/             # 软件包文件，每个只存一份
    └── dists/
        ├── el9/          # 一个 RPM Dist
        │   ├── x86_64/repodata/
        │   └── aarch64/repodata/
        └── bookworm/     # 一个 DEB Dist
            └── main/binary-amd64/ ...
```

**工作区** 是 `sow init` 创建的目录，里面放着 `sow.yml` 和私有的 `.sow/` 目录。一个工作区通常服务于一台主机或一个团队，可以容纳多个仓库。
操作标准仓库的命令都靠查找 `sow.yml` 来定位工作区，所以本文档把它们统称为工作区命令。

**仓库** 是客户端看到的东西：`pool/` 加 `dists/`，作为一棵完整的目录树对外提供。
它同时也是存储、历史和发布的边界：每个仓库有自己的包池、自己的构建历史、自己的发布目标，因此一个仓库里的保留和清理不会影响另一个。
生命周期不同的内容，比如基础设施工具和数据库扩展，应该放在不同的仓库里。

**Dist** 是一组同一格式的具名软件包集合，例如放 RPM 的 `el9`、放 DEB 的 `bookworm`。
名字只是你起的标签：SOW 会检查每个包的格式和架构，但不会检查它是否适合名字所暗示的操作系统。APT 客户端把 Dist 名称当作 suite 使用。

**架构视图** 是某一种架构的客户端所读取的索引，例如 `dists/el9/x86_64/repodata/`。与架构无关的包（RPM `noarch`、DEB `all`）会出现在所属 Dist 的每个视图里。

只对外提供仓库目录。`sow.yml` 和 `.sow/` 必须留在 Web 根目录之外。

<span id="每个软件包只存一份" data-td-print-local></span>
<span id="一条规范包体路径" data-td-print-local></span>
<span id="store-each-package-once" data-td-print-local></span>

## 每个软件包只存一份 {#one-canonical-payload}

即使多个 Dist、多种架构都需要同一个软件包，标准仓库里也只存一个文件。SOW 用文件内容的 SHA-256 标识它，从包头读取名称、版本和架构。
每个收录它的视图都会生成指向 `pool/` 下这同一个文件的索引条目。一个被三个 EL Dist、两种架构共用的 `noarch` 包，是一个文件而不是六个，发布时也只上传一次。

由此带来两个结果：

- **必须提供或复制完整的仓库根目录。** RPM 索引通过 `../../../pool/…` 这样的相对路径找到包池，APT 的 `Filename` 则相对于仓库根目录。单独拿出一个视图目录，这些路径都无法解析。
- **部分镜像工具需要导出。** 默认的 `dnf reposync` 拒绝指向父目录的路径。[`sow export rpm-leaf`](/zh/docs/command/export/) 可以为它导出某个 RPM 视图的独立副本。

不同仓库之间从不共享包池。目录布局的详细说明见[包池与元数据视图](/zh/docs/feature/views/)。

<span id="期望成员与构建快照" data-td-print-local></span>
<span id="desired-与-built" data-td-print-local></span>
<span id="desired-membership-and-built-generations" data-td-print-local></span>

## 期望状态与构建状态 {#desired-and-built}

标准仓库把"决定 Dist 应该包含什么"和"生成客户端读取的文件"拆成两步。

- **期望成员** 是每个 Dist 经过过滤规则和版本上限之后选中的软件包集合。
- **构建快照（Generation）** 是仓库的一次完整构建，附带它生成的全部文件清单。最新的一次就是构建状态，也就是客户端看到的状态。

```mermaid
flowchart LR
  input["sow add / sow rm"] --> desired["期望成员"]
  desired -- "sow build" --> built["当前构建快照<br/>pool/ + dists/"]
  built -- "sow publish TARGET" --> target["发布目标<br/>目录或 R2"]
```

客户端只会看到构建完成的结果，所以做到一半的改动，比如导入失败、或者一批变更还没加完，永远不会暴露给客户端。
平时你感觉不到这个拆分：`add` 和 `rm` 在一条命令里同时更新成员并完成构建。加上 `--skip` 则只更新成员，等这一批改完再执行一次 `sow build`。
修改 `sow.yml` 中的过滤规则、架构或签名设置后，也要执行 `sow build`。

构建只写新的元数据，软件包仍在共享包池里，所以保留历史的代价很低。下面这些命令围绕构建状态工作：

| 命令 | 用途 |
|---|---|
| `sow status` | 查看是否有待构建的变更，以及目录树是否 `ready_to_copy` |
| `sow check` | 校验软件包内容、索引、签名与记录的文件清单，不做任何修改 |
| `sow changes [BASE_GENERATION]` | 列出某个已记录构建快照与当前构建之间变化的文件 |
| `sow publish TARGET` | 把当前构建上传到已配置的发布目标，只传变化的文件 |
{.wide .expand}

<span id="理解仓库状态" data-td-print-local></span>
<span id="事务与失败状态" data-td-print-local></span>
<span id="understand-repository-state" data-td-print-local></span>

## 仓库状态 {#transactions-and-failure-states}

`sow status` 用一个词概括标准仓库当前所处的状态：

| 状态 | 含义 | 下一步 |
|---|---|---|
| `clean` | 期望成员和配置与已构建的输出一致 | `sow check`，然后发布 |
| `dirty` | 上次构建之后，成员或配置有变化 | `sow build`，然后 `sow check` |
| `recovering` | 有一个被中断的操作等待完成 | 执行报错中给出的命令；参见[中断恢复](/zh/docs/reference/troubleshooting/#a-command-was-interrupted) |
| `error` | 记录的状态与文件不一致 | 阅读错误信息和 [`sow log`](/zh/docs/command/log/) |
{.wide .expand}

`dirty` 的仓库仍然对外提供上一次的构建结果，所以你准备下一次构建时，客户端始终有一份可用的索引。
SOW 在执行每个改动之前先记录它，所以恢复通常只需要重新执行一条命令；详见[事务与恢复](/zh/docs/feature/transactions/)。

## 继续阅读 {#continue}

- [标准仓库](/zh/docs/feature/managed/) — 配置、工作区发现，以及 add/build 工作流。
- [简易仓库](/zh/docs/feature/plain/) — `sow create` 与 `sow prune` 做什么，能力边界在哪里。
- [包池与元数据视图](/zh/docs/feature/views/) — 一个软件包文件如何服务所有 Dist 和架构。
- [事务与恢复](/zh/docs/feature/transactions/) — 命令被中断时会发生什么。
