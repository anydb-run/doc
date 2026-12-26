# anydb

`anydb` is the embedded engine assembly and protocol entry crate for AnyDB: on top of `anydb_runtime`, `anydb_pg_engine`, and `anydb_pg_server` it provides purely static-dispatch `PgModule` registration and `PgProtocolServer` service assembly, shared by the `anydb_srv` daemon and in-process callers.

Protocol-neutral five-view keyspaces, the control-plane catalog, CDC invalidation subscriptions, billing, and GC safepoint coordination live in `anydb_runtime` (`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`); the PostgreSQL 19 engine context, SQL sessions, and logical replication backend live in `anydb_pg_engine` (`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`). All storage access goes through the static `anydb_spi_kv::KvStore` interface.

## Module and protocol assembly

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

## Core exports

- `PgModule`: the PostgreSQL protocol module descriptor from `anydb_pg_engine`, default port `5432`, keyspace suffix `"pg"`.
- `EngineModuleDesc`: carries `engine: EngineId`, `default_port: u16`, and `keyspace_suffix: &'static str`; projected by `module_desc::<M>()` and enumerated for the compiled modules by `module_li()`.
- `module_addr`: derives a module listen address from the IP of the given base address and `EngineModuleDesc::default_port`.
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: the static-dispatch protocol service over `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>`, implementing `anydb_spi_net::ProtocolServerSpi`.
- `open_protocol_server`: assembles a `PgProtocolServer<B, C>` from `Rc<EngineCtx<B>>`, an optional default tenant `default_org`, `ServerCfg`, and `NetCfg`.
- `server_module_set`: builds the compile-time static `ServerModuleSet` containing `PgModule`.

## Feature flags

The crate exposes only the PostgreSQL built-in extension and ABI switches (`default = ["builtin_all", "pg_abi"]`):

- `builtin_all`: enables `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`, and `pgext` together.
- `pg_abi`: forwards to `anydb_pg_engine/pg_abi`.

## Configuration and storage architecture

`AnyDbConfig` is defined by `anydb_runtime` and re-exported by `anydb_pg_engine`. It covers the local data directory `data_dir`, multi-node peer endpoints `peer_endpoint_li`, the keyspace prefix `keyspace`, core planning `worker_core_cnt` / `pin_cpu_li`, operator memory `work_mem` and paging windows `paging_min` / `paging_max`, the default timeout template `default_org_timeout`, AutoID caching `autoid`, `on_conflict_defer_autoid`, the TLS listener policy (`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`), and metering flush parameters `usage_flush_interval_ms` / `usage_hourly_retention_day`.

Every keyspace view and transactional read/write reaches storage through the static `anydb_spi_kv::KvStore` generic:

- Production daemons implement `KvStore` in `anydb_srv` over the shard lease and object storage chain (`ShardMgr` + `KvRpcClient` + `ObjStore`).
- Tests and embedded validation can pass any `KvStore` implementation directly (for example `anydb_mock_kv::spi::ScopedMemKvStore`) and combine it with `EngineCtx::from_backend`, `SessionHandle`, or `AnyDbBuilder` to build a single-core or multi-core topology.

Key configuration constraints:

- `default_org_timeout` is only the creation-time template for `CREATE ORG`; the default `0` means no limit. The effective session timeout is the smallest non-zero value across the tenant, database, role, and session layers.
- `tls_mode` defaults to `TlsMode::Disabled`; configuring the certificate pair `tls_cert` / `tls_key` alone does not enable TLS, and `TlsMode::Require` needs both the certificate and the private key.
- `worker_core_cnt` must be at least `1`, and `paging_min` must not exceed `paging_max`.
