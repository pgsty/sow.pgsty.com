---
title: "服务与发布仓库"
linkTitle: "对外服务"
description: "按客户端安全的顺序把标准仓库发布到 filesystem 发布目标，用 Nginx 对外提供服务，并交付更新或离线副本。"
categories: [Tutorial]
tags: [publish, filesystem, standard-repository]
url: "/zh/docs/tutorial/serving/"
weight: 400
icon: fa-solid fa-server
---

把仓库放上 Web 服务器，不只是复制一个目录。更新进行到一半时，客户端可能先读到新索引、而它引用的软件包还没传到；
也可能还在用缓存的旧索引，而你已经删掉了它引用的软件包。两种情况在 `dnf` 和 `apt` 里都表现为 404 或校验和错误。
手写的复制脚本也没法续传上传了一半的内容，更说不清服务器上实际有什么。

对于[标准仓库](/zh/docs/start/concepts/#plain-or-managed)，`sow publish` 替你处理这些问题：

- **按客户端安全的顺序发布。** 先复制软件包文件，再复制以内容命名的元数据，最后才替换客户端最先读取的入口文件 `repomd.xml` 与 `Release`。
- **可以续传。** 它记录进度，中断后重新执行同一条命令即可完成发布；成功之后再执行则是空操作。
- **删除前留出缓存宽限期。** 新构建不再需要的文件，会在发布目标上保留你声明的缓存时长，持有旧索引的客户端仍能下载其中引用的文件，
  之后才允许 `sow gc` 删除。
- **验证交付结果。** 记录发布之前，它会通过公共地址把已发布的文件读回来核对。

本教程把 `local` 仓库发布到一个目录，用 Nginx 提供这个目录，从客户端验证，再发布一次更新。最后一节介绍 SOW 无法直接连到的主机该怎么交付。

需要准备：

- [第一个标准仓库](/zh/docs/start/workspace/)中建好的 `local` 仓库及其 `el9` 与 `bookworm` 两个 Dist，位于工作区 `/srv/sow`。
- 服务主机上的 Nginx，以及创建 `/srv/repo-public` 所需的 `sudo` 权限。
- 一台能访问该服务器的 `dnf` 或 `apt` 客户端。

<span id="公共与私有路径" data-td-print-local></span>

源目录是 `/srv/sow/local`，公开副本将位于 `/srv/repo-public/local`。两者都包含完整的 `pool/` 与 `dists/` 目录树。
`sow.yml` 与私有状态目录 `.sow/` 都留在服务目录之外。

<span id="1-校验源-generation" data-td-print-local></span>

## 1. 构建并检查 {#1-build-and-check}

```bash
cd /srv/sow
sow build -r local
sow check -r local
```

`publish` 交付的是最近一次完成的构建，所以先构建尚未完成的变更。`check` 成功后再继续。

<span id="2-配置-filesystem-target" data-td-print-local></span>

## 2. 添加 filesystem 发布目标 {#2-add-a-filesystem-target}

创建目标的父目录，并让执行 `sow publish` 的账户（这里就是你自己）拥有写权限：

```bash
sudo install -d -m 0755 /srv/repo-public
sudo chown "$(id -u):$(id -g)" /srv/repo-public
```

endpoint 必须已经作为真实目录存在；路径中含有符号链接时，SOW 会拒绝。在 `/srv/sow/sow.yml` 中添加目标：

```yaml
targets:
  public:
    repository: local
    provider: filesystem
    endpoint: file:///srv/repo-public
    prefix: local
    public_endpoint: file:///srv/repo-public/local/
    max_cache_ttl: 0s
    authoritative_workspace: true
    single_writer: true
    exclusive_write_authority: true
```

SOW 根据 `endpoint` 与 `prefix` 创建 `/srv/repo-public/local`。最后三个权限字段声明：本工作区是该路径的权威来源，也是唯一写入者。
它们省略时默认为 `true`，显式写成 `false` 会被拒绝。其他工具请使用独立的前缀；同一父目录下前缀不同的同级目标互不阻塞。

`public_endpoint` 与 `max_cache_ttl` 告诉 SOW 客户端从哪里读取文件、最多缓存多久。本例通过 `file://` 检查文件，并声明没有缓存，
所以被取代的文件没有宽限期。等到客户端会缓存旧索引，或者前面加了代理或 CDN，就把 `public_endpoint` 改为公共仓库 URL、
把 `max_cache_ttl` 设为最长缓存时间，再用 [`sow publish public --rebind`](/zh/docs/command/publish/) 应用变更。

发布仓库：

```bash
sow publish public
```

对示例仓库而言，第一次执行与重复执行分别输出：

```console
published local generation=00000000000000000004 to public (filesystem): phase=grace objects=28
publication local generation=00000000000000000004 to public is already current (noop)
```

构建快照（Generation）编号与对象数量取决于你的仓库。退出码为 `0` 表示目标上已经是当前构建。

<span id="3-用-nginx-服务-target" data-td-print-local></span>

## 3. 配置 Nginx {#3-configure-nginx}

安装 Nginx，添加类似下面的 server 配置，把 `repo.example.com` 换成你的主机名：

```nginx
server {
    listen 80;
    server_name repo.example.com;

    root /srv/repo-public;
    autoindex off;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ (^|/)\. {
        deny all;
    }
}
```

最后一个 `location` 让隐藏文件（包括临时文件）无法被访问。检查并重载配置：

```bash
sudo nginx -t
sudo nginx -s reload
```

`reload` 假定 Nginx 已在运行。全新安装时，`nginx -t` 通过后用系统的服务管理器启动它。

客户端地址如下：

| 客户端 | 地址 |
|---|---|
| DNF `baseurl` | `http://repo.example.com/local/dists/el9/$basearch/` |
| APT `URIs` | `http://repo.example.com/local` |
| APT `Suites` / `Components` | `bookworm` / `main` |
{.wide .expand}

完整的源配置见 [YUM](/zh/docs/tutorial/yum-repo/) 与 [APT](/zh/docs/tutorial/apt-repo/) 教程。需要验签时，按[仓库签名](/zh/docs/tutorial/signing/)分发公钥。

<span id="4-验证服务入口" data-td-print-local></span>

## 4. 检查客户端访问 {#4-check-client-access}

用上表的地址配置客户端，刷新索引并安装一个软件包。安装成功说明 `dists/` 与 `pool/` 都能通过 HTTP 访问；
如果只有刷新成功，说明服务器对这两个目录的处理不一致，应给它们相同的访问规则。

<span id="下一步" data-td-print-local></span>

## 发布更新 {#publish-an-update}

修改成员或配置之后，重新构建并发布：

```bash
sow build -r local
sow check -r local
sow publish public
```

发布中途停止时，重新执行 `sow publish public` 即可续传。缓存宽限期过后，从目标上删除已没有任何当前构建需要的文件：

```bash
sow gc public
```

中止、恢复与目标变更见 [`sow publish`](/zh/docs/command/publish/)；`gc` 会保留哪些文件见[目标 GC](/zh/docs/command/gc/#target-gc)。

<span id="手工与隔离交付" data-td-print-local></span>

## 交付到隔离主机 {#deliver-to-an-isolated-host}

SOW 连不到目标时，`publish` 平时负责的发布顺序就要由你来保证。不要在在线目录上直接覆盖：先准备一个完整的新发布目录，再一步切换过去。
创建并检查副本期间，暂停对源仓库的一切写入。

1. 在源端执行 `sow check`。
2. 把完整仓库复制到目标主机上的一个新发布目录，保留硬链接，例如使用 `rsync -aH` 或 `tar`。
3. 用 `sow changes 0`（列出当前构建中每个文件的大小与 SHA-256）或归档校验清单，核对传输后的文件。
4. 把服务器路径切换到新发布目录。
5. 旧索引引用的软件包 URL 与不可变元数据 URL 要继续可访问，直到客户端的最长缓存期过去，再清理旧发布目录。
{.steps .td-steps-compact}

在此期间，HTTP 服务可以把新目录中缺失的路径回退到上一个发布目录。

> [!WARNING]
> 直接覆盖在线目录，可能在软件包到达之前就暴露新索引。先准备好新目录，再整体切换。

## 提供简易仓库 {#serve-a-plain-repository}

[简易仓库](/zh/docs/feature/plain/)直接提供传给 `sow create` 的目录，并沿用同样的隐藏文件规则，让临时文件无法被访问。
`sow publish` 只适用于标准仓库，所以简易仓库的更新也要按上面的方式整体切换。

<span id="r2-target" data-td-print-local></span>
<span id="r2-targets" data-td-print-local></span>

## 发布到 R2 {#publish-to-r2}

Cloudflare R2 使用 `provider: r2`，需要配置 endpoint、bucket、凭据引用、公共 URL 与缓存时间，详见[目标配置参考](/zh/docs/reference/config/#publication-targets)。
先发布到一个测试前缀，再用实际的包管理器检查。

在 R2 上，缓存宽限期过后，`sow gc TARGET` 只报告候选对象。确认该前缀只由本工作区写入后，执行 `sow gc TARGET --delete` 回收它们。
详见[目标 GC](/zh/docs/command/gc/#target-gc)。

## 后续 {#next-steps}

- [仓库签名](/zh/docs/tutorial/signing/)：在其他主机依赖这个仓库之前完成签名。
- [构建 pigsty-infra 仓库](/zh/docs/tutorial/infra-repo/)：用同一个包池支撑多个频道。
- [`sow publish`](/zh/docs/command/publish/) 与[发布与恢复](/zh/blog/design/publication/)：恢复机制的细节。
