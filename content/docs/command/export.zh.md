---
title: "sow export"
linkTitle: "export"
description: "把一个 RPM Dist 的某个架构导出为自包含的仓库目录。"
categories: [Command]
tags: [cli, rpm, dist]
url: "/zh/docs/command/export/"
weight: 1800
icon: fa-solid fa-file-export
---

`sow export rpm-leaf` 把[标准仓库](/zh/docs/start/concepts/#plain-or-managed)中一个 RPM Dist 的某个架构写到单独的目录里：
软件包复制到该目录下，元数据中的包路径改写为本地 `pool/...` 路径。在仓库内部，架构视图通过上级相对路径引用共享
包池中的包，有些工具不接受这种写法，例如默认的
`dnf reposync` 不允许写到单个仓库目录之外。工具需要自包含目录时，就用导出。要对外提供仓库本身，用
[`sow publish`](/zh/docs/command/publish/)。

## 语法 {#synopsis}

```text
sow export rpm-leaf DIST ARCH DIR [--hardlink] [-C|--workdir DIR] [-r|--repo NAME] [--json] [--passfile PATH]
```

| 参数 | 要求 |
|---|---|
| `DIST` | 已配置的 RPM Dist 名称 |
| `ARCH` | `x86_64` 或 `aarch64` |
| `DIR` | 不存在或为空的目录，本身不能是符号链接，父目录必须已存在；不能与仓库、私有 `.sow/` 目录或文件系统发布目标重叠 |
{.wide .expand}

| 选项 | 含义 | 默认值 |
|---|---|---|
| `--hardlink` | 用硬链接代替复制；仅限同一文件系统上的只读用途 | 复制 |
| `-C, --workdir DIR` | [工作区发现](/zh/docs/command/#workspace-discovery)起点 | 当前目录 |
| `-r, --repo NAME` | 选择仓库 | [选择规则](/zh/docs/command/#repository-selection) |
| `--passfile PATH` | 为已签名视图签署导出的 `repomd.xml` 时使用的口令文件（[口令文件](/zh/docs/reference/config/#passfile)） | — |
| `--json` | 输出 JSON | false |
{.wide .expand}

## 输出 {#output}

```console
sow export rpm-leaf el9 x86_64 /srv/export/el9-x86_64
exported RPM leaf el9/x86_64 generation=00000000000000000012 method=copy packages=84 to /srv/export/el9-x86_64
```

目标目录是一个不依赖工作区的完整 RPM 仓库：

```filetree
/srv/export/el9-x86_64/
  .sow-export.json # 来源记录：仓库、构建快照、Dist、架构、签名者
  manifest.tsv # 导出清单
  pool/ # 该视图列出的软件包，例如 pool/c/<name>/<file>.rpm
  repodata/ # 使用本地 pool/... 包路径的元数据
    <sha256>-primary.xml.gz
    <sha256>-filelists.xml.gz
    <sha256>-other.xml.gz
    repomd.xml
    repomd.xml.asc # 仅签名视图
```

导出物独立于工作区，因此不会阻止 [`sow gc`](/zh/docs/command/gc/) 回收源仓库中的包。

## 源仓库要求 {#source-requirements}

源仓库必须有已完成的构建快照（Generation），没有未完成的操作，也没有等待构建的成员变更（例如 `add --skip` 之后），否则导出返回 `5`。只改了 `sow.yml`、等待重新构建时不受影响：`sow status` 显示 `dirty`，导出使用的是上一次构建。所请求的视图必须属于该构建快照。

后续构建没有改动的 Dist 无需重新构建也能导出，因为它未变化的视图会沿用到当前构建快照。导出物记录当前仓库的
构建快照编号；已签名的视图使用该构建快照记录的签名身份签名，元数据签名采用该 Dist 记录的构建发布时间。

## 复制与硬链接 {#copy-versus-hard-link}

默认复制文件，导出物与源仓库完全分离。目标位于同一文件系统时，`--hardlink` 能省去复制的空间和时间，但硬链接
文件就是包池中的那个文件：修改它也会修改 SOW 包池里的包。只在只读用途下使用。

## 细节 {#details}

- 导出失败后，修正报告的问题，换一个不存在或为空的目录重试；失败的目标目录里可能留有部分文件。
- 无关的文件系统发布目标在导出期间可以处于未挂载状态；与已配置目标重叠的导出路径仍会被拒绝。
- 导出路径经过符号链接父目录时，会解析到真实目录；只有 `DIR` 本身不能是符号链接。
- 导出的 `repomd.xml` 的 data 时间戳固定为 `0`，也没有 `--metadata-timestamp` 选项。如果 EL7 客户端在同一个
  repository ID 下缓存了正数时间戳，这份导出不能直接接替该仓库，只换 baseurl 也无济于事，见
  [已有 EL7 缓存](/zh/docs/reference/compatibility/#existing-el7-caches)。

## 退出行为 {#exit-behavior}

| 代码 | 触发条件 |
|---|---|
| `0` | 独立 RPM 仓库导出完成 |
| `1` | 文件系统、复制、硬链接或元数据写入错误 |
| `2` | 语法错误、Dist 或架构格式无效、工作区发现错误或隐式仓库选择有歧义 |
| `5` | 源仓库有未构建的成员变更或未完成的操作，或其构建快照、状态不一致 |
| `6` | 显式仓库未配置、Dist 不是 RPM、视图或签名者不可用，或 `DIR` 不安全、非空、重叠、父目录不存在 |
{.wide .expand}

## 参见 {#see-also}

- [平台与集成](/zh/docs/reference/compatibility/) —— 客户端与工具兼容性
- [仓库布局](/zh/docs/reference/layout/) —— 源目录与导出边界
- [`sow publish`](/zh/docs/command/publish/) —— 把整个仓库交付到已配置的目标
