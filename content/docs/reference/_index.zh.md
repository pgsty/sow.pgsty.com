---
title: "参考"
linkTitle: "参考"
description: "查阅 sow.yml 字段、包引用、文件路径、退出码、JSON 字段、平台支持，以及常见错误的处理方法。"
categories: [Reference]
tags: [config, cli]
url: "/zh/docs/reference/"
weight: 400
icon: fa-solid fa-book-open
---

教程和功能页概括介绍的内容，在这里都有确切的说法：每个 `sow.yml` 字段及其默认值、SOW 写入的每条路径、脚本可以依赖的每个退出码和 JSON 字段，
以及命令失败时该怎么办。需要精确答案而不是原理讲解时，来这里查。命令的参数和输出见[命令参考](/zh/docs/command/)，也可运行 `sow help COMMAND`。

- [**配置参考** — `sow.yml` 每个字段的默认值和校验规则，包括签名密钥、口令文件和发布目标。](/zh/docs/reference/config/)
- [**包引用** — 如何在命令行中指定已存储的软件包，以及引用有歧义时怎么办。](/zh/docs/reference/package-ref/)
- [**仓库布局** — 包文件、索引和私有状态各在哪里，以及该对外服务哪个目录。](/zh/docs/reference/layout/)
- [**退出码** — 每个退出码的含义，以及脚本该如何应对。](/zh/docs/reference/exit-codes/)
- [**JSON 输出** — `sow.cli/v1` 顶层封装与每条命令的结果字段。](/zh/docs/reference/json/)
- [**平台与集成** — 支持的系统、文件系统、软件包和客户端，如何测试，以及已知的缺口。](/zh/docs/reference/compatibility/)
- [**故障处理** — 根据报错、状态或客户端故障，找到原因和修复方法。](/zh/docs/reference/troubleshooting/)
{.cards}

<span id="conventions" data-td-print-local></span>
<span id="约定" data-td-print-local></span>

## 示例约定 {#example-conventions}

命令代码块省略 shell 提示符，便于直接复制。语法说明中，`NAME`、`DIR` 等大写词是占位符，方括号表示可选参数，
`...` 表示可重复的参数，`|` 分隔备选项。

示例输出中的路径、ID、摘要、时间和计数随工作区而变。操作 ID 和构建快照（Generation）ID 一律按字符串处理，
详见 [JSON 输出](/zh/docs/reference/json/#identities)。
