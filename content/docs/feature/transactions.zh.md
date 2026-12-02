---
title: "事务与恢复"
linkTitle: "事务与恢复"
description: "查看中断后的仓库状态，恢复未完成的操作，了解本地构建如何逐个切换 Dist。"
categories: [Feature]
tags: [transaction, generation, audit]
url: "/zh/docs/feature/transactions/"
weight: 700
icon: fa-solid fa-shield-halved
---

一次仓库更新要改写很多文件：软件包、各架构的索引、签名，以及客户端最先读取的入口文件（`repomd.xml`、`InRelease`）。
如果更新中途停下，比如按了 Ctrl-C、进程崩溃、磁盘写满，或者两个写者同时运行，靠复制文件再生成索引的脚本可能留下指向不存在软件包的索引，
而且没人说得清仓库现在是什么状态。对于[标准仓库](/zh/docs/start/concepts/#plain-or-managed)，SOW 会在动手之前把每项变更记进日志，每个仓库同时只允许一个写者。构建会先准备软件包，再逐个原子切换 Dist 的完整目录。中断之后，恢复通常只需要一条命令。

<span id="崩溃恢复" data-td-print-local></span>
<span id="恢复中断操作" data-td-print-local></span>

## 恢复中断操作 {#recover-an-interrupted-operation}

先查看记录的状态：

```bash
sow status -r demo
sow log -r demo
```

| `status` | 含义 | 下一步 |
|---|---|---|
| `clean` | 构建状态与期望状态一致，没有待处理的工作 | 交付前运行 `sow check` |
| `dirty` | 已提交的成员或配置变化等待构建 | 运行 `sow build` |
| `recovering` | 有操作没有执行完就停下了 | 按下表运行该操作对应的恢复命令 |
| `error` | 记录的状态或文件需要处理 | 阅读诊断信息，再查看 `sow check` 与 `sow log` |
{.wide .expand}

| 中断的操作 | 恢复命令 |
|---|---|
| `add`、`rm`、`dist new`、`dist rm` 或 `build` | `sow build -r demo` |
| `init`、`repo new` 或 `repo rm` | 重新运行同一条生命周期命令 |
| 发布 | `sow publish TARGET` |
| 本地或目标垃圾回收 | `sow gc -r demo` 或 `sow gc TARGET`；中断的 R2 条件删除用 `sow gc TARGET --delete` 继续 |
| 移除保留的构建快照（Generation） | `sow retain rm GENERATION -r demo` |
| 对简易仓库运行的 `sow create` 或 `sow prune` | 用原来的选项重新运行 |
{.wide .expand}

`add`、`rm`、`build`、`gc` 这类仓库写命令在开始前都会先处理日志中遗留的未完成操作，所以恢复命令通常就是你接下来本来要运行的命令。
只到 `planned` 就中断的操作会被回滚；输入一旦进入暂存（staged），恢复就会把它完成。
本地或目标 `gc` 以及 `retain rm` 会保留已固定的执行计划，重新运行即可完成剩下的清理。
恢复之后，`sow log` 会显示结果。下例中，一次 `add` 在刚记录计划后被强行终止：

```console
sow status -r demo
repository=demo status=recovering ready_to_copy=false revision=3 generation=5 dirty_dists= pending=0/0 locked=false

sow build -r demo
build repository=demo dists=el9 already current (noop) revision=3 generation=00000000000000000005 dirty=false

sow log -r demo
repository=demo operations=7
ID	KIND	STATE	CREATED	UPDATED
7292569097943274424	build	done	2026-11-27T08:38:25Z	2026-11-27T08:38:25Z
5457885375845821029	add	rolled_back	2026-11-27T08:38:20Z	2026-11-27T08:38:25Z
...
```

`rolled_back` 或 `failed` 的操作什么都没有提交，重新运行即可。`done` 或 `done_dirty` 表示操作已经生效；如果是 `done_dirty`，再运行 `sow build`。

先解决导致命令停下的问题，例如输入有误、配置错误或磁盘写满，并且让工作区配置、数据库和 `.sow/` 状态保持配套。
如果恢复过程需要签名元数据，就需要再次提供密钥口令，因为 SOW 从不把口令写进日志：可以传 `--passfile PATH`，
依靠该密钥配置的 `passfile`，或者设置 `SOW_GPG_PASSFILE`（见[口令文件](/zh/docs/reference/config/#passfile)）。
如果待恢复的是 `init`、`repo new` 或 `repo rm`，请通过命令行或环境变量提供口令，不要改动 `sow.yml`，因为恢复时要拿它和日志比对。

本地恢复完成后，运行 `sow check -r demo`。常见原因见[故障处理](/zh/docs/reference/troubleshooting/#a-command-was-interrupted)，
发布恢复见 [`publish`](/zh/docs/command/publish/#abort-and-recovery)。

<span id="不变式" data-td-print-local></span>
<span id="提交顺序" data-td-print-local></span>
<span id="本地构建顺序" data-td-print-local></span>

## 本地构建如何切换 Dist {#local-build-order}

客户端先读取入口文件，再按其中的路径和校验和读取元数据和软件包。为了让入口引用的文件及时就位，本地构建按以下顺序进行。

```text
暂存并校验 Dist → 软件包就位于 pool/ → 逐个切换 Dist 目录 → 记录仓库构建快照
```

1. 在同一文件系统上为各个待构建的 Dist 生成完整目录，包括架构视图、索引、客户端入口和已配置的签名。暂存目录还会带上上一版按校验和命名的 RPM 元数据和 APT by-hash 索引。
2. 将新软件包放入公开的 `pool/`。此时客户端仍可读取旧的 Dist 目录。
3. 逐个原子交换暂存目录与公开的 `dists/<dist>/`，每个 Dist 的架构视图、索引、入口和签名随目录一起切换。
4. 所有相关 Dist 切换完成、公开目录校验通过后，记录仓库的构建快照（Generation）。
{.steps .td-steps-compact}

一次构建涉及多个 Dist 时，读者在切换期间可能看到不同批次的 Dist。刚读到旧入口的客户端仍可按旧摘要获取上一版元数据。要保留更早的构建，见 [`sow retain`](/zh/docs/command/retain/)。

`sow build` 更新本地目录。向在线目标交付已检查的构建，请用 [`sow publish`](/zh/docs/command/publish/)。它按阶段传输对象，先传软件包及元数据，再更新客户端入口。

<span id="两类持久日志" data-td-print-local></span>
<span id="操作生命周期" data-td-print-local></span>
<span id="sow-记录什么" data-td-print-local></span>

## SOW 记录什么 {#what-sow-records}

| 记录 | 位置 | 用途 |
|---|---|---|
| 工作区生命周期日志 | `.sow/workspace-ops/active.json` | 协调配置与仓库的创建、删除 |
| 仓库操作日志 | `.sow/<repo>.db` | 记录本地成员变更、构建与维护 |
| 发布状态 | `.sow/<repo>.db` | 记录目标绑定、固定的发布计划和进度 |
{.wide .expand}

每个仓库操作在动手之前先把预定范围写进日志，然后随着 `planned → staged → applied → built → done` 逐步记录进度。
恢复时决定回滚还是完成，依据的就是这份记录，`sow log` 显示的也是它。
用 `sow log OPERATION -r demo` 查看某个操作的状态转换和时间。

<span id="锁模型" data-td-print-local></span>
<span id="锁与等待" data-td-print-local></span>

## 锁与等待 {#locks-and-waiting}

两个写者同时修改一个仓库，各自的文件会交错在一起，所以 SOW 同一时间只允许一个写者修改一个仓库，后来的写者等待锁。
默认会一直等下去，脚本里通常需要限制等待时间：

| 选项 | 行为 |
|---|---|
| `-T 30s` | 最多等待写锁 30 秒 |
| `-T 0` | 一直等到锁可用，默认行为 |
| `-N` | 只尝试一次，其他写者占锁时立即退出 |
{.wide .expand}

取不到锁时退出码为 `4`；`-N` 与非零 `-T` 同用时退出码为 `2`。只有写命令接受这些选项。
需要一致快照的读命令会取共享锁并等待写者结束；`status` 则不等待，直接报告 `locked=true`。
脚本如何处理中断、占锁和完整性错误，见[退出码](/zh/docs/reference/exit-codes/)。

## 细节 {#details}

### 操作状态 {#operation-states}

```text
planned → staged → applied → built → done
                       └────────────→ done_dirty
```

| 状态 | 含义 |
|---|---|
| `planned` | SOW 已记录操作及其范围 |
| `staged` | SOW 已为下一阶段准备好输入 |
| `applied` | SOW 已提交期望状态，公开目录可能仍是上一个构建快照 |
| `built` | SOW 已安装新生成的公开目录 |
| `done` | 操作完成 |
| `done_dirty` | SOW 已提交期望状态，仍待构建 |
{.wide .expand}

其他结果还有 `rolled_back` 和 `failed`；恢复过程正在完成的操作显示为 `recovering`。各状态的定义见[操作生命周期](/zh/docs/command/log/#operation-lifecycle)。
`--skip` 通常以 `done_dirty` 结束。已识别的签名策略变化、构建计划固定前的配置变化，或受支持的内部契约升级，
也可能让已提交的操作保持脏状态，日志会记录原因。需要时修正配置，再运行一次 `build`。
SOW 按未完成状态而非时间戳确定活动操作，所以系统时钟调整不会把未完成的操作藏在更早的已完成记录之后。

<span id="已提交变更后的错误" data-td-print-local></span>

### 已提交变更后的错误 {#errors-after-a-committed-change}

数据库提交与后续维护是两个步骤，所以成员关系或构建已经提交之后，仍可能出现检查点或清理错误。
SOW 会在命令输出中保留已提交的结果，不会把这些项目报告为已回滚。先看命令结果和 `sow status`，
再用 `sow log` 查看对应操作，然后按诊断提示继续执行相应命令。确认结果之前，保留原始输入文件。

### 工作区生命周期恢复 {#workspace-lifecycle-recovery}

恢复 `init`、`repo new` 或 `repo rm` 时，SOW 会把当前 `sow.yml` 的摘要与日志中记录的新旧配置摘要比较，
与哪一个一致，决定了这次变更是回滚还是完成。两者都不一致时，报告完整性错误。

### 锁文件 {#lock-files}

工作区生命周期命令使用 `.sow/workspace.lock`，仓库写操作使用 `.sow/repo-locks/<repo>.lock`。两把锁都需要时，先取工作区锁。
`sow create` 与 `sow prune` 锁定简易仓库所在的目录，一拿到这把锁就释放父目录的锁，所以相邻目录中的简易仓库互不阻塞。

<span id="fail-closed-的路径安全" data-td-print-local></span>
<span id="文件系统要求" data-td-print-local></span>

### 文件系统要求 {#filesystem-requirements}

上述顺序依赖建议锁、`fsync` 和原子重命名，所以请使用提供这些能力的本地 POSIX 文件系统，macOS 上使用 APFS。
不要把工作区放在网络文件系统上。公开文件与私有暂存区应位于同一文件系统。
SOW 拒绝控制路径中的符号链接、非预期的文件类型和越界路径，并在替换或删除受控对象之前检查文件身份。

<span id="继续阅读" data-td-print-local></span>
