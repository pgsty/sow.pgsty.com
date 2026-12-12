---
title: "SOW v0.10.0 版本预览"
linkTitle: "SOW v0.10.0 版本预览"
date: 2026-12-12T17:30:00+08:00
description: "一次扫描完成 Pigsty 离线包裁剪与建仓，创建 Dist 时指定架构，更换公开 URL 时验证已发布的入口文件。"
categories: [Release]
tags: [release, rpm, deb, pigsty]
weight: -72
url: "/zh/release/sow-v0.10.0/"
---

**当前为候选版。** [下载页](/zh/download/)仍提供正式版 0.9.1。

## 离线包裁剪

打包单个离线仓库时，SOW 可以从同一次扫描中确定裁剪范围并生成索引。

```bash
sow create --pigsty --trim /www/pigsty
```

这条命令会 **原地删除文件**，包括 EL9 及以上系统的可选 PROJ 数据包、DEB 中多余的 pinentry 前端及其专属依赖。用 [`--protect`](/zh/docs/command/create/#trim) 保留明确需要的包。多个仓库互相依赖时，请省略 `--trim`。

普通 `--pigsty` 也会删除 `patroni-etcd` 3.0.4 RPM。EL9 的这个子包严格依赖同版本的 Patroni 主包，而 Pigsty 一直会删除该主包。

## 仓库管理

- 用 [`sow dist new --arch`](/zh/docs/command/dist/#sow-dist-new) 在创建 Dist 时选择工作区中的一个或多个架构。
- SOW 在暂存 RPM 时校验摘要，导入 DEB 时复用已解析的控制信息。RPM 内嵌校验值不匹配时，`sow prune` 在发布前停止。
- 同一 Dist 内同名同架构的 DEB 若出现等价版本，SOW 在修改成员前拒绝整批输入。`--skip` 同样适用。
- 普通写入校验构建快照链和最近一次变更。用 `sow check` 审计全部历史。
- 用 `publish --rebind` 更换公开 URL 时，SOW 会验证已发布入口。沿用未变的软件包不会重置本地 GC 的宽限期。

使用新版离线打包流程前，请先[升级打包机](/zh/docs/start/install/#upgrade-to-0100)。0.9.1 工作区继续使用数据库 schema v13，无需迁移。
