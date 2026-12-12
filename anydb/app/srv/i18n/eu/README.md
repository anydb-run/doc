# anydbd

`anydbd` anydb-ren zerbitzari-demonioa da: PostgreSQL entzuleak `N` lan-nukleoetan lotzen ditu, eta Infra nukleo independente batek katalogu CDCa, GCa eta fakturazioa kudeatzen ditu; aldi berean, Prometheus kudeaketa-amaiera eskaintzen du.

Ordenagailu bakar batean edo ontzi batean anitz-arduradun PostgreSQL-kompatibleko zerbitzuak exekutatzea behar duten egoeretarako dago. Lan-nukleo bakoitzak bere `SO_REUSEPORT` entzulea lotzen du, erdiko programaziorik gabe; saio bakoitza nukleo bakar bati dagokio.

Benetako kluster bat abiaraztean, `server::run_topology` bidea erabiltzen da: `anydb::run_topology`-k `N + 1` lotura-topologia sortzen du (Infra nukleoa + lan-nukleoak), lan-nukleo bakoitzak bere entzulea lotuz; lehen lan-nukleoak kudeaketa-amaiera ere kudeatzen du. `--mock` konfigurazioak hala ere hilo bakarreko `serve` bidea jarraitzen du, proba deterministak zuzenean abiarazteko.

Hainbat motorren ezaugarri aktibatzean, lan-nukleo berak PostgreSQL entzulea lotzeaz gain, `EngineModuleSpi` deskriptorearen arabera gainerako motorrentzako portu lehenetsiak ere lotzen ditu (MariaDB `3306`, Oracle `1521`, Valkey `6379`); protokolo guztiek `hio` gertaera-biraketa bera partekatzen dute. PostgreSQL-ek kanpoko motorren protokoloak hurrengo zerbitzari-crate-ek kudeatuko dituzte; gaur egungo konfigurazioak entzunketa, lan-nukleo kopurua eta itxiera garbia kudeatzen ditu.

`pg` ezaugarriak Wire zerbitzua eta kudeaketa-amaiera aktibatzen ditu aldi berean; `mariadb`, `oracle` edo `valkey` bakarrik aktibatzen direnean, `serve`-k motor horren portu lehenetsia baino ez du lotzen, eta kudeaketa-amaera ez dago eskuragarri. Ezaugarri bakoitza bere kabuz konpilatu daiteke, lotura-stack ezberdinak erabat apartean utziz.

## Pluggin pertsonalizatuak

`ServerApp`-ek berez aktibatutako ezaugarri guztien barneko hedapenak kargatzen ditu, eta hedapen pertsonalizatuak gehitu ahal zaizkie. Egoerarik gabeko plugginak `with_auto_plugin`-ek automatikoki instalatzen ditu abiaraztean; `with_plugin`-ek, berriz, hedapena erregistratzen du soilik, `CREATE EXTENSION` aginduren zain:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Hedapen pertsonalizatuaren adibidea")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

`Rc`, `Cell` eta antzeko nukleo-barneko egoerak dituzten plugginek `with_plugin_factory` edo `with_auto_plugin_factory` erabiltzen dute; fabrika-ixapenak nukleo guztien artean transmititzen dira, eta plugginaren instantziek ez dute `Send` bete behar, lan-nukleo bakoitzak berreraikitzen baititu:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Adibide osoa `examples/custom_plugin.rs` fitxategian dago.

Behar ez diren barneko hedapenak `Cargo.toml`-n kendu daitezke, behar diren motorren ezaugarriak gordeaz:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` eta `hstore` artean aktibatzen direnak bakarrik sartzen dira binarian; aktibatutakoak ez diren hedapenak eta haien mendekotasunak ez dira binarian sartzen.

## Konpilazioa eta exekuzioa

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock`-ek prozesu barruko kluster determinista erabiltzen du, garapenerako eta integrazio-probetarako egokia. Parametro hori gabe, `--pd-endpoint-li` irakurtzen da; PD bidez keyspace-a analisatzen du, store-ak aurkitzen ditu eta benetako TiKV bezero bat sortzen du.

Prozesua gelditzeko, `SIGTERM` edo `SIGINT` erabili: zerbitzariak lotura berriak jasotzeari uzten dio, eta lotura hutsak `FATAL 57P01` mezuaren ondoren ixten dira; aktibo jarraitzen duten saioek gehienez `--shutdown-grace-ms` itxaromendia jasotzen dute; denbora amaituz gero, etena baliatuz atzera egiten dute eta baliabideak askatzen dituzte.

`/metrics`-eko `anydb_conn{state="active"|"idle"}` balioak `ServerStat` bakoitzetik hartzen dira, eta uneko saioen eta itxita dauden loturen kopurua adierazten dute; ez dute eskaerak exekutatze-kopurua islatzen.

## Komando-lerroa

- `--config <PATH>`: `.nt` konfigurazio-fitxategia irakurtzen du.
- `--keyspace <NAME>`: API v2 keyspace-aren izena; lehenetsiz, `anydb`.
- `--keyspace-id <24-BIT>`: keyspace-aren identifikatzaile esplizitua.
- `--auto-create-keyspace <true|false>`: keyspace-a falta bada, PD API v2 bidez sortzen da; lehenetsiz aktibatuta dago, baina `false` esplizituak balio lehenetsia gainidatzi dezake.
- `--worker-core-cnt <N>`: SQL lan-nukleo kopurua; gainera, Infra nukleo bat dago.
- `--pin-cpu-li <0,2,4>`: CPUren lotura-zerrenda esplizitua.
- `--default-tenant-timeout <MS>`: `CREATE TENANT` sortze-aldirako eredua; lehenetsiz, `0` balioak mugarik ez du esan nahi.
- `--tls-mode <disabled|allow|require>`: transferentziako segurtasun-modua; `disabled` esplizitua ez da ziurtagiri-pare batek `allow`-ra aldatzen.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: zerbitzariko ziurtagiria eta giltza pribatua.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: testu arrunteko eta TLS independentearen entzute-helbideak; biak aktibo daude aldi berean.
- `--admin-listen <ADDR>`: kudeaketa-amaieraren helbidea; lehenetsiz, `127.0.0.1:9187`.
- `--pg-port <PORT>`: tokiko socket-aren izeneko portua.
- `--uds-dir <DIR>`: tokiko socketen direktorioa; ezartzean, `.s.PGSQL.<port>` entzuten du gainera.
- `--shutdown-grace-ms <MS>`: itxierarako epe leuna; lehenetsiz, `30000`.
- `--grpc-compression <none|gzip>` eta `--grpc-gzip-level`, `--grpc-compress-min-byte` eta `--grpc-max-decode-byte`: TiKV-ren gRPC konpresioa.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32` eta `--autoid-ttl-ms`: AutoID cachea.
- `--pd-endpoint-li <A,B>`: koma bidez bereizitako PD helbideak.
- `--mock`: prozesu barruko kluster determinista erabiltzen du.

Lehentasuna finkatuta dago: komando-lerroa > `.nt` fitxategiak > integratutako balio lehenetsiak.

## Konfigurazio-fitxategia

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

`autoid.max_entries` eta `autoid.max_entry` biak erabil daitezke; baliokideak dira.

`default_tenant_timeout` parametroak `CREATE TENANT` aginduak muga espezifikorik ematen ez duenean sortutako tenporalaren ereduari baino ez dio eragiten; ez da exekuzio-denborako muga gogor bat.

## Kudeaketa-eremua

- `GET /healthz`: prestutasun-egiaztapena; `ok` itzultzen du.
- `GET /livez`: bizirik dagoen-egiaztapena; `ok` itzultzen du.
- `GET /metrics`: Prometheus formatuko testua; konexio-kopurua, TSO atzerapena, TiKV `slow_score` balioa, CDC atzerapena, fakturazioaren idazketa-akzioak, paging/bucket atzeraegiteak, giltza-desegikuntza, Region berrsaioak eta erreplikazio-atzerapena biltzen ditu. Konexio-kopurua eta eskaera-kontagailuak lan-nukleoetako errealitateko kontagailuetatik datoz, eta kontsultaren ondoren berehala aldatzen dira.

Kudeaketa-eremuko konexio bakoitza bere ataza independente batean prozesatzen da; irakurketa-eskaeren buruek denbora-muga dute, eta aldi bereko konexioen kopuruak goi-muga bat du. Bezero motelak ez ditu `/metrics`, `/healthz` edo `/livez` bideak blokeatzen.

## Sarea eta nukleoa

Entzuleak `SO_REUSEPORT` eta `TCP_DEFER_ACCEPT` aukerak aktibatzen ditu, eta konexioei keep-alive eta, ahal den neurrian, `TCP_USER_TIMEOUT` ezartzen dizkie. `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl parametroen doikuntza automatikoan baino ez da oinarritzen; `SO_RCVBUF` ez du mugatzen, eta jasotze-leihoaren doikuntza automatikoa desaktibatzea saihesten du.
