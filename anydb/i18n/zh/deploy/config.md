# 配置文件参考

AnyDB 使用 [NestedText](https://nestedtext.org/)（`.nt`）目录式配置，所有字段均在启动时做严格模式校验，拼写错误或未知字段会直接拒绝启动。

配置目录解析优先级为：命令行 `--conf-dir` > 环境变量 `ANYDB_CONF_DIR` > 默认路径 `/etc/anydb`。

目录内 `node.nt` 为必填文件；其余 `.nt` 文件按需放入即可启用对应角色，也可在文件中显式写 `enabled: false` 关闭。

## 必填：node.nt

`node.nt` 定义节点身份、监听地址、核心数、传输安全、共识拓扑与共享运行时参数。

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 127.0.0.1:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

顶层常用字段：

- `node_id`：集群内唯一节点标识；`anydbd` 要求非负整数，`anydb-compactd` 也支持非空文本。
- `worker_core_cnt`：工作核心数。
- `pin_cpu_li`：可选，逗号分隔的 CPU 核心绑定列表（如 `"1,2,3,4"`）。
- `data_dir`：本地数据与元数据落盘目录。
- `keyspace_prefix`：各引擎共享的逻辑键空间隔离前缀。
- `admin_listen`：HTTP 管理与探针监听地址，提供 `/livez`、`/healthz`、`/metrics` 与管理接口；生产环境建议绑定内网或本机地址。
- `admin_uds`：本地管理 Unix 套接字路径（用于初始化与恢复命令）。
- `node_key`：节点 HMAC 签名密钥文件路径。
- `uds_dir`：本地协议 Unix 套接字目录。
- `peer_listen`：节点间 QUIC 主监听地址。
- `peer_listen_li`：可选，额外的节点间监听地址列表（不可为空或重复）。
- `advertise_endpoint_li`：本节点对外宣告的多平面端点列表（每项支持 `addr`、可选 `net_class` 取 `private` 或 `public`、可选 `planes` 取 `control` / `data` / `bulk` / `all`、可选 `nic_group`、可选 `weight` 默认 `100`）；`endpoint_li` 为旧版别名，两者不可冲突。
- `peer_endpoint_li`：逗号分隔的集群对端地址字符串。
- `shutdown_grace_ms`：优雅停机排空等待窗口（毫秒）。
- `kv_enabled`：未传 `--roles` 时显式控制是否启用 KV 角色。
- `consensus_enabled`：未传 `--roles` 时显式控制是否启用共识角色。
- `kv_peer_li`：跨节点路由使用的 KV 对端地址列表。
- `obj_peer_li`：跨节点路由使用的对象存储对端地址列表。

传输安全字段 `tls`（可由各协议模块继承并按需覆盖）：

- `tls.mode`：TLS 级别，取值 `disabled`、`allow` 或 `require`；顶层 `tls_mode` 为别名，两者不可冲突。
- `tls.cert`：PEM 证书链文件路径；顶层 `tls_cert` 为别名。
- `tls.key`：PEM 私钥文件路径；顶层 `tls_key` 为别名。
- `tls.peer_ca_cert`：校验证书链的 CA 文件路径，用于节点间 QUIC 双向 TLS。
- `tls.peer_cert`：本节点间通信使用的证书链文件路径。
- `tls.peer_key`：本节点间通信使用的私钥文件路径。
- 上述三项 `peer_*` 必须同时配置或同时省略，禁止只配部分字段或留空；当存在公网可达的宣告端点且启用校验时，三项均为必填。

共识与分片子段 `consensus`：

- `cluster_id`：全局唯一非零集群标识。
- `seed_li`：集群启动或加入时使用的种子节点地址列表。
- `witness_li`：见证节点地址列表（`node_id@ip:port` 或 `ip:port`）。
- `consensus_peer_li`：共识成员列表（`node_id@ip:port`）。
- `learner`：是否以非投票学习者身份启动。
- `lease_ttl_ms`：主节点租约有效期（毫秒）。
- `heartbeat_ms`：共识心跳间隔（毫秒）。
- `election_timeout_ms`：选举超时时间（毫秒）。
- `shard_count`：引导初始化时的分片数量。
- `init_shard_li`：启动时显式托管的分片编号列表。

其他可选运行时子段：

- `storage`：包含 `data_dir` 与逗号分隔的 `peer_endpoint_li`。
- `autoid`：自增号缓存调优，包含 `max_entry`、`min_step`、`max_step`、`max_step_i32`、`ttl_ms`。
- `usage`：计量落盘与保留策略，包含 `flush_interval_ms`、`hourly_retention_day`、`daily_retention_month`。

## 对象存储：obj.nt

定义本地物理 NVMe 路径、初始纠删码存储池与远端对象节点地址。

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
    weight: 100
    tier: standard
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

字段说明：

- `enabled`：是否启用对象存储角色，文件存在时默认为 `true`。
- `nvme_li`：本地物理 NVMe 目录或裸块设备列表，每项包含必填 `path`，以及可选的 `io_budget_cost`、`ec_k`、`ec_m`（`ec_k` 与 `ec_m` 须成对填写或同时省略；省略时继承首个存储池的几何参数）。
- `pool_li`：初始存储池列表，池名不可为空或重复，每项包含：
  - `name`：存储池名称。
  - `ec`：纠删码比例 `K+M`（`K >= 1`，单机直写为 `1+0`）；默认要求 `K + M <= 32`。
  - `allow_wide_ec`：是否允许超过 32 分片的宽比例纠删码（最大 `K + M <= 255`）。
  - `stripe_byte`：条带单元字节数，必须大于 `0`，默认 `65536`。
  - `weight`：写入调度权重，必须大于 `0`，默认 `100`。
  - `tier`：存储分层标签，不可为空，默认 `standard`。
- `obj_peer_li`：额外的远端对象存储节点地址列表。

## PostgreSQL 协议：pg.nt

启用 PostgreSQL 线协议监听。

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

字段说明：

- `enabled`：是否启用 PostgreSQL 网关，文件存在时默认为 `true`。
- `plain_listen`：明文 TCP 监听地址。
- `tls_listen`：独立 TLS 监听地址；配置后要求有效 TLS 模式为 `allow` 或 `require` 且具备 `cert` 与 `key`。
- `uds_dir`：覆盖 `node.nt` 的 Unix 套接字目录。
- `tls`：独立 TLS 覆盖段，继承自 `node.nt` 的 `tls` 默认配置。
- `default_org_timeout`：默认语句超时上限（毫秒）。

PostgreSQL 侧自定义模式仅保留 `cron`（兼容 `pg_cron`）与 `anydb`，不再提供其他自定义模式。

## Valkey 协议：valkey.nt

Valkey 监听由 `sql` 角色提供。运维部署配置默认生成 `valkey.nt` 并启用监听（`enabled: true`），也可通过配置关闭。启用监听后，还需在 PostgreSQL 中[开通资源并授权](../valkey/provision.md)。

```nt
enabled: true
plain_listen: 127.0.0.1:6379
```

- `enabled` 控制是否启用监听。配置目录中存在 `valkey.nt` 时默认启用。
- `plain_listen` 指定明文 TCP 地址。运维部署配置默认监听本机，IPv4 为 `127.0.0.1:6379`，IPv6 为 `[::1]:6379`；官方容器镜像与发布包内置的默认 `conf/valkey.nt` 监听 `0.0.0.0:6379`（宿主机通过 `-p 127.0.0.1:6379:6379` 仅暴露到本机回环）；可通过配置关闭监听或自定义该地址。
- `tls_listen` 指定独立 TLS 监听地址，可通过配置自定义；配置后要求节点或 Valkey 的 TLS 模式为 `allow` 或 `require`，并配套有效的节点或 Valkey TLS 证书与私钥。
- `replica_source_li` 是可选的[只读副本](../valkey/replica.md)上游列表。每项采用 `租户编号@IP:端口` 格式，同一租户不能重复配置。

## S3 对象存储网关：s3.nt

启用兼容 S3 的对象存储 HTTP 网关。

```nt
enabled: true
listen: 0.0.0.0:9000
```

字段说明：

- `enabled`：是否启用 S3 网关，文件存在时默认为 `true`。
- `listen`：S3 HTTP 监听地址（与 `plain_listen` 互为别名，同时配置时不可冲突）。
- `plain_listen`：显式明文监听地址。
- `virtual_host_domain_li`：虚拟主机模式域名列表，当前嵌入式网关最多支持 1 个非空域名。

以下字段已写入配置模式定义，但当前嵌入式 S3 网关尚未支持，启动时若填写非空值会被拒绝：`tls_listen`、`tls`、`region`、`inline_max_byte`、`pack_volume_byte`、`storage_class_li`（子项含 `name`、`pool`、`ec`、`allow_wide_ec`）。

## 后台压实：compact.nt

启用无状态的后台 LSM 合并与孤立文件回收角色。

```nt
enabled: true
work_dir: /var/lib/anydb/compact
poll_ms: 1000
heartbeat_ms: 2000
lease_timeout_ms: 10000
gc_grace_ms: 60000
max_job_cnt: 4
bottommost_level: 6
```

字段说明：

- `enabled`：是否启用压实角色，文件存在时默认为 `true`。
- `work_dir`：可选，本地子压实排序临时目录（填写时不可为空）。
- `poll_ms`：任务轮询间隔（毫秒），必须大于 `0`，默认 `1000`。
- `heartbeat_ms`：租约心跳间隔（毫秒），必须大于 `0`，默认 `2000`。
- `lease_timeout_ms`：租约过期时间（毫秒），必须严格大于 `heartbeat_ms`，默认 `10000`。
- `gc_grace_ms`：过期 SST 安全回收宽限期（毫秒），必须大于 `0`，默认 `60000`。
- `max_job_cnt`：单轮最大并发压实任务数，必须大于 `0`，默认 `4`。
- `bottommost_level`：压实目标最底层 LSM 层级，必须大于 `0`，默认 `6`。

## 无服务器函数运行时：worker.nt

配置无服务器函数隔离实例的并发、内存与超时上限。

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

字段说明：

- `enabled`：是否启用函数运行时，文件存在时默认为 `true`。
- `max_workers`：每核最大并发实例数，必须大于 `0`，默认 `8`。
- `mem_limit_mb`：单实例内存上限（MiB），必须大于 `0`，默认 `64`。
- `timeout_ms`：单次执行超时上限（毫秒），必须大于 `0`，默认 `30000`。

## 定时任务：cron.nt

配置分布式定时任务调度循环参数。

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

字段说明：

- `enabled`：是否启用定时调度器，文件存在时默认为 `true`。
- `tick_ms`：调度循环检查步长（毫秒），必须大于 `0`，默认 `1000`。
- `max_concurrent`：单实例最大并发触发任务数，必须大于 `0`，默认 `16`。

## 权威域名解析：dns.nt

启用内置 UDP/TCP 权威域名解析服务。

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

字段说明：

- `enabled`：是否启用域名解析服务，文件存在时默认为 `true`。
- `listen_addr`：监听 IP 地址。
- `listen_port`：监听端口。
- `max_udp_payload`：最大 UDP 响应载荷字节数。
- `rrl_per_sec`：响应速率限制（每秒）。
- `cache_max_byte`：缓存内存上限（字节）。
- `soa_mname`：SOA 主域名服务器名称。
- `soa_rname`：SOA 管理员邮箱域名。
- `soa_serial`：SOA 序列号。
- `soa_refresh`：SOA 刷新间隔（秒）。
- `soa_retry`：SOA 重试间隔（秒）。
- `soa_expire`：SOA 过期时间（秒）。
- `soa_minimum`：SOA 否定缓存最小生存时间（秒）。
- `root_base`：根域基准前缀。

## 邮件服务：mail.nt

启用入站收信、出站发信与转发 HTTP 接口。

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

字段说明：

- `enabled`：是否启用邮件服务，文件存在时默认为 `true`。
- `hostname`：对外宣告的邮件主机名。
- `port_li`：监听端口，支持单个字符串或字符串列表（别名为 `ports`），每项须为合法端口号。
- `max_msg_byte`：单封邮件最大字节数。
- `auth_cache_ttl_ms`：认证缓存有效期（毫秒）。
- `auth_cache_max_byte`：认证缓存上限（字节）。
- `outbound_concurrency`：出站投递最大并发数。
- `tls_cert_path`：邮件服务 TLS 证书路径。
- `tls_key_path`：邮件服务 TLS 私钥路径。
- `tls_enabled`：是否启用 TLS（布尔字符串）。
- `mem_budget_byte`：内存预算上限（字节）。
- `max_received_hops`：最大 `Received` 跳数上限。
- `strict_dmarc_temp_err`：DMARC 临时错误是否按严格模式处理（布尔字符串）。
- `fbl_local_parts`：反馈环本地地址列表（支持单个字符串或字符串列表）。
- `trusted_fbl_domains`：受信任的反馈环域名列表（支持单个字符串或字符串列表）。
- `bucket_resource_id`：关联存储桶的资源编号。
- `forward_http_listen`：HTTP 转发服务监听地址（须为合法套接字地址）。
- `forward_http_trust_proxy`：HTTP 转发是否信任反向代理头（布尔字符串）。
- `public_base_url`：对外访问根 URL（须以 `http://` 或 `https://` 开头）。

## 常用环境变量

- `ANYDB_CONF_DIR`：指定配置目录路径；未传命令行 `--conf-dir` 时生效，未设置时默认读取 `/etc/anydb`。
- `ANYDB_POSTGRESQL_PASSWORD`：设置默认 PostgreSQL 超级用户口令。
- 管理 HTTP 接口不再读取静态令牌环境变量；请使用 `anydb init` 或 `anydb recover-root` 签发的 `adb1` 令牌，通过 `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>` 传入。
