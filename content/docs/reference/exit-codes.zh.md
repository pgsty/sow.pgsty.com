---
title: "退出码"
linkTitle: "退出码"
description: "退出码 0–6 与 130 的含义、下一步操作，以及如何在脚本中据此分支。"
categories: [Reference]
tags: [cli, output]
url: "/zh/docs/reference/exit-codes/"
weight: 500
icon: fa-solid fa-triangle-exclamation
---

SOW 的每条命令都以下表中的某个退出码结束，同一个退出码在所有命令中含义相同。
因此脚本可以按退出码分支，错误消息留给人看。用脚本封装 SOW，或者想知道一次非零退出是否已经提交了部分工作时，查这一页。

<span id="1--运行时错误" data-td-print-local></span>
<span id="2--用法发现或配置错误" data-td-print-local></span>
<span id="6--预期拒绝" data-td-print-local></span>

| 退出码 | 含义 | 下一步 |
|---|---|---|
| `0` | 成功，或无需变更 | 查看结果；无需变更时可能报告 `noop: true` |
| `1` | 运行时 I/O、包解析、渲染或其他未分类错误 | 修正诊断指出的输入或环境问题后重试 |
| `2` | 命令行无效、工作区查找失败或配置无效 | 检查 `sow help COMMAND`、选择参数和 `sow config check` |
| `3` | 部分成功 | 查看结果，区分已提交的工作与失败项 |
| `4` | 无法取得写锁 | 稍后重试，或放宽 `--timeout` |
| `5` | 完整性或恢复错误，或仓库、发布目标尚未就绪，不能执行该操作 | 查看 `status` 和 `check`；构建脏仓库，或完成错误中指出的已记录操作 |
| `6` | 操作被拒绝 | 修正错误中指出的冲突、包引用、架构、签名或保护设置 |
| `130` | 收到 SIGINT 或 SIGTERM 而中断 | 对被中断的操作运行相应的恢复命令 |
{.wide .expand}

<span id="0--成功或无操作" data-td-print-local></span>
<span id="5--完整性恢复或不可交付" data-td-print-local></span>

## 成功不一定表示可以交付 {#success-does-not-always-mean-ready}

只要能报告状态，`status` 就返回 `0`，包括 `dirty`、`recovering` 和 `error`。它的 `ready_to_copy` 字段只是对状态的概括，并不检查字节。
交付仓库之前运行 `check`：

```bash
sow build -r demo
sow check -r demo
```

脏仓库的旧索引可以完全一致，但期望状态尚未构建，所以 `check` 仍会返回 `5`。构建后再检查一次。
如果诊断报告的是包字节损坏或恢复证据冲突，请先查明原因，见[故障处理](/zh/docs/reference/troubleshooting/)。

<span id="3--部分成功" data-td-print-local></span>
<span id="在脚本里使用" data-td-print-local></span>

## 部分成功 {#partial-success}

退出码 `3` 表示一部分工作已经提交、一部分失败了，所以不看结果就全部重试，或者直接往下执行，都不安全：

- `add`：至少一个输入被接受或复用，同时至少一个输入失败。JSON 结果保留每个输入的处理结果。被策略排除的包不算失败。
- `init`：创建了部分已声明的对象后，后续对象失败。
- `prune`：发布筛选后的索引或删除至少一个 RPM 之后发生了错误。

先同时保存输出和退出码，再决定是否继续：

```bash
#!/usr/bin/env bash
set -uo pipefail

sow add ./incoming/ -r demo -d el9 --json > add-result.json
rc=$?
case "$rc" in
  0) ;;
  3) jq '.result.items[] | select(.status == "failed")' add-result.json
     exit 3 ;;
  4) echo 'Repository is busy; retry later.' >&2
     exit 4 ;;
  *) exit "$rc" ;;
esac

sow check -r demo || exit $?
sow publish mirror
```

脚本在部分成功时停下，让你先检查失败的输入，再决定是否发布。`mirror` 必须是 `demo` 已配置的发布目标。

<span id="130--中断" data-td-print-local></span>
<span id="4--锁不可用" data-td-print-local></span>

## 等待锁与中断 {#lock-waits-and-interruption}

写命令默认无限期等待锁（`-T 0`）。`-T 30s` 最多等待 30 秒，`-N` 只尝试一次；锁一直被占用时两者都返回 `4`。
`-N` 与非零 `-T` 同时使用属于用法错误（`2`）。只读命令不接受这些选项；其中一部分会用共享锁获取一致快照，
而 `status` 无需等待写者就能报告写锁状态。

SOW 处理 Ctrl-C 或 SIGTERM 时返回 `130`。内部超时（例如上传长时间没有进展）保留其原本的错误分类。
中断不会撤销已经提交的工作：先检查状态，再按[事务与恢复](/zh/docs/feature/transactions/)继续操作。

## JSON 错误 {#json-errors}

使用 `--json` 时，stdout 输出结果封装，stderr 输出诊断。`errors` 数组中每一项的 `class` 与退出码对应：

| 退出码 | JSON `class` |
|---|---|
| `1` | `runtime` |
| `2` | `usage`、`discovery` 或 `config` |
| `3` | `partial` |
| `4` | `lock` |
| `5` | `integrity` |
| `6` | `rejected` |
| `130` | `interrupted` |
{.wide .expand}

按退出码或分类判断，不要解析消息文本。简易仓库命令 `create` 与 `prune` 会把底层错误（以 `plain:` 开头）打印到 stderr，它们的 JSON 消息可能多带一个 CLI 分类前缀。
`ok` 为 `false` 时，诊断信息和部分结果仍然保留。封装结构见 [JSON 输出](/zh/docs/reference/json/)。

<span id="延伸阅读" data-td-print-local></span>
