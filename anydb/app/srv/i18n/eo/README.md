# anydbd

`anydbd` estas la serva demono de anydb: ĝi ligas PostgreSQL-aŭskultilojn al `N` laboraj kernoj, kaj sendependa Infra-kerno portas catalog CDC, GC kaj fakturadon, samtempe provante la administran interfacon de Prometheus.

Ĝi celas scenarojn, en kiuj necesas ruli plurlokantajn PostgreSQL-kongruajn servojn sur unu maŝino aŭ en ujo. Ĉiu labora kerno ligas sian propran `SO_REUSEPORT`-aŭskultilon, sen centra ordigilo; ĉiu sesio apartenas al nur unu kerno.

Ekfunkciigo en vera klastero sekvas `server::run_topology`: `anydb::run_topology` starigas topologion de `N + 1` ligiloj (Infra-kerno + laboraj kernoj), kie ĉiu labora kerno ligas sian propran aŭskultilon kaj la unua labora kerno ankaŭ portas la administran interfacon. La `--mock`-agordo daŭre uzas unufladan `serve`, por ke determinaj testoj povu rekte funkcii ĝin.

Kiam pluraj motoraj funkcioj estas samtempe aktivigitaj, krom la PostgreSQL-aŭskultilo la sama labora kerno ankaŭ ligas defaŭltajn havenojn por la ceteraj motoroj laŭ la `EngineModuleSpi`-priskribo (MariaDB `3306`, Oracle `1521`, Valkey `6379`); ĉiuj protokoloj dividas la saman `hio`-eventociklon. Protokollaborado por nem-PostgreSQL-aj motoroj estos poste konektita de iliaj propraj servaj crate-oj; la nuna aranĝo respondecas pri aŭskultado, la nombro de laboraj kernoj kaj glata malŝalto.

La funkcio `pg` samtempe aktivigas la Wire-servon kaj la administran interfacon; kiam nur `mariadb`, `oracle` aŭ `valkey` estas aktivigitaj, `serve` ligas nur la defaŭltan havenon de la koncerna motoro kaj la administra interfaço ne disponeblas. Ĉiu sola funkcio povas esti sendepende kompilata, sen tirado de nekoncernaj protokolfararoj.

## Propra kromprogramo

`ServerApp` defaŭlte ŝargas ĉiujn enkonstruitajn kromprogramojn aktivigitajn de la nuna funkcio kaj povas aldoni al ili proprajn kromprogramojn. Senstatan kromprogramon `with_auto_plugin` aŭtomate instalas dum ekfunkciigo, dum `with_plugin` nur registras la kromprogramon kaj atendas `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Ekzemplo de propra kromprogramo")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Por kromprogramoj tenantaj kerninternan staton kiel `Rc` aŭ `Cell`, uzu `with_plugin_factory` aŭ `with_auto_plugin_factory`; la fabrika fermitaĵo estas transdonata inter kernoj, kaj la kromprograma ekzemplero mem ne postulas `Send` — ĝi estas rekonstruita de ĉiu labora kerno:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Plenan ekzemplon vidu en `examples/custom_plugin.rs`.

Nebezonaĵojn de la enkonstruitaj kromprogramoj oni povas forigi en `Cargo.toml`, samtempe konservante la bezonatajn motorajn funkciojn:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Kiel ajn el `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` vi aktivigas, nur tiujn oni kompilas; neaktivigitaj kromprogramoj kaj iliaj dependaĵoj ne eniras la binaraĵon.

## Konstruado kaj funkciigo

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` uzas determinan klasteron interne de la procezo, kio taŭgas por evoluo kaj integraj testoj. Sen ĉi tiu parametro, ĝi legas `--pd-endpoint-li`, per PD analizas la keyspace'n, malkovras la store-ojn kaj starigas veran TiKV-klienton.

Por haltigi la procezon, uzu `SIGTERM` aŭ `SIGINT`: la servo ĉesas akcepti novajn konektojn; senaktivaj konektoj estas fermitaj post ricevo de `FATAL 57P01`; ankoraŭ aktivaj sesioj atendas maksimume `--shutdown-grace-ms`, kaj post la tempolimo ili estas nuligitaj kaj liberigitaj per nuliga markilo.

En `/metrics`, `anydb_conn{state="active"|"idle"}` estas prenitaj el ĉiu `ServerStat`, montrante la nunajn nombrojn de sesioj kaj parkigitaj konektoj, ne la nombron de plenumitaj instrukcioj.

## Komandlinio

- `--config <PATH>`: legas la agorddosieron `.nt`.
- `--keyspace <NAME>`: nomo de la keyspace por API v2, defaŭlte `anydb`.
- `--keyspace-id <24-BIT>`: eksplicita identigilo de la keyspace.
- `--auto-create-keyspace <true|false>`: kiam la keyspace mankas, ĝi estas kreita per PD API v2; tio estas aktiva defaŭlte, kaj eksplicita `false` superregas la defaŭltan valoron.
- `--worker-core-cnt <N>`: nombro de SQL-laboraj kernoj; krome estas 1 Infra-kerno.
- `--pin-cpu-li <0,2,4>`: eksplicita listo de CPU-ligoj.
- `--default-tenant-timeout <MS>`: ŝablona tempolimo por `CREATE TENANT`; defaŭlte `0` signifas sen limo.
- `--tls-mode <disabled|allow|require>`: transporta sekureca reĝimo; eksplicita `disabled` ne estos ŝanĝita al `allow` de atestilparoj.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: serveraj atestilo kaj privata ŝlosilo.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: adresoj por neĉifrita kaj aparta TLS-aŭskultado; ambaŭ povas esti aktivigitaj samtempe.
- `--admin-listen <ADDR>`: adreso de la administra interfaço, defaŭlte `127.0.0.1:9187`.
- `--pg-port <PORT>`: haveno en la nomo de la loka soketa dosiero.
- `--uds-dir <DIR>`: katalogo por lokaj soketoj; post ĝia agordo, ankaŭ `.s.PGSQL.<port>` estas aŭskultata.
- `--shutdown-grace-ms <MS>`: glata malŝalta gracio-periodo, defaŭlte `30000`.
- `--grpc-compression <none|gzip>` kaj `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: gRPC-kunpremado por TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID-bufero.
- `--pd-endpoint-li <A,B>`: per komoj apartigitaj adresoj de PD.
- `--mock`: uzas determinan klasteron interne de la procezo.

Prioritato estas fiksita je: komandlinio > `.nt`-dosiero > enkonstruita defaŭlto.

## Agorddosiero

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

Kaj `autoid.max_entries` kaj `autoid.max_entry` estas uzeblaj; ambaŭ estas ekvivalentaj.

`default_tenant_timeout` influas nur la kreadan ŝablonon, kiam `CREATE TENANT` ne eksplicite donas limon; ĝi ne estas rigida funkciiga supralimo.

## Administrado

- `GET /healthz`: preteco-kontrolo, respondas per `ok`.
- `GET /livez`: vivokontrolo, respondas per `ok`.
- `GET /metrics`: Prometheus-teksto, kiu enhavas konektnombron, TSO-malfruiĝon, TiKV `slow_score`, CDC-malfruiĝon, fakturad-fluŝadon, paging/bucket-retrirojn, ŝlosil-rezolvojn, Region-reprovadon kaj replikomalfruiĝon. La konektnombro kaj la petokvanto venas de realtempaj nombriloj de laboraj kernoj kaj ŝanĝiĝas tuj post demandado.

Ĉiu konekto al la administra flanko estas traktata en aparta tasko. La legado de la petkapo havas tempolimon, la samtempa nombro havas supran limon; malrapidaj klientoj ne blokas `/metrics`, `/healthz` aŭ `/livez`.

## Reto kaj kerno

La aŭskultilo aktivigas `SO_REUSEPORT` kaj `TCP_DEFER_ACCEPT`, kaj agordas keep-alive kaj la plej bonfartan `TCP_USER_TIMEOUT` por konektoj. Ĝi dependas nur de la aŭtomata agordo de sysctl por `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, sen klampi `SO_RCVBUF`, por ne malŝalti la aŭtomatan agordon de la ricevfenestro.
