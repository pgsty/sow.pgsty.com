---
title: "sow build"
linkTitle: "build"
description: "把期望状态与当前配置构建成新的构建快照，或完成被中断的操作。"
categories: [Command]
tags: [cli, standard-repository, generation]
url: "/zh/docs/command/build/"
weight: 1200
icon: fa-solid fa-hammer
---

`sow build` 重新应用当前的 `limit` 与 `exclude` 策略，为受影响的 Dist 生成索引和已配置的签名。软件包在 `pool/` 就位后，SOW 逐个原子切换 Dist 目录，完成后记录仓库的构建快照（Generation）。`add` 和 `rm` 默认会自动构建。使用 `add --skip`、`rm --skip`，修改工作区配置，或需要继续中断的构建时，可以手动运行 `sow build`。交付前运行 [`sow check`](/zh/docs/command/check/)。

<span id="语法" data-td-print-local></span>

## 语法 {#synopsis}

```text
sow build [-j|--jobs N] [-C|--workdir DIR] [-r|--repo NAME] [-d|--dist NAME]... [-T|--timeout DUR | -N|--no-wait] [--json] [--passfile PATH]
```

| 参数 | 含义 | 默认值 |
|---|---|---|
| `-j, --jobs N` | 解析软件包与渲染索引的并行数，不得小于 `1` | 逻辑 CPU 数 |
| `-C, --workdir DIR` | [工作区发现](/zh/docs/command/#workspace-discovery)起点 | 当前目录 |
| `-r, --repo NAME` | 选择仓库 | [选择规则](/zh/docs/command/#repository-selection) |
| `-d, --dist NAME` | 只构建这些 Dist；可重复 | 全部受影响 Dist |
| `-T, --timeout DUR` | 最长[等锁](/zh/docs/command/#locking)时间；`0` 表示无限等待 | `0` |
| `-N, --no-wait` | 锁被占用时立即失败 | false |
| `--passfile PATH` | 本次运行的签名口令文件，优先于单个密钥配置（[口令文件](/zh/docs/reference/config/#passfile)） | — |
| `--json` | 输出 JSON | false |
{.wide .expand}

不带 `-d` 时，SOW 构建仓库中全部受影响的 Dist；带 `-d` 时只构建指定的 Dist，其余 Dist 的变更继续保持 dirty。

<span id="结果" data-td-print-local></span>

## 结果 {#result}

```console
sow build -r demo -d el9
built repository=demo operation=2769214987359113555 dists=el9 revision=4 generation=00000000000000000005 dirty=false
```

`dirty=false` 表示没有剩余待构建的内容。脚本中读取结果时用 `--json`。

<span id="空操作构建" data-td-print-local></span>
<span id="no-op-builds" data-td-print-local></span>

成员关系、相关策略、渲染设置与签名配置都已与当前构建快照一致时，`build` 什么也不做，构建快照保持不变：

```console
sow build -r demo -d el9
build repository=demo dists=el9 already current (noop) revision=4 generation=00000000000000000005 dirty=false
```

<span id="策略收敛" data-td-print-local></span>

## 应用策略变更 {#policy-convergence}

`build` 会用当前的 `exclude` 与 `limit` 策略重新筛选期望成员。收紧策略可能移除成员；放宽策略不会从包池
残留的文件中找回以前的成员，需要恢复的包请重新运行 [`sow add`](/zh/docs/command/add/)。

<span id="元数据签名" data-td-print-local></span>

## 元数据签名 {#metadata-signing}

在 [`sow.yml`](/zh/docs/reference/config/#signing) 中配置元数据签名。修改已配置的密钥引用或指纹后，
相关 Dist 变为 dirty，下一次构建会重新签名它们的元数据。

- RPM：总是生成 `repodata/repomd.xml`；配置签名后额外生成 `repomd.xml.asc`。
- DEB：总是生成 `Release`；配置签名后额外生成 `InRelease` 与 `Release.gpg`。

## 提交与恢复 {#commit-and-recovery}

SOW 先把本次构建需要的包从待构建区移入 `pool/`，再写入新索引，最后才替换 `repomd.xml`、`Release`
等客户端入口，因此入口文件不会指向尚不存在的文件。一次构建可以覆盖多个 Dist，它们共用本次产生的构建快照；
未选择的 Dist 保持 dirty，等待后续构建。

构建中断后，再运行一次即可。SOW 按待处理状态（而不是时间戳顺序）找出未完成的操作，并根据操作日志完成或
回滚。如果日志、数据库与文件三者不一致，命令会报告完整性错误；用 `sow check` 和 `sow log` 找出受影响的状态。

如果构建会撤下某个已配置目标已发布的客户端入口（`pointer` 阶段文件），构建会被拒绝。见
[移除已发布视图](/zh/docs/command/publish/#removing-a-published-view)。

<span id="发布时间" data-td-print-local></span>

## 发布时间 {#publication-time}

每次新构建记录一个精确到秒的 UTC 发布时间。受影响 Dist 的 APT `Release` 日期、RPM data 时间戳和元数据
签名都使用它。恢复时复用已记录的时间；空操作构建不改变它。

这个时间不能早于之前构建记录的时间，也不能早于所选签名密钥的启用时间；密钥尚不可用时构建失败。请保持主机
时钟准确。

<span id="进度事件" data-td-print-local></span>

## 进度事件 {#progress-events}

耗时较长的构建会向操作日志追加结构化的 `build_progress` 记录。每条记录包含 `phase`、`completed`、
`total` 与 `jobs`；阶段依次为 `rendering`、`promoting_payload`、`publishing_dists`、
`normalizing_public_tree` 和 `finalizing`。用
[`sow log OPERATION`](/zh/docs/command/log/#one-operation-in-detail) 查看。

## 细节 {#details}

- `repo migrate` 以及没有记录发布时间的旧日志保持原有时间戳行为，见
  [发布时间](/zh/docs/reference/compatibility/#publication-times)。
- `rm --check` 预览会自行选择发布时间，因此它预测的哈希与大小可能与实际执行不同。

<span id="退出码" data-td-print-local></span>

## 退出码 {#exit-codes}

| 代码 | 触发条件 |
|---|---|
| `0` | 构建完成，或无需构建 |
| `1` | 渲染、签名或文件系统错误 |
| `2` | 用法错误、未发现工作区或隐式仓库选择有歧义 |
| `4` | 仓库写锁不可用 |
| `5` | 无法安全完成恢复，或仓库处于 `error` |
| `6` | 显式范围未配置、当前配置拒绝既有状态，或构建会撤下已发布的入口 |
{.wide .expand}

## 参见 {#see-also}

- [`sow status`](/zh/docs/command/status/) —— 判断是否需要构建
- [`sow check`](/zh/docs/command/check/) —— 校验构建结果
- [`sow changes`](/zh/docs/command/changes/) —— 列出本次构建改动的文件
- [事务与恢复](/zh/docs/feature/transactions/) —— 完整提交协议
