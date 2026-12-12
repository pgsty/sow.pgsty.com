---
title: "sow publish"
linkTitle: "publish"
description: "按不影响客户端的顺序把当前构建快照交付到文件系统或 R2 目标，支持续传与放弃。"
categories: [Command]
tags: [cli, publish, object-storage, filesystem]
url: "/zh/docs/command/publish/"
weight: 1500
icon: fa-solid fa-cloud-arrow-up
---

`sow publish` 把当前构建快照（Generation）交付到 `sow.yml` 的 `targets:` 中配置的发布目标：Web 服务器背后的目录，或一个
R2 存储桶。它只发送自该目标上次发布以来变化的文件，发送顺序保证任何索引都不会指向尚未到位的文件；随后通过
公开 URL 读回结果并记录检查点。旧文件会留在目标上，直到客户端缓存过期；运行中断后，再次运行即可从中断处继续。
每次更新已配置的目标都用它；如果要把仓库复制到隔离主机，见[服务与发布](/zh/docs/tutorial/serving/)。

## 语法 {#synopsis}

```text
sow publish TARGET [--abort | --rebind] [-C|--workdir DIR] [-T|--timeout DUR | -N|--no-wait] [--json] [--passfile PATH]
```

`TARGET` 是已配置的 `filesystem` 或 `r2` 发布目标名称。目标本身已指定所属仓库，所以 `publish` 不接受 `-r`。

| 参数 | 含义 | 默认值 |
|---|---|---|
| `--abort` | 放弃一次尚未进入提交意图（commit intent）的中断发布 | false |
| `--rebind` | 确认目标名称、`public_endpoint` 或 `max_cache_ttl` 的修改，然后继续发布 | false |
| `-C, --workdir DIR` | [工作区发现](/zh/docs/command/#workspace-discovery)起点 | 当前目录 |
| `-T, --timeout DUR` | 最长[等锁](/zh/docs/command/#locking)时间；`0` 表示无限等待 | `0` |
| `-N, --no-wait` | 锁被占用时立即失败 | false |
| `--passfile PATH` | 签名口令文件，仅在 SOW 需要先恢复中断的本地操作时使用（[口令文件](/zh/docs/reference/config/#passfile)） | — |
| `--json` | 输出 JSON | false |
{.wide .expand}

`--abort` 与 `--rebind` 互斥。

<span id="安全边界" data-td-print-local></span>
<span id="safety-boundaries" data-td-print-local></span>

## 发布前准备 {#before-you-publish}

1. 在 `sow.yml` 的 `targets:` 中配置目标，字段见[发布目标](/zh/docs/reference/config/#publication-targets)。
   文件系统目标需要先创建 endpoint 目录。
2. 让 `public_endpoint` 能访问到发布的文件（Web 服务器根目录或存储桶访问权限），因为 SOW 每次发布都要
   通过它验证结果。
3. 运行 `sow build` 和 [`sow check`](/zh/docs/command/check/)。`publish` 总是发送最新一次完成的构建快照，
   所以 dirty 仓库发布的是上一次构建的结果，不含尚未构建的变更。

## 发布协议 {#publication-protocol}

客户端通过入口文件（`repomd.xml`、`InRelease`、`Release`）找到其他所有文件，所以 SOW 最后才改动入口。
每次运行依次：

1. **核对源文件。** 本地文件必须与已完成构建快照的清单一致。
2. **上传软件包。** 新包先到达目标，之后才会有索引列出它。目标上的包路径不可变：SOW 不会用不同内容覆盖它。
3. **上传不可变元数据。** `…-primary.xml.gz`、APT `by-hash` 索引等按内容寻址的文件使用新文件名，
   仍在读取旧入口的客户端不受影响。
4. **记录提交意图。** 从这一步起，本次发布只能向前完成。
5. **替换入口文件**，逐个视图进行，签名文件先于它所签的索引。此时刷新的客户端会看到新的构建快照。
6. **验证并记录检查点。** SOW 通过 `public_endpoint` 读回变化的文件，记录目标的新检查点，并为被替换的
   文件开始计算缓存宽限期。

第 5 步进行期间，不同视图可能短暂提供来自不同构建的索引，独立签名文件与其索引也分两次写入，因此客户端可能
需要重试一次刷新。各格式的具体顺序见设计记录[发布与恢复](/zh/blog/design/publication/)。

```console
sow publish local
published demo generation=00000000000000000005 to local (filesystem): phase=grace objects=14
sow publish local
publication demo generation=00000000000000000005 to local is already current (noop)
```

`objects` 是目标上现有的文件数。`phase=grace` 表示检查点已记录，新构建快照不再需要的文件进入宽限期：客户端
和 CDN 可能在 `max_cache_ttl` 内仍持有旧入口文件，而旧入口指向的正是这些旧文件。`publish` 从不删除它们，
宽限期过后，文件系统目标可用 [`sow gc TARGET`](/zh/docs/command/gc/#target-gc) 清理符合条件的文件。R2 默认只报告候选对象，实际删除需加 `--delete`。没有新内容时再次运行 `publish` 不做任何事。

## 续传或放弃 {#abort-and-recovery}

SOW 会保存每次发布尝试的计划和进度。`publish` 因网络错误、Ctrl-C 或崩溃停止后，排除原因再运行同一条命令即可。
续传按保存的计划进行，因此即使中途又构建过，它完成的仍是最初那个构建快照；之后再运行一次 `publish` 发送更新的
构建快照。

| 保存的状态 | 处理方法 |
|---|---|
| 提交意图之前 | 重新运行以续传，或运行 `sow publish TARGET --abort` 放弃本次尝试 |
| 提交意图之后 | 重新运行以完成；入口文件可能已经改动，`--abort` 会被拒绝 |
| 检查点已记录 | 重新运行以完成剩余记录工作；目标已是最新时什么也不做 |
| 远端文件冲突 | 先检查报告的文件与目标配置，再重试 |
{.wide .expand}

`--abort` 会核对本次尝试已上传的对象，并把它们记为已放弃，后续尝试可以复用内容相同的文件。它不删除目标上的
任何文件；对文件系统目标，只清理私有的暂存文件。没有进行中的尝试时，`--abort` 返回 `6`。

## 修改目标设置 {#rebind-mutable-target-settings}

更换公开 URL 时，`--rebind` 会检查新地址能否提供已发布的入口文件。若构建快照未变且检查失败，SOW 保留原绑定。

首次发布会把目标与其仓库、存储位置绑定。之后如果在 `sow.yml` 中修改了目标名称、`public_endpoint` 或
`max_cache_ttl`，`publish` 会以退出码 `1` 停止，直到你确认修改：

```console
sow publish local
bind publication target "local": state object conflicts with existing identity: publication target "local" is already bound with different mutable configuration; rerun publish with --rebind after operator review
```

核对修改后，带 `--rebind` 重新运行；如果改了目标名，使用新名称。SOW 记录新设置并继续发布：

```bash
sow publish local --rebind
```

| 可用 `--rebind` 修改 | 不可变；需配置新目标 |
|---|---|
| 目标名称 | 仓库身份 |
| `public_endpoint` | 存储类型（provider）、存储 `endpoint` 或区域 |
| `max_cache_ttl` | 存储桶或 `prefix` |
{.wide .expand}

- GC 取两个时间中较晚的一个：已记录的截止时间，或检查点发布时间加当前 `max_cache_ttl`。提高 TTL 会延长先前发布的保护期，降低 TTL 也要满足已记录的最短期限。
- 修改 `max_cache_ttl` 前，先完成被中断的 `sow gc TARGET`；修改 `public_endpoint` 前，先完成进行中的条件删除。
- 从未发布过的目标没有可重绑定的内容，先不带 `--rebind` 发布一次。

## 移除已发布视图 {#removing-a-published-view}

只要目标仍在配置中，SOW 就拒绝任何会撤下该目标已发布入口的本地变更，包括整个 Dist、某个 RPM 架构视图或
签名文件；否则该目标的客户端会失去正在使用的索引。`build`、`dist rm` 等命令会指出具体文件并返回 `6`：

```console
sow dist rm el8
operation rejected: managed: operation rejected: mutation would withdraw published pointer "dists/el8/aarch64/repodata/repomd.xml" from configured target "local"; retire or move that target binding/prefix before removing the view, architecture, or signing companion
```

确实要移除该视图时，先停用目标：

1. 停止向该目标发布，并从 `sow.yml` 的 `targets:` 中删除它。
2. 运行 `sow config check`。
3. 在本地移除视图，例如 `sow dist rm el8`。

原有的远端文件和发布历史保持不变。要发布删减后的仓库，配置一个使用不同存储前缀的新目标，并把客户端切换过去。

## 细节 {#details}

### 公开可见性校验 {#public-visibility-checks}

记录检查点之前，SOW 会通过 `public_endpoint` 下载变化的文件和受影响的入口文件，并核对内容。文件系统目标的
`public_endpoint` 可以是 `file://` 或 HTTP(S)，R2 目标必须是 HTTP(S)。

使用 HTTP(S) 时，SOW 发送普通 GET 请求并跟随 CDN 重定向（最多 10 次）。它拒绝从 HTTPS 降级到 HTTP 的重定向、
指向回环、链路本地或未指定地址的重定向（实际建立连接的地址也会再查一次），以及经 HTTP 代理跳转到其他源的重定向；
遇到最后一种情况，请直接配置最终的公开 URL，或让该主机不走代理。CDN 可能仍返回缓存的旧内容，所以 SOW 会在
`max_cache_ttl` 内重试过期或缺失的内容。目标根目录下 `pool/` 与 `dists/` 之外的无害外部文件会被忽略。

### R2 清点 {#r2-inventory}

每次 R2 发布都会列举目标前缀。路径、大小和 ETag 与已知不可变对象一致的，直接复用记录的 SHA-256；其余对象用
HEAD 请求核对，每页最多并发八个。上传有实际进展时会重置空闲超时，因此仍在传输数据的大文件不会超时。

### 文件系统目标路径 {#filesystem-target-paths}

文件系统目标与仓库目录或私有的 `.sow/` 目录重叠时，SOW 拒绝发布。它只检查所选目标自身的预期路径，因此共享
同一父目录的相邻目标（如 `/srv/www/pgsql` 与 `/srv/www/pigsty`）不会互相阻塞。

### 内容变化与冲突 {#changed-content-and-conflicts}

已发布的包 URL 对应固定内容。内容有变化时，使用新的包版本和文件名。如果远端文件与本次尝试的记录不符，
`publish` 会停止并指出该文件，处理方法见[故障处理](/zh/docs/reference/troubleshooting/)。

### 其他前置条件 {#other-preconditions}

- `publish` 会先完成仓库中被中断的本地操作。如果恢复需要重新签名元数据，传入 `--passfile`；发布已有的
  构建快照本身不签名任何文件。
- 之前的 `sow gc TARGET` 在生成报告的过程中停止时，`publish` 返回 `5`，并提示先继续完成那次 GC。
- 从未构建过、或正处于布局迁移中的仓库不能发布（返回 `5`）。

## 退出行为 {#exit-behavior}

| 代码 | 触发条件 |
|---|---|
| `0` | 发布完成，或目标已是当前构建快照 |
| `1` | 文件系统、存储服务、网络或验证错误，或目标绑定冲突（包括需要 `--rebind` 的修改） |
| `2` | 用法错误、工作区发现错误或 `sow.yml` 无效 |
| `4` | 仓库写锁不可用 |
| `5` | 源不可交付、恢复证据不一致，或需要先继续未完成的目标 GC |
| `6` | 目标不存在或不安全、`--abort` 没有可放弃的尝试，或其他安全前置条件拒绝请求 |
{.wide .expand}

## 参见 {#see-also}

- [`sow status`](/zh/docs/command/status/) 与 [`sow check`](/zh/docs/command/check/) —— 确认当前构建快照就是要交付的版本
- [`sow gc`](/zh/docs/command/gc/) —— 缓存宽限期过后删除目标上被替换的文件
- [`sow.yml` 发布目标](/zh/docs/reference/config/#publication-targets) —— 存储类型配置
- [发布与恢复](/zh/blog/design/publication/) —— 阶段、恢复与缓存宽限期的完整说明
