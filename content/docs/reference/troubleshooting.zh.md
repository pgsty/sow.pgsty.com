---
title: "故障处理"
linkTitle: "故障处理"
description: "根据报错信息、状态值、退出码或客户端故障，找到原因和修复命令。"
url: "/zh/docs/reference/troubleshooting/"
categories: [Reference]
tags: [cli, recovery, troubleshooting]
weight: 80
icon: fa-solid fa-wrench
---

在下表中找到你看到的现象，跳到对应小节：每节说明可能的原因和修复命令。
示例中的工作区是 `/srv/sow`，仓库是 `pgsql`，发布目标是 `prod`，请换成实际名称。

动手修改之前，先收集状态。`status` 告诉你仓库处于 `clean`、`dirty`、`recovering` 还是 `error`；`log` 列出最近的操作以及哪一个失败了。
错误消息沿用 SOW 的内部名称：工作区命令（操作标准仓库的命令）的错误大多在错误分类之后带有 `managed:`，例如 `operation rejected: managed: operation rejected: …`；
操作简易仓库的 `create`、`prune` 的错误以 `plain:` 开头。

```bash
sow version
sow status -C /srv/sow -r pgsql
sow log -C /srv/sow -r pgsql
```

| 现象 | 跳转 |
|---|---|
| `configuration error`，或 `config check` 返回 `2`、`6` | [配置被拒绝](#the-configuration-is-rejected) |
| `status` 显示 `dirty`；`check` 返回 `5` 但没有指出损坏的文件 | [状态显示有待构建变更](#status-shows-pending-changes) |
| `status` 显示 `recovering`，命令以 `130` 退出，或进程被杀掉 | [命令执行中断](#a-command-was-interrupted) |
| 退出码非零，但输出列出了已提交的包或新的构建快照（Generation） | [已提交变更后的错误](#errors-after-a-committed-change) |
| `publish` 报告目标 `already bound` | [发布目标配置发生变化](#target-configuration-changed) |
| 退出码 `5`，并报告 `a target publication must roll forward`、`write-active publication attempt` 或 `unfinished ... report` | [发布与目标端 GC 互相等待](#publication-and-target-gc-wait-for-each-other) |
| 退出码 `6`，并报告 `mutation would withdraw published pointer` | [变更会撤下已发布的文件](#a-change-would-withdraw-a-published-file) |
| 写命令卡住不动，或返回 `4` | [命令等待锁](#a-command-waits-for-a-lock) |
| 弹出口令输入框、`signing credential is unavailable`，或密钥 `unusable for signing` | [签名密钥要求输入口令或无法解锁](#signing-password) |
| `add`、`build` 或 `check` 拒绝某个包文件、签名或路径 | [其他校验失败](#other-validation-failures) |
| `dnf`、`yum` 或 `apt` 无法同步、安装，或拿到旧内容 | [客户端报错](#client-errors) |
| `repository schema migration required`，或刚升级完就出问题 | [升级之后](#after-upgrading) |
{.wide .expand}

## 配置被拒绝 {#the-configuration-is-rejected}

所有工作区命令都先读取 `sow.yml`，这里出一个错，所有命令都会停下。单独运行检查，查看第一个问题及其指向的字段：

```bash
sow config check -C /srv/sow
```

退出码 `2` 表示文件本身有误：YAML 语法错误、未知字段（多半是拼写或缩进错了）、名称不合法，或取值超出规则。
退出码 `6` 表示文件合法，但与已记录的状态矛盾，或解析不出签名密钥。最常见的原因是手工从文件里删掉了仓库或 Dist，
或者移除了仍被包或已构建快照使用的架构。先把删掉的内容加回去；要删除仓库或 Dist，改用 `sow repo rm` 或 `sow dist rm`。
改了 Dist 的 `format` 会返回 `5`，Dist 一旦创建，格式就不能再变。每个字段的规则见[配置参考](/zh/docs/reference/config/)。

## 状态显示有待构建变更 {#status-shows-pending-changes}

`status` 报告 `dirty` 并列出 `dirty_dists`，`check` 返回 `5`，但实际上没有任何损坏。原因是 `add --skip`、`rm --skip` 或配置修改
已经提交了期望状态，但还没有构建。客户端拿到的仍是上次构建的索引：内容一致，但不是你声明的状态。构建并检查：

```bash
sow build -C /srv/sow -r pgsql
sow check -C /srv/sow -r pgsql
```

本地构建只更新工作区。还要更新已配置的发布目标时，再运行 `sow publish prod -C /srv/sow`。各状态字段见 [`sow status`](/zh/docs/command/status/)。

<span id="命令执行中断" data-td-print-local></span>

## 命令执行中断 {#a-command-was-interrupted}

命令以 `130` 退出、被杀掉或遇到断电，`status` 可能显示 `recovering`。标准仓库在应用每项变更之前先写日志，
所以被中断的操作会一直挂起，直到之后某条命令把它完成或回滚。先修复诊断中报告的问题（磁盘满、输入文件缺失、存储不可达），
再运行能恢复该操作的命令：

| 被中断的命令 | 运行 |
|---|---|
| `sow create`（简易仓库） | 原命令，保留相同的 `--pigsty`、`--metadata-timestamp` 和签名选项 |
| `sow prune`（简易仓库） | 原命令，保留相同的 `--protect` 和 `--metadata-timestamp` 选项 |
| `add`、`rm`、Dist 修改或 `build` | `sow build -C /srv/sow -r pgsql`；已提交的期望状态变更仍属于待构建内容 |
| `init`、`repo new` 或 `repo rm` | 再次运行同一条生命周期命令 |
| 本地 `gc` 或 `retain rm` | 再次运行 `sow gc` 或 `sow retain rm GENERATION` |
| R2 目标端删除 | `sow gc prod --delete` |
| `publish` | `sow publish prod`，见下文 |
{.wide .expand}

如果恢复过程需要用受口令保护的密钥签名元数据，需要再次提供口令：日志从不保存口令。在恢复命令上使用 `--passfile PATH`
或 `SOW_GPG_PASSFILE`；单个密钥的 `passfile` 设置照常生效。`init`、`repo new` 或 `repo rm` 尚未恢复时不要编辑 `sow.yml`：
恢复时会把文件与日志比对，文件既不是旧版本也不是新版本时，恢复会以完整性错误停止。详见[口令文件](/zh/docs/reference/config/#passfile)。

发布中断时，先恢复对存储和公开 endpoint 的访问，再对同一目标运行发布。SOW 会继续之前保存的发布尝试，而不是从头开始：

```bash
sow publish prod -C /srv/sow
```

发布尝试记录提交意图之前，可以用 `sow publish prod --abort -C /srv/sow` 放弃它。记录提交意图之后，只能重新运行 `publish` 完成它，
此时 `--abort` 返回 `6`，与没有可放弃的发布尝试时相同。发布完成之前，本地变更和目标端 GC 都会等待它，
见[发布与目标端 GC 互相等待](#publication-and-target-gc-wait-for-each-other)、[`publish`](/zh/docs/command/publish/) 和[事务与恢复](/zh/docs/feature/transactions/)。

## 已提交变更后的错误 {#errors-after-a-committed-change}

命令以非零码退出，输出里却列出了已接受的包或新的构建快照。数据库提交与随后的维护（检查点、清理）是两个独立步骤，
后者可能在前者成功之后失败。SOW 会把已提交的内容报告为已提交，而不是已回滚。查看命令结果和 `sow status`，
用 `sow log` 查看对应操作，再运行诊断中指出的命令。确认结果之前，保留原始输入文件。

## 发布目标配置发生变化 {#target-configuration-changed}

`sow publish` 以退出码 `1` 失败，并报告以下消息之一：

- `already bound with different mutable configuration; rerun publish with --rebind after operator review`
- `already bound to different storage or prefix; configure a new target name`

首次发布时记录了目标的绑定，而现在的 `sow.yml` 与之不符。对照文件确认是否是有意修改。
如果确实要修改目标名称、`public_endpoint` 或 `max_cache_ttl`，确认这次变更：

```bash
sow publish prod --rebind -C /srv/sow
```

仓库、Provider、endpoint、region、bucket 或 prefix 发生变化时不能重新绑定，需要用新名称配置一个新目标。
修改 TTL 之前，先完成尚未结束的目标端维护。详见[修改发布目标](/zh/docs/reference/config/#publication-targets)。

## 发布与目标端 GC 互相等待 {#publication-and-target-gc-wait-for-each-other}

发布依据的是一份冻结的本地目录树计划，而发布和目标端 GC 都会改变目标上的内容。因此，未完成的发布会阻塞本地变更和目标端 GC，
未完成的目标端 GC 报告会阻塞发布。这些情况都返回退出码 `5`，并指出完成挂起工作所需的命令：

| 消息 | 报告者 | 运行 |
|---|---|---|
| `a target publication must roll forward before Repository bytes can change` | `add`、`rm`、`build`、`dist new`/`rm`、`repo rm`、`init` | `sow publish prod`；记录提交意图之前也可以 `sow publish prod --abort` |
| `target "prod" has write-active publication attempt ...` | `gc prod` | `sow publish prod`；记录提交意图之前也可以 `--abort` |
| `target "prod" has an unfinished candidate report; resume with gc prod` | `publish prod` | `sow gc prod` |
| `target "prod" has an unfinished conditional-delete report; resume with gc prod --delete` | `gc prod`（R2） | `sow gc prod --delete` |
{.wide .expand}

完成之后，再重新运行被阻塞的命令。

## 变更会撤下已发布的文件 {#a-change-would-withdraw-a-published-file}

`dist rm`，或会撤下已发布 RPM 架构视图或元数据签名的 `build`，以退出码 `6` 失败，并报告
`mutation would withdraw published pointer "dists/..." from configured target "prod"`。
目标已发布的快照会保护仓库入口及对应签名文件的路径。按摘要命名的索引仍可正常轮换。
要继续这项变更，先停用该目标（从 `sow.yml` 中删除），或把它换成新的目标和前缀，再重新执行。想撤销的话，恢复原来的设置即可，仓库会回到已构建的状态。

## 命令等待锁 {#a-command-waits-for-a-lock}

写命令卡住不动，或者在使用 `--no-wait`、`--timeout` 时返回 `4`。另一个 SOW 进程持有工作区或仓库的写锁，而写命令默认会无限期等待。
`sow status` 无需等待该写者，就能报告 `locked=true`。等另一条命令结束，或者通过正常的进程控制方式停止它，然后重试。

脚本中可用 `--no-wait`（`-N`）立即返回，或用 `--timeout 30s`（`-T 30s`）限定等待时间。这两个选项只适用于写命令，
不适用于 `init` 和读命令。需要一致快照的读命令会一直等待写者，直到你取消它。

不要删除锁文件：SOW 通过这些固定路径协调各个进程。如果已有数据的工作区丢失了 `.sow/workspace.lock`：

1. 停止该工作区的所有 SOW 进程和定时任务。
2. 以工作区所有者身份，独占创建一个权限为 `0600` 的空文件 `.sow/workspace.lock`。
3. 运行 `sow init /srv/sow`，再重启任务。
{.steps .td-steps-compact}

锁模型见[事务与恢复](/zh/docs/feature/transactions/#locks-and-waiting)。

## 软件包、签名或路径校验失败 {#a-package-signature-or-path-fails-validation}

### 签名密钥要求输入口令或无法解锁 {#signing-password}

签名时弹出口令输入框，或者报 `signing credential is unavailable`、`passfile ... is empty`，或者元数据密钥 `unusable for signing`。
加密密钥文件的口令错误或缺失时，报错正是最后这一种。SOW 依次从 `--passfile PATH`、该密钥的 `passfile`、`SOW_GPG_PASSFILE` 取口令，
请检查实际生效的那个来源：

- **路径。** 命令行和环境变量中的相对路径以进程当前目录为基准，与 `-C` 无关；`sow.yml` 中的路径以工作区根为基准。
  `SOW_GPG_PASSFILE` 为空会报错，与未设置不是一回事。
- **内容。** 单行、非空；可选的 UTF-8 BOM 与末尾一个 LF 或 CRLF 会被移除，空格和制表符都算口令。文件不是 shell 脚本，也不是 `NAME=value` 赋值。
  支持普通文件、符号链接和命名管道（写入端有 2 秒时限）。
- **不回退。** 选中的来源有问题时直接失败，不会改用其他来源或弹出输入框。外部 GPG 需要 agent 允许 loopback 模式，硬件密钥仍可能要求自己的确认操作。
- **简易仓库。** `sow create` 只有指定 `--sign-with` 才会签名，仅设置环境变量不会启用签名。

`config check` 会解锁元数据密钥，并对外部 GPG 元数据签名做试签，因此能发现元数据口令错误。对 RPM 包密钥，它只检查格式、工具和私钥是否可用；
口令是否正确，要用一次真正需要签包的构建来确认。`check` 只验证公开签名，从不读取口令。完整约定见[口令文件](/zh/docs/reference/config/#passfile)。

### 其他校验失败 {#other-validation-failures}

根据报错中的文件和检查阶段定位：

| 错误 | 原因与处理 |
|---|---|
| 同一包池路径对应不同字节 | 已有另一个包使用了这个文件名。比较两者；内容不同就用新的版本号和文件名。把文件换到别的输入目录不会改变它的包池 URL。 |
| 文件名仅大小写不同 | 大小写别名不能产生第二个包池 URL。沿用已记录的拼写。 |
| 包池文件丢失或被修改 | 从匹配的备份恢复原始字节，再运行 `sow check`。 |
| 签名密钥不可用 | 检查配置的密钥、私钥访问权限、GPG agent 和密钥有效期，修正后重新构建。 |
| RPM 不满足信任策略 | 用 `key` 和 `trusted_keys` 核对包签名。详见[仓库签名](/zh/docs/tutorial/signing/)。 |
{.wide .expand}

`sow check` 只报告完整性错误，从不改写损坏的数据。排查时保留报错中的路径和操作 ID。
哪些文件属于包池、生成的索引和私有状态，见[仓库布局](/zh/docs/reference/layout/)。

## 客户端报错 {#client-errors}

| 客户端现象 | 原因与处理 |
|---|---|
| 从公开 URL 拿到旧内容或 404 | 检查 HTTP 根目录、URL 前缀、缓存设置和 `max_cache_ttl`，然后重新发布。 |
| `dnf reposync` 拒绝包路径 | 标准仓库 RPM 视图中的包路径指向 `../../../pool/`，超出了 `reposync` 允许的目录。用 [`sow export rpm-leaf`](/zh/docs/command/export/) 生成自包含副本。 |
| 切换生成工具后，EL7 `yum` 仍显示旧的包列表 | EL7 会把元数据时间戳与缓存比较。换一个新的仓库 ID 或清理它的缓存，见[已有 EL7 缓存](/zh/docs/reference/compatibility/#existing-el7-caches)。 |
| 模块化包被过滤，或 `dnf module install` 失败 | SOW 不生成模块元数据。普通安装时设置 `module_hotfixes=1`，需要模块时保留能提供模块元数据的工具，见 [RPM 的 XML 与 SQLite 元数据](/zh/docs/reference/compatibility/#xml-and-sqlite-rpm-metadata)。 |
| 某个工具要求 `primary_db` | SOW 只生成 XML 元数据。YUM 会退回读取 XML；其他工具需要支持 XML 输入或另行转换。 |
{.wide .expand}

切换主机之前，先用实际的客户端配置测试一遍；两种格式的客户端配置见[服务与发布](/zh/docs/tutorial/serving/)。

## 升级之后 {#after-upgrading}

以下问题只出现在由旧版 SOW 创建的工作区上。先按[升级说明](/zh/docs/start/install/#upgrade-to-090)操作，其中包括备份和 `max_cache_ttl: 0s` 的检查。

### 数据库需要迁移 {#the-database-needs-migration}

0.5.0 至 0.9.1 创建的仓库已经使用与 0.10.0 相同的 schema v13。0.2.0、0.3.0、0.4.0 创建的仓库依次使用 v8、v10、v12，都需要先迁移。在这些工作区中，0.10.0 的 `sow status` 可以读取 v12，读取 v8 或 v10 时会返回 `5`。`sow build` 和 `sow init` 遇到这三种旧 schema 都会返回 `6`，提示先迁移。

停止所有写入，备份完整工作区并保留硬链接，再对每个仓库运行以下命令。

```bash
sow repo migrate pgsql -C /srv/sow
sow build -C /srv/sow -r pgsql
sow check -C /srv/sow -r pgsql
```

### 旧版本遗留问题 {#leftovers-from-older-releases}

- **0.7.1 中断的本地 GC 计划**，其中 `manifest` 数组为空：再次运行 `sow gc`，0.10.0 会直接继续执行。
- 由 SOW 0.5 或 0.6 从 C2 布局迁移的仓库，在后续构建后报告 **迁移锚点目标无效**：当前版本会自动恢复。
- **C2 迁移暂存残留阻塞本地 GC**：重新运行 `sow repo migrate pgsql -C /srv/sow`。SOW 无法证明可以安全删除的文件会保留在
  `.sow/pgsql/abandoned/` 下并报告位置，删除前请先检查。
