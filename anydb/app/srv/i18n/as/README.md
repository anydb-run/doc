# anydbd

`anydbd` হৈছে anydb-ৰ ছাৰ্ভিচ ডেমন: ই `N`টা কাৰ্যকৰী কোৰত PostgreSQL লিছেনাৰ বেণ্ড কৰে, স্বতন্ত্ৰ Infra কোৰে catalog CDC, GC আৰু বিলিং বহন কৰে, লগতে Prometheus মেনেজমেণ্ট এণ্ডপইণ্টো প্ৰদান কৰে।

ইয়াৰ লক্ষ্য হৈছে এটা মেচিন বা কণ্টেইনাৰত একাধিক টেনেণ্টৰ PostgreSQL-অনুকূল সেৱা চলোৱাৰ পৰিস্থিতি। প্ৰতিটো কাৰ্যকৰী কোৰে নিজৰ `SO_REUSEPORT` লিছেনাৰ বেণ্ড কৰে; কোনো কেন্দ্ৰীয় স্কিডিউলাৰ নাই, আৰু প্ৰতিটো ছেশ্যন কেৱল এটা কোৰৰ অন্তৰ্গত।

বাস্তৱ ক্লাষ্টাৰ আৰম্ভ কৰোঁতে `server::run_topology` ব্যৱহাৰ কৰা হয়: `anydb::run_topology`-এ `N + 1`টা বেণ্ডিং টপ'লজি (Infra কোৰ + কাৰ্যকৰী কোৰ) সৃষ্টি কৰে, প্ৰতিটো কাৰ্যকৰী কোৰে নিজৰ লিছেনাৰ বেণ্ড কৰে, আৰু প্ৰথম কাৰ্যকৰী কোৰে মেনেজমেণ্ট এণ্ডপইণ্টো বহন কৰে। `--mock` কনফিগাৰেচনে তথাপিও একক-থ্ৰেড `serve` ব্যৱহাৰ কৰে, যিয়ে নিৰ্ধাৰিত পৰীক্ষা পোনপটীয়াকৈ চালনা কৰিবলৈ সুবিধা কৰে।

একাধিক ইঞ্জিন সুবিধা একেলগে সক্ৰিয় কৰিলে, একে কাৰ্যকৰী কোৰে PostgreSQL লিছেনাৰ বেণ্ড কৰাৰ উপৰি `EngineModuleSpi` ডেস্ক্ৰিপ্টৰ অনুসৰি বাকী ইঞ্জিনসমূহৰ বাবে ডিফ'ল্ট প'ৰ্টো বেণ্ড কৰে (MariaDB `3306`, Oracle `1521`, Valkey `6379`); সকলো প্ৰ'ট'কলে একেটা `hio` ইভেণ্ট লুপ ভাগ কৰে। PostgreSQL-বহিৰ্ভূত ইঞ্জিনৰ প্ৰ'ট'কল প্ৰক্ৰিয়াকৰণ সংশ্লিষ্ট ছাৰ্ভিচ crate-সমূহে পৰৱৰ্তী সময়ত সংযোগ কৰিব; বৰ্তমানৰ এছেম্বলি কেৱল লিছেনিং, কাৰ্যকৰী কোৰৰ সংখ্যা আৰু সৌম্য বন্ধকৰণৰ বাবে দায়বদ্ধ।

`pg` সুবিধা সক্ৰিয় কৰিলে Wire সেৱা আৰু মেনেজমেণ্ট এণ্ডপইণ্ট—দুয়োটাই একেলগে সক্ৰিয় হয়; কেৱল `mariadb`, `oracle` বা `valkey` সক্ৰিয় কৰিলে `serve`-এ কেৱল সংশ্লিষ্ট ইঞ্জিনৰ ডিফ'ল্ট প'ৰ্ট বেণ্ড কৰে আৰু মেনেজমেণ্ট এণ্ডপইণ্ট উপলব্ধ নহয়। প্ৰতিটো একক সুবিধা স্বতন্ত্ৰভাৱে কম্পাইল কৰিব পাৰি আৰু ই পৰস্পৰৰ সৈতে অপ্ৰাসংগিক প্ৰ'ট'কল ষ্টেক আনি নেন।

## কাষ্টম প্লাগইন

`ServerApp`-এ ডিফ'ল্টভাৱে বৰ্তমান সক্ৰিয় সুবিধাৰ অন্তৰ্গত সকলো বিল্ট-ইন এক্সটেণচন লোড কৰে আৰু তাৰ ওপৰত কাষ্টম এক্সটেণচনো যোগ কৰিব পাৰে। স্টেটবিহীন প্লাগইনসমূহ `with_auto_plugin`-এ আৰম্ভণিৰ সময়ত স্বয়ংক্ৰিয়ভাৱে ইনষ্টল কৰে; `with_plugin`-এ কেৱল এক্সটেণচনটো ৰেজিষ্টাৰ কৰে আৰু `CREATE EXTENSION`-ৰ অপেক্ষা কৰে:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "কাষ্টম এক্সটেণচনৰ উদাহৰণ")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

`Rc`, `Cell` আদি কোৰ-অভ্যন্তৰীণ স্টেট ৰখা প্লাগইনৰ বাবে `with_plugin_factory` বা `with_auto_plugin_factory` ব্যৱহাৰ কৰা হয়; ফেক্টৰী ক্ল'জ কোৰসমূহৰ মাজত প্ৰেৰণ কৰা হয়, প্লাগইন ইনষ্টেন্সটোৱে `Send` প্ৰয়োজন নকৰে, প্ৰতিটো কাৰ্যকৰী কোৰে ইয়াক পুনৰ সৃষ্টি কৰে:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

সম্পূৰ্ণ উদাহৰণৰ বাবে `examples/custom_plugin.rs` চাওক।

প্ৰয়োজন নথকা বিল্ট-ইন এক্সটেণচন `Cargo.toml`-ত কাটি আঁতৰাব পাৰি, একে সময়তে প্ৰয়োজনীয় ইঞ্জিন সুবিধাসমূহ ৰাখিব পাৰি:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`-ৰ মাজৰ যিবোৰ সক্ৰিয় কৰা হয়, কেৱল সেইবোৰহে বিল্ডত অন্তৰ্ভুক্ত হ'ব; সক্ৰিয় নকৰা এক্সটেণচন আৰু সেইবোৰৰ নিৰ্ভৰশীলতাবোৰ বাইনাৰীত অন্তৰ্ভুক্ত নহ'ব।

## বিল্ড আৰু ৰান

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock`-এ প্ৰচেছ-অভ্যন্তৰীণ নিৰ্ধাৰিত ক্লাষ্টাৰ ব্যৱহাৰ কৰে, যি বিকাশ আৰু ইণ্টিগ্ৰেচন পৰীক্ষাৰ বাবে উপযুক্ত। এই পাৰামিটাৰ নথকাৰ ক্ষেত্ৰত `--pd-endpoint-li` পঢ়ি PD-ৰ জৰিয়তে keyspace পাৰ্স কৰা হয়, store আৱিষ্কাৰ কৰা হয় আৰু বাস্তৱ TiKV ক্লায়েণ্ট স্থাপন কৰা হয়।

প্ৰচেছ বন্ধ কৰিবলৈ `SIGTERM` বা `SIGINT` ব্যৱহাৰ কৰা হয়: সেৱাৰে নতুন কানেকচন গ্ৰহণ কৰা বন্ধ হয়, নিষ্ক্ৰিয় কানেকচনসমূহে `FATAL 57P01` পোৱাৰ পিছত বন্ধ হয়; এতিয়াও সক্ৰিয় ছেশ্যনসমূহে সৰ্বাধিক `--shutdown-grace-ms` সময় অপেক্ষা কৰে, আৰু টাইমআউটৰ পিছত এবৰ্ট টোকেনৰ জৰিয়তে ৰোলবেক কৰি সম্পদ পুনৰুদ্ধাৰ কৰা হয়।

`/metrics`-ৰ `anydb_conn{state="active"|"idle"}` প্ৰতিটো `ServerStat`ৰ পৰা লোৱা হয় আৰু ই বৰ্তমানৰ ছেশ্যন আৰু ৰখাই দিয়া কানেকচনৰ সংখ্যা প্ৰতিফলিত কৰে; ই কোৱাৰী নিষ্পাদনৰ গণনা নহয়।

## কমাণ্ড লাইন

- `--config <PATH>`: `.nt` কনফিগাৰেচন ফাইল পঢ়ে।
- `--keyspace <NAME>`: API v2 keyspace-ৰ নাম; ডিফ'ল্ট `anydb`।
- `--keyspace-id <24-BIT>`: স্পষ্ট keyspace আইডি।
- `--auto-create-keyspace <true|false>`: keyspace অনুপস্থিত থাকিলে PD API v2-ৰ জৰিয়তে সৃষ্টি কৰা হয়; ডিফ'ল্টভাৱে সক্ৰিয়, কিন্তু স্পষ্টভাৱে `false` দিলে ডিফ'ল্ট মান অতিক্ৰম কৰে।
- `--worker-core-cnt <N>`: SQL কাৰ্যকৰী কোৰৰ সংখ্যা; ইয়াৰ উপৰি 1টা Infra কোৰ থাকে।
- `--pin-cpu-li <0,2,4>`: স্পষ্ট CPU বেণ্ডিং তালিকা।
- `--default-tenant-timeout <MS>`: `CREATE TENANT` সৃষ্টি সময়ৰ টেমপ্লেট; ডিফ'ল্ট `0` অৰ্থাৎ কোনো সীমা নাই।
- `--tls-mode <disabled|allow|require>`: ট্ৰান্সমিচন সুৰক্ষা মোড; স্পষ্টভাৱে `disabled` দিলে ছেৰ্টিফিকেটে ইয়াক `allow`লৈ পৰিৱৰ্তন নকৰে।
- `--tls-cert <PATH>` / `--tls-key <PATH>`: ছাৰ্ভাৰ ছেৰ্টিফিকেট আৰু ব্যক্তিগত কী।
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: প্লেইনটেক্সট আৰু স্বতন্ত্ৰ TLS লিছেনিং ঠিকনা; দুয়োটা একেলগে কাৰ্যকৰী হয়।
- `--admin-listen <ADDR>`: মেনেজমেণ্ট এণ্ডপইণ্টৰ ঠিকনা; ডিফ'ল্ট `127.0.0.1:9187`।
- `--pg-port <PORT>`: স্থানীয় socket ফাইলৰ নামত ব্যৱহৃত প'ৰ্ট।
- `--uds-dir <DIR>`: স্থানীয় socket ডাইৰেক্টৰী; সেট কৰিলে অতিৰিক্তভাৱে `.s.PGSQL.<port>`-তো লিছেন কৰে।
- `--shutdown-grace-ms <MS>`: বন্ধকৰণৰ কোমল সময়সীমা; ডিফ'ল্ট `30000`।
- `--grpc-compression <none|gzip>` আৰু `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC কম্প্ৰেছন।
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID কেছ।
- `--pd-endpoint-li <A,B>`: কমাৰে পৃথক কৰা PD ঠিকনা।
- `--mock`: প্ৰচেছ-অভ্যন্তৰীণ নিৰ্ধাৰিত ক্লাষ্টাৰ ব্যৱহাৰ কৰে।

অগ্ৰাধিকাৰ ক্ৰম স্থিৰ: কমাণ্ড লাইন > `.nt` ফাইল > অন্তৰ্নিহিত ডিফল্ট।

## কনফিগাৰেচন ফাইল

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

`autoid.max_entries` আৰু `autoid.max_entry`—দুয়োটাই ব্যৱহাৰ কৰিব পাৰি; দুয়োটা সমতুল্য।

`default_tenant_timeout`-এ কেৱল `CREATE TENANT`-ত স্পষ্টভাৱে সীমা নিদিয়াৰ ক্ষেত্ৰত সৃষ্টিৰ সময়ৰ টেমপ্লেটত প্ৰভাৱ পেলায়; ই ৰানটাইমৰ কঠোৰ সৰ্বোচ্চ সীমা নহয়।

## পৰিচালনা এণ্ডপইণ্ট

- `GET /healthz`: ৰেডিনেছ চেক; `ok` ঘূৰাই দিয়ে।
- `GET /livez`: লাইভনেছ চেক; `ok` ঘূৰাই দিয়ে।
- `GET /metrics`: Prometheus টেক্সট; ইয়াত সংযোগৰ সংখ্যা, TSO বিলম্ব, TiKV-ৰ `slow_score`, CDC বিলম্ব, বিলিং ফ্লাছ, paging/bucket ৰোলবেক, লক পাৰ্চিং, Region ৰিট্ৰাই আৰু ৰেপ্লিকেচন বিলম্ব অন্তৰ্ভুক্ত। সংযোগৰ সংখ্যা আৰু অনুৰোধৰ গণনা কৰ্ম-কোৰৰ ৰিয়েল-টাইম কাউণ্টাৰৰ পৰা আহে; কুৱেৰী কৰাৰ পিছতেই সেইবোৰ সংখ্যা সলনি হয়।

প্ৰতিটো পৰিচালনা এণ্ডপইণ্ট সংযোগ স্বতন্ত্ৰ টাস্কত প্ৰক্ৰিয়াকৃত হয়; ৰিড ৰিকুৱেষ্ট হেডাৰৰ টাইমআউট আছে আৰু সমকালীন সংযোগৰ সংখ্যাৰো সৰ্বাধিক সীমা আছে। ধীৰ ক্লায়েণ্টে `/metrics`, `/healthz` বা `/livez`-ক ব্লক কৰিব নোৱাৰে।

## নেটৱৰ্ক আৰু কাৰ্নেল

লিছেনাৰে `SO_REUSEPORT` আৰু `TCP_DEFER_ACCEPT` সক্ৰিয় কৰে আৰু সংযোগসমূহৰ বাবে keep-alive তথা সৰ্বোচ্চ প্ৰচেষ্টাৰ ভিত্তিত `TCP_USER_TIMEOUT` সেট কৰে। ই কেৱল `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl-ৰ স্বয়ংক্ৰিয় টিউনিংৰ ওপৰত নিৰ্ভৰ কৰে; `SO_RCVBUF`-ক ক্লেম্প নকৰে, যাতে ৰিচিভ ৱিণ্ডোৰ স্বয়ংক্ৰিয় টিউনিং বন্ধ নহয়।
