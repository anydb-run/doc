# 架构总览

AnyDB 将协议接入、函数运行时、关系数据库与纠删码对象存储整合在同一进程底座中，按需拆分为可独立扩缩的角色节点。

```mermaid
flowchart TD
  subgraph app["函数运行时与扩展服务"]
    direction LR
    WEB["DNS / 证书 / 邮件<br>按需启用"]
    WK["函数运行时<br>内嵌 workerd"]
    CRON["定时任务<br>cron / 触发器"]
  end

  subgraph db["数据库与接口层"]
    direction LR
    PG["PostgreSQL 协议<br>pgvector / 全文检索"]
    VK["Valkey 协议<br>字符串 / Lua 脚本"]
    KV["分布式键值与事务<br>LSM / 两级混合缓存"]
    S3["S3 对象网关<br>9000"]
  end

  subgraph obj["对象存储层"]
    direction LR
    OBJ[("纠删码对象存储<br>分层压缩 / 在线热扩容")]
    CON["QuePaxa 共识<br>MementoHash 路由"]
  end

  subgraph base["底层引擎"]
    direction LR
    HIO["hio 异步运行时<br>io_uring / 绑核 / 连接休眠"]
    DISK["存储介质<br>本地目录 / Linux 裸 NVMe"]
  end

  WEB --> WK
  CRON -. 唤醒 .-> WK
  WK ==>|SQL 读写| PG
  WK ==>|对象读写| OBJ
  PG ==> KV
  VK ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. 拓扑成员 .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## 分层文档导航

- [对象存储层](./storage.md)：兼容 S3 协议、纠删码、分层压缩、热扩容、共识路由与裸盘直写。
- [关系数据库层](./db.md)：兼容 PostgreSQL、面向对象存储的键值引擎、两级缓存、无状态计算与分布式事务。
- [Valkey](../valkey/provision.md) 通过 PostgreSQL 管理授权，通过独立的协议端口读写键值。
- [函数运行时与扩展服务](./runtime.md)：内嵌 `workerd` 函数运行时、分布式定时任务、邮件、证书与域名解析。

## 各层如何整合

分层不意味着多套微服务来回转发。AnyDB 通过两套机制把所有能力整合成一个整体。

- 同进程直连与跨节点透明切换：

  单机部署时，各层在同一个进程内直接调用，没有网络序列化开销。

  拆成多台机器后，同一套接口自动切换为节点间 QUIC 网络调用（内网默认免加密 + CRC32C 校验降开销，跨公网启用双向 TLS 加密认证），上层逻辑不变。

- 按需裁剪与目录式角色编排：

  服务端支持编译期按需裁剪模块，运行时只需在配置目录放入对应的 `.nt` 文件即可决定本机角色。

  同一份镜像，既可以启动全能单节点，也可以拆分为纯存储节点、共识见证节点、后台合并节点或无状态协议网关。

## 多租户治理

统一的多租户机制贯穿所有协议，让海量组织安全共享同一套集群。

- 轻量隔离：按组织与数据库隔离数据空间和权限，空闲组织几乎不占常驻线程与内存。
- 超时与配额：支持组织、数据库、角色与会话四级超时限制，统一约束 PostgreSQL 与 S3 的资源配额。
- 用量统计按引擎分开汇总。[Valkey 用量](../valkey/metering.md)包括请求与回复的字节数，以及 Lua 脚本占用的线程 CPU 时间。

## 下一步

- [对象存储层](./storage.md)：深入了解持久化底座设计。
- [关系数据库层](./db.md)：深入了解分布式事务与缓存机制。
- [函数运行时与扩展服务](./runtime.md)：深入了解函数运行时与定时任务。
- [开发环境](../deploy/dev.md)：用 Docker 在本机快速启动单节点实例。
