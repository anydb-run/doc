# anydb

`anydb` to pakiet odpowiedzialny za składanie wbudowanego silnika AnyDB oraz punkty wejściowe protokołu: na bazie `anydb_runtime`, `anydb_pg_engine` i `anydb_pg_server` zapewnia rejestrację modułu `PgModule` z czysto statycznym przydziałem oraz składanie usług protokołu `PgProtocolServer`, udostępniane wspólnie demonowi `anydb_srv` i wywołującym wewnątrz procesu.

Niezależna od protokołu przestrzeń kluczy pięciu widoków, katalog warstwy kontrolnej, subskrypcje CDC po awarii, rozliczenia oraz koordynacja punktów bezpieczeństwa GC są obsługiwane przez `anydb_runtime` (`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`); kontekst silnika PostgreSQL 19, sesje SQL oraz backend replikacji logicznej są obsługiwane przez `anydb_pg_engine` (`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`), a dostęp do pamięci masowej jest jednolicie realizowany przez statyczny interfejs `anydb_spi_kv::KvStore`.

## Składanie modułów i protokołów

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

## Główne eksporty

- `PgModule`: opis modułu protokołu PostgreSQL pochodzący z `anydb_pg_engine`; domyślny port to `5432`, a przyrostek przestrzeni kluczy to `"pg"`.
- `EngineModuleDesc`: zawiera `engine: EngineId`, `default_port: u16` oraz `keyspace_suffix: &'static str`; jest rzutowany przez `module_desc::<M>()` i wymieniany w `module_li()` w celu wyliczenia modułów włączonych w bieżącej kompilacji.
- `module_addr`: generuje adres nasłuchiwania modułu na podstawie podanego adresu nasłuchiwania `base` oraz `EngineModuleDesc::default_port`.
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: typ usługi protokołu z statycznym przydziałem, oparty na `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>`, implementujący `anydb_spi_net::ProtocolServerSpi`.
- `open_protocol_server`: składa `PgProtocolServer<B, C>` na podstawie `Rc<EngineCtx<B>>`, opcjonalnego domyślnego najemcy `default_org`, `ServerCfg` oraz `NetCfg`.
- `server_module_set`: tworzy statyczny w czasie kompilacji `ServerModuleSet` zawierający `PgModule`.

## Przełączniki funkcjonalności

Obecny pakiet udostępnia jedynie wbudowane rozszerzenia PostgreSQL oraz przełączniki ABI (domyślnie włączone: `default = ["builtin_all", "pg_abi"]`):

- `builtin_all`: jednocześnie włącza `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` oraz `pgext`.
- `pg_abi`: transparentnie włącza `anydb_pg_engine/pg_abi`.

## Konfiguracja i architektura pamięci masowej

Konfiguracja wbudowana i uruchomieniowa `AnyDbConfig` jest zdefiniowana w `anydb_runtime` (i ponownie eksportowana przez `anydb_pg_engine`); obejmuje lokalny katalog danych `data_dir`, punkty końcowe peer-to-peer dla wielu węzłów `peer_endpoint_li`, prefiks przestrzeni kluczy `keyspace`, podstawowe planowanie `worker_core_cnt` / `pin_cpu_li`, pamięć operatorów `work_mem` oraz okna paginacji `paging_min` / `paging_max`, domyślny szablon czasu oczekiwania `default_org_timeout`, pamięć podręczną AutoID `autoid`, `on_conflict_defer_autoid`, strategię nasłuchiwania TLS (`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`), a także parametry zapisu metryk `usage_flush_interval_ms` / `usage_hourly_retention_day`.

Wszystkie widoki przestrzeni kluczy oraz operacje odczytu i zapisu w transakcjach są realizowane przez uogólniony statyczny interfejs `anydb_spi_kv::KvStore`:

- w produkcyjnym demonie `anydb_srv` adaptacja `KvStore` jest realizowana za pomocą dzierżaw fragmentów oraz połączeń z pamięcią obiektową (`ShardMgr` + `KvRpcClient` + `ObjStore`);
- w testach i walidacji wbudowanej można bezpośrednio przekazać instancję pamięci masowej implementującą `KvStore` (np. `anydb_mock_kv::spi::ScopedMemKvStore`), a następnie zbudować topologię jednordzeniową lub wielordzeniową za pomocą `EngineCtx::from_backend`, `SessionHandle` lub `AnyDbBuilder`.

Kluczowe ograniczenia konfiguracji:

- `default_org_timeout` służy wyłącznie jako domyślny szablon podczas tworzenia najemcy za pomocą `CREATE ORG`; wartość domyślna `0` oznacza brak ograniczenia; rzeczywisty czas oczekiwania sesji jest najmniejszą spośród niezerowych wartości ustawionych na czterech poziomach: najemcy, bazy danych, roli i sesji.
- `tls_mode` domyślnie przyjmuje wartość `TlsMode::Disabled`; samo skonfigurowanie certyfikatu za pomocą `tls_cert` / `tls_key` nie włączy automatycznie TLS; tryb `TlsMode::Require` wymaga jednoczesnego podania certyfikatu i klucza prywatnego.
- `worker_core_cnt` musi być większe lub równe `1`, a `paging_min` nie może przekraczać `paging_max`.
