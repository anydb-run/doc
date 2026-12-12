# anydbd

`anydbd` သည် anydb ၏ service daemon ဖြစ်သည်：`N` ခုသော worker core များပေါ်တွင် PostgreSQL listener ကို bind လုပ်ပြီး သီးခြား Infra core က catalog CDC၊ GC နှင့် ငွေတွက်ချက်မှုတို့ကို ထမ်းဆောင်ကာ Prometheus admin endpoint ကိုလည်း တစ်ပြိုင်နက် ပံ့ပိုးပေးသည်။

၎င်းသည် single machine သို့မဟုတ် container အတွင်း multi-tenant PostgreSQL နှင့် ကိုက်ညီသော service များကို run ရန် လိုအပ်သည့် အခြေအနေများအတွက် ရည်ရွယ်သည်။ worker core တစ်ခုစီသည် မိမိ၏ `SO_REUSEPORT` listener ကို bind လုပ်ထားပြီး central scheduling မရှိပါ；session တစ်ခုစီသည် core တစ်ခုတည်းနှင့်သာ သက်ဆိုင်သည်။

အမှန်တကယ် cluster စတင်ခြင်းကို `server::run_topology` ဖြင့် လုပ်ဆောင်သည်：`anydb::run_topology` က `N + 1` bind topology (Infra core + worker core များ) ကို တည်ဆောက်ပြီး worker core တစ်ခုစီသည် မိမိ listener ကို bind လုပ်သည်။ ပထမဆုံး worker core သည် admin endpoint ကိုလည်း တစ်ပြိုင်နက် ထမ်းဆောင်သည်။ `--mock` configuration သည် deterministic စမ်းသပ်မှုများကို တိုက်ရိုက် drive လုပ်ရန် single-thread `serve` ကိုပင် ဆက်လက်အသုံးပြုသည်။

အင်ဂျင် feature များစွာကို တစ်ပြိုင်နက် enable လုပ်သည့်အခါ တစ်ခုတည်းသော worker core သည် PostgreSQL listener ကို bind လုပ်ခြင်းအပြင် `EngineModuleSpi` descriptor အရ ကျန်အင်ဂျင်များအတွက် default port များကိုလည်း bind လုပ်ပေးသည် (MariaDB `3306`၊ Oracle `1521`၊ Valkey `6379`)။ protocol အားလုံးသည် တစ်ခုတည်းသော `hio` event loop ကို မျှဝေသည်။ PostgreSQL မဟုတ်သော အင်ဂျင်များ၏ protocol ကိုင်တွယ်မှုကို သက်ဆိုင်ရာ service crate များက နောက်ပိုင်းတွင် ချိတ်ဆက်မည်ဖြစ်ပြီး လက်ရှိ assembly သည် listening၊ worker core အရေအတွက်နှင့် graceful shutdown တို့ကို တာဝန်ယူသည်။

`pg` feature သည် Wire service နှင့် admin endpoint ကို တစ်ပြိုင်နက် enable လုပ်သည်；`mariadb`၊ `oracle` သို့မဟုတ် `valkey` တစ်ခုတည်းကိုသာ enable လုပ်ပါက `serve` သည် သက်ဆိုင်ရာ အင်ဂျင်၏ default port ကိုသာ bind လုပ်ပြီး admin endpoint ကို အသုံးပြု၍မရပါ။ feature တစ်ခုစီကို သီးခြား compile လုပ်နိုင်ပြီး မသက်ဆိုင်သော protocol stack များကို အချင်းချင်း မဆွဲယူပါ။

## ကိုယ်ပိုင် plugin များ

`ServerApp` သည် လက်ရှိ feature များက enable လုပ်ထားသော built-in extension အားလုံးကို default အားဖြင့် load လုပ်ပြီး ၎င်းတို့အပေါ်တွင် custom extension များကို ထပ်ပေါင်းနိုင်သည်။ stateless plugin များကို `with_auto_plugin` ဖြင့် စတင်ချိန်တွင် အလိုအလျောက် install လုပ်ပြီး `with_plugin` ကမူ extension ကို register လုပ်ရုံသာလုပ်ကာ `CREATE EXTENSION` ကို စောင့်ဆိုင်းသည်：

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "ကိုယ်ပိုင် extension နမူနာ")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

`Rc`၊ `Cell` စသည့် core အတွင်း state များကို ကိုင်ဆောင်ထားသော plugin များအတွက် `with_plugin_factory` သို့မဟုတ် `with_auto_plugin_factory` ကို အသုံးပြုသည်။ factory closure သည် core များကြား ကူးသန်းပြီး plugin instance ကိုယ်တိုင်သည် `Send` မလိုအပ်ဘဲ worker core တစ်ခုစီက ပြန်လည်တည်ဆောက်သည်：

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

အပြည့်အစုံ နမူနာကို `examples/custom_plugin.rs` တွင် ကြည့်ပါ။

မလိုအပ်သော built-in extension များကို `Cargo.toml` တွင် ဖြတ်တောက်နိုင်ပြီး လိုအပ်သော အင်ဂျင် feature များကို ဆက်လက်ထိန်းသိမ်းထားနိုင်သည်：

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

`pg_trgm`၊ `pgcrypto`၊ `uuid_ossp`၊ `citext`၊ `unaccent`၊ `fuzzystrmatch`၊ `pgvector`၊ `hstore` တို့အနက် မည်သည့်အရာများကို enable လုပ်သည်ဆိုပါက ထိုအရာများကိုသာ compile ထည့်သွင်းမည်；enable မလုပ်ထားသော extension များနှင့် ၎င်းတို့၏ dependency များသည် binary ထဲသို့ မဝင်ပါ။

## တည်ဆောက်ခြင်းနှင့် လည်ပတ်ခြင်း

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` သည် process အတွင်း deterministic cluster ကို အသုံးပြုပြီး ဖွံ့ဖြိုးရေးနှင့် integration test များအတွက် သင့်လျော်သည်။ ဤ parameter မပါဘဲ run ပါက `--pd-endpoint-li` ကို ဖတ်ပြီး PD မှတစ်ဆင့် keyspace ကို ခွဲခြမ်းစိတ်ဖြာကာ store များကို ရှာဖွေပြီး တကယ့် TiKV client ကို တည်ဆောက်သည်။

process ကို ရပ်တန့်ရန် `SIGTERM` သို့မဟုတ် `SIGINT` ကို အသုံးပြုသည်：service သည် connection အသစ်များကို လက်ခံခြင်း ရပ်တန့်ပြီး idle connection များသည် `FATAL 57P01` ရရှိပြီးနောက် ပိတ်သွားသည်；ဆက်လက် active ဖြစ်နေသော session များသည် အများဆုံး `--shutdown-grace-ms` အထိ စောင့်ဆိုင်းပြီး အချိန်ကျော်လွန်ပါက abort token ဖြင့် rollback လုပ်ကာ ပြန်လည်ရယူသည်။

`/metrics` ရှိ `anydb_conn{state="active"|"idle"}` သည် `ServerStat` တစ်ခုစီမှ ယူပြီး လက်ရှိ session များနှင့် parked connection အရေအတွက်ကို ထင်ဟပ်စေသည်၊ statement လုပ်ဆောင်မှု အကြိမ်ရေကို မဟုတ်ပါ။

## ကွန်မန်းလိုင်း

- `--config <PATH>`：`.nt` configuration file ကို ဖတ်သည်။
- `--keyspace <NAME>`：API v2 keyspace အမည်၊ default မှာ `anydb`။
- `--keyspace-id <24-BIT>`：တိကျသော keyspace identifier။
- `--auto-create-keyspace <true|false>`：keyspace မရှိပါက PD API v2 မှတစ်ဆင့် ဖန်တီးသည်၊ default အားဖြင့် ဖွင့်ထားသည်；`false` ဟု တိကျစွာ သတ်မှတ်ပါက default တန်ဖိုးကို အစားထိုးသည်။
- `--worker-core-cnt <N>`：SQL worker core အရေအတွက်；ထို့အပြင် Infra core 1 ခု ရှိသည်။
- `--pin-cpu-li <0,2,4>`：CPU bind စာရင်းကို တိကျစွာ သတ်မှတ်သည်။
- `--default-tenant-timeout <MS>`：`CREATE TENANT` ဖန်တီးစဉ်ကာလ template၊ default `0` သည် ကန့်သတ်မရှိဟု ဆိုလိုသည်။
- `--tls-mode <disabled|allow|require>`：transport security mode；`disabled` ဟု တိကျစွာ သတ်မှတ်ထားပါက certificate pair က `allow` သို့ ပြောင်းလဲစေမည် မဟုတ်ပါ။
- `--tls-cert <PATH>` / `--tls-key <PATH>`：server certificate နှင့် private key။
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`：plaintext နှင့် သီးခြား TLS listen address များ；နှစ်ခုစလုံး တစ်ပြိုင်နက် အသက်ဝင်သည်။
- `--admin-listen <ADDR>`：admin endpoint address၊ default မှာ `127.0.0.1:9187`။
- `--pg-port <PORT>`：local socket file အမည်အတွင်းရှိ port။
- `--uds-dir <DIR>`：local socket directory；သတ်မှတ်ပါက `.s.PGSQL.<port>` ကိုပါ ထပ်မံ listen လုပ်သည်။
- `--shutdown-grace-ms <MS>`：shutdown grace period၊ default မှာ `30000`။
- `--grpc-compression <none|gzip>` နှင့် `--grpc-gzip-level`၊ `--grpc-compress-min-byte`၊ `--grpc-max-decode-byte`：TiKV gRPC compression။
- `--autoid-max-entries`၊ `--autoid-min-step`၊ `--autoid-max-step`၊ `--autoid-max-step-i32`၊ `--autoid-ttl-ms`：AutoID cache။
- `--pd-endpoint-li <A,B>`：comma ဖြင့် ခွဲထားသော PD address များ။
- `--mock`：process အတွင်း deterministic cluster ကို အသုံးပြုသည်။

အလေးအနက်အဆင့်ကို အမြဲသတ်မှတ်ထားသည်: command line > `.nt` ဖိုင် > အတွင်းပိုင်း စံသတ်မှတ်ချက်။

## ကိန်းရှင်ဖိုင်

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

`autoid.max_entries` နှင့် `autoid.max_entry` နှစ်ခုစလုံးကို အသုံးပြုနိုင်ပြီး နှစ်ခုသည် တန်းတူညီမျှသည်။

`default_tenant_timeout` သည် `CREATE TENANT` တွင် ကန့်သတ်ချက်ကို ရှင်းလင်းမပြထားသည့်အခါ ဖန်တီးမှုကာလ template ကိုသာ သက်ရောက်စေပြီး လည်ပတ်မှုကာလ၏ တင်းကျပ်သော အမြင့်ဆုံးကန့်သတ်ချက် မဟုတ်ပါ။

## စီမံခန့်ခွဲမှုဘက်

- `GET /healthz`: အဆင်သင့်ဖြစ်မှု စစ်ဆေးချက်ဖြစ်ပြီး `ok` ကို ပြန်ပို့သည်။
- `GET /livez`: အသက်ရှင်နေဆဲဖြစ်မှု စစ်ဆေးချက်ဖြစ်ပြီး `ok` ကို ပြန်ပို့သည်။
- `GET /metrics`: Prometheus စာသားဖြစ်ပြီး ချိတ်ဆက်မှုအရေအတွက်၊ TSO နှောင့်နှေးမှု၊ TiKV `slow_score`၊ CDC နှောင့်နှေးမှု၊ ကုန်ကျစရိတ်တွက်ချက်မှု ရေးသွင်းမှု၊ paging/bucket ပြန်လည်ဆုတ်ယူမှု၊ lock ဖြေရှင်းမှု၊ Region ပြန်လည်ကြိုးစားမှုနှင့် ကူးယူမှု နှောင့်နှေးမှုတို့ ပါဝင်သည်။ ချိတ်ဆက်မှုအရေအတွက်နှင့် တောင်းဆိုမှုအရေအတွက်တို့သည် လုပ်ဆောင်သူ core များ၏ အချိန်နှင့်တစ်ပြေးညီ တွက်ချက်မှုကောင်တာများမှ ရရှိသဖြင့် မေးမြန်းပြီးနောက် ချက်ချင်းပြောင်းလဲသွားမည်။

စီမံခန့်ခွဲမှုဘက်ချိတ်ဆက်မှုတစ်ခုစီကို သီးခြား task တစ်ခုတွင် ကိုင်တွယ်ပြီး ဖတ်ရှုမှု header များတွင် အချိန်ကန့်သတ်ချက်ရှိသည်။ တစ်ပြိုင်နက်ဆောင်ရွက်နိုင်သည့် အရေအတွက်တွင်လည်း အမြင့်ဆုံးကန့်သတ်ချက်ရှိသဖြင့် နှေးကွေးသော client များက `/metrics`၊ `/healthz` သို့မဟုတ် `/livez` ကို ပိတ်ဆို့မည်မဟုတ်ပါ။

## ကွန်ရက်နှင့် kernel

listener တွင် `SO_REUSEPORT` နှင့် `TCP_DEFER_ACCEPT` ကို စတင်ထားပြီး ချိတ်ဆက်မှုများအတွက် keep-alive နှင့် အတတ်နိုင်ဆုံး `TCP_USER_TIMEOUT` ကို သတ်မှတ်ထားသည်။ `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl များ၏ အလိုအလျောက်ညှိနှိုင်းမှုကိုသာ အားကိုးပြီး `SO_RCVBUF` ကို မဖိနှိပ်ထားသဖြင့် လက်ခံဝင်းဒိုး အလိုအလျောက်ညှိနှိုင်းမှု ပိတ်သွားခြင်းမှ ရှောင်ရှားနိုင်သည်။
