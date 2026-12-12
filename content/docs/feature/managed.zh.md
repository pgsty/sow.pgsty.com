---
title: "标准仓库"
linkTitle: "标准仓库"
description: "标准仓库是 SOW 在工作区里维护的仓库：它为什么把每个 Dist 应包含什么与客户端实际看到什么分开记录；工作区、仓库与 Dist 如何组织；以及 add、rm、build 的工作流程。"
categories: [Feature]
tags: [standard-repository, repository, dist, generation]
url: "/zh/docs/feature/managed/"
weight: 300
icon: fa-solid fa-sitemap
---

在简易仓库里，目录中有什么文件，仓库就是什么，这是唯一的事实来源。只要有别的东西负责决定目录里该放什么，这样没问题，
但它表达不了意图：你没法说“el9 收录这些包，每个包保留最新两个版本”；想移除一个包，就得删掉文件，而缓存了旧索引的客户端可能还在请求它；
改动之后，也没有任何东西告诉你客户端看到的是不是你想发布的内容。

**标准仓库** 把这份意图记录成数据。它是 SOW 在工作区里维护的仓库：一个共享的包池，若干具名的软件包集合（称为 Dist，例如 `el9`、`trixie`），
还有构建记录、签名与发布。标准仓库用 `sow repo new` 创建。SOW 为每个标准仓库记录两种状态：

- **期望状态** 是每个 Dist 应包含的内容：你加入的包，再经过该 Dist 的排除规则和版本上限筛选。
- **构建状态** 是客户端看到的内容：最近一次完成的构建，记录为一个 **构建快照（Generation）**，附带它写出的每个文件的清单。

`sow add` 和 `sow rm` 修改期望状态，构建再把它变成新的构建快照。使用 `--skip` 暂存的成员变更要等构建才出现在索引中。构建涉及多个 Dist 时，各 Dist 的公开目录逐个切换。
移除一个包，会让它从下一次构建的索引中消失，但文件仍留在包池里，直到不再有任何构建、保留、恢复或发布记录需要它。
两种状态都有记录，所以 `sow status` 随时能告诉你仓库是否需要构建。
它与[简易仓库](/zh/docs/feature/plain/)的对比见[核心概念](/zh/docs/start/concepts/#plain-or-managed)。

<span id="三个层级" data-td-print-local></span>
<span id="工作区仓库与-dist" data-td-print-local></span>

## 工作区、仓库与 Dist {#workspace-repository-and-dist}

```text
工作区
└── 仓库
    └── Dist（软件包集合）
        └── 架构视图
```

**工作区** 是 `sow init` 创建的目录，可以容纳多个标准仓库。每一层都是某件事的边界：

| 层级 | 是什么的边界 | 包含 |
|---|---|---|
| 工作区 | 配置与加锁 | `sow.yml`、私有 `.sow/` 状态、允许的架构族 |
| 仓库 | 存储、历史与发布 | 一个包池、其中的 Dist、一个 SQLite 数据库、构建快照、发布状态 |
| Dist | 包的选择 | 一组有名字的包，格式为 `rpm` 或 `deb` 之一，有自己的排除规则和版本上限 |
| 架构视图 | 一类客户端读取的内容 | Dist 在某一种架构下的索引 |
{.wide .expand}

**标准仓库** 是对外服务的单位，也是历史的单位。客户端读取的一切，即 `pool/` 加 `dists/`，都在一个仓库目录下；
构建其中任何一个 Dist，都会推进这个仓库的构建快照。不同仓库之间从不共享包文件、历史或清理，
所以生命周期不同的内容，例如基础设施工具和数据库扩展，应各自放在独立的仓库里。

**Dist** 是选择的单位。同一个包可以属于同一仓库的多个 Dist，不需要再复制一份文件。
一个 Dist 只有一种格式，因为 RPM 和 APT 客户端读取的索引不同；一个仓库里可以同时有两种格式的 Dist。
`el9`、`trixie`、`el9-beta` 这样的名字是你自己起的标签：SOW 不会拿它们去核对操作系统，也不会在它们之间建立版本晋级流程。

**架构视图** 由 Dist 派生。每个配置的架构都有自己的索引；架构无关包（RPM 的 `noarch`、DEB 的 `all`）在 Dist 里只有一份成员关系，
却会出现在每个适用的视图中。一份文件如何同时服务所有视图，见[包池与视图](/zh/docs/feature/views/)。

<span id="磁盘布局" data-td-print-local></span>
<span id="公开文件与私有状态" data-td-print-local></span>

## 公开文件与私有状态 {#public-files-and-private-state}

```filetree
/srv/repo/                 # 工作区
├── sow.yml                # 你编辑的配置
├── .sow/                  # 私有：数据库、锁、日志、待入池的包
│   ├── demo.db
│   └── demo/
└── demo/                  # 仓库：对外提供这个目录
    ├── pool/
    └── dists/
```

对外服务或发布完整的仓库目录，这里是 `/srv/repo/demo/`；`sow.yml` 和 `.sow/` 不要放进 Web 根目录。
这三部分是一体的：要备份一个能继续工作的工作区，就同时复制配置、私有状态和包文件。全部路径见[仓库布局](/zh/docs/reference/layout/)。

<span id="sowyml-驱动一切" data-td-print-local></span>
<span id="protected-仓库" data-td-print-local></span>
<span id="创建与配置" data-td-print-local></span>

## 创建与配置 {#create-and-configure}

```bash
sow init /srv/repo
sow repo new demo -C /srv/repo
sow dist new el9 --format rpm -r demo -C /srv/repo
sow dist new trixie --format deb -r demo -C /srv/repo
```

`init` 写出的配置使用 `schema: sow/v3`，架构族为 `x86_64` 和 `aarch64`，不会创建任何仓库。
之后由仓库与 Dist 的生命周期命令替你维护 `sow.yml`；执行完上面的命令后，它的内容是：

```yaml
schema: sow/v3
architectures:
  - x86_64
  - aarch64
repos:
  demo:
    signing:
      rpm:
        packages:
          mode: never
    dists:
      el9:
        format: rpm
      trixie:
        format: deb
```

其余设置，包括架构限制、排除规则、版本上限、签名和发布目标，都通过编辑 `sow.yml` 完成。每次编辑后检查一遍：

```bash
sow config check -C /srv/repo
sow config show --all -C /srv/repo
```

`config check` 拒绝未知字段，把配置与已初始化的状态相互比对，并解析签名引用；`config show` 展开默认值，打印实际生效的设置，`--all` 则覆盖整个工作区。
配置中可以用 `amd64`、`arm64` 代替 `x86_64`、`aarch64`，DEB 索引仍使用 Debian 的原生名称。全部字段见 [`sow.yml` 参考](/zh/docs/reference/config/)。

要防止某个仓库被删除，给它设置 `protected: true`。它会阻止 `sow repo rm`，带 `-f` 也不行，但包和 Dist 的修改照常可用。

<span id="空-dist-也有合法协议发布面" data-td-print-local></span>
<span id="期望状态与构建状态" data-td-print-local></span>

## 期望状态与构建状态 {#desired-state-and-built-state}

`add` 和 `rm` 通常会在一条命令里同时更新期望状态并构建受影响的 Dist。批量操作时，传入 `--skip` 只记录改动，最后统一构建一次：

```bash
sow add ./incoming/ -C /srv/repo -r demo -d el9 --skip
sow status -C /srv/repo -r demo
sow build -C /srv/repo -r demo
sow check -C /srv/repo -r demo
```

在这几条命令之间，两种状态的差别清晰可见。`status` 报告仓库为 `dirty`，新包文件仍处于待入池状态；
`sow where` 显示某个包在 `el9` 中是期望成员，但还没有构建进去：

```console
sow status -C /srv/repo -r demo
repository=demo status=dirty ready_to_copy=false revision=1 generation=2 dirty_dists=el9 pending=2/38040 locked=false

sow where epel-release -C /srv/repo
reference="epel-release" locations=1
repository=demo coordinate="rpm:epel-release-0:7-5.noarch" sha256:d6f332ed157de1d42058ec785b392a1cc4b5836c27830af8fbf083cce29ef0ab dists=el9 built_dists=
```

执行 `sow build` 之后，`built_dists=el9` 与 `dists=el9` 一致，状态变为 `clean`。

仓库处于 dirty 状态时，公开目录里仍是上一个构建快照，所以你准备下一次构建期间，客户端始终能拿到一致的索引。
新包文件先放在私有目录 `.sow/<repo>/pending/` 里，构建时才移入包池。在 `sow.yml` 里修改某个 Dist 的策略、架构或签名设置，也会让它变成 dirty，
所以这类编辑之后要运行 `sow build`。

Dist 永远有索引。新建的 Dist 会立即为每个架构获得有效的空索引，配置了元数据签名时也会签名；移除最后一个成员后，留下的是空索引而不是没有索引，
所以配置了这个 Dist 的客户端看到的是一个空仓库，而不是报错。被移除的包，其文件仍留在 `pool/` 里，供更早的构建快照、恢复记录和发布目标使用；
等到它们都不再引用，再由 [`sow gc`](/zh/docs/command/gc/) 删除。

<span id="发现哪个工作区" data-td-print-local></span>
<span id="查找工作区" data-td-print-local></span>
<span id="选择哪个仓库哪个-dist" data-td-print-local></span>
<span id="选择仓库与-dist" data-td-print-local></span>
<span id="select-a-repository-and-dist" data-td-print-local></span>

## 查找工作区 {#find-the-workspace}

除 `sow init` 之外，工作区命令查找工作区的方式和 Git 查找仓库一样：从当前目录向上搜索 `sow.yml`（或 `sow.yaml`），找不到再从 `$SOW_DIR` 开始找。
`-C DIR` 会用 `DIR` 取代这两个起点。它只改变 SOW 从哪里找，不改变进程的工作目录，所以相对路径的包仍然相对于你当前所在的位置：

```bash
sow add ./build/example.rpm -C /srv/repo -r demo -d el9
```

省略 `-r` 和 `-d` 时，起点目录还决定使用哪个仓库和 Dist：SOW 选择包含起点目录的那个，或者唯一的那个。
仍然无法确定时，命令以退出码 `2` 停止并列出候选，而不是自己猜。`build`、`check` 和 `status` 默认覆盖仓库中的所有 Dist，可以用 `-d` 缩小范围。
完整规则见[工作区发现](/zh/docs/command/#workspace-discovery)、[仓库选择](/zh/docs/command/#repository-selection)
和 [Dist 选择](/zh/docs/command/#dist-selection)。简易仓库命令 `sow create` 和 `sow prune` 从不查找工作区。

<span id="状态数据库与软件包事实" data-td-print-local></span>
<span id="init-只做收敛不做重置" data-td-print-local></span>
<span id="重复初始化与升级" data-td-print-local></span>

## 重复初始化与升级 {#repeat-initialization-or-upgrade}

`sow init` 只做收敛，不做重置。如果你手工在 `sow.yml` 里声明了仓库或 Dist，就再运行一次 `init`：
它会初始化缺失的对象，对已有对象只做检查，绝不重置它们的构建快照。如果它初始化了一部分对象后失败，会以退出码 `3` 结束并报告已完成的内容；
修正错误后再运行一次即可。给已有 Dist 新增架构后，运行 `sow build` 生成新视图。

升级已有工作区，请按[升级步骤](/zh/docs/start/install/#upgrade-to-0100)操作。SOW 0.5.0 至 0.9.1 创建的工作区已经使用与 0.10.0 相同的数据库 schema（v13）。
对于 0.2.0 至 0.4.0 创建的工作区，先备份完整工作区，再运行 [`sow repo migrate`](/zh/docs/command/repo/#sow-repo-migrate)。不要手工修改 SQLite 的 schema 版本。

## 细节 {#details}

### 查找工作区的边界情况 {#discovery-edge-cases}

- SOW 使用找到的第一个配置文件，即使它有错误，也不会跳过它继续往上找。
- 指定 `-C DIR` 时，只从 `DIR` 开始找，不会回退到当前目录或 `$SOW_DIR`。
- 起点可以是符号链接，但搜索沿着给定路径本身向上，而不是沿着链接目标。工作区内的符号链接会使隐式选择仓库和 Dist 失效（退出码 `2`）；
  请改用物理路径，或显式传入 `-r` 和 `-d`。

### 缓存的包信息 {#cached-package-facts}

仓库数据库还缓存了解析后的包信息，后续构建可以连同文件指纹一起复用，不必重新解析每个包。
`sow check` 则会读取全部包字节并计算哈希，因此它才是完整的一致性检查。

### 移除已发布的 Dist 或架构 {#removing-a-published-view}

只要成员关系或构建状态还引用某个架构，SOW 就拒绝从 `sow.yml` 中删除它。
某个已配置的发布目标一旦发布过某个 Dist 或架构视图，SOW 还会拒绝任何会撤下该目标客户端入口（例如 `repomd.xml` 或 `Release`）的 `dist rm`、架构删除或构建（退出码 `6`），
因为发布流程从不删除目标上仍在使用的入口。要下线这样的视图，先从 `targets:` 中移除该目标，再移除视图，然后把缩减后的仓库发布到一个使用新前缀的目标；
见[移除已发布视图](/zh/docs/command/publish/#removing-a-published-view)。

<span id="继续阅读" data-td-print-local></span>

接下来，[成员策略](/zh/docs/feature/policy/)介绍排除规则与版本上限，[事务与恢复](/zh/docs/feature/transactions/)介绍命令被中断时会发生什么。
