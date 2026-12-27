# anydb

`anydb` ಎಂಬುದು AnyDB ಎಂಬೆಡೆಡ್ ಎಂಜಿನ್ ಅಸೆಂಬ್ಲಿ ಮತ್ತು ಪ್ರೋಟೋಕಾಲ್ ಎಂಟ್ರಿ ಪ್ಯಾಕೇಜ್ ಆಗಿದೆ: `anydb_runtime`, `anydb_pg_engine` ಮತ್ತು `anydb_pg_server`ಗಳ ಮೇಲೆ ಶುದ್ಧ ಸ್ಥಿರ-ವಿತರಣಾ `PgModule` ಮಾಡ್ಯೂಲ್ ನೋಂದಣಿ ಮತ್ತು `PgProtocolServer` ಪ್ರೋಟೋಕಾಲ್ ಸೇವಾ ಅಸೆಂಬ್ಲಿಯನ್ನು ಒದಗಿಸುತ್ತದೆ, ಡೀಮನ್ `anydb_srv` ಮತ್ತು ಪ್ರಕ್ರಿಯಾ-ಆಂತರಿಕ ಕರೆದಾರರಿಗೆ ಹಂಚಿಕೊಳ್ಳಲು.

ಪ್ರೋಟೋಕಾಲ್-ನಿರಪೇಕ್ಷ ಐದು-ವ್ಯೂ ಕೀಸ್ಪೇಸ್, ನಿಯಂತ್ರಣ-ಮುಖಪುಟ ನಿರ್ದೇಶನಾವಳಿ, CDC ಅಸಮರ್ಥ-ಸಬ್‌ಸ್ಕ್ರಿಪ್ಷನ್, ಶುಲ್ಕ ಮತ್ತು GC ಸುರಕ್ಷತಾ-ಬಿಂದು ಸಮನ್ವಯವನ್ನು `anydb_runtime`（`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`） ವಹಿಸಿಕೊಳ್ಳುತ್ತದೆ; PostgreSQL 19 ಎಂಜಿನ್ ಸಂದರ್ಭ, SQL ಸೆಷನ್ ಮತ್ತು ಲಾಜಿಕಲ್ ರೆಪ್ಲಿಕೇಶನ್ ಬ್ಯಾಕೆಂಡ್ ಅನ್ನು `anydb_pg_engine`（`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`） ವಹಿಸಿಕೊಳ್ಳುತ್ತದೆ; ಸ್ಟೋರೇಜ್ ಪ್ರವೇಶವನ್ನು ಏಕೀಕೃತವಾಗಿ `anydb_spi_kv::KvStore` ಸ್ಥಿರ ಇಂಟರ್‌ಫೇಸ್ ಮೂಲಕ ಜೋಡಿಸಲಾಗುತ್ತದೆ.

## ಮಾಡ್ಯೂಲ್ ಮತ್ತು ಪ್ರೋಟೋಕಾಲ್ ಅಸೆಂಬ್ಲಿ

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

## ಮುಖ್ಯ ರಫ್ತುಗಳು

- `PgModule`: `anydb_pg_engine`ನಿಂದ ಬಂದ PostgreSQL ಪ್ರೋಟೋಕಾಲ್ ಮಾಡ್ಯೂಲ್ ವಿವರಣೆ; ಡೀಫಾಲ್ಟ್ ಪೋರ್ಟ್ `5432`, ಕೀಸ್ಪೇಸ್ ಸಫಿಕ್ಸ್ `"pg"`.
- `EngineModuleDesc`: `engine: EngineId`, `default_port: u16` ಮತ್ತು `keyspace_suffix: &'static str` ಅನ್ನು ಒಳಗೊಂಡಿದ್ದು, `module_desc::<M>()` ಮೂಲಕ ಪ್ರಕ್ಷೇಪಿಸಲಾಗುತ್ತದೆ ಮತ್ತು `module_li()`ನಲ್ಲಿ ಪ್ರಸ್ತುತ ಕಂಪೈಲ್‌ನಲ್ಲಿ ಸಕ್ರಿಯಗೊಳಿಸಲಾದ ಮಾಡ್ಯೂಲ್‌ಗಳನ್ನು ಪಟ್ಟಿಪಡಿಸುತ್ತದೆ.
- `module_addr`: ನೀಡಲಾದ ಲಿಸನ್ ವಿಳಾಸ `base`ನ IP ಮತ್ತು `EngineModuleDesc::default_port` ಆಧಾರಿತವಾಗಿ ಮಾಡ್ಯೂಲ್ ಲಿಸನ್ ವಿಳಾಸವನ್ನು ರಚಿಸುತ್ತದೆ.
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>` ಆಧಾರಿತ ಸ್ಥಿರ-ವಿತರಣಾ ಪ್ರೋಟೋಕಾಲ್ ಸೇವಾ ಪ್ರಕಾರವಾಗಿದ್ದು, `anydb_spi_net::ProtocolServerSpi` ಅನ್ನು ಅನುಷ್ಠಾನಗೊಳಿಸುತ್ತದೆ.
- `open_protocol_server`: `Rc<EngineCtx<B>>`, ಐಚ್ಛಿಕ ಡೀಫಾಲ್ಟ್ ಟೆನೆಂಟ್ `default_org`, `ServerCfg` ಮತ್ತು `NetCfg`ಗಳಿಂದ `PgProtocolServer<B, C>` ಅನ್ನು ಅಸೆಂಬ್ಲಿ ಮಾಡುತ್ತದೆ.
- `server_module_set`: `PgModule` ಅನ್ನು ಒಳಗೊಂಡ ಕಂಪೈಲ್-ಸಮಯದ ಸ್ಥಿರ `ServerModuleSet` ಅನ್ನು ನಿರ್ಮಿಸುತ್ತದೆ.

## ಫೀಚರ್ ಸ್ವಿಚ್‌ಗಳು

ಪ್ರಸ್ತುತ ಪ್ಯಾಕೇಜ್ PostgreSQL ಒಳನಿರ್ಮಿತ ವಿಸ್ತರಣೆಗಳು ಮತ್ತು ABI ಸ್ವಿಚ್‌ಗಳನ್ನು ಮಾತ್ರ ಬಹಿರಂಗಪಡಿಸುತ್ತದೆ（ಡೀಫಾಲ್ಟ್ ಸಕ್ರಿಯಗೊಳಿಸುವಿಕೆ `default = ["builtin_all", "pg_abi"]`）:

- `builtin_all`: `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`, `pgext` ಎಲ್ಲವನ್ನೂ ಒಟ್ಟಿಗೆ ಸಕ್ರಿಯಗೊಳಿಸುತ್ತದೆ.
- `pg_abi`: `anydb_pg_engine/pg_abi` ಅನ್ನು ಪಾರದರ್ಶಕವಾಗಿ ಸಕ್ರಿಯಗೊಳಿಸುತ್ತದೆ.

## ಕಾನ್ಫಿಗರೇಶನ್ ಮತ್ತು ಸ್ಟೋರೇಜ್ ವಾಸ್ತುಶಿಲ್ಪ

ಎಂಬೆಡೆಡ್ ಮತ್ತು ರನ್‌ಟೈಮ್ ಕಾನ್ಫಿಗರೇಶನ್ `AnyDbConfig` ಅನ್ನು `anydb_runtime`（ಮತ್ತು `anydb_pg_engine` ಮೂಲಕ ಮರು-ರಫ್ತು） ವ್ಯಾಖ್ಯಾನಿಸುತ್ತದೆ; ಇದು ಸ್ಥಳೀಯ ಡೇಟಾ ಡೈರೆಕ್ಟರಿ `data_dir`, ಬಹು-ನೋಡ್ ಪಿಯರ್ ಎಂಡ್‌ಪಾಯಿಂಟ್‌ಗಳು `peer_endpoint_li`, ಕೀಸ್ಪೇಸ್ ಪ್ರೀಫಿಕ್ಸ್ `keyspace`, ಮುಖ್ಯ ಯೋಜನೆ `worker_core_cnt` / `pin_cpu_li`, ಆಪರೇಟರ್ ಮೆಮೊರಿ `work_mem` ಮತ್ತು ಪೇಜಿಂಗ್ ವಿಂಡೋ `paging_min` / `paging_max`, ಡೀಫಾಲ್ಟ್ ಟೈಮ್‌ಔಟ್ ಟೆಂಪ್ಲೇಟ್ `default_org_timeout`, AutoID ಕ್ಯಾಶ್ `autoid`, `on_conflict_defer_autoid`, TLS ಲಿಸನ್ ನೀತಿಗಳು（`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`）ಮತ್ತು ಮಾಪನ-ರೈಟ್ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು `usage_flush_interval_ms` / `usage_hourly_retention_day` ಅನ್ನು ಒಳಗೊಂಡಿದೆ.

ಎಲ್ಲಾ ಕೀಸ್ಪೇಸ್ ವ್ಯೂಗಳು ಮತ್ತು ಟ್ರಾನ್ಸಾಕ್ಷನ್ ಓದು-ಬರಹಗಳು `anydb_spi_kv::KvStore` ಸ್ಥಿರ ಜನರಲೈಸ್ಡ್ ಇಂಟರ್‌ಫೇಸ್ ಮೂಲಕ ಪ್ರವೇಶಿಸುತ್ತವೆ:

- ಉತ್ಪಾದನಾ ಡೀಮನ್‌ನಲ್ಲಿ `anydb_srv` ಶಾರ್ಡ್ ಲೀಸ್ ಮತ್ತು ಆಬ್ಜೆಕ್ಟ್ ಸ್ಟೋರೇಜ್ ಲಿಂಕ್（`ShardMgr` + `KvRpcClient` + `ObjStore`）ಮೂಲಕ `KvStore` ಅನ್ನು ಅಡಾಪ್ಟ್ ಮಾಡುತ್ತದೆ;
- ಪರೀಕ್ಷೆ ಮತ್ತು ಎಂಬೆಡೆಡ್ ಪುಷ್ಟೀಕರಣದಲ್ಲಿ `KvStore` ಅನ್ನು ಅನುಷ್ಠಾನಗೊಳಿಸುವ ಸ್ಟೋರೇಜ್ ಇನ್‌ಸ್ಟಾನ್ಸ್ ಅನ್ನು（ಉದಾಹರಣೆಗೆ `anydb_mock_kv::spi::ScopedMemKvStore`） ನೇರವಾಗಿ ನೀಡಬಹುದು; ಇದನ್ನು `EngineCtx::from_backend`, `SessionHandle` ಅಥವಾ `AnyDbBuilder` ಜೊತೆಗೆ ಬಳಸಿ ಸಿಂಗಲ್-ಕೋರ್ ಅಥವಾ ಮಲ್ಟಿ-ಕೋರ್ ಟೋಪಾಲಜಿಯನ್ನು ನಿರ್ಮಿಸಬಹುದು.

ಮುಖ್ಯ ಕಾನ್ಫಿಗರೇಶನ್ ನಿರ್ಬಂಧಗಳು:

- `default_org_timeout` ಅನ್ನು `CREATE ORG` ಮೂಲಕ ಟೆನೆಂಟ್ ಸೃಷ್ಟಿಸುವಾಗ ಡೀಫಾಲ್ಟ್ ಟೆಂಪ್ಲೇಟ್ ಆಗಿ ಮಾತ್ರ ಬಳಸಲಾಗುತ್ತದೆ; ಡೀಫಾಲ್ಟ್ `0` ಎಂದರೆ ಯಾವುದೇ ಮಿತಿ ಇಲ್ಲ. ಸೆಷನ್‌ನ ವ್ಯಾಪ್ತಿ ಟೈಮ್‌ಔಟ್ ಅನ್ನು ಟೆನೆಂಟ್, ಡೇಟಾಬೇಸ್, ರೋಲ್ ಮತ್ತು ಸೆಷನ್—ಈ ನಾಲ್ಕು ಮಟ್ಟಗಳಲ್ಲಿನ ಶೂನ್ಯವಲ್ಲದ ಕಾನ್ಫಿಗರೇಶನ್‌ಗಳಲ್ಲಿ ಅತ್ಯಂತ ಕಡಿಮೆ ಮೌಲ್ಯವಾಗಿ ತೆಗೆದುಕೊಳ್ಳಲಾಗುತ್ತದೆ.
- `tls_mode` ಡೀಫಾಲ್ಟ್‌ನಲ್ಲಿ `TlsMode::Disabled` ಆಗಿರುತ್ತದೆ; `tls_cert` / `tls_key` ಪ್ರಮಾಣಪತ್ರಗಳನ್ನು ಮಾತ್ರ ಕಾನ್ಫಿಗರ್ ಮಾಡಿದರೆ TLS ಸ್ವಯಂಚಾಲಿತವಾಗಿ ಸಕ್ರಿಯಗೊಳ್ಳುವುದಿಲ್ಲ; `TlsMode::Require`ಗೆ ಪ್ರಮಾಣಪತ್ರ ಮತ್ತು ಖಾಸಗಿ ಕೀಲಿ ಎರಡೂ ಅಗತ್ಯ.
- `worker_core_cnt` ಅನ್ನು `1`ಕ್ಕಿಂತ ಕಡಿಮೆ ಇರಿಸಬಾರದು; `paging_min` ಅನ್ನು `paging_max`ಕ್ಕಿಂತ ಹೆಚ್ಚು ಇರಿಸಬಾರದು.
