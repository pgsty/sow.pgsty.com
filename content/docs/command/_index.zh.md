---
title: "命令"
linkTitle: "命令"
description: "SOW 全部命令一览，以及各命令共用的规则：工作区发现、仓库与 Dist 选择、锁、JSON 输出和退出码。"
categories: [Command]
tags: [cli]
url: "/zh/docs/command/"
aliases:
  - "/docs/reference/cli/"
  - "/docs/reference/cli/query/"
  - "/docs/reference/cli/build/"
  - "/docs/reference/cli/publication/"
weight: 450
icon: fa-solid fa-terminal
search_keywords: [CLI, 命令参考, sow help, 参数, 子命令]
search_boost: 1.5
---

SOW 的命令分两组。**简易仓库命令** 只有 `create` 和 `prune` 两条，处理的就是一个软件包目录，除此之外什么都不保存：没有配置文件，没有数据库，也没有历史。
其余都是 **工作区命令**。它们操作的是[标准仓库](/zh/docs/start/concepts/#plain-or-managed)：标准仓库位于 `sow init` 创建的工作区中，命令通过工作区的 `sow.yml` 找到它。
这些命令记录每个 Dist 应当包含哪些包（期望成员），把它构建成构建快照（Generation），校验后再发布出去。

标准仓库的日常操作基本就是一个循环：

```bash
sow add PATH... -r REPO -d DIST   # 修改期望成员（除非加 --skip，否则顺带构建）
sow build -r REPO                 # 把待处理的变更构建成新的构建快照
sow check -r REPO                 # 在客户端看到之前校验整棵目录树
sow publish TARGET                # 把校验过的构建快照复制到服务器或对象存储
```

`add` 和 `rm` 会自己构建受影响的 Dist，所以只有用了 `--skip` 或改过 `sow.yml` 之后才需要单独运行 `build`。
其余工作区命令分别用来搭建（`init`、`config`、`repo`、`dist`）、查看状态（`ls`、`show`、`where`、`status`、`changes`、`log`）和回收空间（`retain`、`gc`）。
表格之后是所有命令共用的规则。

<span id="命令索引" data-td-print-local></span>

## 命令索引 {#command-index}

`help` 与 `version` 在任何目录都能运行。简易仓库命令从不查找工作区；除 `init` 外，所有工作区命令都需要一个已有的工作区。

| 命令 | 作用对象 | 用途 |
|---|---|---|
| [`sow create [DIR]`](/zh/docs/command/create/) | 简易仓库 | 就地为 RPM/DEB 文件目录生成索引 |
| [`sow prune DIR`](/zh/docs/command/prune/) | 简易仓库 | 按包名和架构保留最新 RPM |
| [`sow init [DIR]`](/zh/docs/command/init/) | 工作区 | 创建工作区及其中声明的仓库和 Dist |
| [`sow config check\|show`](/zh/docs/command/config/) | 工作区 | 校验配置或打印有效配置 |
| [`sow repo ls\|new\|show\|migrate\|rm`](/zh/docs/command/repo/) | 工作区 | 创建、查看、升级或删除标准仓库 |
| [`sow dist ls\|new\|show\|rm`](/zh/docs/command/dist/) | 工作区 | 管理 Dist |
| [`sow add PATH...`](/zh/docs/command/add/) | 工作区 | 添加软件包并重建索引 |
| [`sow rm PACKAGE...`](/zh/docs/command/rm/) | 工作区 | 移除软件包并重建索引 |
| [`sow ls`](/zh/docs/command/ls/) | 工作区 | 列出期望成员及其构建位置 |
| [`sow show PACKAGE`](/zh/docs/command/show/) | 工作区 | 查看一个软件包 |
| [`sow where PACKAGE`](/zh/docs/command/where/) | 工作区 | 在工作区中查找软件包 |
| [`sow status`](/zh/docs/command/status/) | 工作区 | 快速读取仓库状态 |
| [`sow build`](/zh/docs/command/build/) | 工作区 | 按期望状态生成构建快照 |
| [`sow check`](/zh/docs/command/check/) | 工作区 | 在交付前校验仓库 |
| [`sow changes [BASE_GENERATION]`](/zh/docs/command/changes/) | 工作区 | 比较两个构建快照的文件差异 |
| [`sow publish TARGET`](/zh/docs/command/publish/) | 工作区 | 将构建快照发布到配置目标 |
| [`sow retain add\|ls\|rm`](/zh/docs/command/retain/) | 工作区 | 保留旧构建快照所需的包文件 |
| [`sow gc [TARGET]`](/zh/docs/command/gc/) | 工作区 | 回收不再需要的本地包，或维护发布目标 |
| [`sow export rpm-leaf`](/zh/docs/command/export/) | 工作区 | 导出独立 RPM 仓库 |
| [`sow log [OPERATION]`](/zh/docs/command/log/) | 工作区 | 查询、导出和裁剪操作记录 |
{.wide .expand}

<span id="全局语法" data-td-print-local></span>

## 全局语法 {#global-syntax}

```text
sow [OPTIONS] COMMAND [ARGS]
```

不带参数运行 `sow` 会打印命令列表并退出 `0`。`sow help COMMAND` 和 `sow help COMMAND SUBCOMMAND` 打印当前二进制内置的用法；
`sow version` 与 `sow --version` 打印版本和构建信息。

选项只对列出它的命令有效；其他选项（包括不认识的选项）都按用法错误处理，退出码 `2`。
单值选项重复出现时以最后一次为准。`-d` 和 `--protect` 可重复使用以指定多个名称。`--strict` 等布尔开关接受 `=true` 和 `=false`，`--help` 与 `--version` 不带值。位置参数以 `-` 开头时，在它前面加 `--`。

## 签名口令 {#passfile}

可能签名、或者需要恢复被中断的签名操作的命令接受 `--passfile PATH`：`create`（必须同时给 `-S`）、`init`、`config check`、
`repo new|migrate|rm`、`dist new|rm`、`add`、`rm`、`build`、`publish`、`gc`、`export rpm-leaf` 和 `log prune`。
其他命令都不接受这个选项，包括 `prune`、`config show`、`check` 和 `retain`。

每个签名密钥按以下顺序取第一个已设置的来源：`--passfile`、该密钥配置的 `passfile`、环境变量 `SOW_GPG_PASSFILE`，最后是原有的密钥/GPG/RPM 行为。
SOW 不会自动搜索默认文件。文件格式、相对路径规则和旧 `passphrase` 的兼容方式见[口令文件](/zh/docs/reference/config/#passfile)。

<span id="工作区发现" data-td-print-local></span>

## 工作区发现 {#workspace-discovery}

工作区命令查找最近一个包含 `sow.yml` 或 `sow.yaml` 的目录：

1. 指定 `-C/--workdir DIR` 时，只从 `DIR` 向上查找，不会再回退到当前目录或 `SOW_DIR`。
2. 未指定 `-C` 时，从当前目录向上查找；找不到且设置了 `SOW_DIR` 时，再从 `SOW_DIR` 向上查找。
3. 在第一个包含其中任一文件的目录停下。两个文件同时以普通文件存在时退出 `2`；`sow.yml` 旁边有一个名为 `sow.yaml` 的旧仓库目录则没有问题。
4. 找不到工作区时退出 `2`。

`--workdir` 只改变查找起点，不会切换进程的工作目录，所以参数里的相对路径仍然相对于真实的当前目录。
`sow create` 与 `sow prune` 从不查找工作区。

<span id="repository-选择" data-td-print-local></span>

## 仓库选择 {#repository-selection}

只作用于一个仓库的命令按以下顺序选择：

1. `-r/--repo NAME`；
2. 发现起点所在的仓库；
3. 工作区里唯一的仓库；
4. 以上都不成立时退出 `2`，并列出候选项。

`repo new` 与 `repo rm` 用位置参数接收 `NAME`，不接受 `-r`。`sow where` 默认搜索所有仓库，`-r` 只用来收窄范围。
发布目标本身绑定一个仓库，所以 `publish TARGET` 和 `gc TARGET` 不接受 `-r`。

<span id="dist-选择" data-td-print-local></span>

## Dist 选择 {#dist-selection}

`add`、`rm`、`ls` 需要一组明确的 Dist，按以下顺序选择：

1. 一个或多个 `-d/--dist NAME`；
2. 发现起点所在的 Dist（位于 `REPO/dists/DIST/` 之下任意位置）；
3. 所选仓库中唯一的 Dist；
4. 以上都不成立时退出 `2`，并列出候选项。

其他命令的默认范围更宽：

- `build`、`check`、`status` 未指定 `-d` 时覆盖全部 Dist。
- `show` 搜索整个所选仓库，`-d` 用来收窄。
- `where` 搜索工作区中所有匹配的 Dist，`-r` 和 `-d` 用来收窄。
- `changes` 始终作用于整个仓库，不接受 `-d`。

<span id="锁" data-td-print-local></span>

## 锁 {#locking}

锁保证两个 SOW 进程不会同时修改同一棵目录树。`create` 和 `prune` 在打开目标目录时短暂锁住父目录。如果目标正忙，会先释放父目录锁再等待。处理过程中持有目标目录锁，因此同级的简易仓库可以并行处理。
会写入的工作区命令通过一把工作区锁和每个仓库各自的仓库锁协调。

- 写命令接受 `-T/--timeout DUR` 与 `-N/--no-wait`，`init` 例外，它总是等待。默认 `--timeout 0`（或 `0s`）表示无限等待；
  正数时长采用 Go duration 格式，例如 `500ms`、`30s` 或 `1m30s`。`--no-wait` 在锁被占用时立即失败，不能与正数超时同时使用。
  拿不到锁时返回退出码 `4`。
- 只读的工作区命令使用共享锁，会排在冲突的写操作后面等待，不接受等锁选项。`status` 通常只探测仓库锁，所以能报告仍在运行的写操作。
- 正在等锁的命令可以按 Ctrl-C 取消。

<span id="并发" data-td-print-local></span>

## 并发 {#parallelism}

只有需要解析软件包、计算哈希、渲染索引或执行校验的命令才有 `-j/--jobs N`：`create`、`prune`、`add`、`rm`、`build`、`check`
和 `repo migrate`。默认值是逻辑 CPU 数，不能小于 `1`。

<span id="json-输出" data-td-print-local></span>

## JSON 输出 {#json-output}

交互操作看文本输出，脚本使用 `--json`。加上 `--json` 后，命令在 stdout 输出一个带版本号的封装，诊断信息仍写到 stderr：

```json
{
  "schema": "sow.cli/v1",
  "command": "add",
  "ok": true,
  "repository": "demo",
  "operation": "1430722512865805553",
  "result": {},
  "errors": []
}
```

任何非零退出都会让 `ok` 为 false；部分成功的批处理仍会同时返回已提交项和失败项。有两条命令例外：
`config show` 不加 `--json` 时输出 YAML；`log export` 直接写 JSONL，不接受 `--json`。完整结果结构见 [JSON 输出](/zh/docs/reference/json/)。

<span id="退出码" data-td-print-local></span>

## 退出码 {#exit-codes}

| 代码 | 含义 |
|---|---|
| `0` | 成功或幂等空操作 |
| `1` | 运行时 I/O、解析、渲染、签名或传输错误 |
| `2` | 用法、工作区发现或配置错误 |
| `3` | 批处理部分成功 |
| `4` | 写锁不可用 |
| `5` | 完整性/恢复失败，或 `check` 判定目录不可交付 |
| `6` | 操作被拒绝：冲突、受保护对象、无匹配或架构不兼容 |
| `130` | 命令被 SIGINT 或 SIGTERM 中断 |
{.wide .expand}

各命令页列出了自己的触发条件，[退出码](/zh/docs/reference/exit-codes/)把它们汇总在一处。
