---
title: "sow.yml 配置参考"
linkTitle: "配置参考"
description: "sow.yml 每个字段的默认值与校验规则，以及密钥引用、口令文件约定和发布目标。"
categories: [Reference]
tags: [config, standard-repository]
url: "/zh/docs/reference/config/"
weight: 200
icon: fa-solid fa-file-code
---

`sow.yml` 是工作区的配置文件，工作区就是存放[标准仓库](/zh/docs/start/concepts/#plain-or-managed)的目录。它声明有哪些仓库，
每个仓库提供哪些 Dist、各用什么包策略，索引和软件包怎么签名，构建结果发布到哪里。手工编辑这个文件，或者需要查某个字段的确切默认值、
校验规则时，查这一页。简易仓库没有配置文件，`sow create` 与 `sow prune` 从不读取它。

<span id="完整示例" data-td-print-local></span>

## 完整示例 {#complete-example}

下面的文件用到了所有配置段，注释写明字段省略时的默认值。必填的只有 `schema` 和每个 Dist 的 `format`：
单写一行 `schema: sow/v3` 就是一个合法的空工作区。

```yaml
schema: sow/v3                         # 必填
architectures: [x86_64, aarch64]       # 默认值；也接受别名 amd64、arm64

repos:
  pgsql:                               # 公开目录树位于 <workspace>/pgsql/
    protected: true                    # 拒绝 `sow repo rm`；默认 false
    signing:                           # 省略时索引不签名，软件包原样保存
      rpm:
        packages:                      # 用主机上的 rpm 与 GPG 给 RPM 文件签名
          mode: fill                   # 默认：有密钥时 fill，无密钥时 never
          key: agent://7F721C4AD40F4A9D8CA578BFAC7E4690B50CCF3B
          passfile: /run/secrets/rpm-password
          trusted_keys: [keys/upstream.asc]
        metadata:                      # 生成 repodata/repomd.xml.asc
          key: keys/repo-signing.asc
          passfile: /run/secrets/gpg-password
      deb:
        metadata:                      # 生成 InRelease 与 Release.gpg
          key: keys/repo-signing.asc
          passfile: /run/secrets/gpg-password
    dists:
      el9:
        format: rpm                    # 必填：rpm 或 deb；创建后不可修改
        limit: 2                       # 保留的最新版本数；默认 0 表示全部保留
        exclude:
          - kind: [debuginfo, debugsource, llvmjit]
      el10:
        format: rpm
        architectures: [x86_64]        # 默认：工作区架构列表
      bookworm:
        format: deb
        exclude:
          - kind: [dbgsym, dbg]
          - name: ["*-experimental"]
            arch: [aarch64]

targets:
  mirror:                              # 复制到本地目录
    repository: pgsql
    provider: filesystem
    endpoint: file:///srv/www          # 目录必须已经存在
    prefix: pgsql
    public_endpoint: https://repo.example.com/pgsql/
    max_cache_ttl: 5m
  cdn:                                 # 上传到 Cloudflare R2
    repository: pgsql
    provider: r2
    endpoint: https://0123456789abcdef.r2.cloudflarestorage.com
    bucket: packages                   # region 默认为 auto
    prefix: pgsql
    credential: env://SOW_R2_CREDENTIAL
    public_endpoint: https://cdn.example.com/pgsql/
    max_cache_ttl: 24h
```

每次编辑后先检查文件，再看 SOW 实际会用到的配置：

```bash
sow config check
sow config show -r pgsql
```

`config check` 解析文件，与每个仓库已记录的状态比对，并解析所有签名引用。文件可用时退出码为 `0`，否则：

- `2`：文件本身有误，例如 YAML 语法错误、未知字段、名称不合法，或取值超出规则。
- `6`：文件合法但无法应用。签名引用解析不出来，文件删掉了已有状态的仓库或 Dist，或者删掉了成员或已构建的构建快照（Generation）仍在使用的架构。
- `5`：某个 Dist 的 `format` 与创建时不同。

`config show` 输出填好全部默认值、附上已解析密钥指纹的生效配置。工作区有多个仓库时，用 `-r` 选一个，或用 `--all` 输出整个工作区。

<span id="文件是怎么读的" data-td-print-local></span>
<span id="文件规则" data-td-print-local></span>

## 文件规则 {#file-rules}

- 整个文件是一个 YAML 文档，`schema: sow/v3`。未知字段、重复键和第二个文档都是错误。
- 文件名为 `sow.yml` 或 `sow.yaml`，放在工作区根目录，是不超过 16 MiB 的普通文件。读取时跟随指向普通文件的符号链接；
  `sow init` 创建 `sow.yml`，并拒绝符号链接。`sow.yml` 与 `sow.yaml` 同时以普通文件存在会报错。使用 `sow.yml` 时，允许存在名为 `sow.yaml` 的仓库目录。
- `sow init`、`repo new`/`rm`、`dist new`/`rm` 在执行过程中自动修改这个文件。策略、签名和发布目标由你直接编辑。
  SOW 读取文件时应用默认值，但不会把默认值写回文件。
- 手工加入的仓库或 Dist 只是声明。运行 `sow init` 创建它的状态，或者直接用会同时完成两步的 `sow repo new`、`sow dist new`。
  删除时用 `sow repo rm` 或 `sow dist rm`；直接从文件里删掉的话，它的状态仍然存在，`config check` 会以退出码 `6` 失败。
- 冻结的 `sow/v2` 工作区在用 [`repo migrate`](/zh/docs/command/repo/#sow-repo-migrate) 升级之前，仍可由 `config check`、`repo ls`、`repo show`、`dist ls`、`dist show` 读取。

<span id="根级字段" data-td-print-local></span>
<span id="architectures" data-td-print-local></span>
<span id="工作区" data-td-print-local></span>

## 工作区 {#workspace}

| 字段 | 类型 | 默认值 | 含义 |
|---|---|---|---|
| `schema` | 字符串 | 必填 | 必须为 `sow/v3` |
| `architectures` | 字符串列表 | `[x86_64, aarch64]` | 本工作区的 Dist 可以构建的 CPU 架构族 |
| `repos` | 映射 | 空 | 仓库名称和设置 |
| `targets` | 映射 | 空 | 发布目标名称和设置 |
{.wide .expand}

SOW 只有两个架构族：`x86_64` 和 `aarch64`。`amd64` 是 `x86_64` 的别名，`arm64` 是 `aarch64` 的别名，SOW 保存规范名称。
显式写出的列表不能为空，规范化之后也不能重复。`noarch` 和 `all` 是包架构而不是架构族，写在这里会被拒绝；
这些架构无关包会由 SOW 自动放进 Dist 的每个架构视图。

<span id="repository-仓库" data-td-print-local></span>
<span id="protected" data-td-print-local></span>
<span id="名称约束" data-td-print-local></span>
<span id="仓库" data-td-print-local></span>

## 仓库 {#repository}

| 字段 | 类型 | 默认值 | 含义 |
|---|---|---|---|
| `protected` | 布尔值 | `false` | 拒绝 `repo rm`，带 `-f` 也不行 |
| `signing` | 映射 | 元数据不签名；包 `mode: never` | [签名设置](#signing) |
| `dists` | 映射 | 空 | Dist 名称和设置 |
{.wide .expand}

`protected` 防止误删整个仓库，不阻止包变更或 `dist rm`。要删除受保护的仓库，先把它设为 `false`，运行 `sow config check`，再执行 `sow repo rm`。

仓库、Dist 和发布目标的名称必须匹配 `[a-z0-9][a-z0-9._-]*`，且不能是保留名称
`.`、`..`、`.sow`、`pool`、`dists`、`sow.yml`、`workspace.lock`、`workspace-ops`、`repo-locks`。
仓库的状态目录、数据库和 SQLite 伴随文件各自需要独立路径。例如，仓库 `db` 的数据库是 `.sow/db.db`，仓库 `db.db` 的状态目录也需要这个路径，因此两个名称不能同时使用。

<span id="format" data-td-print-local></span>
<span id="architectures-1" data-td-print-local></span>
<span id="limit" data-td-print-local></span>

## Dist {#dist}

| 字段 | 类型 | 默认值 | 含义 |
|---|---|---|---|
| `format` | 字符串 | 必填 | `rpm` 或 `deb`；Dist 创建后不可修改 |
| `architectures` | 字符串列表 | 工作区列表 | 工作区架构族的非空子集 |
| `limit` | 整数 | `0` | 每个二进制包名、规范架构保留的最新版本数；`0` 表示全部保留 |
| `exclude` | 规则列表 | 空 | [排除规则](#exclusion-rules) |
{.wide .expand}

增加架构会让 Dist 变脏，随后 `sow build` 生成新的架构视图。成员或构建快照仍引用某个架构时，不能移除它。如果变更会撤下已配置目标发布过且仍受保护的入口文件，例如某个 RPM 架构的 `repomd.xml`，构建也会拒绝这次变更。见[已发布的入口文件](#published-files-stay-put)。

`limit` 必须为零或正数。RPM 按 epoch-version-release 比较版本，插入符 `^` 快照版本排在下一个正式修订版本之前（`2.0^20250611 < 2.0.1`）；
DEB 使用 Debian 版本排序。架构无关包（`noarch`、`all`）单独成组。新版本进来时 `limit` 会移除较旧的成员，
之后放宽 `limit` 也不会把它们找回来，需要重新加入这些包文件。

<span id="exclude" data-td-print-local></span>
<span id="排除规则" data-td-print-local></span>

### 排除规则 {#exclusion-rules}

```yaml
exclude:
  - kind: [debuginfo, debugsource, dbgsym, dbg, llvmjit]
  - name: ["test-*", "*-experimental"]
    arch: [aarch64]
```

任一规则匹配，包就被排除；一条规则的所有字段都匹配，规则才算匹配；一个字段中任一模式匹配，字段就算匹配。
上例排除所有调试包，以及为 `aarch64` 构建的 `test-*`、`*-experimental` 包。
排除规则先于 `limit` 执行，作用于 Dist 的全部候选成员。

| 字段 | 匹配对象 |
|---|---|
| `name` | 二进制包名 |
| `source` | 规范化的 RPM `SOURCERPM` 或 DEB `Source` 名称 |
| `arch` | `x86_64`、`aarch64` 或 `neutral` |
| `kind` | 由包名后缀确定。RPM：`debuginfo`、`debugsource`、`llvmjit`；DEB：`dbgsym`、`dbg`；其余为 `main` |
| `format` | `rpm` 或 `deb` |
{.wide .expand}

模式区分大小写，可以是精确字符串，也可以是 shell 通配符（`*`、`?`、`[...]`）。空规则、空模式或带首尾空白的模式、
同一字段内重复的模式、非法通配符都会报错。取值不会与包可能具有的属性比对，所以 `kind: [debuginf]` 这样的拼写错误能通过校验，但匹配不到任何包。
如何解读结果见[成员策略](/zh/docs/feature/policy/)。

<span id="签名" data-td-print-local></span>

## 签名 {#signing}

签名按仓库配置，分为三个互相独立的配置块。三者都不配置时，SOW 发布未签名的索引，软件包按收到时的字节原样保存。

| 配置块 | 签名对象 | 输出 |
|---|---|---|
| `signing.rpm.metadata` | RPM 索引清单 | `repodata/repomd.xml.asc` |
| `signing.deb.metadata` | APT 发布清单 | `InRelease`、`Release.gpg` |
| `signing.rpm.packages` | RPM 包文件 | 嵌入每个 RPM 的签名 |
{.wide .expand}

DEB 包文件从不重签，APT 通过已签名的 `Release` 信任它们。密钥轮换、包复用和客户端配置见[签名模型](/zh/docs/feature/signing/)。

<span id="rpmpackages" data-td-print-local></span>
<span id="rpm-包设置" data-td-print-local></span>

### RPM 包设置 {#rpm-package-settings}

| `rpm.packages` 字段 | 默认值 | 含义 |
|---|---|---|
| `mode` | 无密钥时 `never`，有密钥时 `fill` | `never`、`fill` 或 `always` |
| `key` | 无 | 签名者的[密钥引用](#key-references)；`fill`、`always` 必填 |
| `passfile` | 无 | [口令文件](#passfile)；需要同时配置 `key` |
| `trusted_keys` | 空 | 额外的公钥引用，`fill` 会保留这些密钥的签名 |
{.wide .expand}

| 模式 | 行为 | 适用场景 |
|---|---|---|
| `never` | 原样保存输入字节 | 不给包签名，或必须原样保留上游字节 |
| `fill` | 签名能用 `key` 或受信密钥验证的包保持不变，其余包签名 | 上游已签名的包与自己构建的包混在一起 |
| `always` | 已由 `key` 签名的包保持不变，其余包全部重签 | 每个包都必须带你的签名 |
{.wide .expand}

`key` 的公钥部分自动受信。`trusted_keys` 中重复列出同一引用会报错。

包签名对暂存副本调用主机上的 `rpm` 命令，因此私钥必须已经在 `rpm` 使用的 GPG 环境中。
在 `key` 里写一个密钥文件只是指明签名者，不会把私钥导入那个环境。

<span id="rpmmetadata-与-debmetadata" data-td-print-local></span>
<span id="元数据设置" data-td-print-local></span>

### 元数据设置 {#metadata-settings}

`rpm.metadata` 与 `deb.metadata` 接受相同的字段：

| 字段 | 默认值 | 含义 |
|---|---|---|
| `key` | 无 | [密钥引用](#key-references)；不配置时索引不签名 |
| `passfile` | 无 | [口令文件](#passfile)；需要同时配置 `key` |
| `passphrase` | 无 | [旧版口令引用](#passphrase-references)；需要同时配置 `key`，不能与 `passfile` 同用 |
{.wide .expand}

<span id="key-引用文法" data-td-print-local></span>
<span id="密钥引用" data-td-print-local></span>

### 密钥引用 {#key-references}

| 形式 | 示例 | 解析结果 |
|---|---|---|
| 路径 | `keys/repo.asc` | OpenPGP 密钥文件；相对路径从工作区根开始 |
| `file://` | `file:///secure/repo.asc` | OpenPGP 密钥文件 |
| `env://` | `env://SOW_METADATA_KEY` | 环境变量，内容为 ASCII 装甲格式密钥、文件路径或 GPG 密钥标识 |
| `agent://` | `agent://7F721C4AD40F4A9D8CA578BFAC7E4690B50CCF3B` | 本地 GPG 环境中的密钥 |
{.wide .expand}

环境变量名匹配 `[A-Za-z_][A-Za-z0-9_]*`。GPG 密钥标识是 16 位 key ID，或 40、64 位指纹，字母大小写均可。

密钥文件保存 ASCII 装甲格式或二进制 OpenPGP 数据，最大 16 MiB，装甲围栏之外的说明文字会被忽略。
它可以是普通文件，也可以是指向普通文件的符号链接，例如 Kubernetes Secret 挂载。
SOW 拿到私钥内容时，直接在进程内签名元数据，支持 RSA、EdDSA（Ed25519、Ed448）、ECDSA 与 DSA 密钥；
引用解析为 GPG 密钥标识时（无论来自 `agent://` 还是环境变量），改为调用外部 `gpg`。

签名用的 `key` 必须解析为恰好一个主密钥。`trusted_keys` 文件可以包含多个完整公钥，包括连续的 ASCII 装甲块；
SOW 读取整个密钥集合，遇到格式错误或被截断的输入直接拒绝，不会悄悄只用第一个密钥。

### 口令文件 {#passfile}

受口令保护的私钥在签名时需要口令。SOW 从你指定的文件读取口令，因此口令不会出现在 `sow.yml`、命令行或环境变量的值里。
RPM 包、RPM 元数据与 APT 元数据共用这一机制，密钥文件和 `agent://` 密钥都适用。

**口令来源的选择。** 对每个签名密钥，SOW 按下列顺序取第一个已设置的来源：

1. 命令行 `--passfile PATH`：作用于本次执行用到的所有密钥。
2. `sow.yml` 中该密钥自己的 `passfile`，或旧版 `passphrase` 引用。
3. `SOW_GPG_PASSFILE`：没有配置口令来源的密钥使用的默认路径。
4. 都没有：交给现有的密钥、GPG 或 RPM 设置解锁。

```bash
sow create ./packages -S 0123456789ABCDEF --passfile /run/secrets/gpg-password
export SOW_GPG_PASSFILE=/run/secrets/gpg-password
sow config check
sow build -r demo
```

`passfile` 与 `key` 同级，位于 `repos.<name>.signing.rpm.packages`、`signing.rpm.metadata` 或 `signing.deb.metadata` 下，没有顶层设置。
`passfile: ""` 视为未设置。命令行覆盖不会跳过校验：同一元数据密钥同时设置了 `passfile` 与 `passphrase`，仍然报错。

**路径。** `passfile` 接收的是普通文件系统路径，不是 `file://` 之类的 URL，也不是变量名。
命令行和 `SOW_GPG_PASSFILE` 中的相对路径以进程当前目录为基准，`-C` 不改变这一点；`sow.yml` 中的相对路径以工作区根为基准。
SOW 不展开配置值或环境变量值中的 `~`、`$VARIABLE`（命令行参数中的这些写法由 shell 展开），也不搜索任何默认位置。
需要在多条命令间复用同一个文件时，把 `SOW_GPG_PASSFILE` 设为绝对路径。
`SOW_GPG_PASSFILE` 为空、恰好被选中且需要口令时会报错；不想使用它时应取消设置。

**文件格式。** 文件内容就是口令本身：

- 单行、非空，含可选行尾在内最多 64 KiB。可选的 UTF-8 BOM 会被移除。
- 可以没有末尾换行；恰好移除末尾的一个 LF 或 CRLF。
- 不做任何 trim：首尾的空格和制表符都属于口令。引号、`#`、反斜杠按字面处理，不支持注释、转义或 `NAME=value` 写法。
- 以下情况会被拒绝：空文件、空行、NUL、口令中间的 CR 或 LF、单独的末尾 CR、多余的空行。只含空格的口令不算空。
- 路径可以是普通文件、符号链接（包括 Kubernetes Secret 挂载）或命名管道。管道的写入端有 2 秒时间写入口令并关闭写端。

把文件放在仓库和任何公开服务目录之外，通常设为 `0600` 并放在私有目录中。SOW 不强制要求恰好 `0600`，
所以访问控制得当的只读 secret 挂载也能用。能读这个文件的人就能读到口令。

**何时读取、如何失败。** SOW 只在签名或执行签名检查时读取选中的来源。来源不存在、不可读或格式错误时命令直接失败，
不会改用下一个来源，也不会弹出口令输入框。指定了来源时，外部 GPG 以 [batch loopback 模式](https://www.gnupg.org/documentation/manuals/gnupg/GPG-Esoteric-Options.html)运行，
需要 agent 允许该模式；需要触摸或输入 PIN 的硬件密钥仍然需要这些操作。

没有任何来源时，加密的元数据私钥文件仍需要口令引用。外部 GPG 元数据签名可以使用 agent 已解锁的密钥，但会禁用 pinentry。
RPM 包签名沿用它原有的 agent 与宏配置行为。未加密的密钥不需要口令文件。`SOW_GPG_PASSFILE` 只提供口令：
`sow create` 仍需 `--sign-with` 才会签名。

**接受 `--passfile` 的命令。** `create`（同时指定 `--sign-with`）、`init`、`config check`、`repo new`/`rm`/`migrate`、
`dist new`/`rm`、`add`、`rm`、`build` 和 `export rpm-leaf`。`add --skip` 仍可能签包，`rm --check` 可能渲染带签名的预览元数据。
`publish`、本地与目标端 `gc`、`log prune` 也接受它，因为完成被中断的操作可能需要签名；恢复时会按本次执行和当前配置重新选择来源。
查询命令、`config show` 和只验证公开签名的 `check` 从不读取口令文件。`retain` 与 `prune` 不接受 `--passfile`。

**SOW 如何处理口令。** 口令值不会写入日志、恢复日志、配置输出、仓库状态或公开文件。外部 GPG 元数据签名通过私有文件描述符接收口令。
RPM 签一个包可能多次调用 GPG，因此 RPM 签名会在 `$TMPDIR`（未设置时为 `/tmp`）下的私有 `sow-gpg-pass-*` 目录中写一个 `0600` 文件，
调用返回后先用零字节覆写再删除；进程被强制终止时这个文件可能残留。签名工具失败时，SOW 从其 stderr 的前 4 KiB 内提取诊断信息。
只修改 `passfile` 路径不会改变签名身份，也不会让任何 Dist 变脏。

<span id="passphrase-引用" data-td-print-local></span>

### Passphrase 引用（旧版） {#passphrase-references}

元数据密钥仍接受旧的 `passphrase` 字段，可写成路径、`file://` 或 `env://` 引用，也可配合 GPG 密钥标识使用。
它与单个密钥的 `passfile` 优先级相同：高于 `SOW_GPG_PASSFILE`，低于 `--passfile`。同一个密钥同时设置 `passfile` 与 `passphrase` 会报错。
新配置建议用 `passfile`。已有密钥从 `passphrase` 改为 `passfile` 可能触发一次元数据重建，因为已记录的配置身份包含旧引用。

旧引用保持原来按字节处理的规则：最多 64 KiB、非空、不含 NUL；先去掉末尾一个 LF，再去掉末尾一个 CR。
进程内签名允许这类口令包含其他字节；外部 GPG 要求单行。旧文件引用中的相对路径与密钥文件一样，从工作区根开始解析。

### 检查签名设置 {#check-signing-settings}

引用格式错误时 `config check` 返回 `2`，引用无法解析或不能签名时返回 `6`。它会解锁元数据私钥文件并检查能否签名，
外部 GPG 元数据密钥还会做一次试签。加密元数据私钥的口令错误或缺失，报错表现为该密钥无法用于签名。
对 RPM 包签名，检查范围是口令文件格式、所需工具以及私钥是否可用。它不会真的签包，因此不能证明口令正确；
口令是否正确要等到第一次需要签包时才知道。

`config show` 会在签名设置中加入公钥身份：`key_fingerprint`，启用 RPM 包签名时还有 `key_snapshot_sha256`、
`trusted_key_fingerprints`、`trusted_key_snapshot_sha256s`。指纹数组与快照数组各自排序，不能按下标配对。
这些只是输出字段，`sow.yml` 不接受它们。

<span id="发布目标" data-td-print-local></span>

## 发布目标 {#publication-targets}

发布目标把一个仓库的公开目录树（`pool/` 与 `dists/`）复制到某个目录或 R2 存储桶，让客户端可以从工作区主机以外的地方安装。
[`sow publish TARGET`](/zh/docs/command/publish/) 先上传软件包，再上传引用它们的索引，最后通过 `public_endpoint` 验证结果。

| 字段 | Provider | 必填 | 规则 |
|---|---|---|---|
| `repository` | 两者 | 是 | `repos` 中定义的仓库 |
| `provider` | 两者 | 是 | `filesystem` 或 `r2` |
| `endpoint` | 两者 | 是 | filesystem：`file:///absolute/path`，不能是 `/`。R2：不带路径的 `https://host`；仅 `localhost`、`127.0.0.1`、`::1` 可用 `http://` |
| `region` | R2 | 否 | 默认 `auto`；字母、数字和 `-`，1–64 个字符，不区分大小写 |
| `bucket` | R2 | 是 | DNS 兼容名称：1–63 个 `a-z`、`0-9`、`.`、`-` 字符，以字母或数字开头和结尾，不含 `..` |
| `prefix` | 两者 | 否 | endpoint 下的相对路径；空值表示存储根 |
| `credential` | R2 | 是 | `env://NAME` 或 `file:///absolute/path` |
| `public_endpoint` | 两者 | 是 | SOW 验证已发布文件的 URL。R2：`http(s)://`；filesystem：`http(s)://` 或 `file://` |
| `max_cache_ttl` | 两者 | 是 | 不小于 `0` 的 Go duration，如 `0s`、`5m`、`24h` |
| `authoritative_workspace` | 两者 | 否 | 默认 `true`；写 `false` 或 `null` 会报错 |
| `single_writer` | 两者 | 否 | 默认 `true`；写 `false` 或 `null` 会报错 |
| `exclusive_write_authority` | 两者 | 否 | 默认 `true`；写 `false` 或 `null` 会报错 |
{.wide .expand}

filesystem 目标不允许出现 `region`、`bucket`、`credential`。能规范化的部分 SOW 会自动处理：协议和主机名的大小写、默认端口、
`endpoint` 的末尾斜杠、`public_endpoint` 一律补上的末尾 `/`，以及时长（`24h` 变为 `24h0m0s`）。其余部分必须本来就是规范写法：

- `prefix` 不能以 `/` 开头或结尾，不能有空段、`.` 段或 `..` 段，不能含反斜杠、`?`、`#` 或百分号编码的分隔符，只能使用可见 ASCII 字符。
- `endpoint` 与 `public_endpoint` 不能带用户名、查询串或片段，`public_endpoint` 的路径中不能有 `.` 段或空段。
- `file://` 形式的 `public_endpoint` 必须正好指向发布目录本身，即 endpoint 路径加上 `prefix`；指向其他目录时 `publish` 会拒绝。

**缓存寿命。** `max_cache_ttl` 是客户端、代理或 CDN 缓存一个已发布文件的最长时间。目标端 GC 会把某次发布替换下来的文件
在发布后至少保留这么久，让缓存中的旧索引仍然找得到对应的软件包。把它设为 HTTP 服务使用的最长缓存寿命。
设为 `0s` 后，只要已记录的宽限期结束且没有受保护的引用，被替换的文件最早可在下次目标 GC 时成为候选。R2 默认只报告候选对象，删除需指定 `--delete`。允许的上限是 Go 最大 duration 减去 24 小时，含上限。

**写入权。** 三个权限字段声明了目标端 GC 所依赖的前提：此工作区是目标前缀下唯一的写者。它们默认为 `true`，不能关闭。
同理，两个目标不能重叠：同一存储上，前缀不能相同或互相嵌套，空前缀与任何前缀都重叠；两个 R2 目标只要 endpoint 和 bucket 相同，
无论 `region` 怎么写都算同一存储。filesystem 目标解析出的目录不能相同或互相嵌套。

**filesystem endpoint。** 首次发布前先创建 endpoint 目录。它必须是真实目录，不能是符号链接；SOW 在其下创建 prefix。

**R2 凭据。** `credential` 指向的环境变量或文件包含一个 JSON 文档：

```json
{"access_key_id":"YOUR_ACCESS_KEY_ID","secret_access_key":"YOUR_SECRET_ACCESS_KEY"}
```

也可以包含 `session_token`。未知字段、多余的尾部数据、缺少的键以及超过 64 KiB 的内容都会被拒绝。
凭据文件必须解析为普通文件，允许指向普通文件的符号链接。`config check` 只校验引用的格式；环境变量未设置或文件不可读，
要到运行 `publish` 或目标端 `gc` 时才会暴露，此时命令返回退出码 `5`。凭据不会出现在公开目录树或 `config show` 的输出中。

<span id="published-files-stay-put" data-td-print-local></span>

**已发布的入口。** 目标仍在配置中时，SOW 保护其已发布快照中的 `repomd.xml`、`Release`、`InRelease`、`Release.gpg` 和 `repomd.xml.asc` 路径。构建可以更新这些文件，也可以轮换按摘要命名的元数据。如果变更会撤下受保护的路径，例如删除已发布的 RPM 架构视图或关闭该视图的元数据签名，命令返回 `6` 并报告 `mutation would withdraw published pointer`。要撤下入口，先停用或迁移目标绑定。

**修改发布目标。** 首次发布会把目标绑定到它的仓库、Provider、存储身份（endpoint、region、bucket）和前缀。
之后要修改目标名称、`public_endpoint` 或 `max_cache_ttl`，编辑文件后用 [`publish --rebind`](/zh/docs/command/publish/#rebind-mutable-target-settings) 确认变更。
仓库、Provider、endpoint、region、bucket 和 prefix 不能重新绑定，需要配置新的目标。
尚未完成的目标端维护可能阻止修改 TTL 或 `public_endpoint`，需等维护完成。

<span id="sowyml-里没有什么" data-td-print-local></span>
<span id="固定设置" data-td-print-local></span>

## 固定设置 {#fixed-settings}

有些内容没有对应字段，因为 SOW 会自行推导。仓库路径固定为 `<workspace>/<name>`，APT 索引的 component 固定为 `main`，
架构视图由 Dist 配置与包头信息决定。构建快照的保留由 [`retain`](/zh/docs/command/retain/) 管理，而不是在文件里写一个保留数量。

这些路径的具体位置见[仓库布局](/zh/docs/reference/layout/)，在脚本中处理 `config check` 的结果见[退出码](/zh/docs/reference/exit-codes/)。

<span id="延伸阅读" data-td-print-local></span>
