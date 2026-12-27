# anydb

`anydb` er en pakke til montering af AnyDBs indlejrede motor samt til protokolindgangspunkter: Oven på `anydb_runtime`, `anydb_pg_engine` og `anydb_pg_server` tilbyder den ren statisk allokeret registrering af `PgModule`-moduler og montering af `PgProtocolServer`-protokoltjenester, som både vagtprocessen `anydb_srv` og indprocessanmodere kan dele.

Den protokoluafhængige femvisningsnøgleplads, kontrolfladens katalog, udløbne CDC-abonnementer, fakturering og koordinering af sikkerhedspunkter for GC håndteres af `anydb_runtime` (`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`); PostgreSQL 19-motorens kontekst, SQL-sessioner og logiske replikeringsbackend håndteres af `anydb_pg_engine` (`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`), mens alle lagringsadgange via den statiske grænseflade `anydb_spi_kv::KvStore` kobles til.

## Modul- og protokolmontering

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

## Centrale eksporterede elementer

- `PgModule`: En beskrivelse af PostgreSQL-protokolmodulet fra `anydb_pg_engine`; standardporten er `5432`, og nøglepladsprefixet er `"pg"`.
- `EngineModuleDesc`: Indeholder `engine: EngineId`, `default_port: u16` og `keyspace_suffix: &'static str`; den projiceres via `module_desc::<M>()` og opregnes i `module_li()` for de moduler, der er aktiveret i den aktuelle kompilering.
- `module_addr`: Genererer en lytteadresse for modulet ud fra IP-adressen på den angivne baseadresse `base` og `EngineModuleDesc::default_port`.
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: En statisk allokeret protokoltjenestetype baseret på `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>`, som implementerer `anydb_spi_net::ProtocolServerSpi`.
- `open_protocol_server`: Monterer `PgProtocolServer<B, C>` ud fra en `Rc<EngineCtx<B>>`, en valgfri standardtenant `default_org`, `ServerCfg` og `NetCfg`.
- `server_module_set`: Konstruerer en statisk `ServerModuleSet` på kompileringstidspunktet, som indeholder `PgModule`.

## Funktionssvitsere

Pakken eksponerer i øjeblikket kun indbyggede PostgreSQL-udvidelser og ABI-svitsere (standardaktivering: `default = ["builtin_all", "pg_abi"]`):

- `builtin_all`: Aktiverer samtidig `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` og `pgext`.
- `pg_abi`: Videreaktiverer `anydb_pg_engine/pg_abi`.

## Konfiguration og lagerarkitektur

Den indlejrede og runtimebaserede konfiguration `AnyDbConfig` defineres af `anydb_runtime` (og reeksporteres via `anydb_pg_engine`) og omfatter den lokale datamappe `data_dir`, peer-endepunkter for flere noder `peer_endpoint_li`, nøglepladsprefixet `keyspace`, kerneplanlægningen `worker_core_cnt` / `pin_cpu_li`, operatorminnet `work_mem` og pagineringsvinduerne `paging_min` / `paging_max`, standardskabelonen for timeout `default_org_timeout`, AutoID-cachen `autoid`, `on_conflict_defer_autoid`, TLS-lyttestrategier (`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`) samt parametrene for udskrivning af målinger `usage_flush_interval_ms` / `usage_hourly_retention_day`.

Alle nøglepladsvisninger og transaktionelle læse- og skriveoperationer tilgås statisk og generelt via `anydb_spi_kv::KvStore`:

- I produktionsvagter implementeres `KvStore`-tilpasningen af `anydb_srv` gennem shard-lejemål og forbindelser til objektlagring (`ShardMgr` + `KvRpcClient` + `ObjStore`);
- I test og indlejret validering kan man direkte overføre en lagerinstans, der implementerer `KvStore` (f.eks. `anydb_mock_kv::spi::ScopedMemKvStore`), og sammen med `EngineCtx::from_backend`, `SessionHandle` eller `AnyDbBuilder` opbygge en topologi med én eller flere kerner.

Vigtige konfigurationsbegrænsninger:

- `default_org_timeout` fungerer kun som standardskabelon, når en tenant oprettes med `CREATE ORG`; værdien `0` betyder som standard ingen begrænsning. Den effektive timeout for en session er den mindste af de ikke-nulværdige konfigurationer på tenant-, database-, rolle- og sessionsniveau.
- `tls_mode` er som standard `TlsMode::Disabled`; alene konfigurationen af certifikater via `tls_cert` / `tls_key` aktiverer ikke TLS automatisk. `TlsMode::Require` kræver både et certifikat og en privat nøgle.
- `worker_core_cnt` skal være mindst `1`, og `paging_min` må ikke overstige `paging_max`.
