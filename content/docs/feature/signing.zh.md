---
title: "签名模型"
linkTitle: "签名模型"
description: "签名仓库元数据，让客户端识破被篡改的镜像；签名 RPM 文件，让每个包自带证明；并安全地轮换密钥。"
categories: [Feature]
tags: [signing, rpm, apt]
url: "/zh/docs/feature/signing/"
weight: 600
icon: fa-solid fa-key
---

客户端可以校验两样不同的东西。开启 DNF 的 `repo_gpgcheck=1` 或配置 APT 的 `Signed-By` 密钥环后，客户端校验的是仓库元数据：
签过名的索引列出了每个包及其校验和，所以镜像、代理或 CDN 只要改动了索引或软件包，在安装之前就会被发现。
开启 DNF 的 `gpgcheck=1` 后，客户端校验的是每个 RPM 文件内嵌的签名，这个签名无论文件被复制到哪里都跟着包走。
两种校验的机制、工具都不同，用的密钥也可以不同，所以 SOW 在每个[标准仓库](/zh/docs/start/concepts/#plain-or-managed)里分别配置它们。

<span id="两条独立的信任链" data-td-print-local></span>
<span id="客户端验证什么" data-td-print-local></span>
<span id="签名对象" data-td-print-local></span>

## 签名对象 {#what-gets-signed}

| 配置 | 签名内容 | 输出 | 客户端设置 |
|---|---|---|---|
| `signing.rpm.metadata` | RPM 索引清单 | `repodata/repomd.xml.asc` | DNF `repo_gpgcheck=1` |
| `signing.deb.metadata` | APT 发布清单 | `InRelease`、`Release.gpg` | APT `Signed-By` |
| `signing.rpm.packages` | RPM 包 | 内嵌 OpenPGP 签名 | DNF `gpgcheck=1` |
{.wide .expand}

SOW 每次构建索引时签名元数据，元数据签名不会动包字节。RPM 包签名则写进文件本身，会改变包字节和 SHA-256，
所以 SOW 只在包进入包池时签一次。SOW 不给 DEB 文件签名：APT 信任一个 `.deb`，依据是它的校验和出现在已签名的索引里。

<span id="配置" data-td-print-local></span>
<span id="配置元数据签名" data-td-print-local></span>

## 配置元数据签名 {#configure-metadata-signing}

```yaml
repos:
  demo:
    signing:
      rpm:
        metadata:
          key: file:///secure/repo-signing.asc
      deb:
        metadata:
          key: file:///secure/repo-signing.asc
    dists:
      el9:
        format: rpm
      trixie:
        format: deb
```

这个仓库有两个 Dist（软件包集合）：RPM 的 `el9` 和 DEB 的 `trixie`，二者可以共用一把密钥，也可以各用各的。私钥带口令时，在 `key` 旁边加上 `passfile: /run/secrets/gpg-password`；
其他口令来源见[密钥引用](#key-and-passphrase-references)。然后检查配置、构建并校验：

```bash
sow config check
sow build -r demo
sow check -r demo
```

`config check` 会解锁每把元数据密钥并确认它能签名，所以口令错误或密钥不合用会在这一步暴露，而不是在构建中途失败。
`check` 校验构建结果中的每个签名。未配置密钥时，SOW 生成未签名的索引。客户端配置见[仓库签名](/zh/docs/tutorial/signing/#5-enable-dnf-verification)。

<span id="四种密钥引用形态" data-td-print-local></span>
<span id="密钥与口令引用" data-td-print-local></span>

## 密钥引用 {#key-and-passphrase-references}

`key` 接受四种引用形式。形式决定了私钥放在哪里、由哪个程序用它签名：

| 引用 | 私钥位置 | 元数据由谁签名 | 典型用途 |
|---|---|---|---|
| `keys/repo.asc` | OpenPGP 密钥文件，相对于工作区根目录 | SOW 进程内 | 随工作区存放的专用仓库密钥 |
| `file:///secure/repo.asc` | 绝对路径的 OpenPGP 密钥文件 | SOW 进程内 | 以 Secret 形式挂载在工作区外的密钥 |
| `env://SOW_METADATA_KEY` | 环境变量，值为 ASCII 装甲格式密钥、文件路径或 GPG 密钥标识 | 取决于变量值 | 由 CI 注入的密钥 |
| `agent://KEY_ID_OR_FINGERPRINT` | 本地 GPG 密钥环或 agent | 外部 `gpg` | 不能离开 GPG 的密钥，例如存放在硬件令牌上的密钥 |
{.wide .expand}

用密钥文件签名元数据不需要安装 GPG。凡是解析为 GPG 密钥标识（16 位十六进制 key ID，或 40、64 位十六进制指纹）的引用，都会调用外部 `gpg`。

对于带口令的密钥，SOW 从文件读取口令，不接受命令行参数直接传口令。它按顺序取第一个已设置的来源：
命令行的 `--passfile PATH`、该密钥自己的 `passfile`、环境变量 `SOW_GPG_PASSFILE`。口令文件只有一行，就是口令本身。
选中的文件不存在或格式不对时，命令直接失败，不会改用其他来源，也不会弹出口令提示。
确切格式、路径规则以及接受 `--passfile` 的命令见[口令文件](/zh/docs/reference/config/#passfile)。

<span id="rpm-包体签名" data-td-print-local></span>
<span id="信任环彼此独立验证" data-td-print-local></span>
<span id="配置-rpm-包签名" data-td-print-local></span>

## 配置 RPM 包签名 {#configure-rpm-package-signing}

包签名让客户端可以单独校验一个 RPM，例如文件被复制出仓库之后。SOW 借助主机上的 `rpm` 工具签名，
所以需要安装 `rpm` 和 `gpg`，并确保 `rpm` 所用的 GPG 环境里有对应私钥。`key` 引用只指明签名者，不会把私钥导入这个环境。

```yaml
signing:
  rpm:
    packages:
      mode: fill
      key: agent://7F721C4AD40F4A9D8CA578BFAC7E4690B50CCF3B
      trusted_keys: [keys/upstream.asc]
```

模式决定每个新进入的 RPM 如何处理：

| 模式 | 新进入的 RPM | 适用场景 |
|---|---|---|
| `never` | 原样保存输入字节 | 按原样发布构建产物，或客户端不启用 `gpgcheck` |
| `fill` | 签名可由 `key` 或 `trusted_keys` 中任一密钥验证时原样保留，否则用 `key` 签名 | 仓库里既有可信的上游包，也有自己构建的包；客户端需导入你的密钥和每个受信上游密钥 |
| `always` | 已由 `key` 签名时原样保留，否则用 `key` 重签 | 所有包都必须能用你这一把密钥验证 |
{.wide .expand}

没有密钥时默认 `never`，有密钥时默认 `fill`；`fill` 和 `always` 都必须配置密钥。
`sow repo new` 会在 `sow.yml` 里显式写入 `mode: never`，所以加密钥时要同时设置 `mode`，或者删掉这一行。

签名发生在包进入包池时，也就是 `add` 期间。SOW 在私有副本上签名，输入文件保持不变；
只有当结果带有 `key` 的有效签名、且包身份和去除签名后的包体都没有变化时，才接受这个结果。此后包池对象不可变。
构建会按当前策略检查已入库的 RPM，但从不重签，因为已发布的包 URL 必须始终提供同样的字节：持有上一份索引的客户端和缓存期待的是原来的校验和。
所以要在导入 RPM 之前配置包签名；之后再启用，就要求 Dist 中已有的每个 RPM 本来就符合新策略。

<span id="更换密钥会让-dist-变-dirty" data-td-print-local></span>
<span id="更换密钥" data-td-print-local></span>

## 更换密钥 {#change-keys}

修改密钥引用，或者引用解析出的密钥发生变化，相关 Dist 都会变脏，下一次构建会重新签名它们的元数据。只修改 `passfile` 路径不会。

更换元数据密钥时，客户端会拒绝由它不信任的密钥签名的元数据，所以顺序很重要：先把新公钥分发给客户端，
再修改 `sow.yml` 中的 `key`，然后依次运行 `sow build`、`sow check` 和 `sow publish TARGET`。

已入库的包不可变，包签名无法原地更新。轮换包签名密钥要分步进行：

1. 把新密钥设为 `key`，使用 `mode: fill`。
2. 只要仍有旧密钥签名的包是成员，就在 `trusted_keys` 中保留旧公钥。
3. 加入新版本的包；`fill` 会用新密钥给其中未签名的包签名。
4. 旧包撤下或被新版本替代后，再从 `trusted_keys` 中移除旧密钥。
{.steps .td-steps-compact}

直接换成新密钥并使用 `always`，前提是 Dist 中已有的每个 RPM 都能用新密钥验证，否则构建会被拒绝。
如果新签名会让某个已有包 URL 对应不同的字节，应发布新的版本和文件名。

证书续期不会让旧包签名失效。RPM 验证按每个包的签名时间检查证书与签名子钥是否有效，
所以导出续期后的公钥时，要保留历史自签名和子钥绑定信息。

<span id="plain-模式" data-td-print-local></span>
<span id="plain-签名" data-td-print-local></span>

## 简易仓库签名 {#plain-signing}

`sow create` 可以给[简易仓库](/zh/docs/feature/plain/)中的 RPM 文件签名，但不签元数据。`KEY_ID` 是 16、40 或 64 位十六进制的 key ID 或指纹，可带 `0x` 前缀：

```bash
sow create /srv/offline --sign-with KEY_ID --passfile /run/secrets/gpg-password
```

默认只给没有可解析签名的 RPM 签名；`--overwrite` 会重签所有保留的 RPM。完整规则见 [`sow create`](/zh/docs/command/create/#signing-rpms)。

## 细节 {#details}

**密钥材料。** 密钥文件可以是 ASCII 装甲格式（容忍装甲围栏外的说明文字），也可以是二进制 OpenPGP 数据。
元数据签名支持 RSA、EdDSA（Ed25519 与 Ed448）、ECDSA 和 DSA 密钥。`key` 引用必须解析为恰好一个主密钥。
`trusted_keys` 文件可以包含多个完整公钥，包括连续的 ASCII 装甲块；SOW 读取整个密钥集合，拒绝格式错误或被截断的输入，不会只用第一个密钥了事。

**口令。** 三种签名设置都接受 `passfile`，`agent://` 密钥也不例外。显式指定口令文件后，外部 GPG 通过 loopback 模式非交互地解锁密钥。
旧的元数据 `passphrase` 引用仍然可用，优先级与 `passfile` 相同，但同一把密钥不能同时设置两者。
口令文件可以是普通文件、符号链接，或写入端须在 2 秒内提供内容的命名管道；SOW 会去掉可选的 UTF-8 BOM 和末尾一个 LF 或 CRLF，保留空格与制表符。
SOW 从不把口令写入日志，所以恢复时会根据当前命令和配置重新选择口令来源。

**检查能证明什么。** `config show` 显示引用和解析出的公钥身份，从不显示私钥或口令。
`config check` 解锁元数据密钥文件并检查能否签名；外部 GPG 元数据密钥还会试签一次。
对 RPM 包签名，它只检查口令文件格式、工具和私钥是否可用，不会签包，也不能证明口令正确，第一次需要签名的 `add` 才能证明。
详见 [`config check`](/zh/docs/command/config/#sow-config-check)。

**元数据签名。** 新的元数据签名使用 SHA-256，签名密钥必须在发布时间和当前时间都有效；验证历史签名时使用保留的证书。
新的发布要求 `InRelease`、`Release.gpg` 和 `repomd.xml.asc` 都使用 SHA-256、SHA-384 或 SHA-512，
因此升级后仍带有 SHA-1 元数据签名的工作区，要先运行一次 `build` 再发布；已有的发布尝试会继续使用它记录的文件。
配置了签名的空 Dist 与非空 Dist 生成同样的签名文件，`InRelease` 的签名正文与 `Release` 一致。

**包复用。** 导入的包与已有包对象的坐标和去除签名后的包体摘要都相同，且已有对象符合当前策略时，SOW 复用已存的签名字节。`never` 模式要求字节完全相同才能复用。

**RPM 签名格式。** SOW 用 `rpm --addsign` 签名，已有签名的包用 `rpm --resign`；设置了 `GNUPGHOME` 时会传入 `--define "_gpg_path $GNUPGHOME"`。
SOW 能验证 RPM v4 与 v6 签名：原生 v6 `RPMSIGTAG_OPENPGP` tag `278`（OpenPGP v4 与 v6 签名数组，含双签与多签 RPM）、
tag `267`（`RPMSIGTAG_DSA`）中的 RSA、DSA、ECDSA 与 EdDSA 签名，以及旧版 PGP 标签（包括历史 CentOS 的 OpenPGP v3、v4 签名）。
tag `278` 存在时以它为准。详见 [RPM 签名](/zh/docs/reference/compatibility/#rpm-signatures)。

完整配置流程见[仓库签名](/zh/docs/tutorial/signing/)，所有签名字段见[配置参考](/zh/docs/reference/config/#signing)。

<span id="继续阅读" data-td-print-local></span>
