# anydbd

`anydbd` ir anydb pakalpojuma dāmons: tas piesaista PostgreSQL klausītājus `N` darba kodoliem, bet neatkarīgs Infra kodols nodrošina kataloga CDC, GC un rēķināmību, vienlaikus piedāvājot arī Prometheus pārvaldības galu.

Tas ir paredzēts scenārijiem, kuros vienā mašīnā vai konteinerā jāpalaista vairāku nomākļu PostgreSQL saderīgs pakalpojums. Katrs darba kodols piesaista savu `SO_REUSEPORT` klausītāju; centrālā koordinēšana nav; katra sesija pieder tikai vienam kodolam.

Reāla klastera palaišanā tiek izmantots `server::run_topology`: `anydb::run_topology` izveido `N + 1` piesaistes topoloģiju (Infra kodols + darba kodoli), kur katrs darba kodols piesaista savu klausītāju, un pirmais darba kodols vienlaikus nodrošina arī pārvaldības galu. `--mock` konfigurācija joprojām izmanto viena pavediena `serve`, lai deterministiskus testus varētu tieši vadīt.

Vienlaikus aktivizējot vairāku dzinēju funkcijas, tas pats darba kodols papildus PostgreSQL klausītāja piesaistei saskaņā ar `EngineModuleSpi` deskriptoru piesaista arī noklusējuma ostas pārējiem dzinējiem (MariaDB `3306`, Oracle `1521`, Valkey `6379`), un visiem protokoliem tiek izmantots viens un tas pats `hio` notikumu cīkla. Ne-PostgreSQL dzinēju protokolu apstrādi vēlāk nodrošinās attiecīgie pakalpojumu crate moduļi; pašreizējā konfigurācija atbild par klausīšanos, darba kodolu skaitu un gludo izslēgšanu.

Funkcija `pg` vienlaikus aktivizē Wire pakalpojumu un pārvaldības galu; aktivizējot tikai `mariadb`, `oracle` vai `valkey`, `serve` piesaista tikai attiecīgā dzinēja noklusējuma ostu, un pārvaldības gals nav pieejams. Katru atsevišķo funkciju var kompilēt neatkarīgi, neiekļaujot nesaistītas protokolu kaudzes.

## Pielāgoti spraudņi

`ServerApp` pēc noklusējuma ielādē visus pašreizējām funkcijām aktivizētos iekšējos paplašinājumus un ļauj tiem pievienot arī pielāgotus paplašinājumus. Bezstāvokļa spraudņus palaišanas laikā automātiski instalē `with_auto_plugin`, savukārt `with_plugin` tikai reģistrē paplašinājumu un gaida `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Pielāgota paplašinājuma piemērs")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Spraudņi, kas glabā kodola iekšējo stāvokli, izmantojot `Rc`, `Cell` u.c., izmanto `with_plugin_factory` vai `with_auto_plugin_factory`; ražošanas slēgums tiek pārraidīts starp kodoliem, un pašam spraudņa eksemplāram nav nepieciešams īstenot `Send`, jo katrs darba kodols to izveido no jauna:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Pilnīgs piemērs atrodams failā `examples/custom_plugin.rs`.

Nevajadzīgos iekšējos paplašinājumus var izņemt no `Cargo.toml`, vienlaikus saglabājot nepieciešamās dzinēju funkcijas:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Tiek iekļauti tikai tie no `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` un `hstore`, kas ir aktivizēti; neaktivizētie paplašinājumi un to atkarības netiek iekļautas binārajā failā.

## Kompilēšana un palaišana

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` izmanto procesa iekšējo deterministisko klasteri, kas piemērots izstrādei un integrācijas testiem. Ja šis parametrs nav norādīts, tiek nolasīts `--pd-endpoint-li`, un, izmantojot PD, tiek noteikts keyspace, atrasti store mezgli un izveidots reāls TiKV klients.

Procesu var izslēgt, nosūtot `SIGTERM` vai `SIGINT`: pakalpojums pārtrauc pieņemt jaunus savienojumus, neaktīvi savienojumi pēc `FATAL 57P01` kļūdas tiek aizvērti; joprojām aktīvās sesijas tiek gaidītas ne ilgāk par `--shutdown-grace-ms`, pēc laika izskaitā tās tiek atsauktas ar pārtraukšanas žetonu un atbrīvotas.

`/metrics` rādītājs `anydb_conn{state="active"|"idle"}` tiek ņemts no katras `ServerStat` un atspoguļo pašreizējo sesiju un apturēto savienojumu skaitu, nevis izpildīto teikumu skaitu.

## Komandrinda

- `--config <PATH>`: nolasīšana no `.nt` konfigurācijas faila.
- `--keyspace <NAME>`: API v2 keyspace nosaukums; pēc noklusējums ir `anydb`.
- `--keyspace-id <24-BIT>`: skaidri norādīts keyspace identifikators.
- `--auto-create-keyspace <true|false>`: ja keyspace nav, tas tiek izveidots, izmantojot PD API v2; pēc noklusējums ir ieslēgts; skaidri norādīta vērtība `false` pārraksta noklusējuma vērtību.
- `--worker-core-cnt <N>`: SQL darba kodolu skaits; papildus tiek izmantots 1 Infra kodols.
- `--pin-cpu-li <0,2,4>`: skaidri norādīts CPU piesaistes saraksts.
- `--default-tenant-timeout <MS>`: `CREATE TENANT` izveides perioda veidne; pēc noklusējums `0` nozīmē, ka ierobežojums nav.
- `--tls-mode <disabled|allow|require>`: pārraides drošības režīms; skaidri norādīta vērtība `disabled` netiks pārveidota par `allow` ar sertifikātu pāri.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: servera sertifikāts un privātā atslēga.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: nešifrēta un atsevišķa TLS klausīšanās adrese; abas ir spēkā vienlaikus.
- `--admin-listen <ADDR>`: pārvaldības gala adrese; pēc noklusējums ir `127.0.0.1:9187`.
- `--pg-port <PORT>`: ports lokālā socket faila nosaukumā.
- `--uds-dir <DIR>`: lokālā socket direktorija; ja tā ir norādīta, tiek klausīts arī `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: gludās izslēgšanas lauks; pēc noklusējums ir `30000`.
- `--grpc-compression <none|gzip>` un `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC saspiešana.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID kešatmiņa.
- `--pd-endpoint-li <A,B>`: ar komatiem atdalītas PD adreses.
- `--mock`: izmanto procesa iekšējo deterministisko klasteri.

Prioritāte ir fiksēta: komandrinda > `.nt` fails > iebūvētais noklusējums.

## Konfigurācijas fails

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

Gan `autoid.max_entries`, gan `autoid.max_entry` ir lietojami, abi ir ekvivalenti.

`default_tenant_timeout` ietekmē tikai izveides perioda veidni, kad `CREATE TENANT` nesatur skaidri norādītu limitu, un nav darbības laika stingrs augšējais slieksnis.

## Administrēšanas saskarne

- `GET /healthz`: gatavības pārbaude, atgriež `ok`.
- `GET /livez`: dzīvotspējas pārbaude, atgriež `ok`.
- `GET /metrics`: Prometheus teksts, kas ietver savienojumu skaitu, TSO aizturi, TiKV `slow_score`, CDC aizturi, maksājumu reģistra izrakstīšanu, paging/bucket atkāpšanos, slēdzu izšķiršanu, Region atkārtotos mēģinājumus un replikācijas aizturi. Savienojumu un pieprasījumu skaits nāk no darba kodu reāllaika skaitītājiem un mainās tūlīt pēc vaicājuma izpildes.

Katrs administrēšanas saskarnes savienojums tiek apstrādāts atsevišķā uzdevumā; lasot pieprasījuma galvenes, ir laika pārsniegums, vienlaicīgo savienojumu skaitam ir augšējais slieksnis, un lēni klienti nebloķē `/metrics`, `/healthz` vai `/livez`.

## Tīkls un kodols

Uzklausītājs aktivizē `SO_REUSEPORT` un `TCP_DEFER_ACCEPT`, kā arī savienojumiem iestata keep-alive un pēc iespējas izmanto `TCP_USER_TIMEOUT`. Tiek paļauts tikai uz `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl automātisko pielāgošanu; `SO_RCVBUF` netiek ierobežots, lai izvairītos no saņēmēja loga automātiskās pielāgošanas atspējošanas.
