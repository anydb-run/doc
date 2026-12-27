# anydb

`anydb` ist das Paket für die Montage der AnyDB-Embedded-Engine und den Protokoll-Einstiegspunkt: Auf `anydb_runtime`, `anydb_pg_engine` und `anydb_pg_server` basierend bietet es die rein statisch zugewiesene Registrierung von `PgModule`-Modulen sowie die Montage von `PgProtocolServer`-Protokolldiensten, die sowohl vom Daemon `anydb_srv` als auch von prozessinternen Aufrufern gemeinsam genutzt werden.

Der protokollunabhängige Schlüsselraum mit fünf Ansichten, das Control-Plane-Verzeichnis, die CDC-Invalidierungsabonnements, die Abrechnung sowie die Koordination von GC-Sicherheitspunkten werden von `anydb_runtime` (`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`) übernommen; der PostgreSQL-19-Engine-Kontext, die SQL-Sitzungen und das Backend für die logische Replikation werden von `anydb_pg_engine` (`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`) übernommen, wobei der Speicherzugriff einheitlich über die statische Schnittstelle `anydb_spi_kv::KvStore` angebunden wird.

## Modul- und Protokollmontage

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

## Kern-Exporte

- `PgModule`: Die aus `anydb_pg_engine` stammende Beschreibung des PostgreSQL-Protokollmoduls; der Standardport ist `5432`, das Schlüsselraum-Suffix lautet `"pg"`.
- `EngineModuleDesc`: Enthält `engine: EngineId`, `default_port: u16` und `keyspace_suffix: &'static str`; es wird durch `module_desc::<M>()` projiziert und in `module_li()` zur Aufzählung der aktuell kompilierten und aktivierten Module verwendet.
- `module_addr`: Generiert die Modul-Listener-Adresse auf Basis der IP der angegebenen Listener-Adresse `base` und von `EngineModuleDesc::default_port`.
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: Ein statisch zugewiesener Protokolldiensttyp auf Basis von `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>`, der `anydb_spi_net::ProtocolServerSpi` implementiert.
- `open_protocol_server`: Montiert `PgProtocolServer<B, C>` aus `Rc<EngineCtx<B>>`, einem optionalen Standard-Tenant `default_org`, `ServerCfg` und `NetCfg`.
- `server_module_set`: Erstellt ein zur Kompilierzeit statisches `ServerModuleSet`, das `PgModule` enthält.

## Feature-Schalter

Das aktuelle Paket stellt lediglich Schalter für PostgreSQL-eingebaute Erweiterungen und die ABI bereit (standardmäßig aktiviert: `default = ["builtin_all", "pg_abi"]`):

- `builtin_all`: Aktiviert gleichzeitig `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` und `pgext`.
- `pg_abi`: Leitet die Aktivierung von `anydb_pg_engine/pg_abi` transparent weiter.

## Konfigurations- und Speicherarchitektur

Die Embedded- und Laufzeitkonfiguration `AnyDbConfig` wird von `anydb_runtime` (und über `anydb_pg_engine` erneut exportiert) definiert und umfasst das lokale Datenverzeichnis `data_dir`, die Peer-Endpunkte für Mehrknotensysteme `peer_endpoint_li`, das Schlüsselraum-Präfix `keyspace`, die Kernplanung `worker_core_cnt` / `pin_cpu_li`, den Operator-Speicher `work_mem` sowie die Paging-Fenster `paging_min` / `paging_max`, die Standard-Timeout-Vorlage `default_org_timeout`, den AutoID-Cache `autoid`, `on_conflict_defer_autoid`, die TLS-Listener-Richtlinien (`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`) sowie die Parameter für die periodische Übertragung von Nutzungsdaten `usage_flush_interval_ms` / `usage_hourly_retention_day`.

Alle Schlüsselraum-Ansichten sowie Transaktions-Lese- und Schreibvorgänge werden über die statische, generische Schnittstelle `anydb_spi_kv::KvStore` angebunden:

- Im Produktions-Daemon wird die `KvStore`-Adaption durch `anydb_srv` über Shard-Leases und eine Objektspeicher-Verbindung (`ShardMgr` + `KvRpcClient` + `ObjStore`) realisiert;
- Bei Tests und Embedded-Verifikationen kann direkt eine `KvStore`-implementierende Speicherinstanz übergeben werden (beispielsweise `anydb_mock_kv::spi::ScopedMemKvStore`), die zusammen mit `EngineCtx::from_backend`, `SessionHandle` oder `AnyDbBuilder` eine ein- oder mehrkernige Topologie aufbaut.

Wesentliche Konfigurationsbeschränkungen:

- `default_org_timeout` dient lediglich als Standardvorlage bei der Erstellung eines Tenants mit `CREATE ORG`; der Standardwert `0` bedeutet keine Begrenzung. Das gültige Sitzungs-Timeout entspricht dem kleinsten der nicht-null Konfigurationen auf den vier Ebenen Tenant, Datenbank, Rolle und Sitzung.
- `tls_mode` ist standardmäßig `TlsMode::Disabled`; die alleinige Konfiguration des Zertifikatspaars `tls_cert` / `tls_key` aktiviert TLS nicht automatisch. Für `TlsMode::Require` müssen sowohl Zertifikat als auch privater Schlüssel bereitgestellt werden.
- `worker_core_cnt` muss größer oder gleich `1` sein, und `paging_min` darf `paging_max` nicht überschreiten.
