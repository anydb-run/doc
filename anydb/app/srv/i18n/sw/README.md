# anydbd

`anydbd` ni daemon ya huduma ya anydb: hufunga wasikilizaji wa PostgreSQL kwenye viini `N` vya kazi, huku kiini kipekee cha Infra kikishughulikia CDC ya katalogi, GC na utozaji, na pia hutoa mwisho wa usimamizi wa Prometheus.

Imelenga matumizi yanayohitaji kuendesha huduma ya wapangaji wengi inayooana na PostgreSQL kwenye mashine moja au ndani ya kontena. Kila kiini cha kazi hufunga msikilizaji wake wa `SO_REUSEPORT`; hakuna upangaji wa kati, na kila kikao ni cha kiini kimoja pekee.

Uanzishaji wa klasta halisi hupitia `server::run_topology`: `anydb::run_topology` huunda topolojia ya miunganisho `N + 1` (kiini cha Infra + viini vya kazi), kila kiini cha kazi hufunga msikilizaji wake, na kiini cha kwanza cha kazi pia hufanya kazi kama mwenyeji wa mwisho wa usimamizi. Usanidi wa `--mock` bado hutumia `serve` ya nyuzi moja, ili majaribio ya kutabirika yaendeshwe moja kwa moja.

Wakati vipengele kadhaa vya injini vinapowashwa kwa pamoja, kiini kilekile cha kazi, mbali na kufunga msikilizaji wa PostgreSQL, pia hufunga bandari chaguomsingi za injini zilizobaki kulingana na maelezo ya `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`), na protokoli zote hushiriki mzunguko mmoja wa matukio wa `hio`. Usindikaji wa protokoli wa injini zisizo za PostgreSQL utaunganishwa baadaye na crate zao za huduma; usanidi wa sasa unahusika na kusikiliza, idadi ya viini vya kazi na kuzimwa kwa utaratibu.

Kipengele cha `pg` huwasha huduma ya Wire na mwisho wa usimamizi kwa pamoja; wakati `mariadb`, `oracle` au `valkey` pekee inapowashwa, `serve` hufunga tu bandari chaguomsingi ya injini husika, na mwisho wa usimamizi haupatikani. Kila kipengele kimoja kinaweza kujengwa kivyake bila kuvuta safu za protokoli zisizohusika.

## Program-jalizi maalum

`ServerApp` chaguomsingi hupakia viendosheji vyote vya ndani vilivyowashwa na vipengele vya sasa, na inaweza kuongeza viendosheji maalum. Program-jalizi zisizo na hali hufungwa kiotomatiki wakati wa kuanzisha kwa `with_auto_plugin`, ilhali `with_plugin` husajili tu kiendosheji na kusubiri `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Mfano wa kiendosheji maalum")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Program-jalizi zenye hali ya ndani ya kiini, kama vile `Rc` na `Cell`, hutumia `with_plugin_factory` au `with_auto_plugin_factory`; kloza ya kiwanda hupitishwa kati ya viini, mfano wa program-jalizi wenyewe hauhitaji `Send`, na huundwa upya na kila kiini cha kazi:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Mfano kamili upo kwenye `examples/custom_plugin.rs`.

Viendosheji vya ndani visivyohitajika vinaweza kuondolewa kwenye `Cargo.toml`, huku vipengele vya injini vinavyohitajika vikidumishwa:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Kati ya `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` na `hstore`, ni vile tu vilivyowashwa hujumuishwa kwenye ujenzi; viendosheji visivyowashwa pamoja na utegemezi wake havitawekwa kwenye faili ya binary.

## Kujenga na kuendesha

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` hutumia klasta ya kutabirika ya ndani ya mchakato, inayofaa kwa maendeleo na majaribio ya ujumuishaji. Bila hoja hii, husoma `--pd-endpoint-li`, kuchanganua keyspace kupitia PD, kugundua store na kuanzisha mteja halisi wa TiKV.

Kusimamisha mchakato, tumia `SIGTERM` au `SIGINT`: huduma huacha kupokea miunganisho mipya, na miunganisho isiyo na shughuli hufungwa baada ya kupokea `FATAL 57P01`; vikao bado vilivyo hai husubiri kwa muda usiozidi `--shutdown-grace-ms`, kisha muda unapopita hufanywa rollback na rasilimali zake kurejeshwa kwa kutumia tokeni ya kusitisha.

Kipimo `anydb_conn{state="active"|"idle"}` cha `/metrics` hupatikana kutoka kwa kila `ServerStat`, na kinaonyesha idadi ya vikao vya sasa na miunganisho iliyosimamishwa, si idadi ya utekelezaji wa sentensi.

## Mstari wa amri

- `--config <PATH>`: Husoma faili ya usanidi ya `.nt`.
- `--keyspace <NAME>`: Jina la keyspace la API v2; chaguomsingi ni `anydb`.
- `--keyspace-id <24-BIT>`: Kitambulishi cha keyspace kilichobainishwa waziwazi.
- `--auto-create-keyspace <true|false>`: Keyspace inapokosekana, huundwa kupitia PD API v2; imewashwa chaguomsingi, na `false` iliyobainishwa waziwazi hubatilisha thamani ya chaguomsingi.
- `--worker-core-cnt <N>`: Idadi ya viini vya kazi vya SQL; kuna kiini 1 cha ziada cha Infra.
- `--pin-cpu-li <0,2,4>`: Orodha ya miunganisho ya CPU iliyobainishwa waziwazi.
- `--default-tenant-timeout <MS>`: Kiolezo cha muda wa kuisha wakati wa uundaji wa `CREATE TENANT`; chaguomsingi `0` kunamaanisha hakuna kikomo.
- `--tls-mode <disabled|allow|require>`: Hali ya usalama wa usafirishaji; `disabled` iliyobainishwa waziwazi haitabadilishwa kuwa `allow` na jozi ya cheti.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: Cheti na ufunguo binafsi wa seva.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: Anwani za kusikiliza kwa maandishi wazi na kwa TLS tofauti; zote mbili hutumika kwa wakati mmoja.
- `--admin-listen <ADDR>`: Anwani ya mwisho wa usimamizi; chaguomsingi ni `127.0.0.1:9187`.
- `--pg-port <PORT>`: Bandari katika jina la faili la soketi ya ndani.
- `--uds-dir <DIR>`: Saraka ya soketi za ndani; ikibainishwa, pia husikiliza `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: Muda wa msamaha wa kuzima; chaguomsingi ni `30000`.
- `--grpc-compression <none|gzip>` pamoja na `--grpc-gzip-level`, `--grpc-compress-min-byte` na `--grpc-max-decode-byte`: Ubanaji wa gRPC wa TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32` na `--autoid-ttl-ms`: Kache ya AutoID.
- `--pd-endpoint-li <A,B>`: Anwani za PD zilizotenganishwa kwa koma.
- `--mock`: Hutumia klasta ya kutabirika ya ndani ya mchakato.

Kipaumbele kimeimbizwa kuwa: mstari wa amri > faili `.nt` > chaguo-msingi cha ndani.

## Faili ya Usanidi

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

`autoid.max_entries` na `autoid.max_entry` zote zinapatikana, na zina maana sawa.

`default_tenant_timeout` huathiri tu kiolezo cha kipindi cha uundaji wakati `CREATE TENANT` haijaweka kikomo waziwazi; si kikomo kamili cha wakati wa uendeshaji.

## Sehemu ya Usimamizi

- `GET /healthz`: ukaguzi wa uko tayari, hurudisha `ok`.
- `GET /livez`: ukaguzi wa uhai, hurudisha `ok`.
- `GET /metrics`: maandishi ya Prometheus, yakiwa na idadi ya viungo, ucheleweshaji wa TSO, `slow_score` ya TiKV, ucheleweshaji wa CDC, uandikishaji wa malipo, kurudi nyuma kwa paging/bucket, utatuzi wa funguo, jaribio upya la Region na ucheleweshaji wa nakala. Idadi ya viungo na idadi ya maombi hutokana na vikadirio vya wakati halisi vya viini vya kazi, na hubadilika mara moja baada ya uchunguzi.

Kila muunganisho wa sehemu ya usimamizi hushughulikiwa katika kazi tofauti; kichwa cha maombi ya kusoma kina muda wa kutarajiwa, na idadi ya maombi yanayofanywa kwa wakati mmoja ina kikomo. Wateja wa polepole hawazuii `/metrics`, `/healthz` au `/livez`.

## Mtandao na Kernel

Kikisikilizi hiiwezesha `SO_REUSEPORT` na `TCP_DEFER_ACCEPT`, na huweka keep-alive pamoja na `TCP_USER_TIMEOUT` ya juhudi za juu zaidi kwa viungo. Inategemea tu urekebishaji wa kiotomatiki wa sysctl wa `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, haikwami `SO_RCVBUF`, na hivyo kuepuka kuzima urekebishaji wa kiotomatiki wa dirisha la kupokea.
