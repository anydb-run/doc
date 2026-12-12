# anydbd

'S e `anydbd` an dàimhean-seirbheis airson anydb: nasgairean PostgreSQL air `N` chruith-obair, le crùch-Infra neo-eisimeach a' giùlan catalog CDC, GC is cunntas, agus a' toirt crìoch-admin Prometheus aig an aon àm.

Tha e airson suidheachaidhean a dh'fheumas seirbheisean co-ionann ri PostgreSQL iomadh-tuasaid air inneal aon no ann an soitheag. Bidh gach crùch-obair a' ceangal a dh'nasgaire `SO_REUSEPORT` fhèin gun sheòladaireachd mheadhanach; tha gach seisean an urra ri aon chrùch a-mhàin.

Tha toiseachadh còmhda fìor a' dol tro `server::run_topology`: tha `anydb::run_topology` a' stèidheachadh toipe ceangail `N + 1` (crùch-Infra + cruith-obair), bidh gach crùch-obair a' ceangal a dh'nasgaire fhèin, agus bidh a' chiad chrùch-obair cuideachd a' giùlan crìoch-admin. Tha an rèiteachadh `--mock` fhathast a' cleachdadh `serve` aon-snàithe airson deuchainnean cinnteach a stèidheachadh gu dìreach.

Nuair a tha feartan iomadh-innle fosgailte aig an aon àm, bidh an aon chrùch-obair, os cionn nasgairean PostgreSQL a ceangal, a' ceangal puirt àbhaisteach airson innleannan eile a-rèir tuairisgeul `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`), a h-uile protocal a' roinn an aon lùb-thachartasan `hio`. Tha làimhseachadh prothacal airson innleannan neo-PostgreSQL ga cheangal le na cratean-seirbheis aca fhèin nas fhaide air adhart; tha an cruachadh làithreach a' dèiligeadh ri nasg, àireamh cruith-obair, is sguir dhona.

Bidh feart `pg` a' cur an sàs seirbheis Wire is crìoch-admin; nuair nach eil ach `mariadb`, `oracle`, no `valkey` fosgailte, bidh `serve` a' ceangal port àbhaisteach an innleain fhreagairtich a-mhàin, agus chan eil crìoch-admin ri fhaighinn. Faodar gach feart singilte a chruinneachadh gu neo-eisimeach gun uachdar prothacal neo-cheangailte a tharraing a-steach.

## Leacain gnàthaichte

Tha `ServerApp` a' laadhadh gach leudachadh stèidhichte a tha fosgailte leis an fheart làithreach, agus faodaidh e leacain gnàthaichte a chruachadh oirre. Bidh leacain gun stàth air an stàladh fèin-ghluasach aig toiseach le `with_auto_plugin`, fad 's a tha `with_plugin` a' clàradh an leudachaidh a-mhàin agus a' feitheamh ri `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Eisimpleir leudachaidh gnàthaichte")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Bidh leacain a' cumail `Rc`, `Cell` no stàth eile taobh a-staigh a' chruich a' cleachdadh `with_plugin_factory` no `with_auto_plugin_factory`; tha an dàrrach factoir air a chur air adhart thar cruith, chan eil feum air `Send` airson an eisimpleir leacan fhèin, ath-thogail le gach crùch-obair:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Faic `examples/custom_plugin.rs` airson eisimpleir iomlan.

Faodaidh leudachaidhean stèidhichte nach eil a dhìth a bhith air an gearradh ann an `Cargo.toml`, a' cumail feartan innle a dh'fheumar:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Bidh na feartan `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` a tha fosgailte a' ciallachadh gun tèid iad a-mhàin a chruinneachadh; chan eil leudachaidhean dùinte is an urraidhean aca a' dol a-steach don bhit-iomair.

## Cruinneachadh is ruith

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

Bidh `--mock` a' cleachdadh còmhda cinnteach taobh a-staigh a' phròiseis, freagarrach airson leasachaidh is deuchainnean cruinneachaidh. Gun an paramadair seo, bidh e a' leughadh `--pd-endpoint-li`, a' dearbhadh keyspace tro PD, a' lorg stòran agus a' stèidheachd tiùchar TiKV fìor.

Bidh stad an phròiseis a' cleachdadh `SIGTERM` no `SIGINT`: bidh a' bhuaidh a' stad ghabhail ceanglaichean ùra, gheibh ceanglaichean suaitheadh `FATAL 57P01` agus bidh iad a' dùnadh; bidh seiseanan fhathast gnìomhach a' feitheamh suas gu `--shutdown-grace-ms`, an dèidh cuing theid an ticean stadach a thilleadh air ais agus a ghlanadh.

Tha `anydb_conn{state="active"|"idle"}` bho `/metrics` air a ghabhail bho gach `ServerStat`, a' nochdadh àireamhan seiseanan làithreach is ceanglaichean suaitheadh, chan ann àireamhachd caitheamh seunasan.

## Loidhne-òrdugh

- `--config <PATH>`: Bidh e a' leughadh faill-rèiteachaidh `.nt`.
- `--keyspace <NAME>`: Ainm keyspace API v2, àbhaist `anydb`.
- `--keyspace-id <24-BIT>`: Sònrachadh keyspace soilleir.
- `--auto-create-keyspace <true|false>`: Cruthaich tro PD API v2 nuair a tha keyspace a dhìth, fosgailte gu àbhaisteach; `false` soilleir a' còmhdach an àbhaist.
- `--worker-core-cnt <N>`: Àireamh cruith-obair SQL; a-rò 1 crùch-Infra.
- `--pin-cpu-li <0,2,4>`: Liosta ceangail CPU soilleir.
- `--default-tenant-timeout <MS>`: Inneal ùine cruthachaidh `CREATE TENANT`, àbhaist `0` a' ciallachadh gun chrìoch.
- `--tls-mode <disabled|allow|require>`: Dòigh tèarainteachd còmhdhail; chan eil `disabled` soilleir ga ath-sgrìobhadh gu `allow` le paidhir dhìreachan.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: Dìreach agus euchar fhuar a' bhuaidh.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: Seòladairean nasg tèaraint is TLS eadar-dhealaichte; bidh an dà ann an gnìomh aig an aon àm.
- `--admin-listen <ADDR>`: Seòladh crìoch-admin, àbhaist `127.0.0.1:9187`.
- `--pg-port <PORT>`: Port ann am faill-ainm a' phròcaid ionadail.
- `--uds-dir <DIR>`: Earbal a' phròcaid ionadail; nuair a tha stèidhichte, bidh e nasgadh air `.s.PGSQL.<port>` cuideachd.
- `--shutdown-grace-ms <MS>`: Ùine gràis dhùnadh, àbhaist `30000`.
- `--grpc-compression <none|gzip>` is `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: Co-mhiotachd gRPC TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: Prìomh-shrù AutoID.
- `--pd-endpoint-li <A,B>`: Seòladairean PD air an sgaradh le comma.
- `--mock`: Bidh e a' cleachdadh còmhda cinnteach taobh a-staigh a' phròiseis.

Tha an t-òrdugh-cumhachd stèidhichte: loidhne-àithne > faidhle `.nt` > roghainn àbhaisteach togte.

## Faidhle-rèiteachaidh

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

Tha `autoid.max_entries` is `autoid.max_entry` an dà chuid rim faighinn, agus tha iad co-ionann.

Cha bheir `default_tenant_timeout` buaidh ach air an teampall ùine-cruthachaidh nuair nach tèid crìoch shònraichte a thoirt seachad ann an `CREATE TENANT`; chan e crìoch chruaidh rè ruith a th' ann.

## Buill-ràinig rianachd

- `GET /healthz`: sgrùdadh deiseil, a' tilleadh `ok`.
- `GET /livez`: sgrùdadh beòthachd, a' tilleadh `ok`.
- `GET /metrics`: teacsa Prometheus, a' gabhail a-steach àireamh nan ceanglaichean, dàil TSO, `slow_score` TiKV, dàil CDC, sgrìobhadh cìsean a-mach, tilleadh gu paging/bucket, mìneachadh glasaidhean, ath-dheuchdainnean Region is dàil co-shìnte. Tha àireamh nan ceanglaichean is cunntasan iarrtasan a' tighinn bho chunntairean fìor-ùine nan nòdan-obrach, agus atharraichidh iad sa bhad às dèidh iarrtais.

Tha gach ceangal ris an bh-uill-ràinig rianachd air a làimhseachadh ann am pròiseas fa leth; tha crìoch-ùine ann airson ceann an iarrtais a leughadh, tha uachdar ann airson an àireamh de chonnarraich, agus cha chuir luchd-ceangail slaodach bacadh air `/metrics`, `/healthz` no `/livez`.

## Lìonra is eintinn

Tha an lorgaire a' comasachadh `SO_REUSEPORT` is `TCP_DEFER_ACCEPT`, agus a' suidheachadh keep-alive is `TCP_USER_TIMEOUT` a rèir a' chùis airson ceanglaichean. Chan eil e ach an urra ri rèiteachadh fèin-obrachail sysctl air `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, gun `SO_RCVBUF` a chuingealachadh, gus dùnadh rèiteachadh fèin-obrachail na h-uinneige-gabhail a sheachnadh.
