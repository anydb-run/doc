# anydbd

`anydbd` er þjónustudæmonn anydb: tengir PostgreSQL hlustara á `N` vinnukjarna, með óháðum Infra kjarna sem ber katalog CDC, GC og reikninga, og veitir samtímis Prometheus stjórnunarenda.

Það er ætlað til að keyra fjölhjúkura PostgreSQL samhæfða þjónustu á einni vélinni eða í gati. Hver vinnukjarni tengir sínum eigin `SO_REUSEPORT` hlustara, engin miðju skipun; hver sessur tilheyrir einum kjarna.

Raunveruleg klústar keyra gegnum `server::run_topology`: `anydb::run_topology` byggir `N + 1` tengingamynd (Infra kjarni + vinnukjarnar), hvor vinnukjarni tengir sinn hlustara, fyrsti vinnukjarni ber samtímis stjórnunarenda. `--mock` stilling notar einþraðað `serve`, til ákveðinna prófa beinbeint.

Þegar fleirir eyðnueiginleikar eru virkjaðir samtímis, sá sami vinnukjarni tengir utan PostgreSQL hlustara, og tengir sjálfgefnar gólfur fyrir aðra eyðnur samkvæmt `EngineModuleSpi` lýsingu (MariaDB `3306`, Oracle `1521`, Valkey `6379`), allir protokoll deila sömu `hio` atburðahjóli. Protokollvinnsla fyrir fleirar en PostgreSQL eyðnur keyrir í sínum þjónustupakka síðar, núverandi uppbygging ber á hlustun, fjölda vinnukjarna og snilldar lokun.

`pg` eiginleiki virkjar samtímis Wire þjónustu og stjórnunarenda; ef aðeins `mariadb`, `oracle` eða `valkey` er virkjað, `serve` tengir aðeins sjálfgefna gölfu við áfanga eyðni, stjórnunarenda er ekki aðgengilegur. Hver ein eiginleiki getur kompiert sjálfstætt, án þess að draga óþarfa protokollstökla.

## Eiginlegrar viðbætur

`ServerApp` setur sjálfgefinn allir innbyggðar útstækkanir sem virkjuðar eru í núverandi eiginleikum, og getur bætt við eigin útvíkjanir á ofan við. Staðlausrar viðbætur eru sjálfkrafa innsettir af `with_auto_plugin` við ræsingu, `with_plugin` skráir aðeins útstækkun og bíður eftir `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Dæmi um eiginlega útstækkun")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Viðbætur sem halda `Rc`, `Cell` eða öðrum innan kjarna ástandi nota `with_plugin_factory` eða `with_auto_plugin_factory`, verksmiðju loka farast á milli kjarna, viðbót dæmi sjálft krefst ekki `Send`, hver vinnukjarni endurgjörir:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Fullt dæmi séð í `examples/custom_plugin.rs`.

Óþarfar innbyggðar útstækkanir geta verið skorpað í `Cargo.toml`, samtímis varðveita nauðsynlegar eyðnuaðgerðir:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Hvilkar af `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` sem eru virkjaðar, aðeins þær eru kompiertaðar; óvirkjaðar útstækkanir og heimilisþær fara ekki inn í tvíundakerfið.

## Samsetning og keyra

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` notar innvínings ákveðnar klústar, hentugt fyrir þróun og samstæðupróf. Án þess stillingar lesur `--pd-endpoint-li`, leitar keyspace við PD, uppgvörum staði og setur upp raunverulega TiKV forrit.

Stöðva ferlið með `SIGTERM` eða `SIGINT`: þjónusta stöðvar að taka við nýjum tengingum, hvíldar tengingar fáa `FATAL 57P01` og loka; enn virkir sessur bíðar að mestu `--shutdown-grace-ms`, eftir tímamót er afturkallað með afbrotstóka og endurheimt.

`anydb_conn{state="active"|"idle"}` í `/metrics` kemur frá hverjum `ServerStat`, endurspeglar núverandi sessa og hvíldar tengingar, ekki setukeyrslutölur.

## Skipanalína

- `--config <PATH>`: Les `.nt` stillingaskrá.
- `--keyspace <NAME>`: API v2 keyspace nafn, sjálfgefið `anydb`.
- `--keyspace-id <24-BIT>`: Beint keyspace auðkennið.
- `--auto-create-keyspace <true|false>`: Myndar keyspace með PD API v2 ef vantar, sjálfgefið virkt; beint `false` yfirskrifar sjálfgefið.
- `--worker-core-cnt <N>`: Fjöldi SQL vinnukjarna; auka 1 Infra kjarni.
- `--pin-cpu-li <0,2,4>`: Beint vinnuhjörð skilgreiningarlisti.
- `--default-tenant-timeout <MS>`: `CREATE TENANT` myndunarsnið, sjálfgefið `0` þýðir ótakmarkað.
- `--tls-mode <disabled|allow|require>`: Gagnflutningsöryggislegis; beint `disabled` er ekki yfirskriðin af gögnagagnapari í `allow`.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: Þjónustugögn og loka.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: Gagn og eiginleitt TLS hlustunaröð; báðir virkjaðir samtímis.
- `--admin-listen <ADDR>`: Stjórnunarenda öð, sjálfgefið `127.0.0.1:9187`.
- `--pg-port <PORT>`: Gólfunum í staðbundinni socket skrá.
- `--uds-dir <DIR>`: Staðbundnum möppu; þegar stillt, hlustar auka á `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: Lokun náðartímabil, sjálfgefið `30000`.
- `--grpc-compression <none|gzip>` og `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC þjöfnun.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID góma.
- `--pd-endpoint-li <A,B>`: Kommaaðskilin PD öð.
- `--mock`: notar innvínings ákveðnar klústar.

Fyrirbyggð forgangsröð er fastsett: skipanalína > `.nt`-skrá > innbyggð sjálfgefin gildi.

## Stillingarskrá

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

Bæði `autoid.max_entries` og `autoid.max_entry` má nota; þau eru jafngild.

`default_tenant_timeout` hefur aðeins áhrif á fyrirmynd sköpunartímabilsins þegar `CREATE TENANT` gefur ekki skýrt tímatakmark; það er ekki fastur hámarksmörk á keyrslutíma.

## Stjórnunargrænviður

- `GET /healthz`: tilbúnleikakönnun, skilar `ok`.
- `GET /livez`: lifunarkönnun, skilar `ok`.
- `GET /metrics`: Prometheus-texti, inniheldur fjölda tenginga, TSO-töf, `slow_score` í TiKV, CDC-töf, uppfærslur gjaldskráningar, afturköll paging/bucket, læsingarúrlausn, endurtilraunir Region og afritunartöf. Fjöldi tenginga og beiðnatölur koma frá rauntímateljum vinnukjarna og breytast strax eftir fyrirspurn.

Hver tenging við stjórnunargrænviðinn er afgreidd í sjálfstæðu verkefni; lestur beiðnahausa hefur tímatök og hámarkssamþjögn er sett; hægir viðskiptavinir loka ekki á `/metrics`, `/healthz` eða `/livez`.

## Net og kjarni

Heyrslan virkjar `SO_REUSEPORT` og `TCP_DEFER_ACCEPT` og stillir keep-alive fyrir tengingar ásamt bestu mögulegu `TCP_USER_TIMEOUT`. Hún treystir eingöngu á sjálfvirk stillingu sysctl fyrir `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, takmarkar ekki `SO_RCVBUF`, til að forðast að loka sjálfvirkri stillingu móttökugluggans.
