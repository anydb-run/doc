# anydb

`anydb`（`app/embed`）是薄层的 PostgreSQL 协议服务与模块注册桥：在 `anydb_runtime`、`anydb_pg_engine` 与 `anydb_pg_server` 之上做纯静态分派，提供 `PgModule` 模块描述与协议服务装配（`PgProtocolServer`、`open_protocol_server`），面向外部自行注入 `B: KvStore + Clone + 'static` 后端的进程内调用方。调用方先通过 `EngineCtx::from_backend` 构建引擎并传入 `Rc<EngineCtx<B>>`，本包只做转发，不选择也不打包或装配对称存储、磁盘对象存储、混合缓存与共识见证（`anydb_obj_disk`、`anydb_cache_hybrid`、`anydb_kv_shard`、`anydb_kv_rpc`、`anydb_cluster_consensus`）。守护进程 `anydb_srv`（`app/srv`）也不依赖 `app/embed`，它独立装配生产环境的多角色节点存储与协议栈。

协议无关的五视图键空间、控制面目录、CDC 失效订阅、计费与 GC 安全点协调由 `anydb_runtime`（`CoreClusterRuntime`、`CoreKeyspaceSet`、`AnyDbConfig`）承接；PostgreSQL 19 引擎上下文、SQL 会话与逻辑复制后端由 `anydb_pg_engine`（`EngineCtx`、`SessionHandle`、`EmbedSqlSession`、`EmbedReplBackend`、`PgOrgAuth`、`KvOpener`、`AnyDbBuilder`、`AnyDbInstance`）承接；协议监听与连接处理由 `anydb_pg_server`（`PgHandler`、`Server`）承接，存储访问统一经由 `anydb_spi_kv::KvStore` 静态接口对接。

## 模块与协议装配

```rust
use std::{net::SocketAddr, rc::Rc};

use anydb::{
  PgModule, PgProtocolServer, module_addr, module_desc, open_protocol_server, server_module_set,
};
use anydb_pg_engine::{AnyDbConfig, EngineCtx, cdc_feed::BackgroundCdcFeed};
use anydb_pg_net::NetCfg;
use anydb_pg_server::ServerCfg;
use anydb_spi_kv::KvStore;

fn build_pg_server<B: KvStore + Clone + 'static>(
  store: B,
  base_addr: SocketAddr,
) -> Result<(SocketAddr, PgProtocolServer<B, BackgroundCdcFeed>), Box<dyn core::error::Error>> {
  let desc = module_desc::<PgModule>();
  let listen_addr = module_addr(base_addr, desc);
  let _modules = server_module_set();

  let engine = Rc::new(EngineCtx::from_backend(store, &AnyDbConfig::default())?);
  let srv = open_protocol_server::<B, BackgroundCdcFeed>(
    engine,
    None,
    ServerCfg::default(),
    NetCfg::default(),
  )?;
  Ok((listen_addr, srv))
}
```

## 核心导出

- `PgModule`：来自 `anydb_pg_engine` 的 PostgreSQL 协议模块描述，默认端口为 `5432`，键空间后缀为 `"pg"`。
- `EngineModuleDesc`：包含 `engine: EngineId`、`default_port: u16` 与 `keyspace_suffix: &'static str`，由 `module_desc::<M>()` 投影并在 `module_li()` 中枚举当前编译启用的模块。
- `module_addr`：基于给定监听地址 `base` 的 IP 与 `EngineModuleDesc::default_port` 生成模块监听地址。
- `PgProtocolServer<B, C = BackgroundCdcFeed>`：基于 `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>` 的静态分派协议服务类型，实现 `anydb_spi_net::ProtocolServerSpi`。
- `open_protocol_server`：由调用方注入的 `Rc<EngineCtx<B>>`（其中 `B: KvStore + Clone + 'static`）、可选默认租户 `default_org`、`ServerCfg` 与 `NetCfg` 装配 `PgProtocolServer<B, C>`。
- `server_module_set`：构造包含 `PgModule` 的编译期静态 `ServerModuleSet`。

## 特性开关

当前包仅暴露 PostgreSQL 内建扩展与 ABI 开关（默认启用 `default = ["builtin_all", "pg_abi"]`）：

- `builtin_all`：同时启用 `pg_trgm`、`pgcrypto`、`uuid_ossp`、`citext`、`unaccent`、`fuzzystrmatch`、`pgvector`、`hstore`、`pgext`。
- `pg_abi`：透传启用 `anydb_pg_engine/pg_abi`。

## 配置与存储架构

嵌入式与运行时配置 `AnyDbConfig` 定义在 `anydb_runtime` 并由 `anydb_pg_engine` 重导出，覆盖本地数据目录 `data_dir`、多节点对等端点 `peer_endpoint_li`、键空间前缀 `keyspace`、核心规划 `worker_core_cnt` / `pin_cpu_li`、算子内存 `work_mem` 与分页窗口 `paging_min` / `paging_max`、默认超时模板 `default_org_timeout`、AutoID 缓存 `autoid`、`on_conflict_defer_autoid`、TLS 监听策略（`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`）以及计量刷写参数 `usage_flush_interval_ms` / `usage_hourly_retention_day`。本包只透传该配置，不新增配置项，也不构造任何 `KvStore` 实现。

所有键空间视图与事务读写均通过 `anydb_spi_kv::KvStore` 静态泛化接入：

- 进程内调用方自行注入实现 `KvStore` 的存储实例（如 `anydb_mock_kv::spi::ScopedMemKvStore`），配合 `EngineCtx::from_backend`、`SessionHandle` 或 `AnyDbBuilder` 构建单核或多核拓扑后交给本包转发；
- 守护进程 `anydb_srv` 不依赖本包，独立装配生产链路（`ShardMgr` + `KvRpcClient` + `ObjStore`）实现 `KvStore` 适配。

关键配置约束：

- `default_org_timeout` 仅作为 `CREATE ORG` 建租户时的默认模板，默认 `0` 表示不限制；会话有效超时取租户、数据库、角色与会话四层非零配置中的最小值。
- `tls_mode` 默认为 `TlsMode::Disabled`；仅配置证书对 `tls_cert` / `tls_key` 不会自动开启 TLS，`TlsMode::Require` 须同时提供证书与私钥。
- `worker_core_cnt` 须大于等于 `1`，`paging_min` 不得超过 `paging_max`。
