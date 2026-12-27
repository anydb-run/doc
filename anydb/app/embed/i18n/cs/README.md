# anydb

`anydb` je balíček pro sestavování vestavěného enginu AnyDB a vstupní bod protokolu: na bázi `anydb_runtime`, `anydb_pg_engine` a `anydb_pg_server` poskytuje registraci modulů `PgModule` s čistě statickým přidělováním a sestavení protokolových služeb `PgProtocolServer`, které sdílejí démon `anydb_srv` i volající v rámci procesu.

Na protokolu nezávislý prostor klíčů pěti pohledů, adresář řídicí roviny, odběry CDC po selhání, zúčtování a koordinaci bezpečnostních bodů GC zajišťuje `anydb_runtime` (`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`); kontext enginu PostgreSQL 19, relace SQL a backendy logické replikace zajišťuje `anydb_pg_engine` (`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`), přičemž přístup k úložišti je jednotně propojen prostřednictvím statického rozhraní `anydb_spi_kv::KvStore`.

## Sestavování modulů a protokolů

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

## Hlavní exporty

- `PgModule`: popis modulu protokolu PostgreSQL pocházející z `anydb_pg_engine`, výchozí port je `5432` a přípona prostoru klíčů je `"pg"`.
- `EngineModuleDesc`: obsahuje `engine: EngineId`, `default_port: u16` a `keyspace_suffix: &'static str`; projekci provádí `module_desc::<M>()` a v `module_li()` jsou vyjmenovány moduly povolené v aktuální kompilaci.
- `module_addr`: generuje poslouchací adresu modulu na základě IP adresy zadané poslouchací adresy `base` a hodnoty `EngineModuleDesc::default_port`.
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: typ protokolové služby se statickým přidělováním založený na `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>`, implementující `anydb_spi_net::ProtocolServerSpi`.
- `open_protocol_server`: sestavuje `PgProtocolServer<B, C>` pomocí `Rc<EngineCtx<B>>`, volitelného výchozího tenantu `default_org`, `ServerCfg` a `NetCfg`.
- `server_module_set`: vytváří kompilačně statický `ServerModuleSet` obsahující `PgModule`.

## Funkcionální přepínače

Současný balíček vystavuje pouze vestavěná rozšíření PostgreSQL a přepínače ABI (ve výchozím nastavení jsou povoleny `default = ["builtin_all", "pg_abi"]`):

- `builtin_all`: současně povoluje `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` a `pgext`.
- `pg_abi`: zprostředkovává povolení `anydb_pg_engine/pg_abi`.

## Konfigurace a architektura úložiště

Vestavěnou a runtime konfiguraci `AnyDbConfig` definuje `anydb_runtime` (a znovu ji exportuje `anydb_pg_engine`); zahrnuje místní datový adresář `data_dir`, body propojení mezi uzly `peer_endpoint_li`, prefix prostoru klíčů `keyspace`, plánování jader `worker_core_cnt` / `pin_cpu_li`, paměť operátorů `work_mem` a okna stránkování `paging_min` / `paging_max`, výchozí šablonu časových limitů `default_org_timeout`, mezipaměť AutoID `autoid`, `on_conflict_defer_autoid`, zásady TLS poslechu (`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`) a parametry zapisování metrik `usage_flush_interval_ms` / `usage_hourly_retention_day`.

Všechny pohledy prostorů klíčů i čtení a zápis transakcí jsou přístupné prostřednictvím statického zobecnění `anydb_spi_kv::KvStore`:

- V produkčním démonu `anydb_srv` je `KvStore` implementován prostřednictvím nájemů fragmentů a propojení s objektovým úložištěm (`ShardMgr` + `KvRpcClient` + `ObjStore`);
- Při testování a ověřování vestavěného řešení lze přímo předat instanci úložiště implementující `KvStore` (například `anydb_mock_kv::spi::ScopedMemKvStore`) a pomocí `EngineCtx::from_backend`, `SessionHandle` nebo `AnyDbBuilder` vytvořit jednojadernou či vícejádrovou topologii.

Hlavní omezení konfigurace:

- `default_org_timeout` slouží pouze jako výchozí šablona při vytváření tenantu příkazem `CREATE ORG`; výchozí hodnota `0` znamená, že není nastaven žádný limit. Efektivní časový limit relace je minimální z ne nulových hodnot nastavených na čtyřech úrovních: tenant, databáze, role a relace.
- `tls_mode` má výchozí hodnotu `TlsMode::Disabled`; nastavení pouze certifikátů `tls_cert` / `tls_key` TLS automaticky nezapne. Pro `TlsMode::Require` je nutné poskytnout jak certifikát, tak soukromý klíč.
- `worker_core_cnt` musí být větší nebo rovno `1` a `paging_min` nesmí překročit `paging_max`.
