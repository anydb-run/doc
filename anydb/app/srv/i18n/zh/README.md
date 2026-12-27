# anydbd

`anydbd` 是 anydb 的服务守护进程：在 `N` 个工作核上绑定 PostgreSQL 监听器，由独立的 Infra 核承载 catalog CDC、GC 与计费，并同时提供 Prometheus 管理端。

它面向需要在单机或容器内跑多组织 PostgreSQL 兼容服务的场景。每个工作核绑定自己的 `SO_REUSEPORT` 监听器，没有中心调度；每个会话只属于一个核。

真实集群启动走 `server::run_topology`：建立 `N + 1` 绑定拓扑（Infra 核 + 工作核），每个工作核绑定自己的监听器，首个工作核同时承载管理端。

同时启用多个引擎角色时，同一工作核在绑定 PostgreSQL 监听器之外，还会按 `anydb::module_li()` 提供的编译期 `EngineModuleDesc` 描述符为其余引擎绑定默认端口。全部协议共享同一个 `hio` 事件循环。

`role-sql` 特性同时启用 Wire 服务与管理端；`role-kv`、`role-obj`、`role-s3`、`role-consensus`、`role-worker`、`role-cron` 与 `role-compact` 在同一套每核运行时上装配对称存储、`HybridCache`、`quepaxa` 见证共识、S3 网关与后台工作平面。

## 资源组

`AnyDbConfig` 提供六个资源组名称：`resource_group_external`、`resource_group_oltp_high`、`resource_group_olap_batch`、`resource_group_throttled`、`resource_group_internal` 与 `resource_group_internal_bg`。`ResourceGroupPolicy` 会在任何监听器开始服务前校验它们：名称为空、使用保留名 `default`，或两个流量层共用同一个名称，都会按配置错误拒绝。

该策略只由服务端配置生成且不提供 setter，客户端协议参数无法覆盖请求所属的资源组。`group_for(TrafficClass)` 把每个流量类别映射到其配置的资源组名称。

## 自定义插件

`ServerApp` 默认装载当前特性启用的全部内置扩展，并可在其上叠加自定义扩展。无状态插件由 `with_auto_plugin` 在启动时自动安装，`with_plugin` 则只注册扩展、等待 `CREATE EXTENSION`：

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "自定义扩展示例")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

持有 `Rc`、`Cell` 等核内状态的插件用 `with_plugin_factory` 或 `with_auto_plugin_factory`，工厂闭包跨核传递，插件实例本身不要求 `Send`，由每个工作核重建：

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

完整示例见 `examples/custom_plugin.rs`。

不需要的内置扩展可在 `Cargo.toml` 中裁剪，同时保留所需引擎特性：

```toml
anydb_srv = { default-features = false, features = ["role-sql", "role-kv", "role-obj", "pg_trgm", "hstore"] }
```

启用 `pg_trgm`、`pgcrypto`、`uuid_ossp`、`citext`、`unaccent`、`fuzzystrmatch`、`pgvector`、`hstore` 中的哪些，就只编入哪些；未启用的扩展及其依赖不会进入二进制。

## 构建与运行

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --conf-dir /etc/anydb --data-dir /var/lib/anydb --worker-core-cnt 2
```

单节点直接在 `data_dir` 上超融合运行（`sql` + `kv` + `obj`），或在 `--conf-dir` 内使用 `node.nt` + `obj.nt` + `pg.nt`，不依赖外部协调服务。多节点集群通过 QUIC `peer_listen` 互联（`N` 用于 KV RPC，`N+1` 用于 Obj RPC，`N+2` 用于 `quepaxa` 共识），并在 `node.nt` 中配置 `consensus.witness_li` 与 `consensus.seed_li`。

停止进程使用 `SIGTERM` 或 `SIGINT`：服务停止接收新连接，空闲连接收到 `FATAL 57P01` 后关闭；仍然活跃的会话最多等待 `--shutdown-grace-ms`，超时后通过中止令牌回滚并回收。

`/metrics` 的 `anydb_conn{state="active"|"idle"}` 取自各 `ServerStat`，反映当前会话与停放连接数，而不是语句执行计数。

### 验证角色依赖

在拆分后的 `anydb/app` 工作区运行。先核对命令清单，再编译所选角色并检查普通依赖树。

```bash
bun ./roleMatrix.js --plan
bun ./roleMatrix.js --case role-s3
bun ./roleMatrix.js --case role-sql --check
```

`--check` 只做编译检查。完整构建还会链接 `anydbd`。内嵌工作线程需通过 `--offline-bazel` 指定已备齐目标架构依赖的离线构建入口。组合检查仅表示清单中已有特性的组合，不能据此认定同名预设已经声明。

### 同进程多实例停机

同一进程的多个服务实例共享后端时，可以通过 `server::drain::DrainTicket::group` 预先为每个实例分配一张凭证，交给 `server::drain::serve`。停止时先通知所有成员，再逐一等待退出。成员完成本地写入后等待同组成员，期间保留后端。成员启动失败、取消或等待超时会使未完成的整组排空失败。

滚动重启中提前离开的实例应使用独立的停止信号和普通服务入口。进程内凭证无法协调其他机器。跨机停机另需确认各服务的最终写入已经持久化。

### 调试构建

在工作区内，`anydb_srv` 的开发和测试构建启用一级优化，保留调试断言与异常展开。这样可缩小全协议构建的栈展开表，避免超出 macOS 紧凑展开格式的偏移范围。

可用 `cargo build -p anydb_srv --all-features --bin anydbd` 构建服务端，再执行 `size -m target/debug/anydbd` 查看 `__eh_frame` 的大小。

## 命令行

- `--conf-dir <PATH>`（别名 `--config-dir`）：存放 `node.nt` 与可选角色 `.nt` 配置的目录，默认取 `ANYDB_CONF_DIR` 或 `/etc/anydb`。
- `--keyspace-prefix <NAME>`：各引擎共用的逻辑键空间前缀，默认 `anydb`。
- `--data-dir <PATH>`：本地存储目录，承载 `DiskObjStore`、KV WAL/SST 与 `quepaxa` 共识日志。
- `--node-id <N>`：全局唯一的节点标识。
- `--worker-core-cnt <N>`：SQL / KV 工作核数量；另有 1 个 Infra 核。
- `--pin-cpu-li <0,2,4>`：显式 CPU 绑定列表。
- `--roles <LIST>`：逗号分隔的启用角色（`sql`、`kv`、`obj`、`s3`、`consensus`、`worker`、`cron`、`compact`、`dns`、`mail`）。
- `--peer-listen <ADDR>`：内部 QUIC 对等 RPC 监听基地址（KV 用 `N`，Obj 用 `N+1`，共识用 `N+2`）。
- `--peer-endpoint-li <A,B>`：逗号分隔的集群对等节点端点。
- `--kv-peer-li <A,B>` / `--obj-peer-li <A,B>`：逗号分隔的远端 KV 或对象 RPC 对等端点。
- `--default-org-timeout <MS>`：`CREATE ORG` 的创建期模板，默认 `0` 表示不限。
- `--tls-mode <disabled|allow|require>`：传输安全模式；显式 `disabled` 不会被证书对改写为 `allow`。
- `--tls-cert <PATH>` / `--tls-key <PATH>`：服务端证书与私钥。
- `--pg-enabled <true|false>`、`--pg-plain-listen <ADDR>`、`--pg-tls-listen <ADDR>`：PostgreSQL 监听控制（各引擎都有对应的 `--valkey-*`、`--mariadb-*`、`--oracle-*` 开关）。
- `--s3-enabled <true|false>`、`--s3-listen <ADDR>`、`--dns-enabled <true|false>`、`--mail-enabled <true|false>`：网关与辅助服务开关。
- `--admin-listen <ADDR>`：管理端地址，默认 `127.0.0.1:9100`。
- `--uds-dir <DIR>`：本地 socket 目录；设置后额外监听 `.s.PGSQL.<port>`，端口取自 PostgreSQL 配置。
- `--admin-uds <PATH>` / `--node-key <PATH>`：本地 `0600` 管理 UDS socket 路径（`init` / `recover-root`），以及用于 HMAC 校验的节点私钥。
- `--shutdown-grace-ms <MS>`：关停宽限期，默认 `30000`。
- `--autoid-max-entry`、`--autoid-min-step`、`--autoid-max-step`、`--autoid-max-step-i32`、`--autoid-ttl-ms`：AutoID 缓存调优。

优先级固定为：命令行 > `.nt` 文件 > 内置默认。

## 配置文件

配置从 `--conf-dir` 加载（`node.nt` 必填，`pg.nt`、`obj.nt`、`valkey.nt`、`s3.nt`、`compact.nt`、`worker.nt`、`cron.nt`、`dns.nt`、`mail.nt` 可选）：

```nt
# node.nt
node_id: 1
keyspace_prefix: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
data_dir: /var/lib/anydb
admin_listen: 127.0.0.1:9100
peer_listen: 127.0.0.1:19200
tls_mode: disabled
consensus:
  seed_li:
    - 127.0.0.1:19200
    - 127.0.0.1:29200
    - 127.0.0.1:39200
  witness_li:
    - 1@127.0.0.1:19202
    - 2@127.0.0.1:29202
    - 3@127.0.0.1:39202
  shard_count: 16
autoid:
  max_entry: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

```nt
# pg.nt
enabled: true
plain_listen: 0.0.0.0:5432
default_org_timeout: 0
```

```nt
# obj.nt
enabled: true
```

`default_org_timeout` 只影响 `CREATE ORG` 未显式给出限额时的创建期模板，不是运行期硬上限。

## 管理端

- `GET /healthz`：就绪检查，初始化并开始服务后返回 `200 ok`，否则返回 `503 uninitialized` 或 `503 draining`。
- `GET /livez`：存活检查，返回 `200 ok`。
- `GET /metrics`：Prometheus 文本，包含 `anydb_up`、`anydb_node_info`、`anydb_core_cnt`、`anydb_conn`、`anydb_billing_flush_total`、`anydb_billing_request_total` 与 `anydb_uptime_seconds`。连接数与请求计数来自工作核的实时计数器，查询后会立即变化。

每个管理端连接在独立任务中处理，读请求头有超时，并发数有上限，慢客户端不会阻塞 `/metrics`、`/healthz` 或 `/livez`。

## 网络与内核

macOS 上，多个对象网关工作核共享同一个监听队列。每核最多为其他核保留一个待接管的连接。目标忙或已停止时，由接收连接的核就地处理。停止时按同一排空时限处理已接收的连接与进行中的请求。

监听器启用 `SO_REUSEPORT` 与 `TCP_DEFER_ACCEPT`，并为连接设置 keep-alive 与尽力而为的 `TCP_USER_TIMEOUT`。仅依赖 `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` 的 sysctl 自动调优，不钳制 `SO_RCVBUF`，避免关闭接收窗口自动调优。
