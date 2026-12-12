# anydbd

`anydbd` is de service-daemon van anydb: op `N` werkcores bindt hij de PostgreSQL-listener, terwijl een afzonderlijke Infra-core catalogus-CDC, GC en facturering draagt, en tegelijkertijd het Prometheus-beheereinde aanbiedt.

Het is bedoeld voor scenario's waarin op één machine of in een container meerdere multi-tenant PostgreSQL-compatibele services moeten draaien. Elke werkcore bindt zijn eigen `SO_REUSEPORT`-listener, zonder centrale scheduling; elke sessie behoort tot slechts één core.

Een echt cluster wordt opgestart via `server::run_topology`: `anydb::run_topology` bouwt een `N + 1`-bindingstopologie (Infra-core + werkcores) op, waarbij elke werkcore zijn eigen listener bindt en de eerste werkcore tegelijkertijd het beheereinde draagt. De `--mock`-configuratie gebruikt nog steeds de single-threaded `serve`, zodat deterministische tests direct kunnen worden aangestuurd.

Wanneer meerdere engine-functies tegelijkertijd zijn ingeschakeld, bindt dezelfde werkcore naast de PostgreSQL-listener ook standaardpoorten voor de overige engines volgens de `EngineModuleSpi`-descriptor (MariaDB `3306`, Oracle `1521`, Valkey `6379`); alle protocollen delen dezelfde `hio`-eventloop. De protocolafhandeling van niet-PostgreSQL-engines wordt later aangesloten door hun eigen service-crate; de huidige assemblage is verantwoordelijk voor luisteren, aantal werkcores en nette afsluiting.

De `pg`-functie schakelt zowel de Wire-service als het beheereinde in; wanneer alleen `mariadb`, `oracle` of `valkey` is ingeschakeld, bindt `serve` uitsluitend de standaardpoort van de betreffende engine en is het beheereinde niet beschikbaar. Elke afzonderlijke functie kan onafhankelijk worden gecompileerd, zonder onnodige protocolstacks mee te trekken.

## Aangepaste plug-ins

`ServerApp` laadt standaard alle ingebouwde extensies die door de huidige functie zijn ingeschakeld, en kan daar aangepaste extensies aan toevoegen. Toestandloze plug-ins worden bij het opstarten automatisch geïnstalleerd via `with_auto_plugin`; `with_plugin` registreert alleen de extensie en wacht op `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Voorbeeld van een aangepaste extensie")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Plug-ins die binnen de core toestand vasthouden, zoals `Rc` of `Cell`, gebruiken `with_plugin_factory` of `with_auto_plugin_factory`; de factory-closure wordt over cores heen doorgegeven, de plug-ininstantie zelf hoeft niet `Send` te zijn en wordt door elke werkcore opnieuw opgebouwd:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Een volledig voorbeeld staat in `examples/custom_plugin.rs`.

Onnodige ingebouwde extensies kunnen in `Cargo.toml` worden weggehaald, terwijl de benodigde engine-functies behouden blijven:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Welke van `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` en `hstore` zijn ingeschakeld, worden uitsluitend ingebouwd; niet-ingeschakelde extensies en hun afhankelijkheden komen niet in de binary terecht.

## Bouwen en uitvoeren

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` gebruikt een deterministisch cluster binnen het proces, geschikt voor ontwikkeling en integratietests. Zonder deze parameter wordt `--pd-endpoint-li` gelezen, waarna PD de keyspace oplost, de stores ontdekt en een echte TiKV-client opzet.

Gebruik `SIGTERM` of `SIGINT` om het proces te stoppen: de service stopt met het accepteren van nieuwe verbindingen, en inactieve verbindingen worden na `FATAL 57P01` gesloten. Nog actieve sessies wachten maximaal `--shutdown-grace-ms`; na het verstrijken van deze tijd worden ze via een abort-token teruggedraaid en opgeruimd.

De `anydb_conn{state="active"|"idle"}`-waarden op `/metrics` zijn afkomstig uit de diverse `ServerStat`-objecten en geven het huidige aantal sessies en geparkeerde verbindingen weer, niet het aantal uitgevoerde instructies.

## Opdrachtregel

- `--config <PATH>`: leest het `.nt`-configuratiebestand.
- `--keyspace <NAME>`: de keyspace-naam voor API v2, standaard `anydb`.
- `--keyspace-id <24-BIT>`: een expliciete keyspace-identificator.
- `--auto-create-keyspace <true|false>`: creëert de keyspace via PD API v2 als deze ontbreekt, standaard ingeschakeld; een expliciete `false` overschrijft de standaardwaarde.
- `--worker-core-cnt <N>`: het aantal SQL-werkcores; daarnaast is er 1 Infra-core.
- `--pin-cpu-li <0,2,4>`: een expliciete lijst voor CPU-binding.
- `--default-tenant-timeout <MS>`: sjabloon voor de creatietijd van `CREATE TENANT`, standaard `0` voor onbeperkt.
- `--tls-mode <disabled|allow|require>`: de transportbeveiligingsmodus; een expliciete `disabled` wordt niet door een certificaatpaar omgezet naar `allow`.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: het certificaat en de privésleutel van de server.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: adres voor onversleuteld respectievelijk afzonderlijk TLS-luisteren; beide kunnen tegelijkertijd actief zijn.
- `--admin-listen <ADDR>`: adres voor het beheereinde, standaard `127.0.0.1:9187`.
- `--pg-port <PORT>`: de poort in de naam van het lokale socketbestand.
- `--uds-dir <DIR>`: map voor lokale sockets; als deze is ingesteld, wordt ook `.s.PGSQL.<port>` beluisterd.
- `--shutdown-grace-ms <MS>`: de afsluitingsgraciperiode, standaard `30000`.
- `--grpc-compression <none|gzip>` en `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC-compressie.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID-cache.
- `--pd-endpoint-li <A,B>`: door komma's gescheiden PD-adressen.
- `--mock`: gebruikt een deterministisch cluster binnen het proces.

De prioriteit is vast: opdrachtregel > `.nt`-bestand > ingebouwde standaardwaarde.

## Configuratiebestand

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` en `autoid.max_entry` zijn beide beschikbaar en equivalent.

`default_tenant_timeout` beïnvloedt alleen het sjabloon voor de aanmaakperiode wanneer `CREATE TENANT` niet expliciet een limiet opgeeft; het is geen harde limiet tijdens de uitvoering.

## Beheerinterface

- `GET /healthz`: gereedheidscheck, retourneert `ok`.
- `GET /livez`: levenscheck, retourneert `ok`.
- `GET /metrics`: Prometheus-tekst, inclusief het aantal verbindingen, TSO-vertraging, TiKV `slow_score`, CDC-vertraging, factureringsschrijvingen, paging-/bucket-terugval, vergrendelingsanalyse, Region-herpogingen en replicatievertraging. Het aantal verbindingen en het aantal verzoeken zijn gebaseerd op realtime-tellers van de werkcores en veranderen onmiddellijk na een query.

Elke beheerinterfaceverbinding wordt verwerkt in een aparte taak. Leesverzoeken hebben een time-out en het aantal gelijktijdige verzoeken is beperkt. Trage clients blokkeren `/metrics`, `/healthz` of `/livez` niet.

## Netwerk en kernel

De listener schakelt `SO_REUSEPORT` en `TCP_DEFER_ACCEPT` in en stelt voor verbindingen keep-alive en een best-effort `TCP_USER_TIMEOUT` in. Er wordt uitsluitend vertrouwd op de automatische afstelling van sysctl voor `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, zonder `SO_RCVBUF` te beperken, om te voorkomen dat de automatische afstelling van het ontvangstvenster wordt uitgeschakeld.
