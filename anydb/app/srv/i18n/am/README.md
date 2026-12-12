# anydbd

`anydbd` የ anydb የአገልግሎት ዳይሞን ነው፦ በ `N` የሥራ ኮሮች ላይ የ PostgreSQL መስማቻዎችን ያያይዛል፤ የተለየ Infra ኮር ደግሞ የ catalog CDC፣ GC እና ክፍያን ይዞ ይሠራል፣ በተጨማሪም የ Prometheus አስተዳደር መገናኛን ይሰጣል።

ይህ ለአንድ ማሽን ወይም ኮንቴነር ውስጥ ባለብዙ ተከራይ PostgreSQL ለሚስማማ አገልግሎት መሥራት የሚያስፈልግበትን ሁኔታ ያነጣጠራል። እያንዳንዱ የሥራ ኮር የራሱን `SO_REUSEPORT` መስማቻን ያያዛል፤ ማዕከላዊ አስተዳደር የለም፣ እያንዳንዱ ስሪትም በአንድ ኮር ብቻ ይካተታል።

እውነተኛ ክላስተር ማስጀመር `server::run_topology`ን ይከተላል፦ `anydb::run_topology` የ `N + 1` ማያያዝ ቶፖሎጂን (Infra ኮር + የሥራ ኮሮች) ይገነባል፤ እያንዳንዱ የሥራ ኮር የራሱን መስማቻ ያያዛል፣ የመጀመሪያው የሥራ ኮር ደግሞ አስተዳደር መገናኛውን ይዟል። `--mock` አወቃቀር አሁንም በአንድ ትሬድ `serve`ን ይከተላል፤ ይህም ለወሰነኝነት ሙከራ በቀጥታ ለማስኬድ ነው።

በአንድ ጊዜ የበርካታ ሞተር ባህሪያትን ሲያቀናብሩ፣ ተመሳሳይ የሥራ ኮር PostgreSQL መስማቻን ከማያያዙ በተጨማሪ፣ በ `EngineModuleSpi` ዲስክሪፕተር መሠረት ለሌሎቹ ሞተሮች መነሻዎችን ያያዛል (MariaDB `3306`፣ Oracle `1521`፣ Valkey `6379`)፤ ሁሉም ፕሮቶኮሎች አንድን `hio` የክስተት ዑደት ይጋራሉ። ከ PostgreSQL ውጭ ያሉ ሞተሮችን ፕሮቶኮል ማስኬድ በኋላ በየአገልግሎት crate-ቸው ይከናወናል፤ በአሁኑ ጊዜ ይህ አወቃቀር መስማትን፣ የሥራ ኮሮችን ብዛት እና ለስላሳ ማብቃትን ይቆጣጠራል።

`pg` ባህሪ Wire አገልግሎትንና አስተዳደር መገናኛን በአንድ ጊዜ ያቀናብራል፤ `mariadb`፣ `oracle` ወይም `valkey` ብቻ ሲያቀናብሩ `serve` የተመለከተውን ሞተር መነሻ ብቻ ያያዛል፣ አስተዳደር መገናኛው ግን አይገኝም። እያንዳንዱ ባህሪ በተናጠል ሊኮድ ሊደረግ ይችላል፣ ለማይመለከታቸው ፕሮቶኮል ስታኮችን አይጎትትም።

## የግል ፕላጊኖች

`ServerApp` በነባሪ በአሁኑ ባህሪ የተቀናብሩትን ሁሉንም የውስጥ ማስፋፊያዎች ይጫናል፣ በዚያም ላይ የግል ማስፋፊያዎችን ሊጨምር ይችላል። ሁኔታ የማይይዙ ፕላጊኖች በ `with_auto_plugin` በማስጀመር ጊዜ በራሳቸው ይጫናሉ፤ `with_plugin` ግን ማስፋፊያውን ብቻ ይመዘግባል እና `CREATE EXTENSION`ን ይጠብቃል፦

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "የግል ማስፋፊያ ምሳሌ")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

`Rc`፣ `Cell` እና ተመሳሳይ የኮር ውስጥ ሁኔታዎችን የሚይዙ ፕላጊኖች `with_plugin_factory` ወይም `with_auto_plugin_factory`ን ይጠቀማሉ፤ የፋክቶሪ ላምታ በኮሮች መካከል ይተላለፋል፣ የፕላጂን ኢንስታንሱ ራሱ `Send` መሆን አያስፈልገውም፣ እያንዳንዱ የሥራ ኮር ደግሞ እንደገና ይገነባዋል፦

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

ሙሉ ምሳሌውን `examples/custom_plugin.rs` ውስጥ ያግኙ።

የማይያስፈልጉ የውስጥ ማስፋፊያዎችን በ `Cargo.toml` ውስጥ ማስወገድ ይቻላል፣ የሚያስፈልጉትን የሞተር ባህሪያት ግን ማቆየት ይቻላል፦

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

`pg_trgm`፣ `pgcrypto`፣ `uuid_ossp`፣ `citext`፣ `unaccent`፣ `fuzzystrmatch`፣ `pgvector` እና `hstore` ከመካከል የሚያቀናብሩትን ብቻ ያካትቱ፤ ያልተቀናብሩ ማስፋፊያዎችና ጥገኞቻቸው ወደ ባይናሪው አይገቡም።

## ግንባታ እና ማስኬድ

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` በፕሮሰስ ውስጥ ወሰነኛ ክላስተርን ይጠቀማል፤ ይህም ለልማት እና ለውህደት ሙከራ ተስማሚ ነው። ይህን መለያ ሳይጠቀሙ `--pd-endpoint-li`ን ያንብባሉ፤ በ PD keyspaceን በመተርጎም store-ዎችን ያገኛል እና እውነተኛ TiKV ክላይንትን ይገነባል።

ፕሮሰሱን ለማብቃት `SIGTERM` ወይም `SIGINT`ን ይጠቀሙ፦ አገልግሎቱ አዳዲስ ግንኙነቶችን ማቀበል ይቆማል፣ ባዶ ግንኙነቶች `FATAL 57P01`ን ከተቀበሉ በኋላ ይዘጋሉ፤ አሁንም የቀጠሉ ስሪቶች ቢበዛ `--shutdown-grace-ms` ይጠብቃሉ፤ ጊዜው ከገደበ በኋላ በማቋረጫ መለያ በመጠቀም ወደኋላ ይመለሳሉ እና ሀብታቸው ይመለሳል።

`/metrics` ላይ ያለው `anydb_conn{state="active"|"idle"}` ከየ `ServerStat` የሚወሰድ ሲሆን፣ የአሁኑን ስሪቶችና የቆሙ ግንኙነቶች ብዛት ያሳያል፤ የቃላትን የማስፈጸም ብዛት አይደለም።

## የቃል ገመድ

- `--config <PATH>`፦ `.nt` የአወቃቀር ፋይልን ያንብባል።
- `--keyspace <NAME>`፦ የAPI v2 keyspace ስም፤ ነባሪው `anydb` ነው።
- `--keyspace-id <24-BIT>`፦ ግልጽ የ keyspace መለያ።
- `--auto-create-keyspace <true|false>`፦ keyspace ሲጎድል በ PD API v2 ይፈጠራል፤ ነባሪው የተቀናባሪ ነው፣ ግልጽ `false` ግን ነባሪውን ይተካል።
- `--worker-core-cnt <N>`፦ የSQL የሥራ ኮሮች ብዛት፤ በተጨማሪ 1 Infra ኮር አለ።
- `--pin-cpu-li <0,2,4>`፦ ግልጽ የCPU ማያያዝ ዝርዝር።
- `--default-tenant-timeout <MS>`፦ ለ `CREATE TENANT` የመፍጠር ጊዜ ንድፍ፤ ነባሪው `0` ማለት ገደብ የለም ማለት ነው።
- `--tls-mode <disabled|allow|require>`፦ የማስተላለፍ ደህንነት ሁነታ፤ ግልጽ `disabled` በስርዓተ ምስክር ወረቀት `allow` አይደረግም።
- `--tls-cert <PATH>` / `--tls-key <PATH>`፦ የአገልግሎት ሰጪ ምስክር ወረቀት እና የግል ቁልፍ።
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`፦ የግልጽ ጽሑፍ እና የተለየ TLS መስማቻ አድራሻዎች፤ ሁለቱም በአንድ ጊዜ ይሠራሉ።
- `--admin-listen <ADDR>`፦ የአስተዳደር መገናኛ አድራሻ፤ ነባሪው `127.0.0.1:9187` ነው።
- `--pg-port <PORT>`፦ በአካባቢ socket ስም ውስጥ የሚገኘው port።
- `--uds-dir <DIR>`፦ የአካባቢ socket መሥሪያ ቤት፤ ከተወሰነ በተጨማሪ `.s.PGSQL.<port>`ን ይስማል።
- `--shutdown-grace-ms <MS>`፦ የማብቃት ጊዜ ማራዘሚያ፤ ነባሪው `30000` ነው።
- `--grpc-compression <none|gzip>` እና `--grpc-gzip-level`፣ `--grpc-compress-min-byte`፣ `--grpc-max-decode-byte`፦ የTiKV gRPC ጭምብል።
- `--autoid-max-entries`፣ `--autoid-min-step`፣ `--autoid-max-step`፣ `--autoid-max-step-i32`፣ `--autoid-ttl-ms`፦ የAutoID ጋሻ።
- `--pd-endpoint-li <A,B>`፦ በኮማ የተለያዩ PD አድራሻዎች።
- `--mock`፦ በፕሮሰስ ውስጥ ወሰነኛ ክላስተርን ይጠቀማል።

ቅድሚያ የተወሰነው፦ የኮማንድ መስመር > `.nt` ፋይል > የውስጥ መደበኛ እሴት ነው።

## የመገንባታ ፋይል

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

`autoid.max_entries` እና `autoid.max_entry` ሁለቱም ሊጠቀሙ ይችላሉ፤ ሁለቱ እኩል ናቸው።

`default_tenant_timeout` የሚጎዳው `CREATE TENANT` ለገደቡ በግልጽ ሳይተገባ ሲፈጠር የሚጠቀመውን የመፍጠሪያ ጊዜ ቴምፕሌት ብቻ ነው፤ በሥራ ጊዜ ጠንካራ ላይ ገደብ አይደለም።

## የአስተዳደር ጫፍ

- `GET /healthz`፦ የዝግጁነት ምርመራ፤ `ok` ይመልሳል።
- `GET /livez`፦ የሕይወት ምርመራ፤ `ok` ይመልሳል።
- `GET /metrics`፦ የPrometheus ጽሑፍ፤ የግንኙነት ብዛት፣ የTSO መዘግየት፣ የTiKV `slow_score`፣ የCDC መዘግየት፣ የክፍያ ምዝገባ፣ የpaging/bucket መመለስ፣ የቁልፍ መተርጎም፣ የRegion እንደገና ሙከራ እና የመቅዳት መዘግየትን ያካትታል። የግንኙነት ብዛት እና የጥያቄ ቆጠራ ከሥራ ኮሮች የቀጥታ ቆጣሪዎች የሚመጡ ሲሆን፣ ከጠየቁ በኋላ ወዲያውኑ ይለወጣሉ።

እያንዳንዱ የአስተዳደር ጫፍ ግንኙነት በተናጠል ተግባር ውስጥ ይታይላል፤ የንባብ ርዕስ ጊዜ ገደብ አለው፣ የተመሳሳይ ጊዜ ግንኙነቶች ብዛትም ገደብ አለው። ዘግይተው የሚሠሩ ደንበኞች `/metrics`፣ `/healthz` ወይም `/livez`ን አይዘግዩም።

## አውታረ መረብ እና ከርነል

አዳራሹ `SO_REUSEPORT` እና `TCP_DEFER_ACCEPT`ን ያስችላል፤ ለግንኙነቶችም keep-alive እና በተቻለ መጠን `TCP_USER_TIMEOUT`ን ያዘጋጃል። በ`tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl የሚደረገውን ራስ-ማስተካከያ ብቻ ይመረኮዛል፤ `SO_RCVBUF`ን አይገድብም፣ የመቀበያ መስኮት ራስ-ማስተካከያ እንዳይዘጋ ይከላከላል።
