# anydbd

`anydbd` ជា daemon សេវាកម្មរបស់ anydb៖ ភ្ជាប់ PostgreSQL listener លើ `N` worker core ដោយ Infrastructure core ឯករាជ្យទទួលខុសត្រូវពី catalog CDC, GC និងការគណនា ហើយផ្តល់ Prometheus admin endpoint ក្នុងពេលដើរ។

វាផ្តោតទៅរកសក្តានុពមួយដែលត្រូវការប្រតិបត្តិសេវា PostgreSQL ឆ្លើងស៊ីស្មានសម្រាប់ពហុ tenant នៅលើម៉ាស៊ីនតែមួយ ឬក្នុង container។ Worker core មួយម្តង់ភ្ជាប់ `SO_REUSEPORT` listener របស់វា គ្មានការប្រព្រឹត្តពីកណ្តាល។ Session មួយម្តង់ស្ថិតនៅ core តែមួយ។

ការចាប់ផ្តើម cluster ពិត តាមរយៈ `server::run_topology`៖ ដោយ `anydb::run_topology` បង្កើត bind topology `N + 1` (Infrastructure core + worker core) worker core មួយម្តង់ភ្ជាប់ listener របស់វា worker core ទីមួយទទួលខុសត្រូវ admin endpoint ផងដែរ។ ការកំណត់ `--mock` នៅតែតាម single-thread `serve` សម្រាប់ deterministic test ដើរផ្ទាល់។

ពេលបើក engine feature មួយច្រើនក្នុងពេលដើរ worker core តែមួយ ក្រៅពីភ្ជាប់ PostgreSQL listener នឹងភ្ជាប់ default port សម្រាប់ engine ផ្សេងទៀតតាម `EngineModuleSpi` descriptor (MariaDB `3306`, Oracle `1521`, Valkey `6379`) protocol ទាំងអស់ចែករក្សា `hio` event loop តែមួយ។ Protocol processing របស់ engine ក្រៅពី PostgreSQL ត្រូវបានភ្ជាប់ដោយ service crate របស់វាជាការក្រោយ ការរៀបចំបច្ចុប្បន្នទទួលខុសត្រូវពីការស្តាប់ ចំនួន worker core និង graceful shutdown។

Feature `pg` បើក Wire service និង admin endpoint ក្នុងពេលដើរ។ ពេលបើក `mariadb`, `oracle` ឬ `valkey` តែមួយ `serve` ភ្ជាប់ default port របស់ engine ដែលត្រូវគ្នា មិនមាន admin endpoint។ Feature តែមួយម្តង់អាច compile ដាច់ដោយឡែក មិនទាញយក protocol stack ដែលមិនពាក់ព័ន្ធ។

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
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` ប្រើ in-process deterministic cluster សម្រាប់ development និង integration test។ មិនប្រើ parameter នេះ គេរឿ `--pd-endpoint-li` ដោយ PD resolve keyspace, discover store និងបង្កើត TiKV client ពិត។

បង្ហប់ process ប្រើ `SIGTERM` ឬ `SIGINT`៖ សេវាបង្ហប់ accept connection ថ្មី idle connection ទទួល `FATAL 57P01` រួច close  session ដែលនៅ active រង់ចាំចំណោច `--shutdown-grace-ms` បើ timeout គេ rollback តាម cancellation token និង reclaim។

`anydb_conn{state="active"|"idle"}` នៃ `/metrics` មកពី `ServerStat` ម្តង់ ឆ្លុះ session បច្ចុប្បន្ន និង parked connection count មិនមែន statement execution count។

## Command line

- `--config <PATH>`៖ រឿ `.nt` config file។
- `--keyspace <NAME>`៖ ឈ្មោះ keyspace សម្រាប់ API v2 ដោយខ្លួនឯង `anydb`។
- `--keyspace-id <24-BIT>`៖ អត្តសញ្ញាណ keyspace ដោយច្បាស់។
- `--auto-create-keyspace <true|false>`៖ បើ keyspace ខ្វាត គេ create តាម PD API v2 ដោយខ្លួនឯងបើក។ បើ `false` ច្បាស់ គេ override តម្លៃដោយខ្លួនឯង។
- `--worker-core-cnt <N>`៖ ចំនួន SQL worker core ម៉្យាង់មួយ Infrastructure core។
- `--pin-cpu-li <0,2,4>`៖ CPU bind list ដោយច្បាស់។
- `--default-tenant-timeout <MS>`៖ ម៉ូដឺល timeout សម្រាប់ `CREATE TENANT` ដោយខ្លួនឯង `0` មានន័យមិនកំណត់។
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
- `--mock`៖ ប្រើ in-process deterministic cluster។

អាទិភាពកំណត់ថា៖ command line > ឯកសារ `.nt` > តម្លៃដើមក្នុងកម្មវិធី។

## ឯកសារកំណត់រចនាបថ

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

`autoid.max_entries` និង `autoid.max_entry` ទាំងពីរអាចប្រើបាន ហើយមានតម្លៃសម្បូរគ្នា។

`default_tenant_timeout` ប៉ះពាល់តែដំណាក់កាលបង្កើតពេល `CREATE TENANT` មិនបានផ្តល់កម្រិតច្បាស់លាស់ មិនមែនជាដែនខាងលើក្នុងដំណាក់កាលដំណើរការទេ។

## ចំណុចគ្រប់គ្រង

- `GET /healthz`៖ ពិនិត្យភាពត្រេដល់សម្រេច ត្រឡប់ `ok`។
- `GET /livez`៖ ពិនិត្យភាពរស់ ត្រឡប់ `ok`។
- `GET /metrics`៖ អត្ថបទ Prometheus រួមមាន ចំនួនតភ្ជាប់ កាលពេល TSO TiKV `slow_score` កាលពេល CDC ការ flush bill ការ fallback paging/bucket ការដោះស្រាយឃុណ ការ retry Region និងកាលពេល replication។ ចំនួនតភ្ជាប់ និងចំនួន request មកពី counter ជាក់ស្តែងនៃ worker ហើយវាតែងប្រែប្រួលភ្លាមៗបន្ទាប់ពី query។

ក្នុងក្នុងការតភ្ជាប់គ្រប់គ្រងម្តងមួយៗត្រូវបានដំណើរការក្នុង task ដាច់ដោយឡែក ការស្តើស request header មាន timeout ចំនួន concurrent មានដែនកំណត់ ក្នុងក្នុងការស្តើសមិនអាចរាំងស្ទះ `/metrics` `/healthz` ឬ `/livez` បានទេ។

## បណ្តាញ និង kernel

listener ត្រូវបានបើកដើម្បីប្រើ `SO_REUSEPORT` និង `TCP_DEFER_ACCEPT` ហើយកំណត់ keep-alive និង `TCP_USER_TIMEOUT` ដោយប្រើបាច់ខ្លាំង។ ពឹងផ្សងលើការកែតម្រូវដោយស្វ័យប្រវត្តិ sysctl សម្រាប់ `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` ប៉ុន្តែមិនកំណត់ `SO_RCVBUF` ទេ ដើម្បីមិនបិទការកែតម្រូវដោយស្វ័យប្រវត្តិរបស់ receive window។
