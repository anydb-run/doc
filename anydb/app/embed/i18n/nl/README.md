# anydb

`anydb` is het assemblage- en protocol-entrypointpakket van de AnyDB-embedded engine: bovenop `anydb_runtime`, `anydb_pg_engine` en `anydb_pg_server` biedt het puur statisch gedispatchte `PgModule`-moduleregistratie en `PgProtocolServer`-protocolserviceassemblage, gedeeld door de daemon `anydb_srv` en in-procesaanroepers.

De protocolonafhankelijke keyspaces met vijf views, de control-plane-directory, CDC-invalidatiemeldingen, facturering en de coördinatie van GC-beveiligingspunten worden afgehandeld door `anydb_runtime` (`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`); de PostgreSQL 19-enginecontext, SQL-sessies en de back-end voor logische replicatie worden afgehandeld door `anydb_pg_engine` (`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`), waarbij de opslagttoegang uniform via de statische interface `anydb_spi_kv::KvStore` wordt gekoppeld.

## Module- en protocolassemblage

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

## Kernexporten

- `PgModule`: de PostgreSQL-protocolmodulebeschrijving afkomstig van `anydb_pg_engine`, met standaardpoort `5432` en keyspace-suffix `"pg"`.
- `EngineModuleDesc`: bevat `engine: EngineId`, `default_port: u16` en `keyspace_suffix: &'static str`, geprojecteerd via `module_desc::<M>()` en opgesomd in `module_li()` voor de tijdens compilatie ingeschakelde modules.
- `module_addr`: genereert het luisteradres van de module op basis van het IP-adres van het opgegeven luisteradres `base` en `EngineModuleDesc::default_port`.
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: een statisch gedispatcht protocoldiensttype gebaseerd op `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>`, dat `anydb_spi_net::ProtocolServerSpi` implementeert.
- `open_protocol_server`: assembleert `PgProtocolServer<B, C>` op basis van `Rc<EngineCtx<B>>`, een optionele standaardtenant `default_org`, `ServerCfg` en `NetCfg`.
- `server_module_set`: construeert een compileertijdstatische `ServerModuleSet` die `PgModule` bevat.

## Kenmerkschakelaars

Het huidige pakket exposeert alleen ingebouwde PostgreSQL-extensies en ABI-schakelaars (standaard ingeschakeld: `default = ["builtin_all", "pg_abi"]`):

- `builtin_all`: schakelt tegelijkertijd `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` en `pgext` in.
- `pg_abi`: schakelt `anydb_pg_engine/pg_abi` transparant door.

## Configuratie- en opslagarchitectuur

De embedded- en runtimeconfiguratie `AnyDbConfig` wordt gedefinieerd door `anydb_runtime` (en opnieuw geëxporteerd door `anydb_pg_engine`) en dekt de lokale datadirectory `data_dir`, de peer-endpoints voor meerdere nodes `peer_endpoint_li`, de keyspace-prefix `keyspace`, de kernplanning `worker_core_cnt` / `pin_cpu_li`, het operatorgeheugen `work_mem` en de pagineringvensters `paging_min` / `paging_max`, de standaardtime-outtemplate `default_org_timeout`, de AutoID-cache `autoid`, `on_conflict_defer_autoid`, het TLS-luisterbeleid (`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`) en de parameters voor het wegschrijven van metingen `usage_flush_interval_ms` / `usage_hourly_retention_day`.

Alle keyspaces-views en transactielees- en schrijfoperaties worden via de statisch gegenereerde interface `anydb_spi_kv::KvStore` aangesloten:

- In productie-demons wordt `KvStore` door `anydb_srv` geïmplementeerd via shard-huurcontracten en objectopslagkoppelingen (`ShardMgr` + `KvRpcClient` + `ObjStore`);
- Voor tests en embedded-verificatie kan direct een opslaginstantie die `KvStore` implementeert worden meegegeven (zoals `anydb_mock_kv::spi::ScopedMemKvStore`), in combinatie met `EngineCtx::from_backend`, `SessionHandle` of `AnyDbBuilder` om een single-core- of multi-core-topologie op te bouwen.

Belangrijke configuratiebeperkingen:

- `default_org_timeout` dient uitsluitend als standaardtemplate bij het aanmaken van een tenant met `CREATE ORG`; een waarde van `0` betekent standaard geen beperking. De effectieve time-out van een sessie is de kleinste van de niet-nulwaarden op het niveau van tenant, database, rol en sessie.
- `tls_mode` is standaard `TlsMode::Disabled`; alleen het configureren van het certificatenpaar `tls_cert` / `tls_key` schakelt TLS niet automatisch in, en voor `TlsMode::Require` moeten zowel het certificaat als de privésleutel worden opgegeven.
- `worker_core_cnt` moet groter zijn dan of gelijk aan `1`, en `paging_min` mag niet groter zijn dan `paging_max`.
