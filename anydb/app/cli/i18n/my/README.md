# anydb သည် anydb အတွက် တစ်စုတစ်စည်းတည်းသော ကွန်မန်းလိုင်းဝင်ပေါက်ဖြစ်သည်။ ၎င်းသည် PostgreSQL v3 အတွက် ရိုက်စ်တွင်းမှာသုံးသော အပြန်အလှန်ဆက်သွယ်နိုင်သော ကလိုင်းန့်တစ်ခုဖြစ်သကဲ့သို့ အဖွဲ့အစည်းများ၊ ဒေတာဘေ့စ်များ၊ အခန်းကဏ္ဍများ၊ ပြန်လည်ထုတ်လုပ်မှုများနှင့် ငွေကြေးဆိုင်ရာများအတွက် တစ်နေရာတည်းမှ လုပ်ဆောင်နိုင်သော ကိရိယာတစ်ခုလည်းဖြစ်သည်။ ဘိုင်နာရီ၏အမည်မှာ anydb ဖြစ်ပြီး ကြိတ်၏အမည်မှာ anydb_cli ဖြစ်သည်။ ထို့ပြင် embedded engine နှင့် တစ်ပြိုင်နက် တည်ဆောက်နိုင်ရန် app/embed ကို တမင်မှီခိုမှုမရှိစေရန် ဖန်တီးထားသည်။

`anydb` သည် anydb ၏ တစ်သားတစ်မာ command-line ဝင်ပေါက်ဖြစ်သည်။ ၎င်းသည် PostgreSQL v3 အတွက် Rust ပါပဲသုံးထားသော interactive client တစ်ခုဖြစ်သကဲ့သို့ organization၊ database၊ role၊ replication နှင့် billing အတွက် ပေါင်းစပ် operations tool တစ်ခုလည်းဖြစ်သည်။ ဤ binary ကို `anydb` ဟုအမည်ပေးထားပြီး crate ကို `anydb_cli` ဟုအမည်ပေးထားသည်။ embedded engine နှင့် parallel build လုပ်နိုင်ရန် `app/embed` ကို တမင် dependency မပြုထားပါ။

Protocol layer သည် [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) တွင်ရှိသော frame format နှင့် TLS transport၊ ထို့အပြင် [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) တွင်ရှိသော startup packet၊ SCRAM-SHA-256၊ `RowDescription` နှင့် `DataRow` တို့၏ encoding/decoding တို့ကို တိုက်ရိုက်ပြန်လည်အသုံးပြုထားသည်။ keyspace နှင့် health check command များကို PD HTTP API v2 မှတစ်ဆင့် access လုပ်ပြီး TiKV client runtime ကို စတင်ရန်မလိုအပ်ပါ။

## ฟีเจอร์များ

- Single-core `hio` runtime အောက်တွင် connection၊ TLS နှင့် PD HTTP request များအားလုံးကို လက်ရှိ core ပေါ်တွင်ပင် ကိုင်တွယ်ပြီး thread တစ်ခုနှင့်တစ်ခုအကြား state များကို မမျှဝေပါ။
- `clap_args` သည် command-line parsing ကို တာဝန်ယူပြီး `--version` / `--help` တို့ကို အလိုအလျောက်ပံ့ပိုးပေးသည်။ sub-command တစ်ခုစီတွင် သီးခြား help page ရှိသည်။
- `serde_nt` ကို NestedText config ဖတ်ရှုရန်အသုံးပြုသည်။ priority အစဉ်မှာ command-line > environment variable > `.nt` file > default value ဟု သတ်မှတ်ထားသည်။
- Authentication တွင် plaintext၊ MD5 နှင့် SCRAM-SHA-256 (RFC 5802 / 7677) တို့ကို ပံ့ပိုးသည်။
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` နှင့် `--no-tls` တို့ကို transport security ကို ထိန်းချုပ်ရန်အသုံးပြုသည်။ ၎င်းတို့အနက် `--no-tls` သည် အမြင့်ဆုံး priority ရှိသည်။
- Result များကို aligned table၊ CSV သို့မဟုတ် JSON format ဖြင့် တစ်သမတ်တည်း output လုပ်သည်။ JSON တွင် integer၊ float နှင့် boolean တို့ကို native type အတိုင်းထားရှိပြီး ကျန်တန်ဖိုးအားလုံးကို string အဖြစ် output လုပ်သည်။
- Server က `42501` ကို ပြန်ပို့သည့်အခါ process သည် non-zero exit code ဖြင့် ပိတ်သွားပြီး actionable HINT တစ်ခုကို ပြသသည်။

## တည်ဆောက်ခြင်းနှင့် လည်ပတ်ခြင်း

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

အောက်ပါအတိုင်းလည်း တိုက်ရိုက် run လုပ်နိုင်သည်။

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ကမ္ဘာလုံးဆိုင်ရာ ရွေးချယ်စရာများ

| ရွေးချယ်စရာ | ဖော်ပြချက် |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd လိပ်စာ၊ အခြေခံတန်ဖိုး `127.0.0.1` |
| `--port <PORT>` | ပို့တ်၊ အခြေခံတန်ဖိုး `5432` |
| `--user <USER>` | login role ဖြစ်ပြီး `role@org` ပုံစံဖြင့် ရေးနိုင်သည်
| `--password <PASSWORD>` | password။ မပေးထားပါက `PGPASSWORD` မှ ဖတ်ယူမည် |
| `--database <DATABASE>` | ပစ်မှတ်ဒေတာဘေ့စ် |
| `--org <ORG>` | session organization။ `role@org` ထဲရှိ organization ထက် priority ပိုမြင့်သည် |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace prefix၊ ပုံမှန် `anydb` |
| `--pd <PD>` | PD HTTP လိပ်စာ၊ အခြေခံတန်ဖိုး `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | plaintext transport ကို အတင်းအကျပ် အသုံးပြုသည်၊ `sslmode` ကို ignore လုပ်သည် |
| `--format <FORMAT>` | `table`၊ `json`၊ `csv`။ ပုံမှန် `table` |
| `--config <PATH>` | `.nt` ဖွဲ့စည်းမှုဖိုင်တစ်ခုကို ဖတ်သည် |

ရှင်းလင်းစွာ ပေးထားသော `--keyspace-prefix` ကို `keyspace` startup parameter အဖြစ် anydbd ထံသို့ လွှဲပြောင်းပေးပြီး၊ တစ်ပြိုင်နက် `keyspace` / `doctor` subcommand များက PD API v2 သို့ ဝင်ရောက်ရာတွင် အသုံးပြုသည်။

Login routing သည် `pg/server` နှင့် တူညီသည်:

1. `--org` ကို `org` startup parameter နှင့် `options=-c org=...` ဖြင့် လွှဲပြောင်းပေးသည်။
2. `--user role@org` သည် composite role name ကို server ထံ တိုက်ရိုက်လွှဲပြောင်းပြီး resolve လုပ်စေသည်။
3. TLS SNI သည် `--host` ကို အသုံးပြုသည်။ `<org>.domain` convention ကို certificate ဖုံးအုပ်ထားပါက server သည် leftmost label မှ org ကို parse လုပ်မည်။

## ဖွဲ့စည်းမှုဖိုင်များ

NestedText ဖွဲ့စည်းမှု ဥပမာ-

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` သည် `org create` / `org set-timeout` တွင် timeout parameter ကို ရှင်းလင်းစွာ မသတ်မှတ်ထားပါကသာ `statement_timeout` fallback ဖြစ်သည်။ CLI တွင် global hard cap မရှိ။ အစစ်အမှန် အကျသော limit သည် org၊ database၊ role၊ session အဆင့်တစ်ခုစီအနက် အနည်းဆုံး non-zero တန်ဖိုးဖြစ်သည်။

## Subcommand များ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ကို ပြန်လည်အသုံးပြုနိုင်သည်။ interactive mode တွင် statement များသည် `;` ဖြင့် ပြီးဆုံးပြီး `\q`၊ `quit` သို့မဟုတ် `exit` ဖြင့် session ကို ပိတ်နိုင်သည်။ `RowDescription` နှင့် `DataRow` ကို protocol layer က တိုက်ရိုက် parse လုပ်သည်။ table mode သည် column width တွက်ရန် row များကို စုဆောင်းသည်။ CSV / JSON format များကိုလည်း ထောက်ပံ့သည်။

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` သည် ပုံမှန် load operation သာ ဆောင်ရွက်သည်။ keyspace မရှိပါက `--auto-create` ထည့်သွင်း၍ `POST /pd/api/v2/keyspaces` request ပို့နိုင်သည်။ status သည် `ENABLED` မဟုတ်ပါက `state` သည် non-zero exit code ပြန်ပေးမည်။

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` သည် လက်ရှိ session တွင် `SET anydb.org` ကို run လုပ်သော်လည်း process ပြီးနောက် မတည်တံ့။ နောက်ဆက်တွဲ command များတွင် `--org acme` ကို ရှင်းလင်းစွာ pass လုပ်ရမည်။

timeout parameter များတွင် `ms`၊ `s`၊ `m`၊ `h` နှင့် `d` suffix များကို ထောက်ပံ့ပြီး `CREATE ORG ... WITH (...)` သို့မဟုတ် `ALTER ORG ... SET (...)` ကို ဖန်တီးသည်။

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` သည် လက်ရှိ org limit ကို ကျော်လွန်သည့်အခါ သို့မဟုတ် org internal limit ကို `0` သတ်မှတ်သည့်အခါ server သည် `42501` ပြန်ပေးသည်။ CLI သည် error ကို မပြောင်းဘဲ ပြသပြီး တန်ဖိုးကို လျှော့ချရန် သို့မဟုတ် `OrgAdmin` နှင့် ဆက်သွယ်ရန် အကြံပြုသည်။ `RESET` သည် sub-level များကို org limit ကို ပြန်လည်မိတ်ဆက်စေသည်။

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

role များကို `SYS_META_ROLE` (physical table 14) တွင် သိမ်းဆည်းထားပြီး org ဖြင့် isolate လုပ်ထားသည်။ အမည်တူ role များသည် အခြား org တွင် မမြင်ရပါ။ `--conn-limit` နှင့် timeout limit သည်လည်း org limit နှင့် ကြိုက်ညီရမည်။

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` သည် `ORDER BY <pk>` (ဆိုလိုသည်မှာ `WHERE (pk...) > (last_pk...)`) ဖြင့် keyset pagination ကို လုပ်ဆောင်ပြီး O(1) memory ဖြင့် row-by-row streaming အားဖြင့် 256-bit deterministic XOF hash (`ihash`) ကို တွက်ချက်သည်။ block တစ်ခုစီတွင် row count နှင့် hash value ကို နှိုင်းယှဉ်ပြီး ကွဲပြားမှု ပထမဆုံးတွေ့ရသည့်အခါ verified row count ကို ထုတ်ပြီး non-zero exit code ပြန်ပေးသည်။ `--sslmode` / `--no-tls` သည် နှစ်ဖက်စလုံးတွင် အသုံးပြုသည်။

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`၊ `pg_stat_database_usage`၊ `pg_billing_current`၊ `pg_billing_usage_hourly` နှင့် `pg_billing_usage_daily` တို့အပေါ် ဖတ်ရုံ query များ။ ဂလိုဘယ် format သည် `table` ဖြစ်နေပါက `export` သည် CSV သို့ အလိုအလျောက် fallback လုပ်မည်ဖြစ်ပြီး၊ `--format json` ကို အသုံးပြုလျှင် JSON အနေဖြင့် export လုပ်နိုင်သည်။

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

PD version၊ API v2 key space status၊ Region အရေအတွက်၊ Store စာရင်း (PD က `slow_score` ပေးထားပါက အတူတကွ စစ်ဆေးမည်) နှင့် PostgreSQL port ပေါ်ရှိ plaintext connection နှင့် `SSLRequest` response တို့ကို အစဉ်လိုက် စစ်ဆေးသည်။ PD၊ TiKV (Region အရေအတွက် သို့မဟုတ် Store status) သို့မဟုတ် PostgreSQL probe မအောင်မြင်ခြင်း၊ key space မရှိခြင်း/ပိတ်ထားခြင်း၊ Store offline ဖြစ်ခြင်း/tombstone ဖြစ်ခြင်း၊ `slow_score` က 1 ထက် ကျော်လွန်ခြင်းတို့ဖြစ်ပါက program သည် သုညမဟုတ်သော exit code ကို ပြန်ပေးမည်ဖြစ်သော်လည်း အပြည့်အစုံသော diagnostic output ကိုမူ ထုတ်ပေးမည်ဖြစ်သည်။

## TLS နှင့်သက်ဆိုင်သော ရှင်းလင်းချက်များ

- `disable`: plaintext `StartupMessage` ကိုသာ ပို့သည်။
- `allow`: ပထမဦးစွာ plaintext `StartupMessage` ကို ပို့သည်။ server က ငြင်းပယ်ပါက (ဥပမာ `28000` ကို ပြန်ပေးပါက) ပြန်လည်ချိတ်ဆက်ပြီး `SSLRequest` မှတစ်ဆင့် TLS သို့ upgrade လုပ်သည်။ libpq ၏ behavior နှင့် ကိုက်ညီသည်။
- `prefer`: ပထမဦးစွာ `SSLRequest` ကို ပို့သည်။ server က လက်ခံပါက TLS သို့ upgrade လုပ်ပြီး၊ ငြင်းပယ်ခြင်း သို့မဟုတ် handshake မအောင်မြင်ပါက plaintext connection သို့ ပြန်ဆုတ်သည်။
- `require`: TLS သို့ မဖြစ်မနေ upgrade လုပ်ရမည်ဖြစ်သော်လည်း certificate ကို verify မလုပ်ပါ (libpq ၏ semantic နှင့် ကိုက်ညီသည်)။
- `verify-ca`: certificate chain ကို verify လုပ်သော်လည်း hostname ကိုမူ verify မလုပ်ပါ။ `verify-full`: certificate chain နှင့် hostname နှစ်ခုစလုံးကို verify လုပ်သည်။ ပထမဦးစွာ `SSL_CERT_FILE` မှ root certificate ကို ဖတ်သည်။ မတွေ့ပါက Debian၊ RHEL၊ Alpine နှင့် အခြား path များရှိသော ယေဘုယျ system certificate package များကို အစဉ်လိုက် စမ်းသပ်ပြီး နောက်ဆုံးတွင် `SSL_CERT_DIR` directory သို့ ပြန်ဆုတ်သည်။

## သိရှိထားပြီးသား ကန့်သတ်ချက်များ

- `repl slot-status` က `pg_replication_slots` အတွင်းရှိ raw LSN ကို output ပေးသည်။ `pgoutput` နှင့် TiKV `ResolvedTs` တို့၏ end-to-end latency ကို သိရှိရန် TiKV/CDC runtime သို့ တိုက်ရိုက်ချိတ်ဆက်ရန် လိုအပ်သော်လည်း ဤ CLI သည် ထိုသို့ချိတ်ဆက်မှုကို မတည်ဆောက်ထားပါ။
- `doctor` သည် PD၊ key space၊ Region စုစုပေါင်းအရေအတွက်၊ Store ၏ health status (PD က ပေးထားသော `slow_score` ပါဝင်

## စမ်းသပ်မှုများ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

စမ်းသပ်မှု လွှမ်းခြုံမှု အပိုင်းအစ:

- `clap_args` ဖတ်ရှုခြင်း၊ `serde_nt` config priority၊ `--sslmode` / `--no-tls` နှင့် `role@org` target format။
- SQL ထုတ်လုပ်ခြင်း၊ duration ဖတ်ရှုခြင်း၊ JSON/CSV formatting နှင့် hash chunking logic။
- `pg/net` listener ပေါ် မူတည်၍ တည်ဆောက်ထားသော lightweight PG Wire mock responder — plaintext နှင့် SCRAM-SHA-256 auth၊ `shell -c`၊ `billing current`၊ `org create` DDL pass-through verification နှင့် `42501` pass-through ကို ပံ့ပိုးသည်။
- `sslmode=allow` သည် plaintext connection ကို `28000` error ဖြင့် ပယ်သောအခါ ပြန်ဆက်ပြီး TLS သို့ upgrade လုပ်သည်။ `hash_page` error ဖြစ်သော်လည်း connection ကို ပြန်အသုံးပြုနိုင်သည်။
- PD နှင့် PG endpoint များကို mock လုပ်ပြီး၊ Store offline သို့မဟုတ် overloaded ဖြစ်ချိန်၊ Region count မရှိချိန်၊ သို့မဟုတ် လိုအပ်သော TLS ကို လက်မခံချိန်တွင် `doctor` ကို non-zero exit code ပြန်ပေးမည်ကို verify ရန်။
