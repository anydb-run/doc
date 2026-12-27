# anydb

`anydb` is the assembly and protocol entry package for the AnyDB embedded engine: it provides purely statically dispatched `PgModule` module registration and `PgProtocolServer` protocol service assembly on top of `anydb_runtime`, `anydb_pg_engine`, and `anydb_pg_server`, shared between the `anydb_srv` daemon and in-process callers.

Protocol-agnostic five-view keyspaces, control-plane directories, CDC invalidation subscriptions, billing, and GC safety-point coordination are handled by `anydb_runtime` (`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`); PostgreSQL 19 engine contexts, SQL sessions, and logical replication backends are handled by `anydb_pg_engine` (`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`), with all storage access uniformly connected through the static `anydb_spi_kv::KvStore` interface.

## Module and Protocol Assembly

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

## Core Exports

- `PgModule`: a PostgreSQL protocol module descriptor from `anydb_pg_engine`, with a default port of `5432` and a keyspace suffix of `"pg"`.
- `EngineModuleDesc`: contains `engine: EngineId`, `default_port: u16`, and `keyspace_suffix: &'static str`; projected by `module_desc::<M>()` and enumerated in `module_li()` for modules enabled in the current compilation.
- `module_addr`: generates a module listening address from the IP of a given base listening address `base` and `EngineModuleDesc::default_port`.
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: a statically dispatched protocol service type built on `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>`, implementing `anydb_spi_net::ProtocolServerSpi`.
- `open_protocol_server`: assembles a `PgProtocolServer<B, C>` from an `Rc<EngineCtx<B>>`, an optional default tenant `default_org`, a `ServerCfg`, and a `NetCfg`.
- `server_module_set`: constructs a compile-time static `ServerModuleSet` containing `PgModule`.

## Feature Toggles

This package currently exposes only PostgreSQL built-in extension and ABI toggles (enabled by default: `default = ["builtin_all", "pg_abi"]`):

- `builtin_all`: enables `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`, and `pgext` simultaneously.
- `pg_abi`: forwards the enablement of `anydb_pg_engine/pg_abi`.

## Configuration and Storage Architecture

The embedded and runtime configuration `AnyDbConfig` is defined by `anydb_runtime` (and re-exported by `anydb_pg_engine`), covering the local data directory `data_dir`, multi-node peer endpoints `peer_endpoint_li`, keyspace prefix `keyspace`, core scheduling `worker_core_cnt` / `pin_cpu_li`, operator memory `work_mem` and paging window `paging_min` / `paging_max`, default timeout template `default_org_timeout`, AutoID cache `autoid`, `on_conflict_defer_autoid`, TLS listening policies (`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`), and usage-flushing parameters `usage_flush_interval_ms` / `usage_hourly_retention_day`.

All keyspace views and transactional reads/writes are accessed through the static generic `anydb_spi_kv::KvStore` interface:

- In the production daemon, `anydb_srv` implements the `KvStore` adapter via the shard-lease and object-storage chain (`ShardMgr` + `KvRpcClient` + `ObjStore`);
- In testing and embedded validation, you can directly pass a storage instance implementing `KvStore` (e.g. `anydb_mock_kv::spi::ScopedMemKvStore`) and combine it with `EngineCtx::from_backend`, `SessionHandle`, or `AnyDbBuilder` to build single-core or multi-core topologies.

Key configuration constraints:

- `default_org_timeout` serves only as the default template when creating a tenant via `CREATE ORG`; a default value of `0` means no limit. The effective session timeout is the minimum of the non-zero values across the tenant, database, role, and session levels.
- `tls_mode` defaults to `TlsMode::Disabled`; configuring only the certificate pair `tls_cert` / `tls_key` does not automatically enable TLS. `TlsMode::Require` requires both a certificate and a private key.
- `worker_core_cnt` must be greater than or equal to `1`, and `paging_min` must not exceed `paging_max`.
