---
title: "sow config"
linkTitle: "config"
description: "按 schema 与已有状态校验 sow.yml，并打印 SOW 实际生效的配置。"
categories: [Command]
tags: [cli, config]
url: "/zh/docs/command/config/"
aliases: ["/docs/reference/cli/config/"]
weight: 300
icon: fa-solid fa-file-code
---

每次修改 `sow.yml` 之后、下一次构建之前，运行 `sow config check`：拼写错误、非法名称、不可用的签名密钥，
以及已有仓库状态无法接受的改动，它都能在不碰任何文件的情况下查出来。想知道 SOW 对某个仓库或 Dist 实际会应用什么，
运行 `sow config show`，它会把所有默认值和继承值都展开。两个命令都是只读的。

## 语法 {#synopsis}

```text
sow config check [-C DIR] [--json] [--passfile PATH]
sow config show [--all] [-C DIR] [-r NAME] [-d NAME]... [--json]
```

`config check` 为签名检查接受 [`--passfile`](/zh/docs/command/#passfile)。`config show` 从不读取口令文件，也不接受这个选项。

## 示例 {#examples}

在 CI 里先校验再构建：

```bash
sow config check -C /srv/repo || exit 1
sow build -C /srv/repo -r pgsql
```

比较两个 Dist 的有效策略：

```bash
sow config show -r pgsql -d el9 > /tmp/el9.yml
sow config show -r pgsql -d el9-beta > /tmp/beta.yml
diff -u /tmp/el9.yml /tmp/beta.yml
```

## sow config check {#sow-config-check}

`config check` 解析并校验整个 `sow.yml`：schema 版本、名称、路径冲突、架构列表、Dist 格式、成员策略和签名密钥引用。
它还会检查配置与已有仓库状态是否兼容，并报告找到的工作区以及校验了多少对象：

```console
sow config check
configuration valid: /srv/repo repositories=1 dists=2
```

```console
sow config check --json
{"schema":"sow.cli/v1","command":"config check","ok":true,"repository":null,"operation":null,"result":{"workspace":"/srv/repo","repositories":1,"dists":2},"errors":[]}
```

### 参数 {#options}

| 参数 | 说明 | 默认 |
|---|---|---|
| `-C, --workdir DIR` | 工作区发现的起始目录 | 当前目录 |
| `--passfile PATH` | [本次签名的口令文件](/zh/docs/reference/config/#passfile) | 单个密钥配置，然后 `SOW_GPG_PASSFILE` |
| `--json` | 输出 JSON | false |
| `-h, --help` | 显示帮助 | — |
{.wide .expand}

### 严格拒绝未知字段 {#strict-field-rejection}

未知的配置键直接报错，而不只是告警，这样拼错的策略字段不会被悄悄忽略：

```console
sow config check
configuration error: load config "/srv/repo/sow.yml": parse sow.yml: yaml: construct errors: line 8: field bogus_field not found in type config.DistConfig
```

活跃的工作区必须使用 `schema: sow/v3`：

```console
sow config check
configuration error: load config "/srv/repo/sow.yml": config schema must be "sow/v3", got "invalid"
```

冻结的 `sow/v2` 工作区在迁移前仍可以查看：`config check`、`repo ls`、`repo show`、`dist ls` 和 `dist show` 只读取它，不做修改。

签名检查能做到哪一步，取决于签名方式：

- 元数据私钥文件会被解锁，并检查是否适合签名；外部 GPG 元数据密钥还会做一次非交互的试签。
- 对于启用中的 RPM 包签名，SOW 检查所选口令文件的格式、`rpm`/GPG，以及私钥是否可用。它不会真的签一个包，
  所以无法证明口令正确；RPM 宏也可能影响认证方式。第一次实际签包并验证输出，才是最终的检验。

只要还有东西在使用某个架构，就不能把它从工作区架构列表中移除。先从 Dist 配置、成员和已构建状态中去掉它。

## sow config show {#sow-config-show}

`config show` 以 YAML 输出所选范围的生效配置：

```console
sow config show
schema: sow/v3
architectures:
  - x86_64
  - aarch64
repos:
  pigsty:
    protected: false
    signing:
      rpm:
        packages:
          mode: never
    dists:
      el9:
        format: rpm
        architectures:
          - x86_64
          - aarch64
        limit: 0
        exclude: []
      trixie:
        format: deb
        architectures:
          - x86_64
          - aarch64
        limit: 0
        exclude: []
```

磁盘上的文件只包含你写下的内容：

```console
cat sow.yml
schema: sow/v3
architectures:
  - x86_64
  - aarch64
repos:
  pigsty:
    signing:
      rpm:
        packages:
          mode: never
    dists:
      el9:
        format: rpm
      trixie:
        format: deb
```

`show` 补上了 `protected: false`、每个 Dist 继承的 `architectures`、`limit: 0` 和空的 `exclude` 列表。
架构使用规范的架构族名称 `x86_64` 与 `aarch64`，对应的 DEB 名称是 `amd64` 与 `arm64`。

### 参数 {#options-1}

| 参数 | 说明 | 默认 |
|---|---|---|
| `--all` | 显示工作区中的全部仓库与 Dist，忽略 `-r` 与 `-d` | 关闭 |
| `-C, --workdir DIR` | 工作区发现的起始目录 | 当前目录 |
| `-r, --repo NAME` | 选择一个仓库 | 按选择规则 |
| `-d, --dist NAME` | 选择一个 Dist；可重复 | 按选择规则 |
| `--json` | 输出 JSON | false |
| `-h, --help` | 显示帮助 | — |
{.wide .expand}

<span id="用--r-d-做作用域投影" data-td-print-local></span>

### 用 -r/-d 选择配置范围 {#scope-projection-with--r-and--d}

`-r` 和 `-d` 把输出限定在所选对象上，想知道“这个 Dist 到底在用什么策略”，这是最快的办法：

```console
sow config show -r pigsty -d el9
schema: sow/v3
architectures:
  - x86_64
  - aarch64
repos:
  pigsty:
    protected: false
    signing:
      rpm:
        packages:
          mode: never
    dists:
      el9:
        format: rpm
        architectures:
          - x86_64
          - aarch64
        limit: 0
        exclude: []
```

不带 `--all` 时按一般的[仓库选择](/zh/docs/command/#repository-selection)规则处理，所以有多个仓库的工作区需要 `-r`。
在某个 Dist 目录内运行时，除非传入 `-d`，否则只显示该 Dist；其他情况显示所选仓库的全部 Dist。
`--all` 显示整个工作区，并忽略 `-r` 与 `-d`。

<span id="秘密永不输出" data-td-print-local></span>

### 签名引用 {#secrets-are-never-printed}

输出包含密钥引用和解析后的指纹，从不包含私钥内容或口令。配置中的 `passfile` 路径按原样显示；
`SOW_GPG_PASSFILE` 属于运行时来源，不会出现在输出中。

## 退出码 {#exit-codes}

| 码 | 触发条件 |
|---|---|
| `0` | 配置合法，或输出成功打印 |
| `1` | 运行时错误或密钥解析失败 |
| `2` | 用法或发现错误、选择有歧义、YAML 无效、未知字段或不支持的 schema |
| `5` | 既有状态、受控路径或恢复记录不一致 |
| `6` | 所选对象不存在、签名配置不可用，或配置与既有状态不兼容 |
{.wide .expand}

## 参见 {#see-also}

- [sow.yml 配置参考](/zh/docs/reference/config/) —— 全部配置键与完整示例文件
- [成员策略](/zh/docs/feature/policy/) —— `exclude` 与 `limit` 如何求值
- [签名模型](/zh/docs/feature/signing/) —— 密钥引用文法与两条信任链
- [sow init](/zh/docs/command/init/) —— 创建手写配置中声明的对象
- [sow check](/zh/docs/command/check/) —— 检查包文件、索引与私有状态
