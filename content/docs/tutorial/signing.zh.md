---
title: "仓库签名"
linkTitle: "仓库签名"
description: "签署仓库元数据，按需签署 RPM 软件包，让 dnf 与 apt 拒绝一切未经你签名的内容。"
categories: [Tutorial]
tags: [signing, apt, yum]
url: "/zh/docs/tutorial/signing/"
weight: 300
icon: fa-solid fa-key
---

未签名的仓库，等于信任任何能控制 Web 服务器或网络路径的人：被改过的索引或软件包照样能装上，客户端一声不吭。
客户端用两项相互独立的检查堵住这个口子，两项需要分别启用：

- **元数据签名** 证明索引出自你手。索引记录了每个软件包的校验和，所以验证过的索引也能发现服务器上被调包的软件包。
  `dnf` 在 `repo_gpgcheck=1` 时检查 `repomd.xml.asc`；`apt` 用 `Signed-By` 指定的公钥检查 `InRelease` 或 `Release.gpg`。
- **RPM 包签名** 嵌在每个 RPM 文件内部。`dnf` 在 `gpgcheck=1` 时检查它，文件离开你的仓库之后签名依然有效。
  DEB 没有对应机制：APT 通过签名的 `Release` 信任包哈希，所以 DEB 不需要单独的包签名。

| 签名对象 | SOW 产物 | 客户端设置 |
|---|---|---|
| RPM 元数据 | `repodata/repomd.xml.asc` | `repo_gpgcheck=1` |
| APT 元数据 | `InRelease` 与 `Release.gpg` | `Signed-By` |
| RPM 软件包 | RPM 内嵌签名 | `gpgcheck=1` |
{.wide .expand}

本教程创建一把专用签名密钥，签署 `pigsty` 仓库的元数据，按需签署其中的 RPM，并在 `dnf` 与 `apt` 上打开验签。
先做元数据签名，它同时覆盖两种格式；客户端要求 `gpgcheck=1` 时，再加上包签名。机制说明见[签名模型](/zh/docs/feature/signing/)。

需要准备：

- [YUM](/zh/docs/tutorial/yum-repo/) 或 [APT](/zh/docs/tutorial/apt-repo/) 教程在工作区 `/srv/sow` 中建好的 `pigsty` 标准仓库。只执行与你已创建的格式和 Dist 对应的命令。
- GPG；签署 RPM 软件包时还需要 `rpm`。
- 一台客户端主机，以及把仓库发布给它的途径，见[服务与发布](/zh/docs/tutorial/serving/)。

## 1. 创建专用密钥 {#1-create-a-dedicated-key}

下面的命令生成一把无口令的测试密钥，并导出到公开仓库目录树之外的私有目录。带口令的密钥见第 2 步的口令说明。

```bash
SIGNING_UID='SOW Repository <repo@example.com>'
gpg --batch --pinentry-mode loopback --passphrase '' \
  --quick-generate-key "$SIGNING_UID" rsa3072 sign 2y

FPR="$(gpg --batch --with-colons --list-secret-keys "$SIGNING_UID" \
  | awk -F: '$1 == "fpr" {print $10; exit}')"
test -n "$FPR"

sudo install -d -m 0700 /srv/sow-secrets
sudo chown "$(id -u):$(id -g)" /srv/sow-secrets
gpg --batch --pinentry-mode loopback --passphrase '' --armor \
  --export-secret-keys "$FPR" > /srv/sow-secrets/repo-signing.asc
gpg --armor --export "$FPR" > /srv/sow-secrets/repo-signing.pub
chmod 600 /srv/sow-secrets/repo-signing.asc
```

SOW 从 `/srv/sow-secrets` 读取私钥。如果 SOW 以另一个服务账户运行，给该账户这个目录的访问权限。`repo-signing.pub` 是要分发给客户端的公钥。

## 2. 配置元数据签名 {#2-configure-metadata-signing}

在 `/srv/sow/sow.yml` 中，把以下条目合并到仓库已有的 `signing` 块。保留其中的包签名策略与 Dist 定义，只加入你用到的格式：

```yaml
repos:
  pigsty:
    signing:
      rpm:
        metadata:
          key: file:///srv/sow-secrets/repo-signing.asc
      deb:
        metadata:
          key: file:///srv/sow-secrets/repo-signing.asc
    dists:
      # 保留已有 Dist 定义
```

带口令的密钥，要在检查或构建之前配好口令来源：在 `key` 旁加上 `passfile: /run/secrets/gpg-password`，
或执行 `export SOW_GPG_PASSFILE=/run/secrets/gpg-password`，也可以只对单次执行传入，例如
`sow build -r pigsty --passfile /run/secrets/gpg-password`。`agent://FINGERPRINT` 密钥同样适用。
口令文件里就是口令本身，占一行；放在仓库之外，权限通常设为 `0600`。`sow.yml` 只保存引用，不保存秘密值。
优先级与准确格式见[口令文件](/zh/docs/reference/config/#passfile)；已有的 `passphrase` 引用继续可用。

校验配置、重新构建并检查：

```bash
cd /srv/sow
sow config check
sow build -r pigsty
sow check -r pigsty
```

新密钥会让相关 Dist 变为 dirty，`build` 随即重新签署它们的元数据。`sow check` 会验证所有元数据签名，它通过就说明元数据签名已经就绪。

<span id="3-手工验证元数据" data-td-print-local></span>

## 3. 可选：查看元数据签名者 {#3-verify-metadata-manually}

想用 GPG 查看签名者时，执行与你的 Dist 对应的命令：

```bash
gpg --verify \
  pigsty/dists/el9/x86_64/repodata/repomd.xml.asc \
  pigsty/dists/el9/x86_64/repodata/repomd.xml

gpg --verify pigsty/dists/trixie/InRelease
gpg --verify \
  pigsty/dists/trixie/Release.gpg \
  pigsty/dists/trixie/Release
```

显示的指纹必须与分发给客户端的公钥一致。

## 4. 可选：签署 RPM 包体 {#4-optional-sign-rpm-package-bodies}

SOW 在 `add` 导入 RPM 时签名，不会重签已经进入包池的软件包：`build` 只检查包池中的 RPM 是否满足策略。
所以新仓库要在导入 RPM 之前配置包签名。在已有的 `signing.rpm` 下加入：

```yaml
repos:
  pigsty:
    signing:
      rpm:
        packages:
          mode: fill
          key: agent://REPLACE_WITH_THE_FINGERPRINT
        metadata:
          key: file:///srv/sow-secrets/repo-signing.asc
```

把占位符换成 `$FPR` 中的 40 位十六进制指纹。SOW 通过主机上的 `rpm` 命令签名，所以要安装 `rpm` 与 `gpg`，
并让私钥出现在 `rpm` 所用的 GPG 密钥环中。

`fill` 会签署每个新导入的包，除非它已有的签名能通过配置的密钥或 `trusted_keys` 中的某把密钥验证。SOW 能验证 RPM v4 与 RPM v6 签名，
支持的签名格式见[签名模型](/zh/docs/feature/signing/)，其他模式见[配置参考](/zh/docs/reference/config/#rpmpackages)。
SOW 签署的是私有副本，输入文件保持不变。

包签名密钥带口令时，在 `signing.rpm.packages` 下配置 `passfile`，或使用 `SOW_GPG_PASSFILE`；`metadata` 下的 `passfile` 只作用于元数据密钥。
`config check` 会校验包签名的前置条件，但不会真正签名，所以口令要等到某次 `add` 实际签署软件包时才得到检验。

如果包池里已经有 RPM，启用 `fill` 之前先检查它们的签名，并把信任的上游公钥放进 `trusted_keys`。包池里未签名或不受信任的包不会被改动：
用版本号与文件名都更新、签名正确的包替换它们，或者在新仓库里先配好签名，再把原始包导入那里。

导入一个新包并检查结果：

```bash
sow config check
sow add /path/to/new.rpm -r pigsty -d el9
sow check -r pigsty
```

需要独立核对某个已签名的包时，对 `pigsty/pool/` 中的文件执行 `rpmkeys --checksig`。

## 5. 启用 DNF 验签 {#5-enable-dnf-verification}

先[发布已签名的仓库](/zh/docs/tutorial/serving/)，再通过可信渠道把公钥传到客户端并导入：

```bash
sudo install -m 0644 /path/to/repo-signing.pub /etc/pki/rpm-gpg/RPM-GPG-KEY-pigsty
sudo rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-pigsty
```

按实际签名的范围打开对应检查：

```ini
[pigsty-el9]
name=Pigsty EL9
baseurl=https://repo.example.com/pigsty/dists/el9/$basearch/
enabled=1
repo_gpgcheck=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-pigsty
```

只签了元数据时，使用 `repo_gpgcheck=1` 与 `gpgcheck=0`。打开包验签时，除了自己的公钥，还要安装你保留了其签名的每个上游供应商的公钥。
然后执行 `sudo dnf makecache --refresh` 并安装一个包；只有签名验证通过，这两步才会成功。

## 6. 启用 APT 验签 {#6-enable-apt-verification}

[发布已签名的仓库](/zh/docs/tutorial/serving/)后，在客户端把公钥安装成独立的密钥环：

```bash
sudo gpg --dearmor --yes \
  --output /usr/share/keyrings/pigsty-archive-keyring.gpg /path/to/repo-signing.pub
sudo chmod 0644 /usr/share/keyrings/pigsty-archive-keyring.gpg
```

在 deb822 源配置中引用它，并去掉 `Trusted: yes`：

```ini
Types: deb
URIs: https://repo.example.com/pigsty
Suites: trixie
Components: main
Architectures: amd64
Signed-By: /usr/share/keyrings/pigsty-archive-keyring.gpg
```

ARM64 客户端把 `Architectures` 改为 `arm64`。执行 `sudo apt update` 并安装一个包。验签失败时，核对客户端密钥环的指纹与 `gpg --verify` 显示的签名者是否一致。

## 简易仓库的 RPM 签名 {#plain-mode-rpm-signing}

在[简易仓库](/zh/docs/feature/plain/)中，`sow create` 可以签署 RPM 包体，但不签署元数据；简易仓库也没有可供签名的 APT `Release`：

```bash
sow create /srv/flat --sign-with 0123456789ABCDEF
```

把 `0123456789ABCDEF` 换成你的密钥 ID 或指纹；对应的私钥必须能被 `rpm` 与 GPG 使用。SOW 保留已有签名，包括上游签名。
要把所有签名换成自己的密钥，在独立的工作副本上加 `--overwrite`。密钥带口令时，加上 `--passfile /run/secrets/gpg-password`
或设置 `SOW_GPG_PASSFILE`；单独执行的 `gpg` 命令仍需要自己的凭据配置。密钥格式见 [`sow create`](/zh/docs/command/create/#signing-rpms)。

已有 YUM 仓库的做法见[迁移指南](/zh/docs/tutorial/yum-migration/)：保留发布时间戳，并在最后一次 `create` 之后签署 `repomd.xml`。

## 更换密钥 {#key-changes}

轮换元数据密钥时，先把新公钥分发给客户端，再更新密钥引用，执行 `build`、`check` 与 `publish`。密钥变化会让相关 Dist 变为 dirty。

轮换 RPM 包密钥时，使用 `fill`，并在 `trusted_keys` 中保留旧公钥，直到旧密钥签署的软件包都已撤下或替换；这段时间客户端也要保留旧公钥。
已有的包对象始终不变。完整的轮换步骤见[签名模型](/zh/docs/feature/signing/)。

## 下一步 {#next}

用用户实际使用的 `dnf` 与 `apt` 版本测试最终仓库；自动化测试覆盖了哪些版本，见[平台与集成](/zh/docs/reference/compatibility/)。
然后[服务与发布](/zh/docs/tutorial/serving/)这个仓库。
