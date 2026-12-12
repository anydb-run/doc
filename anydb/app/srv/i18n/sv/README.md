# anydbd

`anydbd` är anydbs tjänstedemon: den binder PostgreSQL-lyssnare till `N` arbetskärnor, där en separat Infra-kärna hanterar catalog CDC, GC och fakturering, samt tillhandahåller Prometheus-administrationssnittet.

Den är avsedd för scenarier där man behöver köra en multitjänst PostgreSQL-kompatibel tjänst på en enskild maskin eller i containrar. Varje arbetskärna binder sin egen `SO_REUSEPORT`-lyssnare utan central schemaläggning; varje session tillhör endast en kärna.

En verklig klusterstart kör `server::run_topology`: `anydb::run_topology` skapar en `N + 1`-bindningstopologi (Infra-kärna + arbetskärnor), där varje arbetskärna binder sin egen lyssnare och den första arbetskärnan även hanterar administrationssnittet. Konfigurationen `--mock` kör fortfarande en enkeltrådad `serve` för direkt styrning i deterministiska tester.

När flera motormekanismer aktiveras samtidigt binder samma arbetskärna, utöver PostgreSQL-lyssnaren, även standardportar för övriga motorer enligt `EngineModuleSpi`-beskrivaren (MariaDB `3306`, Oracle `1521`, Valkey `6379`); alla protokoll delar samma `hio`-händelseloop. Protokollhanteringen för icke-PostgreSQL-motorer ansluts senare av respektive tjänstekrate; den nuvarande konfigurationen ansvarar för lyssning, antal arbetskärnor och elegant avstängning.

Mekanismen `pg` aktiverar både Wire-tjänsten och administrationssnittet; när endast `mariadb`, `oracle` eller `valkey` är aktiverat binder `serve` endast motsvarande motors standardport och administrationssnittet är inte tillgängligt. Varje enskild mekanism kan kompileras oberoende utan att dra in irrelevanta protokollstackar.

## Anpassade insticksprogram

`ServerApp` laddar som standard alla inbyggda utökningar som är aktiverade för den aktuella mekanismen, och man kan lägga till anpassade utökningar ovanpå dessa. Tillståndslösa insticksprogram installeras automatiskt vid start med `with_auto_plugin`, medan `with_plugin` endast registrerar utökningen och väntar på `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Exempel på anpassad utökning")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Insticksprogram som håller tillstånd inuti kärnan, såsom `Rc` eller `Cell`, använder `with_plugin_factory` eller `with_auto_plugin_factory`. Fabrikskapseln överförs mellan kärnor, och själva insticksprograminstansen kräver inte `Send` eftersom den återskapas av varje arbetskärna:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Ett komplett exempel finns i `examples/custom_plugin.rs`.

Oönskade inbyggda utökningar kan tas bort i `Cargo.toml` samtidigt som de nödvändiga motormekanismerna behålls:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Endast de av `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` och `hstore` som är aktiverade inkluderas; icke-aktiverade utökningar och deras beroenden tas inte med i binärfilen.

## Byggning och körning

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` använder ett deterministiskt kluster inuti processen, lämpligt för utveckling och integrationstester. Utan parametern läses `--pd-endpoint-li`, där PD används för att analysera keyspace, upptäcka stores och skapa en verklig TiKV-klient.

Använd `SIGTERM` eller `SIGINT` för att stoppa processen: tjänsten slutar ta emot nya anslutningar, och inaktiva anslutningar stängs efter att ha fått `FATAL 57P01`; aktiva sessioner väntar i högst `--shutdown-grace-ms` och återställs sedan via en avbrotts-token för resursåtervinning.

`/metrics`-värdet `anydb_conn{state="active"|"idle"}` hämtas från varje `ServerStat` och återspeglar antalet aktuella sessioner och väntande anslutningar, inte antalet exekverade instruktioner.

## Kommandorad

- `--config <PATH>`: Läser konfigurationsfilen `.nt`.
- `--keyspace <NAME>`: Namn på keyspace för API v2, standard `anydb`.
- `--keyspace-id <24-BIT>`: Explicit keyspace-identifierare.
- `--auto-create-keyspace <true|false>`: Skapar keyspace via PD API v2 om det saknas, som standard aktiverat; explicit `false` skriver över standardvärdet.
- `--worker-core-cnt <N>`: Antal SQL-arbetskärnor; dessutom 1 Infra-kärna.
- `--pin-cpu-li <0,2,4>`: Explicit lista över CPU-bindningar.
- `--default-tenant-timeout <MS>`: Tidsgräns för `CREATE TENANT`-skapande, standard `0` innebär ingen gräns.
- `--tls-mode <disabled|allow|require>`: Säkerhetsläge för överföring; explicit `disabled` skrivs inte om till `allow` av certifikatpar.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: Serverns certifikat och privata nyckel.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: Adresser för okrypterad respektive separat TLS-lyssning; båda aktiveras samtidigt.
- `--admin-listen <ADDR>`: Adress för administrationssnittet, standard `127.0.0.1:9187`.
- `--pg-port <PORT>`: Port i namnet på den lokala socketfilen.
- `--uds-dir <DIR>`: Katalog för lokala sockets; om den anges lyssnas även `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: Tidsperiod för elegant avstängning, standard `30000`.
- `--grpc-compression <none|gzip>` samt `--grpc-gzip-level`, `--grpc-compress-min-byte` och `--grpc-max-decode-byte`: TiKV gRPC-komprimering.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32` och `--autoid-ttl-ms`: AutoID-cache.
- `--pd-endpoint-li <A,B>`: Komma-separerade PD-adresser.
- `--mock`: Använder ett deterministiskt kluster inuti processen.

Prioriteten är fastställd: kommandorad > `.nt`-fil > inbyggd standard.

## Konfigurationsfil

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

`autoid.max_entries` och `autoid.max_entry` kan båda användas; de är ekvivalenta.

`default_tenant_timeout` påverkar endast mallen för skapandeperioden när `CREATE TENANT` inte uttryckligen anger en tidsgräns; det är inte en hård övre gräns under körning.

## Administrationsgränssnitt

- `GET /healthz`: beredskapskontroll som returnerar `ok`.
- `GET /livez`: livskontroll som returnerar `ok`.
- `GET /metrics`: Prometheus-text som inkluderar antal anslutningar, TSO-fördröjning, TiKV `slow_score`, CDC-fördröjning, debiteringsuppdateringar, tillbakagång för paging/bucket, låsupplösning, Region-omförsök samt replikeringsfördröjning. Antalet anslutningar och anropsräkningar hämtas från realtidsräknare i arbetskärnorna och ändras omedelbart efter en fråga.

Varje anslutning till administrationsgränssnittet hanteras i en separat uppgift. Läsning av anfrågehuvuden har en tidsgräns, antalet samtidiga anslutningar är begränsat, och långsamma klienter blockerar inte `/metrics`, `/healthz` eller `/livez`.

## Nätverk och kärna

Lyssnaren aktiverar `SO_REUSEPORT` och `TCP_DEFER_ACCEPT` samt ställer in keep-alive och en best-effort-`TCP_USER_TIMEOUT` för anslutningarna. Den förlitar sig enbart på sysctl-automatisk optimering av `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` utan att begränsa `SO_RCVBUF`, för att undvika att stänga av automatisk optimering av mottagningsfönstret.
