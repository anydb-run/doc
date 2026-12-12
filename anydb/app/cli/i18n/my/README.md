# anydb_cli

`anydb` သည် anydb ၏ တစ်စုံတစ်ရာသော command-line ဝင်ပေါက်ဖြစ်သည်။ Pure Rust ဖြင့်ရေးသားထားသော PostgreSQL v3 အပြန်အလှန်သုံး client တစ်ခုဖြစ်သလို၊ tenant၊ database၊ role၊ replication နှင့် ငွေကြေးဆိုင်ရာ စီမံခန့်ခွဲမှုအတွက် တစ်နေရာတည်းသုံး ops tool ဖြစ်သည်။ binary အမည်မှာ `anydb` ဖြစ်ပြီး crate အမည်မှာ `anydb_cli` ဖြစ်သည်။ `app/embed` ကို တမင်မှီခိုမထားသဖြင့် embedded engine နှင့် တစ်ပြိုင်နက် တည်ဆောက်နိုင်သည်။

Protocol layer က [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) ၏ frame ခွဲထုတ်ခြင်းနှင့် TLS transport၊ [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) ၏ startup packet၊ SCRAM-SHA-256၊ `RowDescription` နှင့် `DataRow` encode/decode များကို တိုက်ရိုက် ပြန်အသုံးပြုသည်။ keyspace နှင့် inspection command များကို PD HTTP API v2 မှတစ်ဆင့် access လုပ်သဖြင့် TiKV client runtime ကို စတင်ရန် မလိုအပ်ပေ။

## အင်္ဂါရပ်များ

- Single-core `hio` runtime တွင် connection၊ TLS နှင့် PD HTTP request အားလုံးကို လက်ရှိ core တွင်ပင် ပြီးစီးစေပြီး thread များကြား shared state မရှိပါ။
- `clap_args` က command-line parsing ကို တာဝန်ယူပြီး `--version` / `--help` ကို အလိုအလျောက် ထောက်ပံ့သည်။ sub-command တစ်ခုစီတွင် သီးခြား help page ရှိသည်။
- `serde_nt` က NestedText configuration ကို ဖတ်ယူသည်။ priority အစဉ်မှာ command-line > environment variable > `.nt` > default value ဟု သတ်မှတ်ထားသည်။
- Authentication တွင် cleartext၊ MD5 နှင့် SCRAM-SHA-256 (RFC 5802 / 7677) ကို ထောက်ပံ့သည်။
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` နှင့် `--no-tls` တို့က transport security ကို ထိန်းချုပ်သည်။ `--no-tls` သည် အမြင့်ဆုံး priority ရှိသည်။
- Result များကို aligned table၊ CSV သို့မဟုတ် JSON ပုံစံဖြင့် တစ်သမတ်တည်း output လုပ်သည်။ JSON တွင် integer၊ float နှင့် boolean value များကို မူလ type အတိုင်း ထိန်းသိမ်းထားပြီး ကျန်အရာများကို string အဖြစ် output လုပ်သည်။
- `42501` ကို server က ပြန်ပို့သည့်အခါ process သည် non-zero exit code ဖြင့် exit လုပ်ပြီး လုပ်ဆောင်နိုင်သော HINT ကို ပြသသည်။

## တည်ဆောက်ခြင်းနှင့် လည်ပတ်ခြင်း

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

အောက်ပါအတိုင်း တိုက်ရိုက်လည်ပတ်နိုင်သည်။

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Global option များ

| Option | ရှင်းလင်းချက် |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd address၊ default မှာ `127.0.0.1` |
| `--port <PORT>` | Port၊ default မှာ `5432` |
| `--user <USER>` | Login role၊ `role@tenant` ဟု ရေးသားနိုင်သည် |
| `--password <PASSWORD>` | Password၊ မပေးထားပါက `PGPASSWORD` မှ ဖတ်ယူသည် |
| `--database <DATABASE>` | သတ်မှတ် database |
| `--tenant <TENANT>` | Session tenant၊ `role@tenant` ထဲရှိ tenant ထက် priority ပိုမြင့်သည် |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace prefix၊ default မှာ `anydb` |
| `--pd <PD>` | PD HTTP address၊ default မှာ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`၊ `allow`၊ `prefer`၊ `require`၊ `verify-ca`၊ `verify-full` |
| `--no-tls` | Plaintext ကို အတင်းအကျပ်သုံးပြီး `sslmode` ကို လျစ်လျူရှုသည် |
| `--format <FORMAT>` | `table`၊ `json`၊ `csv`၊ default မှာ `table` |
| `--config <PATH>` | `.nt` configuration file ကို ဖတ်ယူသည် |

ရှင်းရှင်းလင်းလင်း ပေးထားသော `--keyspace-prefix` ကို startup parameter `keyspace` အဖြစ် anydbd ထံ ပို့ဆောင်ပေးပြီး `keyspace` / `doctor` sub-command များကလည်း PD API v2 ကို access လုပ်ရာတွင် အသုံးပြုနိုင်သည်။

Login routing ကို `pg/server` နှင့် ကိုက်ညီအောင် ပြုလုပ်ထားသည်။

1. `--tenant` ကို startup parameter `tenant` နှင့် `options=-c tenant=...` မှတစ်ဆင့် ပို့ဆောင်သည်။
2. `--user role@tenant` က compound role name ကို server ထံ တိုက်ရိုက်ပေးပြီး server က ဖတ်ရှုစေသည်။
3. TLS SNI တွင် `--host` ကို အသုံးပြုသည်။ certificate ကို `<tenant>.domain` သတ်မှတ်ချက်အတိုင်း overwrite လုပ်ထားပါက server က အရှေ့ဆုံး label မှ tenant ကို ရယူမည်။

## Configuration file များ

NestedText configuration နမူနာ။

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` သည် `tenant create` / `tenant set-timeout` တွင် timeout parameter တစ်ခုမျှ ရှင်းရှင်းလင်းလင်း မပေးထားသည့်အခါတွင်သာ `statement_timeout` အတွက် နောက်ဆုံးအကာအကွယ်အဖြစ် အသုံးပြုသည်။ CLI က global hard limit တစ်ခုမျှ မသတ်မှတ်ပေ။ နောက်ဆုံး limit ကို tenant၊ database၊ role နှင့် session ဟူ၍ လေးအဆင့်စလုံးမှ non-zero value များအနက် အနည်းဆုံးတန်ဖိုးဖြင့် သတ်မှတ်မည်။

## Sub-command များ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ကို အကြိမ်ကြိမ် ထပ်တင်းနိုင်သည်။ Interactive mode တွင် `;` ဖြင့် statement ကို အဆုံးသတ်ပြီး `\q`၊ `quit`၊ `exit` တို့ဖြင့် exit လုပ်နိုင်သည်။ `RowDescription` နှင့် `DataRow` တို့ကို protocol layer က တိုက်ရိုက် parse လုပ်ပြီး table mode တွင် row များကို စုဆောင်းကာ column width ကို တွက်ချက်သည်။ CSV / JSON ပုံစံများကိုလည်း ထောက်ပံ့သည်။

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` သည် default အားဖြင့် load လုပ်ရုံသာ လုပ်ဆောင်သည်။ မရှိပါက `--auto-create` ကို ထည့်သွင်း၍ `POST /pd/api/v2/keyspaces` ကို ဖြင့် လုပ်ဆောင်သည်။ `state` သည် status က `ENABLED` မဟုတ်ပါက non-zero exit code ပြန်ပို့သည်။

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` သည် လက်ရှိ session တွင် `SET anydb.tenant` ကို execute လုပ်ပြီး process exit ပြီးနောက် မသိမ်းဆည်းထားပေ။ နောက်ထပ် command များတွင် `--tenant acme` ကို ရှင်းရှင်းလင်းလင်း ပေးပို့ရမည်။

Timeout parameter များတွင် `ms`၊ `s`၊ `m`၊ `h`၊ `d` suffix များကို ထောက်ပံ့ပြီး `CREATE TENANT ... WITH (...)` သို့မဟုတ် `ALTER TENANT ... SET (...)` ကို ဖန်တီးသည်။

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` က လက်ရှိ tenant ၏ upper limit ကို ကျော်လွန်သည် သို့မဟုတ် tenant အတွင်း upper limit ကို `0` အဖြစ် သတ်မှတ်သည့်အခါ server က `42501` ပြန်ပို့သည်။ CLI က မူလအတိုင်းပင် ပြသပြီး တန်ဖိုးကို လျှော့ချရန် သို့မဟုတ် `TenantAdmin` နှင့် ဆက်သွယ်ရန် အကြံပြုသည်။ `RESET` က sub-layer များကို tenant ၏ upper limit ကို ပြန်လည် အမွှာယူစေသည်။

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Role များကို `SYS_META_ROLE` (physical table 14) တွင် သိမ်းဆည်းထားပြီး tenant အလိုက် သီးခြားထားသည်။ အမည်တူ role များကို အခြား tenant များတွင် မမြင်နိုင်ပေ။ `--conn-limit` နှင့် timeout upper limit များသည်လည်း tenant ၏ upper limit အောက်တွင် ကန့်သတ်ခံရသည်။

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` သည် `ORDER BY <pk>` အတိုင်း keyset pagination ကို ဆောင်ရွက်သည် (`WHERE (pk...) > (last_pk...)`)၊ မျဉ်းတစ်မျဉ်းစီစီ စီးဆင်းစဉ် တည်တံ့သော 256-bit XOF hash (`ihash`) ကို ထုတ်တွက်ပြီး memory usage သည် O(1) ဖြစ်သည်။ Block တစ်ခုစီတွင် row count နှင့် hash ကို နှိုင်းယှဉ်ပြီး ပထမဆုံးကွာခြားချက်တွင် verify လုပ်ပြီးသား row count ကို ထုတ်ပြကာ non-zero exit code ပြန်ပေးသည်။ `--sslmode` / `--no-tls` သည် နှစ်ဖက်လုံးကို တစ်ပြိုင်နက် apply လုပ်သည်။

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_tenant_usage`၊ `pg_stat_database_usage`၊ `pg_billing_current`၊ `pg_billing_usage_hourly` နှင့် `pg_billing_usage_daily` တို့ကို read-only query သာ ဆောင်ရွက်သည်။ `export` သည် global format သည် `table` ဖြစ်နေပါက CSV သို့ အလိုအလျောက် ပြောင်းသုံးပြီး `--format json` ဖြင့် JSON အဖြစ် export လုပ်နိုင်သည်။

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

PD version၊ API v2 keyspace status၊ Region count၊ Store list (`slow_score` ပါဝင်ပြီး PD က ထောက်ပံ့ပါက)၊ ထို့ပြင် PostgreSQL port ၏ plaintext connectivity နှင့် `SSLRequest` response တို့ကို အစဉ်လိုက် စစ်ဆေးသည်။ PD၊ TiKV (Region count သို့မဟုတ် Store status) သို့မဟုတ် PostgreSQL probe မအောင်မြင်ခြင်း၊ keyspace မရှိခြင်း၊ မဖွင့်ထားခြင်း၊ Store offline ဖြစ်ခြင်း၊ tombstone ဖြစ်ခြင်း သို့မဟုတ် `slow_score` က 1 ထက် မြင့်မားခြင်းတို့တွင် non-zero exit code ပြန်ပေးသော်လည်း diagnostic results ကို အပြည့်အစုံ ထုတ်ပြသည်။

## TLS ရှင်းလင်းချက်

- `disable`: plaintext `StartupMessage` ကိုသာ ပို့သည်။
- `allow`: ပထမဦးစွာ plaintext `StartupMessage` ကို ပို့သည်။ Server က ငြင်းပယ်ပါက (ဥပမာ `28000`) ပြန်လည်ချိတ်ဆက်ပြီး `SSLRequest` ဖြင့် TLS သို့ upgrade လုပ်သည်။ libpq နှင့် ကိုက်ညီသည်။
- `prefer`: ပထမဦးစွာ `SSLRequest` ကို ပို့သည်။ Server က လက်ခံပါက TLS သို့ upgrade လုပ်ပြီး ငြင်းပယ်ခြင်း သို့မဟုတ် handshake မအောင်မြင်ပါက plaintext သို့ ပြန်လည်ဆုတ်ယူသည်။
- `require`: TLS သို့ မဖြစ်မနေ upgrade လုပ်ရမည်ဖြစ်သော်လည်း certificate ကို မစစ်ဆေးပါ (libpq ၏ semantics နှင့် ကိုက်ညီသည်)။
- `verify-ca`: certificate chain ကို စစ်ဆေးသော်လည်း hostname ကို မစစ်ဆေးပါ။ `verify-full`: certificate chain နှင့် hostname နှစ်ခုလုံးကို စစ်ဆေးသည်။ Root certificate ကို `SSL_CERT_FILE` မှ ဦးစွာ ဖတ်ယူပြီး မတွေ့ပါက ပုံမှန် system bundle များ (Debian, RHEL, Alpine စသည့် path များ) ကို အစဉ်လိုက် probe လုပ်ပြီးနောက် `SSL_CERT_DIR` directory သို့ ပြန်လည်ဆုတ်ယူသည်။

## သိရှိထားသော boundary များ

- `repl slot-status` သည် `pg_replication_slots` ၏ raw LSN ကို ထုတ်ပေးသည်။ `pgoutput` ၏ end-to-end latency နှင့် TiKV `ResolvedTs` တို့အတွက် TiKV/CDC runtime ကို တိုက်ရိုက်ချိတ်ဆက်ရန် လိုအပ်သော်လည်း ဤ CLI သည် ထိုချိတ်ဆက်မှုကို မဖန်တီးပါ။
- `doctor` သည် PD၊ keyspace၊ Region စုစုပေါင်း၊ Store ကျန်းမာရေး (PD က ထုတ်ဖော်သော `slow_score` အပါအဝင်) နှင့် PG port ရောက်ရှိနိုင်မှုကို ပေးသည်။ ဇယားတစ်ခုချင်းအလိုက် Region ဖြန့်ဝေမှုနှင့် hotspot များအတွက် ထပ်လောင်း PD စာရင်းအင်း interface လိုအပ်သည်။

## စမ်းသပ်မှု

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

စမ်းသပ်မှု အကျုံးဝင်သည်များ-

- `clap_args` ခွဲခြမ်းစိတ်ဖြာမှု၊ `serde_nt` config ဦးစားပေးအဆင့်၊ `--sslmode` / `--no-tls` နှင့် `role@tenant` ပစ်မှတ် ပုံစံချခြင်း။
- SQL ဖန်တီးမှု၊ ကြာချိန် ခွဲခြမ်းစိတ်ဖြာမှု၊ JSON/CSV ပုံစံချခြင်းနှင့် hash chunking logic။
- `pg/net` listener ဖြင့် တည်ဆောက်ထားသော ပေါ့ပါးသော mock PG Wire တုံ့ပြန်ကိရိယာ- cleartext နှင့် SCRAM-SHA-256 အတည်ပြုမှု၊ `shell -c`၊ `billing current`၊ `tenant create` DDL ကို မူရင်းအတိုင်း စစ်ဆေးမှု၊ နှင့် `42501` ဖောက်ထုတ်ပေးမှု။
- `sslmode=allow` သည် ရိုးသားစာသားဖြင့် `28000` ငြင်းပယ်ခံရပြီးနောက် ပြန်လည်ချိတ်ဆက်ကာ TLS သို့ အဆင့်မြှင့်သည်။ `hash_page` အမှားဖြစ်ပြီးနောက်လည်း ချိတ်ဆက်မှုကို ပြန်လည်အသုံးပြုနိုင်သည်။
- PD နှင့် PG endpoint များကို ပုံတူပြုလုပ်ကာ offline သို့မဟုတ် ဝန်မြင့်နေသော Store၊ ပျောက်ဆုံးနေသော Region အရေအတွက်၊ လိုအပ်သော TLS ငြင်းပယ်ခံရချိန်တွင် `doctor` က သုညမဟုတ်သော exit code ပြန်ပေးမှုကို အတည်ပြုသည်။
