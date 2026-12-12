# anydbd

`anydbd` yw gwasanaeth gwyliadwr anydb: mae'n rhwymo gwrando PostgreSQL ar `N` craidd gweithio, gyda chraidd Infra annibynnol yn dal catalog CDC, GC a chynhyrchion, ac yn cyflwyno diweddwr Prometheus ar yr un pryd.

Mae'n anelu at senarios lle mae angen rhedeg gwasanaethau cydnaws â PostgreSQL aml-tenant ar un peiriant neu mewn cynhwysydd. Mae pob craidd gweithio'n rhwymo ei wrando `SO_REUSEPORT` ei hun, heb ganolfan drefnu; mae pob sesiwn yn perthyn i un craidd yn unig.

Mae cychwyn clwstwr go iawn yn dilyn `server::run_topology`: mae `anydb::run_topology` yn sefydlu topoleg rhwymo `N + 1` (craidd Infra + craydd gweithio), mae pob craidd gweithio'n rhwymo ei wrando ei hun, a'r craidd gweithio cyntaf hefyd yn dal y diweddwr. Mae'r gosodiad `--mock` yn dal i ddefnyddio `serve` un-thread, er mwyn galluogi profion pendant i'w cyrru'n uniongyrchol.

Pan fydd nifer o nodweddion injan yn cael eu galluogi ar yr un pryd, ychwanegir at y rhwymo gwrando PostgreSQL gan y craidd gweithio, gan rwymo porthladdoedd rhagosodedig ar gyfer yr injan eraill yn ôl disgrifiad `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`), ac mae'r holl protocolau'n rhannu'r un cylch digwyddiadau `hio`. Mae prosesu protocolau'r injan nad ydynt yn PostgreSQL yn cael ei ychwanegu'n ddiweddarach gan y crate gwasanaeth perthnasol; ar hyn o bryd, mae'r gosodiad yn gyfrifol am wrando, nifer y craydd gweithio a chau'n benderfynol.

Mae nodwedd `pg` yn galluogi gwasanaeth Wire a'r diweddwr ar yr un pryd; pan fydd dim ond `mariadb`, `oracle` neu `valkey` yn cael eu galluogi, mae `serve` yn rhwymo'r porthladd rhagosodedig ar gyfer yr injan perthnasol yn unig, ac nid yw'r diweddwr ar gael. Gellir cyfieithu pob nodwedd ar wahân, heb dynnu stackiau protocol nad ydynt yn berthnasol.

## Plwginiau addasol

Mae `ServerApp` yn llwytho'r holl estyniadau mewnol a yw'r nodwedd presennol wedi'u galluogi yn ddiofyn, ac yn gallu ychwanegu estyniadau addasol ar eu pen. Mae plwginiau heb statws yn cael eu gosod yn awtomatig gan `with_auto_plugin` wrth gychwyn, tra bod `with_plugin` yn cofrestru'r estyniad yn unig ac yn aros am `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Enghraifft o estyniad addasol")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Mae plwginiau sy'n dal cyflwr mewnol fel `Rc` neu `Cell` yn defnyddio `with_plugin_factory` neu `with_auto_plugin_factory`; caiff y cloi ffatri ei drosglwyddo ar draws craigiau, ac nid oes angen `Send` ar enghraifft y plwgin ei hun, gan ei bod yn cael ei ail-greu gan bob craig gweithio:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Gweler `examples/custom_plugin.rs` am enghraifft gyflawn.

Gellir tynnu estyniadau mewnol nad oes angen nhw yn `Cargo.toml`, gan gadw nodweddion yr injan sydd eu hangen:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Dim ond y rhai o `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` a `hstore` sydd wedi'u galluogi a gellir eu hymgorffori; ni fydd estyniadau heb eu galluogi na'u dibyniaethau yn y ffeil binedig.

## Adeiladu a rhedeg

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

Mae `--mock` yn defnyddio clwstwr pendant mewn-proses, sy'n addas ar gyfer datblygu a phrofion integreiddio. Heb y paramedr hwn, darllenir `--pd-endpoint-li`, a ddefnyddir gan PD i ddehongli'r keyspace, darganfod y storio a sefydlu cwsmer TiKV go iawn.

I roi'r gorau i'r broses, defnyddiwch `SIGTERM` neu `SIGINT`: mae'r gwasanaeth yn rhoi'r gorau i dderbyn cysylltiadau newydd, ac mae cysylltiadau gwag yn cael eu cau ar ôl derbyn `FATAL 57P01`; mae sesiynau sy'n dal yn weithredol yn aros hyd at `--shutdown-grace-ms` ar y mwyaf, ac ar ôl yr amser terfyn maent yn cael eu dychwelyd a'u hailgylchu drwy ddyfynnod cau.

Mae `anydb_conn{state="active"|"idle"}` ar `/metrics` yn dod o bob `ServerStat`, gan adlewyrchu nifer y sesiynau a'r cysylltiadau aros ar hyn o bryd, yn hytrach na nifer y gorchmynion a weithredwyd.

## Llinell gynnwys

- `--config <PATH>`: Darllen ffeil gosodiadau `.nt`.
- `--keyspace <NAME>`: Enw'r keyspace ar gyfer API v2, yn ddiofyn `anydb`.
- `--keyspace-id <24-BIT>`: Unigryw keyspace penodol.
- `--auto-create-keyspace <true|false>`: Pan fydd y keyspace ar goll, crëir ef drwy API v2 PD, ac mae hyn yn cael ei alluogi yn ddiofyn; mae `false` penodol yn drosi'r gwerth diofyn.
- `--worker-core-cnt <N>`: Nifer y craigiau gweithio SQL; mae 1 craig Infra ar wahân.
- `--pin-cpu-li <0,2,4>`: Rhestr benodol o gysylltiadau CPU.
- `--default-tenant-timeout <MS>`: Templed ar gyfer creu tenant drwy `CREATE TENANT`, yn ddiofyn `0` sy'n golygu dim terfyn.
- `--tls-mode <disabled|allow|require>`: Modd diogelwch drosglwyddo; ni chaiff `disabled` penodol ei newid i `allow` gan y tystiolaethau.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: Tystiolaeth a allwedd breifat y gweinydd.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: Cyfeiriadau gwrando plain-text a TLS ar wahân; mae'r ddau yn weithredu ar yr un pryd.
- `--admin-listen <ADDR>`: Cyfeiriad y rhanbarth rheoli, yn ddiofyn `127.0.0.1:9187`.
- `--pg-port <PORT>`: Port yn enw'r ffeil soced leol.
- `--uds-dir <DIR>`: Cyfeiriad y soced leol; ar ôl ei osod, gwranda hefyd ar `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: Cyfnod ymddiheuriad cau, yn ddiofyn `30000`.
- `--grpc-compression <none|gzip>` a `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: Cywasgu gRPC TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: Caching AutoID.
- `--pd-endpoint-li <A,B>`: Cyfeiriadau PD wedi'u gwahanu gan koma.
- `--mock`: Defnyddio clwstwr pendant mewn-proses.

Mae'r rhagoriaeth wedi'i sefydlogi fel: llinell orchymyn > ffeil `.nt` > rhagosodedd mewnol.

## Ffeil gosodiadau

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

Gellir defnyddio `autoid.max_entries` a `autoid.max_entry` y ddau, ac maent yn gyfwerth.

Dim ond y templed cyfnod creu y mae `default_tenant_timeout` yn effeithio arni pan nad yw `CREATE TENANT` yn rhoi cyfyngiad yn benodol; nid yw'n derfyn uchaf caled yn ystod gweithredu.

## Pont reoli

- `GET /healthz`: prawf parodder, yn dychwelyd `ok`.
- `GET /livez`: prawf byw, yn dychwelyd `ok`.
- `GET /metrics`: testun Prometheus, gan gynnwys nifer y cysylltiadau, oedi TSO, `slow_score` TiKV, oedi CDC, golchi billio, cefnfyndiad paging/bucket, datrys clo, ailgeisio Region ac oedi duplwgio. Daw nifer y cysylltiadau a'r cyfrifon gofyniad o gyfrifwyr amser real y craiddau gweithio, ac maent yn newid ar unwaed ar ôl y gofyniad.

Caiff pob cysylltiad pont reoli ei brosesu mewn tasg annibynnol; mae amser-fudd ar ddarllen penodau gofyniad, mae terfyn ar gyfochrodd, a ni fydd cleientiaid araf yn rhwystro `/metrics`, `/healthz` na `/livez`.

## Rhwydwaith a chraidd

Mae'r gwrando yn galluogi `SO_REUSEPORT` a `TCP_DEFER_ACCEPT`, ac yn gosod keep-alive a `TCP_USER_TIMEOUT` ymdrech gorau ar gyfer cysylltiadau. Dim ond ar ddiwygio awtomatig sysctl `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` y mae'n dibynnu, heb rwystro `SO_RCVBUF`, er mwyn osgoi cau diwygio awtomatig y ffenestr derbyn.
