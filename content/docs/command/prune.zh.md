---
title: "sow prune"
linkTitle: "prune"
description: "从简易仓库中删掉被取代的 RPM 版本并重建索引：参数、安全检查与退出码。"
categories: [Command]
tags: [cli, simple-repository, rpm]
url: "/zh/docs/command/prune/"
weight: 110
icon: fa-solid fa-scissors
---

`sow prune` 在[简易仓库](/zh/docs/start/concepts/#plain-or-managed)中按包名和架构只保留最新的 RPM，重建索引，然后删除较旧的文件。
一个目录会随时间攒下每个发布版本（例如镜像或 Pigsty 离线仓库），而你只想交付最新版本时，就用它。
“最新”按 RPM 的 Epoch/Version/Release 规则判断，包括插入符（`^`）快照版本，例如 `2.0^20250611 < 2.0.1`。
标准仓库请改用 Dist 的 [`limit`](/zh/docs/feature/policy/)；`prune` 拒绝在工作区内运行。

## 语法 {#synopsis}

```text
sow prune DIR [--dry-run] [--strict] [--protect NAME]... [-j N] [--metadata-timestamp SECONDS] [-T DUR | -N] [--json]
```

`DIR` 必填。`prune` 只读取其中顶层的二进制 RPM 文件（RPM v4 与 v6），不扫描子目录，不查找工作区，也不读取 `sow.yml`。

## 选项 {#options}

| 选项 | 行为 |
|---|---|
| `--dry-run` | 校验并预览删除候选项，不写文件 |
| `--strict` | 遇到损坏包、未匹配的 `--protect` 名称或同版本冲突时返回非零退出码 |
| `--protect NAME` | 保留精确包名的全部版本，可重复指定 |
| `-j, --jobs N` | 软件包检查并发数，默认为 CPU 数量 |
| `--metadata-timestamp SECONDS` | 索引发布时间，以 Unix 秒表示；与 [`create`](/zh/docs/command/create/#publication-time-for-existing-yum-repositories) 相同，默认为 `0` |
| `-T, --timeout DUR` | 限制等待目录锁的时间 |
| `-N, --no-wait` | 目录锁被占用时立即失败 |
| `--json` | 返回标准 JSON 封装 |
| `-h, --help` | 显示帮助 |
{.wide .expand}

`--timeout` 与 `--no-wait` 互斥。`prune` 既不签署软件包也不签署元数据，不接受 `--pigsty` 或 `--passfile`。

## 预览与清理 {#preview-and-prune}

先预览，再去掉 `--dry-run` 运行同一条命令：

```console
sow prune /srv/candidate --dry-run
would remove centos-release-6-0.el6.centos.5.x86_64.rpm (keep centos-release-7-2.1511.el7.centos.2.10.x86_64.rpm)
preview /srv/candidate: kept=2 candidates=1 removed=0 index_updated=false noop=false

sow prune /srv/candidate
removed centos-release-6-0.el6.centos.5.x86_64.rpm (keep centos-release-7-2.1511.el7.centos.2.10.x86_64.rpm)
pruned /srv/candidate: kept=2 candidates=1 removed=1 index_updated=true noop=false
```

本例中，再次运行会报告 `noop=true`。`--dry-run` 会校验软件包，列出候选项，并对已签名的 `repomd.xml` 或不支持的元数据等情况发出告警。预览不会渲染索引，即使预览返回 `noop=true`，正式运行仍可能更新过时的索引。

需要保留某些包的多个版本时，按精确包名保护它们。预览和正式运行要使用相同的 `--protect` 选项：

```bash
sow prune /srv/candidate --protect age_18 --protect age_18-llvmjit
```

`--protect NAME` 保留该包名在所有架构下的全部版本。可以重复指定，不支持模式匹配。

在本地发布源上运行 `prune`，不要直接处理客户端读取的那份副本。缓存了上一版索引的客户端仍可能请求刚被删掉的 RPM，
所以要让发布环节把旧文件保留到这些缓存过期为止。

## 跳过的包与 --strict {#skipped-packages-and-strict}

默认情况下，某个包出问题不会中止整次运行。损坏的包、没有匹配到任何包的 `--protect` 名称，以及同版本冲突（EVR 相同但内容不同）
都会告警并安全跳过；发生冲突时，整个包名与架构分组都会保留。如果全部 RPM 都被跳过，原有的 `repodata/` 和完成标记保持不变。

希望在发布前遇错即停时，传入 `--strict`。这时退出码说明了是哪类问题：损坏或不可读的包返回 `1`，未匹配的 `--protect` 名称返回 `2`，
源码 RPM、未受保护分组中的同版本冲突或顶层没有 RPM（包括只有 DEB 的目录）返回 `6`。`--protect` 命中的分组保留所有版本，不作同版本冲突检查。

文本模式把告警写到 stderr；成功的 `--json` 运行把告警放进 stdout 的封装里，stderr 保持为空。
JSON 结果包含 `dir`、`dry_run`、`kept`、`candidates`（每个旧 `path` 及其 `latest` 替换包）、`removed`、可选的 `skipped`
与 `warnings`、`index_updated`、`marker` 和 `noop`。

## 混合目录与 repo_complete {#mixed-directories-and-repo-complete}

目录里同时有 DEB 时，`prune` 只更新 RPM 索引，DEB 索引保持原样，并告警说明它只处理 RPM。

如果存在 `repo_complete`，`prune` 在工作期间先把它撤下，并用 `.sow-prune-repo-complete` 记录这一状态，中断后也不会丢失；
只有成功完成后才写入新的标记。新标记中的 DEB 条目沿用仍在目录中的 DEB 的已有摘要，尚未进入索引的新 DEB 不会被计算哈希。
原先没有标记时，`prune` 不会创建标记，也从不应用 `create --pigsty` 的清理规则。

## 支持的仓库 {#supported-repositories}

`prune` 拒绝处理工作区内的目录。正式运行时，它还拒绝以下目录：存在 `repodata/repomd.xml.asc`；已有的 `repomd.xml`
登记了 SOW 不生成的元数据（软件包组、updateinfo、modules 或未知类型）；上一版 `repomd.xml` 超过 16 MiB。
错误信息会指出应当移走哪个文件（`repodata/repomd.xml.asc` 或 `repodata/repomd.xml`），前提是你接受丢掉其中的内容。
SQLite、zchunk 等其他包索引编码可以接受：它们编码的是 `prune` 本来就会重建的同一份包列表。

## 完整性与恢复 {#integrity-and-recovery}

替换包靠得住，`prune` 才会删除旧 RPM。替换包必须通过包内摘要与签名头检查，包括 RPM v6 原生 `RPMSIGTAG_OPENPGP`
标签 278，以及签名头标签 267（`RPMSIGTAG_DSA`）中的 RSA、DSA、ECDSA 和 EdDSA 数据包。SOW 把这些检查结果和索引记录的内容
绑定到文件身份（包括 `ctime` 与链接数 `nlink`），每次删除前和完成前都会重新检查替换包。如果只有 `ctime` 或 `nlink` 变了，
比如有人加了一个硬链接，SOW 会在已绑定的文件描述符上重算 SHA-256：无害的硬链接可以通过，而原地改写后又恢复大小和修改时间的文件
仍会让后续删除立即停止。

`prune` 只锁目标目录（绑定后立即释放父目录锁），所以相邻的目录可以并行清理。它先发布筛选后的索引，再删除软件包。
如果索引已经发布或部分文件已经删除之后出错，结果会如实报告改动了什么，命令退出 `3`；被中断时退出 `130`。
已删除的软件包不会恢复。解决报告的问题后，重新运行同一条命令。

## 退出码 {#exit-codes}

| 代码 | 含义 |
|---|---|
| `0` | 清理成功，或 `--dry-run` / `noop` 完成 |
| `1` | 目录不存在或不可读、文件系统、摘要校验或元数据渲染错误；使用 `--strict` 时遇到损坏或不可读的包 |
| `2` | 参数无效、缺少 `DIR`，或（使用 `--strict` 时）`--protect` 名称未匹配 |
| `3` | 部分完成：发布筛选后的索引或删除至少一个 RPM 后发生失败 |
| `4` | 目录锁被其他进程占用 |
| `6` | 仓库状态不受支持（目录位于工作区内、已签名的 `repomd.xml`、外部元数据、上一版 `repomd.xml` 超过 16 MiB），或使用 `--strict` 时遇到源码 RPM、EVR 相同但内容不同的包，或顶层没有 RPM |
| `130` | 被 SIGINT 或 SIGTERM 中断 |
{.wide .expand}

## 参见 {#see-also}

- [`sow create`](/zh/docs/command/create/)：重建不含额外元数据的候选仓库，以及元数据时间戳规则
- [简易仓库](/zh/docs/feature/plain/)：简易仓库的行为
- [迁移已有 YUM 仓库](/zh/docs/tutorial/yum-migration/)：替换 `createrepo_c` 并清理简易 RPM 仓库
