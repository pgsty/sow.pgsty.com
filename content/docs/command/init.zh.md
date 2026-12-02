---
title: "sow init"
linkTitle: "init"
description: "为标准仓库创建工作区，或者把 sow.yml 中已声明但尚不存在的仓库和 Dist 创建出来。"
categories: [Command]
tags: [cli, standard-repository, config]
url: "/zh/docs/command/init/"
aliases: ["/docs/reference/cli/init/"]
weight: 200
icon: fa-solid fa-seedling
---

`sow init` 把一个目录变成工作区，用来存放一个或多个[标准仓库](/zh/docs/start/concepts/#plain-or-managed)：它创建私有状态目录 `.sow/`，并读取已有的 `sow.yml` 或 `sow.yaml`。两个配置文件都不存在时，才写入默认的 `sow.yml`。
如果配置里已经声明了仓库和 Dist，它会把缺少的那些创建出来。所以你可以先写好 `sow.yml`（或者把它放进版本控制），
再让 `init` 把其中描述的一切建好。它随时可以重复运行。只想给已有工作区加一个仓库或 Dist 时，
[`sow repo new`](/zh/docs/command/repo/) 和 [`sow dist new`](/zh/docs/command/dist/) 针对单个对象做同样的事。

## 语法 {#synopsis}

```text
sow init [DIR] [--json] [--passfile PATH]
```

`DIR` 默认为当前目录。`init` 用位置参数接收目录，不接受 `-C/--workdir`。已有工作区使用 `sow.yml` 或 `sow.yaml` 均可。

## 参数 {#options}

| 参数 | 说明 | 默认 |
|---|---|---|
| `--passfile PATH` | [本次签名的口令文件](/zh/docs/reference/config/#passfile) | 单个密钥配置，然后 `SOW_GPG_PASSFILE` |
| `--json` | 输出 JSON | false |
| `-h, --help` | 显示帮助 | — |
{.wide .expand}

<span id="description" data-td-print-local></span>

## 示例 {#examples}

在当前目录创建一个空工作区：

```console
sow init .
initialized /srv/repo: config_created=true repositories_initialized=0 dists_initialized=0
```

```console
cat sow.yml
schema: sow/v3
architectures:
  - x86_64
  - aarch64
```

```console
ls -a /srv/repo
.  ..  .sow  sow.yml
```

`.sow/` 存放私有状态、锁和恢复记录，目录权限为 `0700`。通过 HTTP 对外提供的是各仓库目录，`.sow/` 永远不要暴露出去。

然后手动添加仓库和 Dist：

```bash
sow repo new infra
sow repo new pgsql
sow dist new el9 --format rpm -r pgsql
sow dist new trixie --format deb -r pgsql
```

也可以装上一份放在版本控制里的配置，初始化其中声明的全部对象，再做一次校验：

```bash
install -m 0644 sow.yml /srv/repo/sow.yml
sow init /srv/repo
sow config check -C /srv/repo
```

## 幂等规则 {#idempotence-rules}

新配置使用 `schema: sow/v3`，架构为 `x86_64` 和 `aarch64`，不声明任何仓库。已有配置不会被改写：`init` 只创建尚不存在的已声明对象，
没有东西可建时计数全部为零。目录不必为空，只要已有文件不和 SOW 保留的路径冲突即可。

<span id="收敛已声明的配置" data-td-print-local></span>

## 应用已声明的配置 {#converging-a-declared-configuration}

`sow.yml` 描述了仓库和 Dist 时，`init` 会为它们创建目录树、SQLite 数据库和空索引，已经存在的对象直接跳过。计数器说明这次运行创建了什么：

```yaml
schema: sow/v3
architectures: [x86_64, aarch64]

repos:
  pgsql:
    dists:
      el9:
        format: rpm
        limit: 1
        exclude:
          - kind: [debuginfo, debugsource]
      trixie:
        format: deb
  infra:
    protected: true
    dists:
      el9:
        format: rpm
```

```console
sow init .
initialized /srv/repo: config_created=false repositories_initialized=2 dists_initialized=3
```

```console
sow repo ls
NAME	PROTECTED	DISTS	GENERATION	STATUS	PACKAGES	MEMBERSHIPS
infra	true	1	1	clean	0	0
pgsql	false	2	2	clean	0	0
```

每个新 Dist 立刻就有合法的空索引，所以在放入软件包之前就可以把客户端指向它：RPM Dist 在每个架构视图里有一个空的 `repodata/`，
DEB Dist 有空的 `Packages` 与 `Packages.gz`、`by-hash` 条目和一个 `Release` 文件。

第二次运行不会改变任何东西：

```console
sow init . --json
{"schema":"sow.cli/v1","command":"init","ok":true,"repository":null,"operation":null,"result":{"workspace":"/srv/repo","config_created":false,"repositories_initialized":0,"dists_initialized":0,"existing":["sow.yml"]},"errors":[]}
```

## 锁与恢复 {#locking-and-recovery}

`init` 会等待工作区中的其他写操作结束，没有超时选项。`init` 被中断后，在同一目录再运行一次即可。
SOW 先完成或回滚被中断的操作，补回 `.sow/repo-locks/` 下缺失的仓库锁文件，再初始化剩余的已声明对象。

如果一个已有内容的 `.sow/` 丢了 `.sow/workspace.lock`，`init` 会以完整性错误停止，而不是去猜是否还有写操作在运行。
停止所有写操作，创建一个权限为 `0600` 的空 `.sow/workspace.lock`，然后重新运行 `sow init`。

## 退出码 {#exit-codes}

| 代码 | 触发条件 |
|---|---|
| `0` | 工作区初始化完成，或已经初始化（空操作） |
| `1` | 写入配置或状态目录时发生运行时 I/O 错误 |
| `2` | 用法错误，或已有的 `sow.yml` 无法解析或校验失败 |
| `3` | 部分成功：部分已声明的仓库/Dist 已提交，至少一个失败 |
| `5` | 工作区日志无法恢复到终态，或已有内容的 `.sow/` 丢失了 `workspace.lock` |
| `6` | 已有文件与 SOW 保留路径冲突，或某个已声明仓库的数据库需要先运行 `sow repo migrate` |
{.wide .expand}

## 参见 {#see-also}

- [第一个标准仓库](/zh/docs/start/workspace/) —— 逐步操作示例
- [标准仓库](/zh/docs/feature/managed/) —— 三层模型
- [sow.yml 配置参考](/zh/docs/reference/config/) —— 全部配置键
- [sow repo](/zh/docs/command/repo/) 与 [sow dist](/zh/docs/command/dist/)
- [仓库布局](/zh/docs/reference/layout/) —— `.sow/` 里有什么
