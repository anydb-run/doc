# anydbd

`anydbd` হলো anydb-এর সার্ভিস ড্যামন: এটি `N`টি ওয়ার্ক কোরে PostgreSQL লিসেনার বাইন্ড করে, স্বতন্ত্র Infra কোরে catalog CDC, GC এবং বিলিং পরিচালনা করে, একই সঙ্গে Prometheus ম্যানেজমেন্ট এন্ডপয়েন্টও সরবরাহ করে।

এটি এমন পরিস্থিতির জন্য যেখানে একটি মেশিন বা কনটেইনারে একাধিক টেন্যান্টের PostgreSQL-সামঞ্জস্যপূর্ণ সার্ভিস চালানো প্রয়োজন। প্রতিটি ওয়ার্ক কোর নিজস্ব `SO_REUSEPORT` লিসেনারের সঙ্গে বাইন্ড হয়; কোনো কেন্দ্রীয় শিডিউলার নেই, এবং প্রতিটি সেশন কেবল একটি কোরের অন্তর্গত।

বাস্তব ক্লাস্টার স্টার্টআপে `server::run_topology` ব্যবহৃত হয়: `anydb::run_topology` একটি `N + 1` বাইন্ডিং টপোলজি (Infra কোর + ওয়ার্ক কোর) তৈরি করে। প্রতিটি ওয়ার্ক কোর নিজস্ব লিসেনারের সঙ্গে বাইন্ড হয়, আর প্রথম ওয়ার্ক কোরটি ম্যানেজমেন্ট এন্ডপয়েন্টও বহন করে। `--mock` কনফিগারেশন এখনও সিঙ্গেল-থ্রেড `serve` ব্যবহার করে, যা নির্ধারক পরীক্ষায় সরাসরি চালানোর জন্য উপযোগী।

একাধিক ইঞ্জিন ফিচার একই সঙ্গে সক্রিয় করলে, একই ওয়ার্ক কোর PostgreSQL লিসেনার বাইন্ড করার পাশাপাশি `EngineModuleSpi` ডেস্ক্রিপ্টর অনুযায়ী অন্যান্য ইঞ্জিনের জন্য ডিফল্ট পোর্টও বাইন্ড করে (MariaDB `3306`, Oracle `1521`, Valkey `6379`)। সব প্রোটোকল একই `hio` ইভেন্ট লুপ ভাগ করে নেয়। অ-PostgreSQL ইঞ্জিনের প্রোটোকল প্রসেসিং পরে সংশ্লিষ্ট সার্ভিস ক্রেটগুলোর মাধ্যমে যোগ করা হবে; বর্তমান অ্যাসেম্বলিটি কেবল লিসেনিং, ওয়ার্ক কোরের সংখ্যা এবং মসৃণ শাটডাউনের দায়িত্ব পালন করে।

`pg` ফিচার সক্রিয় করলে Wire সার্ভিস এবং ম্যানেজমেন্ট এন্ডপয়েন্ট—উভয়ই সক্রিয় হয়; কেবল `mariadb`, `oracle` বা `valkey` সক্রিয় করলে `serve` শুধু সংশ্লিষ্ট ইঞ্জিনের ডিফল্ট পোর্ট বাইন্ড করে এবং ম্যানেজমেন্ট এন্ডপয়েন্ট অলব্ধ থাকে। প্রতিটি একক ফিচার স্বাধীনভাবে কম্পাইল করা যায় এবং অসংশ্লিষ্ট প্রোটোকল স্ট্যাক অন্তর্ভুক্ত করে না।

## কাস্টম প্লাগইন

`ServerApp` ডিফল্টভাবে বর্তমানে সক্রিয় ফিচারের সব বিল্ট-ইন এক্সটেনশন লোড করে এবং এর ওপর কাস্টম এক্সটেনশনও যোগ করা যায়। স্টেটলেস প্লাগইন `with_auto_plugin` দ্বারা স্টার্টআপের সময় স্বয়ংক্রিয়ভাবে ইনস্টল হয়; `with_plugin` কেবল এক্সটেনশনটি রেজিস্টার করে এবং `CREATE EXTENSION`-এর অপেক্ষায় থাকে:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "কাস্টম এক্সটেনশনের উদাহরণ")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

`Rc`, `Cell` ইত্যাদির মতো কোর-অভ্যন্তরীণ স্টেট ধারণকারী প্লাগইনের জন্য `with_plugin_factory` বা `with_auto_plugin_factory` ব্যবহার করা হয়। ফ্যাক্টরি ক্লোজারটি কোরের মধ্যে পাঠানো হয় এবং প্লাগইন ইনস্ট্যান্সের নিজের `Send` বাস্তবায়নের প্রয়োজন হয় না; প্রতিটি ওয়ার্ক কোর এটি পুনরায় তৈরি করে:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

পূর্ণাঙ্গ উদাহরণের জন্য `examples/custom_plugin.rs` দেখুন।

অপ্রয়োজনীয় বিল্ট-ইন এক্সটেনশন `Cargo.toml` থেকে বাদ দেওয়া যায়, একই সঙ্গে প্রয়োজনীয় ইঞ্জিন ফিচারগুলো রেখে দেওয়া যায়:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` বা `hstore`-এর মধ্যে যেগুলো সক্রিয় করা হবে, শুধু সেগুলোই কম্পাইল করে অন্তর্ভুক্ত করা হবে; অসক্রিয় এক্সটেনশন এবং সেগুলোর নির্ভরতা বাইনারিতে অন্তর্ভুক্ত হবে না।

## বিল্ড ও রান

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` প্রসেস-অভ্যন্তরীণ নির্ধারক ক্লাস্টার ব্যবহার করে, যা ডেভেলপমেন্ট এবং ইন্টিগ্রেশন পরীক্ষার জন্য উপযুক্ত। এই প্যারামিটার ছাড়া `--pd-endpoint-li` পড়ে, PD-এর মাধ্যমে keyspace বিশ্লেষণ করে, store খুঁজে পেয়ে এবং বাস্তব TiKV ক্লায়েন্ট তৈরি করে।

প্রসেস বন্ধ করতে `SIGTERM` বা `SIGINT` ব্যবহার করুন: সার্ভিস নতুন কানেকশন গ্রহণ বন্ধ করে দেয় এবং নিষ্ক্রিয় কানেকশনগুলো `FATAL 57P01` পাওয়ার পর বন্ধ হয়; সক্রিয় সেশনগুলো সর্বোচ্চ `--shutdown-grace-ms` সময় অপেক্ষা করে, সময়সীমা পার হলে অ্যাবর্ট টোকেনের মাধ্যমে রোলব্যাক করে এবং রিসোর্স পুনরুদ্ধার করে।

`/metrics`-এর `anydb_conn{state="active"|"idle"}` প্রতিটি `ServerStat` থেকে নেওয়া হয় এবং বর্তমান সেশন ও স্থগিত কানেকশনের সংখ্যা প্রতিফলিত করে; এটি স্টেটমেন্ট নির্বাহের সংখ্যা নয়।

## কমান্ড-লাইন

- `--config <PATH>`: `.nt` কনফিগারেশন ফাইল পড়া হয়।
- `--keyspace <NAME>`: API v2-এর keyspace নাম, ডিফল্ট `anydb`।
- `--keyspace-id <24-BIT>`: স্পষ্ট keyspace আইডেন্টিফায়ার।
- `--auto-create-keyspace <true|false>`: keyspace অনুপস্থিত থাকলে PD API v2-এর মাধ্যমে তৈরি করা হয়, ডিফল্ট সক্রিয়; স্পষ্ট `false` ডিফল্ট মান অতিক্রম করে।
- `--worker-core-cnt <N>`: SQL ওয়ার্কার কোরের সংখ্যা; এছাড়া আরও 1টি Infra কোর।
- `--pin-cpu-li <0,2,4>`: স্পষ্ট CPU বাইন্ডিং তালিকা।
- `--default-tenant-timeout <MS>`: `CREATE TENANT` তৈরির সময়ের টেমপ্লেট, ডিফল্ট `0` অর্থাৎ সীমাহীন।
- `--tls-mode <disabled|allow|require>`: ট্রান্সমিশন সুরক্ষা মোড; স্পষ্ট `disabled` সার্টিফিকেট জোদার মাধ্যমে `allow`-এ পরিবর্তন হবে না।
- `--tls-cert <PATH>` / `--tls-key <PATH>`: সার্ভার সার্টিফিকেট ও প্রাইভেট কী।
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: প্লেইনটেক্সট ও স্বতন্ত্র TLS লিসেন ঠিকানা; দুটি একই সঙ্গে কার্যকর থাকে।
- `--admin-listen <ADDR>`: অ্যাডমিন এন্ডপয়েন্ট ঠিকানা, ডিফল্ট `127.0.0.1:9187`।
- `--pg-port <PORT>`: লোকাল সোকেট ফাইলনামের পোর্ট।
- `--uds-dir <DIR>`: লোকাল সোকেট ডিরেক্টরি; সেট করলে অতিরিক্তভাবে `.s.PGSQL.<port>`-এ লিসেন করে।
- `--shutdown-grace-ms <MS>`: বন্ধ করার গ্রাস পিরিয়ড, ডিফল্ট `30000`।
- `--grpc-compression <none|gzip>` এবং `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC কম্প্রেশন।
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID ক্যাশ।
- `--pd-endpoint-li <A,B>`: কমা দ্বারা পৃথককৃত PD ঠিকানা।
- `--mock`: প্রসেস-অভ্যন্তরীণ নির্ধারক ক্লাস্টার ব্যবহার করা হয়।

অগ্রাধিকার স্থায়ীভাবে নির্ধারিত: কমান্ড-লাইন > `.nt` ফাইল > অন্তর্নিহিত ডিফল্ট।

## কনফিগারেশন ফাইল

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

`autoid.max_entries` এবং `autoid.max_entry`—দুটিই ব্যবহারযোগ্য, উভয় সমতুল্য।

`default_tenant_timeout` শুধু `CREATE TENANT`-এ স্পষ্টভাবে সীমা নির্ধারণ না করলে সৃষ্টির সময়ের টেমপ্লেটকে প্রভাবিত করে; এটি রানটাইমের কঠোর সর্বোচ্চ সীমা নয়।

## ব্যবস্থাপনা ইন্টারফেস

- `GET /healthz`: প্রস্তুততা পরীক্ষা, `ok` ফেরত দেয়।
- `GET /livez`: জীবিত থাকার পরীক্ষা, `ok` ফেরত দেয়।
- `GET /metrics`: Prometheus টেক্সট, যাতে সংযোগ সংখ্যা, TSO বিলম্ব, TiKV `slow_score`, CDC বিলম্ব, বিলিং ফ্লাশ, paging/bucket রোলব্যাক, লক রিজলিউশন, Region পুনঃপ্রয়াস ও প্রতিলিপি বিলম্ব অন্তর্ভুক্ত। সংযোগ সংখ্যা ও অনুরোধ গণনা কর্ম-কোরের রিয়েল-টাইম কাউন্টার থেকে আসে, কোয়েরির পরেই তা সঙ্গে সঙ্গে পরিবর্তিত হয়।

প্রতিটি ব্যবস্থাপনা সংযোগ স্বতন্ত্র টাস্কে প্রক্রিয়া করা হয়, রিকোয়েস্ট হেডার পড়ার জন্য টাইমআউট আছে, সমকালীন সংখ্যার সর্বোচ্চ সীমা আছে; ধীর ক্লায়েন্ট `/metrics`, `/healthz` বা `/livez`-কে ব্লক করবে না।

## নেটওয়ার্ক ও কার্নেল

লিসেনার `SO_REUSEPORT` ও `TCP_DEFER_ACCEPT` সক্রিয় করে এবং সংযোগের জন্য keep-alive ও সর্বোচ্চ প্রচেষ্টাভিত্তিক `TCP_USER_TIMEOUT` সেট করে। কেবল `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`-এর sysctl স্বয়ংক্রিয় টিউনিংয়ের ওপর নির্ভর করা হয়, `SO_RCVBUF` সীমাবদ্ধ করা হয় না, যাতে রিসিভ উইন্ডোর স্বয়ংক্রিয় টিউনিং বন্ধ না হয়।
