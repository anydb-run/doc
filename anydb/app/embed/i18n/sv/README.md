# anydb

`anydb` är montering- och protokollingångspaketet för AnyDBs inbyggda motor: ovanför `anydb_runtime`, `anydb_pg_engine` och `anydb_pg_server` tillhandahåller det ren statisk dispatch för `PgModule`-modulregistrering och `PgProtocolServer`-protokolltjänstmontering, avsedda att delas av daemonprocessen `anydb_srv` och anropare inom processen.

Protokolloberoende nyckelrymd med fem vyer, kontrollplanskatalog, CDC-avbrutna prenumerationer, fakturering och GC-säkerhetspunktsamordning hanteras av `anydb_runtime` (`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`); PostgreSQL 19-motorkontext, SQL-sessioner och logiska replikeringsbackend hanteras av `anydb_pg_engine` (`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`), och all lagringsåtkomst ansluts enhetligt via det statiska gränssnittet `anydb_spi_kv::KvStore`.

## Modul- och protokollmontering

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

## Kärnexport

- `PgModule`: Beskrivning av PostgreSQL-protokollmodulen från `anydb_pg_engine`, med standardporten `5432` och nyckelrumsuffixet `"pg"`.
- `EngineModuleDesc`: Innehåller `engine: EngineId`, `default_port: u16` och `keyspace_suffix: &'static str`, projiceras med `module_desc::<M>()` och uppräknas i `module_li()` för de moduler som är aktiverade i aktuell kompilering.
- `module_addr`: Genererar en modullyssningsadress utifrån IP-adressen i given lyssningsadress `base` och `EngineModuleDesc::default_port`.
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: En statiskt allokerad protokolltjänsttyp baserad på `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>` som implementerar `anydb_spi_net::ProtocolServerSpi`.
- `open_protocol_server`: Monterar `PgProtocolServer<B, C>` med hjälp av `Rc<EngineCtx<B>>`, valfri standardtenant `default_org`, `ServerCfg` och `NetCfg`.
- `server_module_set`: Bygger en kompileringstidsstatisk `ServerModuleSet` som innehåller `PgModule`.

## Funktionsswitchar

Paketet exponerar för närvarande endast switchar för PostgreSQLs inbyggda tillägg och ABI (standardaktiverat `default = ["builtin_all", "pg_abi"]`):

- `builtin_all`: Aktiverar samtidigt `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` och `pgext`.
- `pg_abi`: Aktiverar transparent `anydb_pg_engine/pg_abi`.

## Konfiguration och lagringsarkitektur

Inbyggd- och runtime-konfigurationen `AnyDbConfig` definieras av `anydb_runtime` (och återexporteras av `anydb_pg_engine`) och omfattar lokal datamapp `data_dir`, peer-endpunkter för multi-node `peer_endpoint_li`, nyckelrumsprefix `keyspace`, kärnplanering `worker_core_cnt` / `pin_cpu_li`, operationsminne `work_mem` och sidningsfönster `paging_min` / `paging_max`, standardtimeout-mall `default_org_timeout`, AutoID-cache `autoid`, `on_conflict_defer_autoid`, TLS-lyssningspolicy (`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`) samt mätvärdeskivningsparametrar `usage_flush_interval_ms` / `usage_hourly_retention_day`.

Alla nyckelrumsvyer och transaktionsskriv/läs ansluts statiskt generiskt via `anydb_spi_kv::KvStore`:

- I produktionsdaemonen implementeras `KvStore`-anpassningen av `anydb_srv` genom shard-lease
- Vid testning och inbäddningsverifiering kan man direkt skicka in en lagringsinstans som implementerar `KvStore` (t.ex. `anydb_mock_kv::spi::ScopedMemKvStore`) och tillsammans med `EngineCtx::from_backend`, `SessionHandle` eller `AnyDbBuilder` bygga en enkelkärnig eller flerkärnig topologi.

Viktiga konfigurationsbegränsningar:

- `default_org_timeout` används endast som standardmall när en hyresgäst skapas med `CREATE ORG`; standardvärdet `0` innebär ingen begränsning. Den effektiva timeouten för en session är det minsta av de icke-nollvärden som konfigurerats på de fyra nivåerna hyresgäst, databas, roll och session.
- `tls_mode` är som standard `TlsMode::Disabled`; att enbart konfigurera certifikatparet `tls_cert` / `tls_key` aktiverar inte TLS automatiskt, och `TlsMode::Require` kräver att både certifikat och privat nyckel tillhandahålls.
- `worker_core_cnt` måste vara större än eller lika med `1`, och `paging_min` får inte överstiga `paging_max`.
