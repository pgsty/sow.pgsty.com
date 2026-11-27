---
title: "sow rm"
linkTitle: "rm"
description: "从 Dist 中移除软件包：可以先精确预览文件变化，也可以先暂存多次移除、最后统一构建。"
categories: [Command]
tags: [cli, standard-repository, policy]
url: "/zh/docs/command/rm/"
aliases: ["/docs/reference/cli/rm/"]
weight: 700
icon: fa-solid fa-minus
---

`sow rm` 把软件包从所选 Dist 的期望成员中移除，并重建这些 Dist 的本地索引。需要撤下有问题或不再需要的包时就用它：
可以先用 `--check` 预览结果，也可以用 `--skip` 暂存多次移除、最后统一构建。包文件仍留在 `pool/` 中，因为其他 Dist 或被保留的构建快照
可能还在用它们，直到 [`sow gc`](/zh/docs/command/gc/) 能够回收为止。要删除整个 Dist，用 [`sow dist rm`](/zh/docs/command/dist/#sow-dist-rm)。

## 语法 {#synopsis}

```text
sow rm PACKAGE... [-c|--check] [--skip] [-j|--jobs N] [-C|--workdir DIR] [-r|--repo NAME] [-d|--dist NAME]... [-T|--timeout DUR | -N|--no-wait] [--json] [--passfile PATH]
```

`PACKAGE` 可以是包名、坐标、文件名或 `sha256:` 引用，见[包引用](#package-references)。`--check` 预览可能渲染带签名的元数据，
所以它同样接受 [`--passfile`](/zh/docs/command/#passfile)。

## 参数 {#options}

| 参数 | 说明 | 默认 |
|---|---|---|
| `-c, --check` | 只预览；计算并打印计划，不写任何文件 | 关闭 |
| `--skip` | 只更新期望状态，不构建 | 关闭 |
| `-j, --jobs N` | 并发工作线程数 | 逻辑 CPU 数 |
| `-C, --workdir DIR` | 工作区发现的起始目录 | 当前目录 |
| `-r, --repo NAME` | 选择一个仓库 | [按选择规则](/zh/docs/command/#repository-selection) |
| `-d, --dist NAME` | 选择一个 Dist；可重复 | [按选择规则](/zh/docs/command/#dist-selection) |
| `-T, --timeout DUR` | 等待锁的最长时间；`0` 无限等待 | `0` |
| `-N, --no-wait` | 锁被占用时立即失败 | false |
| `--passfile PATH` | [本次签名的口令文件](/zh/docs/reference/config/#passfile) | 单个密钥配置，然后 `SOW_GPG_PASSFILE` |
| `--json` | 输出 JSON | false |
{.wide .expand}

`--check` 与 `--skip` 互斥，`--check` 也不接受等锁选项：

```console
sow rm epel-release -c --skip
usage error: --check and --skip are mutually exclusive

sow rm centos-release -r pigsty -d el9 -c -T 5s
usage error: rm --check does not accept --timeout or --no-wait
```

## 示例 {#examples}

先预览移除结果，再执行：

```bash
sow rm patroni -r pgsql -d el9 -c
sow rm patroni -r pgsql -d el9
```

一次从两个 Dist 中移除同一个精确对象：

```bash
sow rm sha256:d6f332ed157de1d42058ec785b392a1cc4b5836c27830af8fbf083cce29ef0ab -r pgsql -d el9 -d el9-beta
```

暂存多次移除，最后只构建一次：

```bash
sow rm old-tool legacy-agent -r pgsql -d el9 --skip
sow build -r pgsql -d el9
sow check -r pgsql
```

把预览计划交给其他工具：

```bash
sow rm patroni -r pgsql -d el9 -c --json | jq -r '.result.changes[] | "\(.phase)\t\(.op)\t\(.path)"'
```

## 包引用 {#package-references}

`PACKAGE` 接受五种写法。完整文法与消歧规则见[包引用](/zh/docs/reference/package-ref/)。

| 形式 | 示例 |
|---|---|
| 内容哈希 | `sha256:d6f332ed157de1d42058ec785b392a1cc4b5836c27830af8fbf083cce29ef0ab` |
| RPM 坐标 | `rpm:epel-release-0:7-5.noarch` |
| DEB 坐标 | `deb:libpq5=18.3-1:amd64` |
| 完整文件名 | `epel-release-7-5.noarch.rpm` |
| 裸包名 | `epel-release` |
{.wide .expand}

裸包名匹配所选 Dist 中该名称的所有版本和架构；其他写法都必须恰好指向一个对象，有歧义时报错并列出匹配的候选项。
[`sow ls`](/zh/docs/command/ls/) 会打印精确的 `sha256:` 引用和规范坐标，不需要手工拼写。只要有一个引用什么也没匹配到，整条命令就会失败：

```console
sow rm nosuch -r pigsty -d el9
operation rejected: managed: operation rejected: package reference not found: package reference "nosuch" matches no Desired Membership
```

<span id="preview-with---check" data-td-print-local></span>
<span id="用---check-预览" data-td-print-local></span>

## 用 --check 预览 {#preview-with-check}

`-c/--check` 计算这次移除以及它会造成的本地文件变化，但不修改仓库，也不碰 `.sow/<repo>/stage`。它会校验候选配置和现有状态，
使用共享锁，因此会等待正在运行的写操作。

```console
sow rm centos-release -r pigsty -d el9 -c
preview repository=pigsty operation= dists=el9 memberships=2 revision=3 generation=00000000000000000005 dirty=false changes=8
membership dist=el9 name="centos-release" coordinate="rpm:centos-release-0:6-0.el6.centos.5.x86_64" sha256:ffd9e7bdaa4884831a6c055ada01dac96b84c50a8d518dac409b445af5dadc16
membership dist=el9 name="centos-release" coordinate="rpm:centos-release-0:7-2.1511.el7.centos.2.10.x86_64" sha256:b4111ef2a51542eacc9bd1ebd080da02e53d400f9d172530c75a1e4ac06e7ead
change op=add phase=metadata path="dists/el9/x86_64/repodata/47950aa13d195a32d224ff9bc4c21ff9ef17ff7ff0a5df2e5f081b165efcff51-primary.xml.gz" size=800 sha256:47950aa13d195a32d224ff9bc4c21ff9ef17ff7ff0a5df2e5f081b165efcff51
change op=add phase=metadata path="dists/el9/x86_64/repodata/bd11398342b0976d30b04fc6ddc8cefeb95c71d9b54f3c49abec0525aadf8dc2-filelists.xml.gz" size=374 sha256:bd11398342b0976d30b04fc6ddc8cefeb95c71d9b54f3c49abec0525aadf8dc2
change op=add phase=metadata path="dists/el9/x86_64/repodata/e1ad4e4ee9c9d78e7b39c3dd04f6ae5aded0a935d0ed707a090e7b1227871e54-other.xml.gz" size=620 sha256:e1ad4e4ee9c9d78e7b39c3dd04f6ae5aded0a935d0ed707a090e7b1227871e54
change op=update phase=pointer path="dists/el9/aarch64/repodata/repomd.xml" size=1538 sha256:7ef73230d19b3e145e27d04f604e782c904588250d54c1167be32cfb5068c026
change op=update phase=pointer path="dists/el9/x86_64/repodata/repomd.xml" size=1538 sha256:7ef73230d19b3e145e27d04f604e782c904588250d54c1167be32cfb5068c026
change op=delete phase=delete path="dists/el9/x86_64/repodata/2446439ec26f96463b15e8b47796bb0f8b68400f3b129756d37f942f7f81ba70-other.xml.gz"
change op=delete phase=delete path="dists/el9/x86_64/repodata/67c4c4607c8ea8b41365a948f0a437843b2d5217c6eae5cc1e098e5bfc0ae310-filelists.xml.gz"
change op=delete phase=delete path="dists/el9/x86_64/repodata/70643c948cae2d671dc2935692d33c6dc62d8749f2c983fa992a4e1e5e2ab4b6-primary.xml.gz"
```

裸包名同时匹配了 `centos-release` 的两个版本。`membership` 行列出你的引用匹配到的成员；`change` 行按
`payload → metadata → pointer → delete` 的顺序列出预期的本地文件变化。如果当前策略因此还会剔除其他成员，它们的索引变化也会出现在
`change` 行里，被剔除的成员数则在正式运行后出现在 [`sow log`](/zh/docs/command/log/) 中。使用 `--json` 时读取 `removed[]` 与 `changes[]` 数组。

只要引用、所选 Dist、仓库状态、配置和签名密钥在正式运行前都没变，预览对成员移除、策略结果、文件路径、动作、构建快照和修订号的预测就是准确的。
但索引和签名的字节、哈希与大小仍可能不同：正式构建会记录自己的发布时间，ECDSA、DSA 这类非确定性签名算法每次签名都会产生新的字节。
崩溃恢复复用的是正式运行已暂存或已安装的元数据，而不是预览的结果。

## 默认行为：移除并重建 {#default-behavior-remove-and-rebuild}

不带 `--check` 或 `--skip` 时，`rm` 提交期望状态的变更，并在返回前重建所有受影响的 Dist：

```console
sow rm 'rpm:centos-release-0:6-0.el6.centos.5.x86_64' -r pigsty -d el9
removed repository=pigsty operation=6815056191216444844 dists=el9 memberships=1 revision=3 generation=00000000000000000005 dirty=false changes=2
membership dist=el9 name="centos-release" coordinate="rpm:centos-release-0:6-0.el6.centos.5.x86_64" sha256:ffd9e7bdaa4884831a6c055ada01dac96b84c50a8d518dac409b445af5dadc16
change op=update phase=pointer path="dists/el9/aarch64/repodata/repomd.xml" size=1538 sha256:3a73bb4d0c1e10a1d5e6cf8d1e33e8407211c4e4f413297ff04db727efcc17cf
change op=update phase=pointer path="dists/el9/x86_64/repodata/repomd.xml" size=1541 sha256:c94ca3b2d93db245a5ba17a32f795293fb6669079075c3a8530580ea0db27aa4
```

汇总行之后，每个受影响的文件一行 `change`。这次只有两个 `repomd.xml` 指针发生变化，它们现在引用的、以校验和命名的元数据文件本来就在目录树里。
`--json` 用标准封装返回同样的结果。

移除 Dist 的最后一个成员也没有问题：SOW 仍会渲染合法的空索引，配置了签名时同样签名，例如空的 `Packages` 加上可验证的 `InRelease`，
或每个架构一个空的 `repodata/`。

<span id="--skip" data-td-print-local></span>

## --skip {#skip}

`--skip` 只提交期望状态的变更，公开目录保持不动。期望状态与构建状态不同时，仓库变为 dirty；移除一个从未构建过的新增项，
仓库不用构建也可能回到 clean。

```console
sow rm 'rpm:centos-release-0:7-2.1511.el7.centos.2.10.x86_64' --skip -r pigsty -d el9
removed repository=pigsty operation=2095701184059097821 dists=el9 memberships=1 revision=4 generation=00000000000000000005 dirty=true changes=0
membership dist=el9 name="centos-release" coordinate="rpm:centos-release-0:7-2.1511.el7.centos.2.10.x86_64" sha256:b4111ef2a51542eacc9bd1ebd080da02e53d400f9d172530c75a1e4ac06e7ead
```

```console
sow status -r pigsty
repository=pigsty status=dirty ready_to_copy=false revision=4 generation=5 dirty_dists=el9 pending=0/0 locked=false
```

没有进行构建，所以 `changes=0`。运行 [`sow build`](/zh/docs/command/build/) 应用待处理的变更。

## 与策略的交互 {#policy-interaction}

移除不会让之前被策略剔除的包回来。SOW 对剩余成员重新执行策略，所以从 `limit: 1` 的 Dist 中移除 `libpq5 18.3-1` 后，
先前被排除的 `18.2-1` 仍然保持排除。要恢复它，对它运行 `sow add`。

## 退出码 {#exit-codes}

| 码 | 触发条件 |
|---|---|
| `0` | 成员已移除并重建，或 `--check` 预览已打印 |
| `1` | 运行时 I/O 或渲染失败 |
| `2` | 用法错误——`--check` 与 `--skip` 同用、`--check` 与锁参数同用、选择有歧义、工作区未找到 |
| `4` | 仓库锁被占用，且给了 `--no-wait` 或 `--timeout` 到期 |
| `5` | 完整性或恢复错误 |
| `6` | 引用无匹配，或非裸名的引用有歧义；整批拒绝，不删除任何成员 |
{.wide .expand}

## 参见 {#see-also}

- [包引用](/zh/docs/reference/package-ref/) —— 完整引用文法
- [`sow ls`](/zh/docs/command/ls/)、[`show`](/zh/docs/command/show/) 与 [`where`](/zh/docs/command/where/) —— 找到要移除的精确引用
- [sow add](/zh/docs/command/add/) —— 反向操作
- [sow build](/zh/docs/command/build/) —— `--skip` 之后构建
- [成员策略](/zh/docs/feature/policy/) —— 如何重新添加被移除的成员
- [`sow retain`](/zh/docs/command/retain/) 与 [`sow gc`](/zh/docs/command/gc/) —— 何时可以回收包文件
