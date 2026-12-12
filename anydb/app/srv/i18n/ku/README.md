# anydbd

`anydbd` parzûvaneke xizmeta anydb ye: li ser `N` navikên kareyî guhêrkerê PostgreSQLê girêdide; navikeke serbixwe ya Infra barê catalog CDC, GC û hesabê berpirsiyar e, û di heman demê de rûmeta rêveberiya Prometheusê peyda dike.

Ew ji bo rewşên ku xizmeta lihevhatî ya pir-xwedîderve ya PostgreSQLê di makîneyeke tenê an konteynerê de dixwazin xebitandinê hatiye sêwirandin. Her navika kareyî guhêrkerê xwe yê `SO_REUSEPORT` girêdide, bêyî rêkxistineke navendî; her rûniştin tenê bi yek navikê ve girêdayî ye.

Destpêkirina komeke rastîn bi rêya `server::run_topology` diçe: `anydb::run_topology` topolojiya girêdanê ya `N + 1` ava dike (navika Infra + navikên kareyî), her navika kareyî guhêrkerê xwe girêdide, û navika kareyî ya yekem di heman demê de rûmeta rêveberiyê jî hilgir e. Rêxistina `--mock` hîn jî `serve`-ya yek-têlî bi kar tîne, ji bo ku ceribandinên diyarker rasterast werin xebitandin.

Dema ku çend taybetmendiyên motoran bi hev re tên çalak kirin, heman navika kareyî, ji bilî girêdana guhêrkerê PostgreSQLê, li gorî nîşandera `EngineModuleSpi` portên standard ên motorên mayî jî girêdide (MariaDB `3306`, Oracle `1521`, Valkey `6379`); hemû protokol di heman çerxa bûyeran a `hio` de parve dikin. Dermankirina protokolên motorên ne-PostgreSQLê paşê ji aliyê crate-ên xizmetê yên têkildar ve tê pêkanîn; sazkirina niha ji bo guhêrkirinê, hejmara navikên kareyî û rawestandina bi rêkûpêk berpirsiyar e.

Taybetmendiya `pg` di heman demê de xizmeta Wire û rûmeta rêveberiyê çalak dike; tenê dema ku `mariadb`, `oracle` an `valkey` bê çalak kirin, `serve` tenê porta standard a motora têkildar girêdide û rûmeta rêveberiyê neberdest e. Her taybetmendiya yekane bi serbixwe dikare were derbaskirin, bêyî ku komên protokolên ne-têkildar bikişîne.

## Plagînên xwerû

`ServerApp` bi awayê standard hemû berfirehkirinên hundirîn ên ji bo taybetmendiyên çalak kirî bar dike û dikare berfirehkirinên xwerû li ser wan zêde bike. Plagînên bê-dewlemendî bi `with_auto_plugin` di dema destpêkirinê de bixweber tên sazkirin; `with_plugin` tenê berfirehkirinê qeyd dike û li benda `CREATE EXTENSION` dimîne:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Mînaka berfirehkirina xwerû")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Plagînên ku rewşên hundirê navikê wekî `Rc` an `Cell` dihewînin, `with_plugin_factory` an `with_auto_plugin_factory` bi kar tînin; closure-a kargehê di navbera navikan de tê veguhastin, mînakê xwe-plagînê ne hewce ye `Send` pêk bîne, û ji aliyê her navika kareyî ve ji nû ve tê avakirin:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Mînaka temam li `examples/custom_plugin.rs` heye.

Berfirehkirinên hundirîn ên ne-pêwîst dikarin di `Cargo.toml` de bên kêm kirin, di heman demê de taybetmendiyên motorê yên pêwîst tên parastin:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Tenê yên ku ji `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` tên çalak kirin tên derbaskirin; berfirehkirinên neçalak û girêdayiyên wan nekevin binêrî.

## Avakirin û xebitandin

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` komeke diyarker a hundirê pêvajoyê bi kar tîne, ji bo pêşxistin û ceribandinên entegrasyonê guncaw e. Dema ku ev parametre neyê dayîn, `--pd-endpoint-li` tê xwendin; bi PD ve keyspace tê analîzkirin, store tê dîtin û xerîdarê rastîn ê TiKV tê avakirin.

Ji bo rawestandina pêvajoyê `SIGTERM` an `SIGINT` bi kar bînin: xizmet êdî girêdanên nû qebûl nake, girêdanên vala piştî wergirtina `FATAL 57P01` tên girtin; rûniştinên ku hîn jî çalak in herî zêde heta `--shutdown-grace-ms` tên çewrkirin, û piştî dema dawî bi tomarkirina rawestandinê tên vegerandin û paqijkirin.

Di `/metrics` de, `anydb_conn{state="active"|"idle"}` ji her `ServerStat` tê wergirtin û hejmara rûniştinên niha û girêdanên rawestiyayî nîşan dide, ne hejmara pêkanînên daxwazan.

## Rêza fermanan

- `--config <PATH>`: pelê konfigurasyonê yê `.nt` dixwîne.
- `--keyspace <NAME>`: navê keyspace yê API v2, bi awayê standard `anydb`.
- `--keyspace-id <24-BIT>`: nîşankera keyspace ya eşkere.
- `--auto-create-keyspace <true|false>`: dema keyspace tune be, bi API v2 ya PD tê afirandin; bi awayê standard çalak e, `false` ya eşkere nirxa standard guher dike.
- `--worker-core-cnt <N>`: hejmara navikên kareyî yên SQLê; herwiha 1 navika Infra heye.
- `--pin-cpu-li <0,2,4>`: lîsteya eşkere ya girêdana CPUyê.
- `--default-tenant-timeout <MS>`: şablona dema afirandina `CREATE TENANT`, bi awayê standard `0` ku tê wateya bê-sînor.
- `--tls-mode <disabled|allow|require>`: moda ewlehiya veguhastinê; `disabled` ya eşkere bi cotê sertîfîkayan nayê guhertin bo `allow`.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: sertîfîka û mifteya taybet a aliyê xizmetê.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: navnîşanên guhêrkerê plain-text û TLS-ê yên serbixwe; her du jî di heman demê de bandor dikin.
- `--admin-listen <ADDR>`: navnîşana rûmeta rêveberiyê, bi awayê standard `127.0.0.1:9187`.
- `--pg-port <PORT>`: porta di navê pelê soketa herêmî de.
- `--uds-dir <DIR>`: peldanka soketên herêmî; piştî sazkirinê, wekî zêde guhêr li `.s.PGSQL.<port>` tê kirin.
- `--shutdown-grace-ms <MS>`: dema toleransê ya rawestandinê, bi awayê standard `30000`.
- `--grpc-compression <none|gzip>` û `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: kompresyona gRPC ya TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: depoya AutoID.
- `--pd-endpoint-li <A,B>`: navnîşanên PD yên bi komayî veqetandî.
- `--mock`: komeke diyarker a hundirê pêvajoyê bi kar tîne.

Pêşengî sabît e: xeta fermanan > pelên `.nt` > mîhengên standard ên hundirîn.

## Pelê mîhengê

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

Her du `autoid.max_entries` û `autoid.max_entry` tên bikaranîn û bi hev re wekhev in.

`default_tenant_timeout` tenê bandorê li şablona dema afirandinê dike dema ku di `CREATE TENANT` de sînor bi awayekî eşkere nehatibe dayîn; ew ne sînoreke hişk a dema xebitandinê ye.

## Beşa rêveberiyê

- `GET /healthz`: Kontrola amadebûnê, `ok` vedigere.
- `GET /livez`: Kontrola saxbûnê, `ok` vedigere.
- `GET /metrics`: Nivîsa Prometheus, dihewîne hejmara girêdanan, derengiya TSO, `slow_score` ya TiKV, derengiya CDC, nivîsandina hesabkirinê, vegerandina paging/bucket, analîza qeflan, dubarekirina Region û derengiya kopîkirinê. Hejmara girêdanan û hejmartina daxwazan ji hejmêrerên dem-rast ên navika kar tê û piştî pirsînê yekser diguhere.

Her girêdana beşa rêveberiyê di peywirek serbixwe de tê pêvajoykirin; xwendina sernavên daxwazê xwedî dema bendê ye û hejmara pêvajoyên hevdem sînordar e; xerîdarên hêdî `/metrics`, `/healthz` an `livez`/ asteng nakin.

## Tor û navik

Bihîzer `SO_REUSEPORT` û `TCP_DEFER_ACCEPT` çalak dike û ji bo girêdanan keep-alive û `TCP_USER_TIMEOUT`-a bi hewla herî baş saz dike. Tenê xweberahiya sysctl a ku bi `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` ve girêdayî ye tê bikaranîn; `SO_RCVBUF` nayê sînordarkirin da ku xweberahiya pencereya wergirtinê neyê girtin.
