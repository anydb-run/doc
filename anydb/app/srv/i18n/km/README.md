# anydbd

`anydbd` ជា daemon សេវាកម្មរបស់ anydb៖ ភ្ជាប់ PostgreSQL listener លើ `N` worker core ដោយ Infrastructure core ឯករាជ្យទទួលខុសត្រូវពី catalog CDC, GC និងការគណនា ហើយផ្តល់ Prometheus admin endpoint ក្នុងពេលដើរ។

កម្មវិធីនេះត្រូវបានរចនាសម្រាប់ករណីដែលត្រូវការដំណើរការសេវាដែលឆ្លើយតបតាមស្តង់ដារ PostgreSQL ជាច្រើនបរិវត្តិ នៅលើម៉ាស៊ីនតែមួយ ឬក្នុង container ។ work core ម្ត្បងភ្ជាប់ listener `SO_REUSEPORT` របស់ខ្លួនដោយឯករាជ្យ មិនមានការបញ្ជាចាំកណ្តាលទេ ។ session ម្តង់ស្ថិតក្នុង work core តែមួយ ។

ការផ្លាស់ទី (start) របស់ cluster ពិតប្រាកដចូលរក `server::run_topology` ៖ ដោយ `anydb::run_topology` បង្កើត topology ភ្ជាប់ `N + 1` (Infra core + work core) ។ work core ម្ត្បងភ្ជាប់ listener របស់ខ្លួន ។ work core ទីមួយស្របច្បាប់ទ្រទ្រផ្នែកគ្រប់គ្រងផងដែរ ។

ពេលបើក engine feature មួយច្រើនក្នុងពេលដើរ worker core តែមួយ ក្រៅពីភ្ជាប់ PostgreSQL listener នឹងភ្ជាប់ default port សម្រាប់ engine ផ្សេងទៀតតាម `EngineModuleSpi` descriptor (MariaDB `3306`, Oracle `1521`, Valkey `6379`) protocol ទាំងអស់ចែករក្សា `hio` event loop តែមួយ។ Protocol processing របស់ engine ក្រៅពី PostgreSQL ត្រូវបានភ្ជាប់ដោយ service crate របស់វាជាការក្រោយ ការរៀបចំបច្ចុប្បន្នទទួលខុសត្រូវពីការស្តាប់ ចំនួន worker core និង graceful shutdown។

Feature `pg` បើក Wire service និង admin endpoint ក្នុងពេលដើរ។ ពេលបើក `mariadb`, `oracle` ឬ `valkey` តែមួយ `serve` ភ្ជាប់ default port របស់ engine ដែលត្រូវគ្នា មិនមាន admin endpoint។ Feature តែមួយម្តង់អាច compile ដាច់ដោយឡែក មិនទាញយក protocol stack ដែលមិនពាក់ព័ន្ធ។

## ការគ្រប់គ្រងបរិវត្តិ និងក្រុមគណនា

ការដាក់ធាតុ (dedicated deployment) អាចកំណត់ `ANYDB_VALKEY_PLANE=sys` ដើម្បីបើក directory របស់បរិវត្តិ ឬកំណត់ជា `usage` ដើម្បីបើកការស្វែងរកការប្រើប្រាស់របស់បរិវត្តិខ្លួន ។ ទាំងពីរដាក់ធាតុដាច់ដោយឡែក ប្រើ credential និង keyspace ដាច់ដោយឡែក ។ ពេល start ត្រូវតែផ្តល់ `ANYDB_VALKEY_PASSWORD` ។ បើមិនបានកំណត់គោលបំណងទេ listener ធម្មតាមិនផ្តល់ command ទាំងនេះទេ ។ `SELECT` មិនអាចប្តូរគោលបំណងបានទេ ។ មើលបន្ថែមនៅ [ផ្ទាំងប្រើការគ្រប់គ្រង](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) ។

ស្ថានភាពបិទ (disable) របស់បរិវត្តិត្រូវបានរក្សាទុកនៅក្នុង keyspace ប្រព័ន្ធ ។ បើ directory របស់ PostgreSQL បែងចែកពី directory ប្រព័ន្ធ  node ការងារ subscribe metadata របស់បរិវត្តិបន្ថែម  recovery subscribe តាម progress របស់ខ្លួន ។ Valkey ប្រើឡើងវិញ (reuse) change stream របស់ប្រព័ន្ធ ។ បន្ទាប់ពី submit ការបិទ node នីមួយៗទទួលបាន notification ម្តង់ទើបបិទ connection ចាស់ ។ គណនីគ្រប់គ្រង និងគណនីអានការប្រើប្រាស់ដែលដាក់ធាតុដាច់ដោយឡែកត្រូវតែដកសិទ្ធិ (revoke) ដាច់ដោយឡែក ។

prototype ប្រើទម្រង់ record ថ្មីរបស់បរិវត្តិ និង database ។ ពេលប្តូរ version ត្រូវប្រើ keyspace ទទេ ហើយ initialize ឡើងវិញក្រុមគណនា និងសិទ្ធិគណនី ។ សេវាមិន migrate ទិន្នន័យចាស់ដោយស្វ័យប្រវត្តិទេ ។

កំណត់ `ANYDB_POLICY_SOCKET` និង `ANYDB_POLICY_PASSWORD` ម្តង់ដោយម៉ាត់ ដើម្បីឱ្យ work core របស់ PostgreSQL និង Valkey អានគ្រឿងទុកទិន្នន័យគ្រប់គ្រងតាម socket ក្នុងម៉ាស៊ីន ។ ដើម្បីមុនៗ ប្រើ `anydb_admin::AdminExt::set_policy_password` ដើម្បីបើកគណនីសេវាដែលមានសិទ្ធិអានតែប៉ុណ្ណោះ ។ បើ variable ខ្វះ ឬទទេ ទើប error ។ បើទាំងពីរមិនបានកំណត់ទេ ប្រើក្រុមដើម (default group) ក្នុងម៉ាស៊ីន ពេលវេលា CPU ក្នុង request មួយដងជា 1 វិនាទី ។

work core ម្ត្បង cache ពេលវេលាតាមបរិវត្តិ និង user ដែលបានភ្ជាប់ ។ user ដែលមិនទាន់ភ្ជាប់មានសិទ្ធិអានក្រុម 1 តែប៉ុណ្ណោះ ។ កម្មវិធី (platform) ប្រើលេខក្រុមដើម្បីកំណត់ `group` hash គណនីបរិវត្តិមានសិទ្ធិអានតែប៉ុណ្ណោះ ។ ពេលអានដំបូងបំផុត combine request ដែលដំណើរការពេលតែមួយ ពេល cache ត្រូវ (hit) មិនចាំបាច់រង់ចាំគ្រឿងទុកទិន្នន័យគ្រប់គ្រងទេ ។ user ដែលសកម្ម trigger background refresh បន្ទាប់ពី cache ពេញ 2.5 វិនាទី ត្រូវបាន require តម្លៃថ្មីបន្ទាប់ពីពេញ 5 វិនាទី ។ user ដែលមិនសកម្មមិន trigger polling ទេ ។

ការអានក្រុមរួមមានពេលរង់ចាំក្នុង queue អតិបរមា 2 វិនាទី ពេលរង់ចាំមិនបានដកគណនាចូល CPU សេវាទេ ។ បើគ្មាន policy ដែលមានប្រសិទ្ធភាពទេ បដិសេធ (reject) ការដំណើរការ PostgreSQL ត្រឡប់ (rollback) transaction ដែលបានបើក ។ request ដែលបានចាប់ផ្តើមរក្សា budget ដើម ។ ការកំណត់ក្រុមមិនផ្លាស់ប្តូរសិទ្ធិគ្រឿងទុកទិន្នន័យ ឬការប្រើប្រាស់ប្រវត្តិសាស្ត្រទេ ។

## Plugin ផ្ទាល់ខ្លួន

`ServerApp` ដោយខ្លួនឯង ដំឡើង extension ប្រព័ន្ធទាំងអស់ដែល feature បច្ចុប្បន្នបានបើក ហើយអាច overlay extension ផ្ទាល់បាន។ Stateless plugin ត្រូវបាន install ដោយខ្លួនឯងនៅពេលចាប់ផ្តើមដោយ `with_auto_plugin` ចំណែក `with_plugin` គ្រាន់ register extension រង់ចាំ `CREATE EXTENSION`៖

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "ឧទាហរណ៍ extension ផ្ទាល់")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Plugin ដែលរក្សា in-core state ដូចជា `Rc`, `Cell` ជាដើម ប្រើ `with_plugin_factory` ឬ `with_auto_plugin_factory` factory closure ផ្តល់ឆ្លង core plugin instance ខ្លួនឯងមិនទាមទារ `Send` ដោយ worker core ម្តង់ rebuild៖

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

ឧទាហរណ៍ពេញលេញមើល `examples/custom_plugin.rs`។

អាចកាត់ extension ប្រព័ន្ធដ៏មិនចាំបាច់ក្នុង `Cargo.toml` ដោយជ្រុង ដោយរក្សា engine feature ដែលត្រូវការ៖

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

បើក `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` ណា ក៏ compile ចូលនោះប៉ុណ្ណោះ  extension ដែលមិនបានបើក និង dependency របស់វា មិនចូល binary ទេ។

## Build និងដំណើរការ

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

ដំណើរការ PD និង TiKV ជាមុនសិន ។ កំណត់ address របស់ PD តាមរយៈ `--pd-endpoint-li` ឬ configuration file ។ សេវា resolve keyspace តាមរយៈ PD ហើយ connect TiKV ។ ពេលបង្កើត keyspace ដំបូងត្រូវបើក `--auto-create-keyspace` ។

បង្ហប់ process ប្រើ `SIGTERM` ឬ `SIGINT`៖ សេវាបង្ហប់ accept connection ថ្មី idle connection ទទួល `FATAL 57P01` រួច close  session ដែលនៅ active រង់ចាំចំណោច `--shutdown-grace-ms` បើ timeout គេ rollback តាម cancellation token និង reclaim។

`anydb_conn{state="active"|"idle"}` នៃ `/metrics` មកពី `ServerStat` ម្តង់ ឆ្លុះ session បច្ចុប្បន្ន និង parked connection count មិនមែន statement execution count។

### ការ build សម្រាប់ debug

ក្នុង workspace ការ build សម្រាប់ development និង testing របស់ `anydb_srv` បើក optimization កម្រិត 1 រក្សា assertion សម្រាប់ debug និង exception unwinding ។ ដូច្នេះអាចកាត់បន្ថយ តារាង stack unwinding របស់ការ build ពេញលេញ ជៀសវាងលើសពី offset range របស់ទម្រង់ compact unwinding របស់ macOS ។

អាចប្រើ `cargo build -p anydb_srv --all-features --bin anydbd` ដើម្បី build ផ្នែក server ហើយប្រើ `size -m target/debug/anydbd` ដើម្បីមើលទំហំ `__eh_frame` ។

## Command line

- `--config <PATH>`៖ រឿ `.nt` config file។
- `--keyspace <NAME>`៖ ឈ្មោះ keyspace សម្រាប់ API v2 ដោយខ្លួនឯង `anydb`។
- `--keyspace-id <24-BIT>`៖ អត្តសញ្ញាណ keyspace ដោយច្បាស់។
- `--auto-create-keyspace <true|false>`៖ បើ keyspace ខ្វាត គេ create តាម PD API v2 ដោយខ្លួនឯងបើក។ បើ `false` ច្បាស់ គេ override តម្លៃដោយខ្លួនឯង។
- `--worker-core-cnt <N>`៖ ចំនួន SQL worker core ម៉្យាង់មួយ Infrastructure core។
- `--pin-cpu-li <0,2,4>`៖ CPU bind list ដោយច្បាស់។
- `--default-org-timeout <MS>` ៖ ទម្រង់ (template) សម្រាប់ការបង្កើត (creation period) របស់ `CREATE ORG` ដើម (default) `0` មានន័យថាមិនកំណត់ ។
- `--tls-mode <disabled|allow|require>`៖ TLS transport mode។ បើ `disabled` ច្បាស់ មិនត្រូវបាន certificate pair មកកែជា `allow`។
- `--tls-cert <PATH>` / `--tls-key <PATH>`៖ certificate និង private key របស់ server។
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`៖ អាសយដ្ឋាន listen របស់ plain text និង TLS ឯករាជ្យ។ ទាំងពីរសកម្មមួយគ្នា។
- `--admin-listen <ADDR>`៖ អាសយដ្ឋាន admin endpoint ដោយខ្លួនឯង `127.0.0.1:9187`។
- `--pg-port <PORT>`៖ តម្រៀបនៅក្នុងឈ្មោះ file របស់ local socket។
- `--uds-dir <DIR>`៖ directory របស់ local socket។ ក្រោយពីកំណត់ នឹង listen បន្ថែម `.s.PGSQL.<port>`។
- `--shutdown-grace-ms <MS>`៖ ពេលវេលាទទួលសម្រាប់ shutdown ដោយខ្លួនឯង `30000`។
- `--grpc-compression <none|gzip>` និង `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`៖ TiKV gRPC compression។
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`៖ AutoID cache។
- `--pd-endpoint-li <A,B>`៖ PD អាសយដ្ឋាន បំបែកដោយ comma។

អាទិភាពកំណត់ថា៖ command line > ឯកសារ `.nt` > តម្លៃដើមក្នុងកម្មវិធី។

## ឯកសារកំណត់រចនាបថ

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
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
  flush_interval_ms: 60000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` និង `autoid.max_entry` ទាំងពីរអាចប្រើបាន ហើយមានតម្លៃសម្បូរគ្នា។

`default_org_timeout` មានឥរិយាបថត្រឹមតែ template creation period របស់ `CREATE ORG` ដែលមិនបានបញ្ជាក់ limit យ៉ាងច្បាស់ មិនមែនជា hard limit នៅពេល runtime ទេ ។

## ការ write ការប្រើប្រាស់ជា batch

`usage.flush_interval_ms` គ្រប់គ្រង interval រវាងការ write ការប្រើប្រាស់ទៅ TiKV ផ្នែក background ដើម (default) 60 វិនាទី ។ query ពិនិត្យពេលវេលា CPU តាមក្រុមគណនាជា real-time ។ ការកំណត់ទាំងពីរដាច់ដោយឡែកពីគ្នា ។

គ្រឿងទុកទិន្នន័យសេវា aggregate CPU nanoseconds របស់ thread តាម user ID ដែលស្ថិរភាព user ដែលមិនអាចកំណត់អត្តសញ្ញាណបញ្ជាក់ដាច់ដោយឡែក ។ Storage គណនាតាមការផ្លាស់ប្តូរ net ក្នុង local របស់ process នីមួយៗ ពិនិត្យម្តងមួយនាទីថាតើការប្រែប្រួលដល់ 128 MB ឬអត់ បំណែក rest រង់ចាំម៉ោង on the hour UTC ម្តង់ទើប submit ។ គ្រឿងទុកទិន្នន័យ directory បរិវត្តិ និង query ការប្រើប្រាស់មិនប្រើ billing queue ទេ ។ ស្ថិតិ diagnostic ដែលបង្ហាញតាម role នៅផ្នែកគ្រប់គ្រងមិន write ទៅគ្រឿងទុកទិន្នន័យគិតថ្លៃទេ ។

collector តែមួយ combine increment របស់បរិវត្តិម្ត្បង ចាប់ផ្តើមរាប់ពេលវេលាពេលទទួលបាន item ដំបូង ។ ការ query ជាបន្តបន្ទាត់មិន delay ការ submit ទេ ។ ពេលអត់សកម្មមិន write ការប្រើប្រាស់ database ទេ ។ node នីមួយៗនៃ engine នីមួយៗ update submit progress ត្រឹមតែពេល on the hour ។ ពេល item ដែលរង់ចាំ write ដល់ពាក់កណ្តាល capacity ឬ explicit flush ឬ normal shutdown ឧបត្ថម្ភ (try) submit ឆាប់ ។ ការ flush មួយដង split តាម keyspace គោលដៅ បើមិនជោគជ័យ reuse លេខ batch ដើម្បី retry ។

សេវា PostgreSQL ដែលមាន event loop តែមួយ ប្រមូល increment រាល់ 10 វិនាទីជាមួយ heartbeat និងពិនិត្យថាដល់ពេល ឬទេ ។ ក្នុងការកំណត់ដើម increment ដែល just miss heartbeat អាចត្រូវរង់ចាំប្រហែល 70 វិនាទីមុននឹងចាប់ផ្តើម write ។ សេវា multi-core បង្កើត (wake up) collector ពេលទទួល increment ។

ពេល shutdown សេវា multi-core PostgreSQL រង់ចាំ work core បញ្ចប់ និងទទួល increment ដែលនៅសល់ ។ Valkey រង់ចាំ writer ចុះឈ្មោះ (register) មុនពេលបើកស្តាប់ (listen) សេវា ពេល shutdown ធម្មតារង់ចាំអតិបរមា 1 វិនាទីដើម្បី drain queue ។ បើ timeout ព្រលឹម មិនបញ្ឈប់ (still) ឧបត្ថម្ភ submit ទិន្នន័យដែលទទួលបាន ហើយរក្សាស្ថានភាពដែលខ្វះ report ។ បើ process exit មិនធម្មតា អាចបាត់ increment ដែលមិនទាន់ submit ។ ការកាត់បន្ថយ interval អាចកាត់បន្ថយ risk window ពេលដំណើរការធម្មតា ប៉ុន្តែក៏បង្កើនចំនួន write ផងដែរ ។

## ការ publish ការប្រើប្រាស់ក្នុងមួយ database

កម្មវិធី (trusted) ផ្នែក background ហៅ (call) `server::ledger::publish_database` ផ្តល់ storage ការប្រើប្រាស់ក្នុង keyspace សេវា ការ connect ទៅគ្រឿងទុកទិន្នន័យគិតថ្លៃ receipt ដែលបានផ្ទៀងផ្ទាត់តាម directory រឿងបើក database និង `end_hour` ។ database នីមួយៗត្រូវបានដំណើរការដោយ job publish មួយតាមលំដាប់ពេលវេលា ។ ការ query ធម្មតាមិន connect ទៅគ្រឿងទុកទិន្នន័យគិតថ្លៃទេ ។

- `end_hour` ជាម៉ោងកាត់ (cutoff) ដែលមិនរាប់បញ្ចូលក្នុង statistics ។ សរុបតាមខែធម្មជាតិ UTC ។ ម៉ោង 0 ថ្ងៃទី 1 ខែក្រោយប្រើសម្រាប់ close of account ខែមុន ។
- អាន progress នៃ node ដោយស្វ័យប្រវត្តិពី snapshot របស់ TiKV នៃ engine សេវា ។ Node ក្នុងកំណត់ (registering) សកម្ម និងខ្វះ report រួមចូលក្នុងការផ្ទៀងផ្ទាត់ ។ បើ cutoff time របស់ request លើសពី confirmation time របស់ node យឺតបំផុត បដិសេធការ publish ។ ប្រើ `TiKvUsageStore::source_progress` ដើម្បីស្វែងរកមូលហេតុ ។ ការ background auto-scheduling និងការ repair ការខ្វះ report នៅស្ថិតក្នុងគម្រោង (pending integration) ។
- user ដើម (default) រក្សាតម្លៃ 0 ទោះបីជាអត់សកម្មក៏ដោយ ។ ការប្រើប្រាស់ដែល unassigned បញ្ជាក់ដាច់ដោយឡែកជា user ID 0 ។ ការ aggregate ពេញ database និង detail មកពីការអានតែម្តង មិនអាច charge រាល់វិក្កយភាព (duplicate) បានទេ ។ បើការ publish មិនជោគជ័យ ក៏ retry batch ដដែលជាមុនសិន ។

ដំណើរការ `./app/admin/test.sh --ledger` នៅឈុតដើមនៃ repository។ ត្រូវការ Docker test image, `valkey-server` និង `valkey-cli`។ អាចកំណត់ផ្លូវ program ដោយប្រើ `VALKEY_SERVER`។ Script ចាប់ផ្តើម TiKV និង Valkey បណ្តោះពេល verify ការ replay ពីរ node, ទំហំសមត្ថភាពរវាងខែ, ការបដិសេធខ្វះរាយការណ៍ និងការស្វែងរក read-only រួចសម្អាតក្រោយពេលចេញ។ ការកំណត់ `ANYDB_TEST_PD` នឹង reuse external test cluster ហើយរក្សា test data ក្នុងនោះ។

## រក្សាសុពលភាពការប្រមូលផ្ទៃក្នុង Valkey

ដំណើរការ `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` ពិនិត្យថា បន្ទាប់ពី restart តើ backlog tasks អាចសម្អាតអស់បានទេ បន្ទាប់ពីរដ្ឋាបរិច្ឆេកមួយឆ្លើយកាត់ limit តើអាចបន្តភ្លាមៗបានទេ ហើយពេល idle តើអាចបញ្ឈប់ scan បានទេ។ ទិន្នន័យជួសតូច លុប per-key ទិន្នន័យជួសធំ អាច merge ប្រមូល។ តេសក្សនពិនិត្យ queue ដែលត្រូវប្រមូល មិនអាចសន្និដ្ឋានចំនួន tasks ដែលបានដំណើរការ ឬ storage usage ចេញពីចំនួនលុប overall។

## ចំណុចគ្រប់គ្រង

- `GET /healthz`៖ ពិនិត្យភាពត្រេដល់សម្រេច ត្រឡប់ `ok`។
- `GET /livez`៖ ពិនិត្យភាពរស់ ត្រឡប់ `ok`។
- `GET /metrics`៖ អត្ថបទ Prometheus រួមមាន ចំនួនតភ្ជាប់ កាលពេល TSO TiKV `slow_score` កាលពេល CDC ការ flush bill ការ fallback paging/bucket ការដោះស្រាយឃុណ ការ retry Region និងកាលពេល replication។ ចំនួនតភ្ជាប់ និងចំនួន request មកពី counter ជាក់ស្តែងនៃ worker ហើយវាតែងប្រែប្រួលភ្លាមៗបន្ទាប់ពី query។

ក្នុងក្នុងការតភ្ជាប់គ្រប់គ្រងម្តងមួយៗត្រូវបានដំណើរការក្នុង task ដាច់ដោយឡែក ការស្តើស request header មាន timeout ចំនួន concurrent មានដែនកំណត់ ក្នុងក្នុងការស្តើសមិនអាចរាំងស្ទះ `/metrics` `/healthz` ឬ `/livez` បានទេ។

## បណ្តាញ និង kernel

listener ត្រូវបានបើកដើម្បីប្រើ `SO_REUSEPORT` និង `TCP_DEFER_ACCEPT` ហើយកំណត់ keep-alive និង `TCP_USER_TIMEOUT` ដោយប្រើបាច់ខ្លាំង។ ពឹងផ្សងលើការកែតម្រូវដោយស្វ័យប្រវត្តិ sysctl សម្រាប់ `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` ប៉ុន្តែមិនកំណត់ `SO_RCVBUF` ទេ ដើម្បីមិនបិទការកែតម្រូវដោយស្វ័យប្រវត្តិរបស់ receive window។
