# anydb သည် anydb အတွက် တစ်စုတစ်စည်းတည်းသော ကွန်မန်းလိုင်းဝင်ပေါက်ဖြစ်သည်။ ၎င်းသည် PostgreSQL v3 အတွက် ရိုက်စ်တွင်းမှာသုံးသော အပြန်အလှန်ဆက်သွယ်နိုင်သော ကလိုင်းန့်တစ်ခုဖြစ်သကဲ့သို့ အဖွဲ့အစည်းများ၊ ဒေတာဘေ့စ်များ၊ အခန်းကဏ္ဍများ၊ ပြန်လည်ထုတ်လုပ်မှုများနှင့် ငွေကြေးဆိုင်ရာများအတွက် တစ်နေရာတည်းမှ လုပ်ဆောင်နိုင်သော ကိရိယာတစ်ခုလည်းဖြစ်သည်။ ဘိုင်နာရီ၏အမည်မှာ anydb ဖြစ်ပြီး ကြိတ်၏အမည်မှာ anydb_cli ဖြစ်သည်။ ထို့ပြင် embedded engine နှင့် တစ်ပြိုင်နက် တည်ဆောက်နိုင်ရန် app/embed ကို တမင်မှီခိုမှုမရှိစေရန် ဖန်တီးထားသည်။

`anydb` သည် anydb အတွက် တစ်စုတစ်စည်းတည်းသော ကွန်မန်းလိုင်းဝင်ပေါက်ဖြစ်သည်။ ၎င်းသည် PostgreSQL v3 အတွက် ရှုတ်ဘာသာစကားနဲ့ရေးသားထားသော အပြန်အလှန်ဆက်သွယ်နိုင်သည့် ကလိုင်းန့်တစ်ခုဖြစ်သကဲ့သို့ အဖွဲ့အစည်းများ၊ ဒေတာဘေ့စ်များ၊ အခန်းကဏ္ဍများ၊ ပြန်လည်ထုတ်လုပ်မှုများနှင့် ငွေကြေးဆိုင်ရာများအတွက် တစ်နေရာတည်းမှ လုပ်ဆောင်နိုင်သည့် လုပ်ဆောင်မှုကိရိယာတစ်ခုလည်းဖြစ်သည်။ ဘိုင်နာရီ၏အမည်မှာ `anydb` ဖြစ်ပြီး ကြိတ်၏အမည်မှာ `anydb_cli` ဖြစ်သည်။ ထို့ပြင် embedded engine နှင့် တစ်ပြိုင်နက် တည်ဆောက်နိုင်ရန် `app/embed` ကို တရပ်တည်းမှီခိုမှုမရှိစေရန် ဖန်တီးထားသည်။

ပရိုတိုကောအလွှာသည် [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) မှ ဖြရေးမင်းနှင့် TLS သယ်ယူပို့ဆောင်မှုကို တိုက်ရိုက်ပြန်လည်အသုံးပြုထားပြီး [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) မှ စတင်မှုပက်ကက်များ၊ SCRAM-SHA-256၊ `RowDescription` နှင့် `DataRow` ကုဒ်ပြောင်းခြင်း/ဖြေရှင်းခြင်းတို့ကိုလည်း အသုံးပြုထားသည်။ Keyspace နှင့် ကျန်းမာရေးစစ်ဆေးမှုအမိန့်များကို PD HTTP API v2 မှတစ်ဆင့် ဝင်ရောက်သုံးစွဲနိုင်ပြီး TiKV ကလိုင်းန့် ရန်တိုင်းမ်ကို စတင်ရန် မလိုအပ်ပေ။

## အင်္ဂါရပ်များ

- တစ်ကိုယ်တည်း `hio` ရန်တိုင်းမ်တွင် ဆက်သွယ်မှုများ၊ TLS နှင့် PD HTTP တောင်းဆိုမှုများအားလုံးကို လက်ရှိကိုယ်တွင်း၌ပင် ကိုင်တွယ်ပြီး သရုပ်တူအခြေအနေများကို သရုပ်တူများကြား မမျှဝေဘဲ လုပ်ဆောင်သည်။
- `clap_args` သည် ကွန်မန်းလိုင်းဖတ်ရှုမှုကို ကိုင်တွယ်ပြီး အလိုအလျောက် `--version` / `--help` ကို ပံ့ပိုးပေးသည်။ အောက်ခွဲအမိန့်တိုင်းတွင် သီးသန့်အကူအညီစာမျက်နှာရှိသည်။
- `serde_nt` သည် NestedText ကိန်းရှင်ကို ဖတ်ရှုသည်။ အလေးအနက်ကို ကွန်မန်းလိုင်း > ပတ်ဝန်းကျင်ပြောင်းလဲမှုများ > `.nt` > အခြေခံတန်ဖိုးများ အစဉ်အတိုင်း သတ်မှတ်ထားသည်။
- အထောက်အထားစစ်ဆေးမှုတွင် ရိုးရှင်းသောစာသား၊ MD5 နှင့် SCRAM-SHA-256 (RFC 5802 / 7677) တို့ကို ပံ့ပိုးပေးသည်။
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` နှင့် `--no-tls` တို့သည် သယ်ယူပို့ဆောင်မှုလုံခြုံရေးကို ထိန်းချုပ်သည်။ `--no-tls` သည် အလေးအနက်အမြင့်ဆုံးရှိသည်။
- ရလဒ်များကို တန်းစီထားသော ဇယားများ၊ CSV သို့မဟုတ် JSON အဖြစ် တစ်သမတ်တည်း ထုတ်ပေးသည်။ JSON တွင် ပြည့်ကိန်းများ၊ အပျေ့ကိန်းများ နှင့် ဘူလီယန်တန်ဖိုးများသည် ၎င်းတို့၏ မူလအမျိုးအစားများကို ဆက်လက်ထိန်းသိမ်းထားပြီး အခြားတန်ဖိုးအားလုံးကို စာသားအဖြစ် ထုတ်ပေးသည်။
- ဆာဗာမှ `42501` ကို ပြန်ပို့သည့်အခါ လုပ်ငန်းသည် သုညမဟုတ်သော ကုဒ်ဖြင့် ပိတ်သွားပြီး လုပ်ဆောင်နိုင်သော အကြံပြုချက်တစ်ခုကို ပုံနှိပ်ပေးသည်။

## တည်ဆောက်ခြင်းနှင့် လည်ပတ်ခြင်း

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

သင်သည် ၎င်းကို တိုက်ရိုက်လည်း လည်ပတ်နိုင်သည်-

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ကမ္ဘာလုံးဆိုင်ရာ ရွေးချယ်စရာများ

| ရွေးချယ်စရာ | ဖော်ပြချက် |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd လိပ်စာ၊ အခြေခံတန်ဖိုး `127.0.0.1` |
| `--port <PORT>` | ပို့တ်၊ အခြေခံတန်ဖိုး `5432` |
| `--user <USER>` | ဝင်ရောက်သုံးစွဲမည့် အခန်းကဏ္ဍ၊ `role@org` အဖြစ် ရေးသားနိုင်သည် |
| `--password <PASSWORD>` | ကုဒ်ဝှက်၊ မပေးထားပါက `PGPASSWORD` ကို ဖတ်ရှုမည် |
| `--database <DATABASE>` | ပစ်မှတ်ဒေတာဘေ့စ် |
| `--org <ORG>` | အစည်းအဝေးအဖွဲ့အစည်း၊ `role@org` တွင်ရှိသော အဖွဲ့အစည်းထက် အလေးအနက်မြင့်မားသည် |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace အရှေ့ပိုင်း၊ အခြေခံတန်ဖိုး `anydb` |
| `--pd <PD>` | PD HTTP လိပ်စာ၊ အခြေခံတန်ဖိုး `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | `sslmode` ကို လျစ်လျူရှုပြီး ရိုးရိုးစာသား (cleartext) ကို အတင်းသုံးစေသည် |
| `--format <FORMAT>` | `table`, `json`, `csv`; မူလတန်ဖိုး `table` |
| `--config <PATH>` | `.nt` ဖွဲ့စည်းမှုဖိုင်တစ်ခုကို ဖတ်သည် |

အသုံးပြုသူက အတိအလင်း ပေးထားသော `--keyspace-prefix` ကို anydbd ထံ `keyspace` စတင်ချိန် parameter အဖြစ် ပို့ဆောင်ပြီး တစ်ချိန်တည်းတွင် `keyspace` / `doctor` subcommand များက PD API v2 ကို ဝင်ရောက်ရန် ထို parameter ကို အသုံးပြုသည်။

လော့ဂ်အင် လမ်းကြောင်းသတ်မှတ်မှုကို `pg/server` နှင့် ကိုက်ညီအောင် ချိန်ညှိထားသည်-

1. `--org` ကို `org` စတင်ချိန် parameter နှင့် `options=-c org=...` မှတစ်ဆင့် ပို့ဆောင်သည်။
2. `--user role@org` သည် ပေါင်းစပ်ထားသော role အမည်ကို ဖြေရှင်းရန် server ထံ တိုက်ရိုက်ပို့ဆောင်သည်။
3. TLS SNI သည် `--host` ကို အသုံးပြုသည်။ လက်မှတ်တစ်ခုက `<org>.domain` သဘောတူညီချက်ကို ကျော်လွန်သောအခါ server သည် ဘယ်ဘက်အစွန်းဆုံး label မှ org ကို ဖြေရှင်းသည်။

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

`default_org_timeout` သည် `org create` / `org set-timeout` တွင် timeout parameter များကို အတိအလင်း သတ်မှတ်ထားခြင်းမရှိသည့်အခါတွင်သာ `statement_timeout` အတွက် အရန်တန်ဖိုးအဖြစ် အသုံးပြုသည်။ CLI သည် ကမ္ဘာလုံးဆိုင်ရာ ခိုင်မာသော ကန့်သတ်ချက် (hard cap) ကို ချမှတ်ထားခြင်းမရှိပါ။ အကျိုးသက်ရောက်သော ကန့်သတ်ချက်မှာ org၊ database၊ role နှင့် session အလွှာများအနက် သုညမဟုတ်သော တန်ဖိုးအငယ်ဆုံးဖြစ်သည်။

## Subcommand များ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ကို အကြိမ်ကြိမ် ထပ်သုံးနိုင်သည်။ အပြန်အလှန် တုံ့ပြန်သည့် (interactive) မုဒ်တွင် statement များသည် `;` တွင် အဆုံးသတ်ပြီး `\q`၊ `quit` သို့မဟုတ် `exit` ဖြင့် session ကို အဆုံးသတ်သည်။ `RowDescription` နှင့် `DataRow` တို့ကို protocol အလွှာက တိုက်ရိုက် ခွဲခြမ်းစိတ်ဖြာသည်။ table မုဒ်သည် ကော်လံအကျယ်များ တွက်ချက်ရန် row များကို စုဆောင်းသည်။ CSV / JSON တို့ကိုလည်း ထောက်ပံ့သည်။

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` သည် မူလအားဖြင့် load-only ကိုသာ လုပ်ဆောင်သည်။ keyspace မရှိပါက `POST /pd/api/v2/keyspaces` တောင်းဆိုချက် ပို့ရန် `--auto-create` ကို ထည့်ပါ။ `state` သည် အခြေအနေက `ENABLED` မဟုတ်ပါက သုညမဟုတ်သော exit code ကို ပြန်ပေးသည်။

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` သည် လက်ရှိ session တွင် `SET anydb.org` ကို လုပ်ဆောင်ပြီး လုပ်ငန်းစဉ် ထွက်သွားပြီးနောက် ဆက်လက်တည်မြဲမနေပါ။ နောက်ဆက်တွဲ command များတွင် `--org acme` ကို အတိအလင်း ထည့်သွင်းသင့်သည်။

အချိန်ကန့်သတ်ချက် ပါရာမီတာများသည် `ms`, `s`, `m`, `h` နှင့် `d` နောက်ဆက်တွဲများကို ထောက်ပံ့ပြီး `CREATE ORG ... WITH (...)` သို့မဟုတ် `ALTER ORG ... SET (...)` ကို ဖန်တီးပေးသည်။

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` သည် လက်ရှိ org အမြင့်ဆုံးကန့်သတ်ချက်ကို ကျော်လွန်သွားခြင်း သို့မဟုတ် org အတွင်းကန့်သတ်ချက်တစ်ခုကို `0` အဖြစ် သတ်မှတ်လိုက်သည့်အခါ ဆာဗာက `42501` ကို ပြန်ပေးသည်။ CLI သည် ယင်းကို မပြောင်းလဲဘဲ ပြသပြီး တန်ဖိုးကို လျှော့ချရန် သို့မဟုတ် `OrgAdmin` နှင့် ဆက်သွယ်ရန် အကြံပြုသည်။ `RESET` သည် child layer ကို org အမြင့်ဆုံးကန့်သတ်ချက်ကို ပြန်လည်အမွေဆင့်ရစေသည်။

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Role များကို `SYS_META_ROLE` (ရုပ်ပိုင်းဆိုင်ရာ table 14) တွင် သိမ်းဆည်းထားပြီး org အလိုက် သီးခြားထားသည်။ အမည်တူ role တစ်ခုသည် အခြား org များတွင် မမြင်နိုင်ပေ။ `--conn-limit` နှင့် အချိန်ကန့်သတ်ချက်များသည်လည်း org အမြင့်ဆုံးကန့်သတ်ချက်အောက်တွင် ကန့်သတ်ထားသည်။

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` သည် `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) မှတစ်ဆင့် keyset pagination ကို ဆောင်ရွက်ပြီး row တစ်ခုချင်းစီကို streaming ဖြင့် 256-bit deterministic XOF hash (`ihash`) ကို O(1) memory ဖြင့် တွက်ချက်သည်။ block တစ်ခုချင်းစီတွင် row အရေအတွက်နှင့် hash ကို နှိုင်းယှဉ်ပြီး ပထမဆုံးကွာခြားမှုတွေ့ရှိသည့်အခါ စစ်ဆေးပြီးသား row အရေအတွက်ကို ထုတ်ပြန်ကာ သုညမဟုတ်သော exit code ကို ပြန်ပေးသည်။ `--sslmode` / `--no-tls` တို့သည် နှစ်ဖက်စလုံးတွင် တစ်ပြိုင်နက် အသုံးဝင်သည်။

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` နှင့် `pg_billing_usage_daily` တို့အပေါ် read-only query များ ဖြစ်သည်။ global format သည် `table` ဖြစ်နေသည့်အခါ `export` သည် CSV သို့ အလိုအလျောက် ပြန်လည်သုံးစွဲသည်။ JSON အဖြစ် export လုပ်ရန် `--format json` ကို အသုံးပြုပါ။

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

PD ဗားရှင်း၊ API v2 keyspace အခြေအနေ၊ Region အရေအတွက်၊ Store စာရင်း (PD က ပေးထားပါက `slow_score` ပါဝင်သည့်အထိ) နှင့် PostgreSQL port တွင် plaintext ချိတ်ဆက်မှုအပြင် `SSLRequest` တုံ့ပြန်ချက်ကို အစဉ်လိုက် စစ်ဆေးသည်။ PD၊ TiKV (Region အရေအတွက် သို့မဟုတ် Store အခြေအနေ) သို့မဟုတ် PostgreSQL probes များ မအောင်မြင်သောအခါ၊ keyspace တစ်ခု မရှိသို့မဟုတ် ပိတ်ထားသောအခါ၊ Store တစ်ခု အော့ဖ်လိုင်း သို့မဟုတ် tombstoned ဖြစ်နေသောအခါ၊ သို့မဟုတ် `slow_score` သည် 1 ထက် ကျော်လွန်သောအခါ သုညမဟုတ်သည့် exit code ကို ပြန်ပေးသည်။ သို့သော် diagnostic output အပြည့်အစုံကိုတော့ ထုတ်ပေးနေမည်ဖြစ်သည်။

## TLS သတိပေးချက်များ

- `disable`: plaintext `StartupMessage` ကိုသာ ပို့သည်။
- `allow`: ပထမဦးစွာ plaintext `StartupMessage` ကို ပို့သည်။ ဆာဗာက ငြင်းပယ်ပါက (ဥပမာ `28000`) ပြန်လည်ချိတ်ဆက်ပြီး `SSLRequest` မှတစ်ဆင့် TLS သို့ အဆင့်မြှင့်သည်။ libpq နှင့် ကိုက်ညီသည်။
- `prefer`: ပထမဦးစွာ `SSLRequest` ကို ပို့သည်။ ဆာဗာက လက်ခံပါက TLS သို့ အဆင့်မြှင့်ပြီး၊ ငြင်းပယ်ခြင်း သို့မဟုတ် handshake မအောင်မြင်ပါက plaintext သို့ ပြန်လည်ဆုတ်ယူသည်။
- `require`: TLS အဆင့်မြှင့်ခြင်းသည် မဖြစ်မနေ လိုအပ်သော်လည်း certificate ကို စစ်ဆေးအတည်ပြုခြင်း မပြုပါ (libpq semantics နှင့် ကိုက်ညီသည်)။
- `verify-ca`: certificate chain ကို စစ်ဆေးအတည်ပြုသော်လည်း hostname ကို မစစ်ဆေးပါ။ `verify-full`: chain နှင့် hostname နှစ်မျိုးစလုံးကို စစ်ဆေးအတည်ပြုသည်။ root certificate ကို `SSL_CERT_FILE` မှ ပထမဦးစွာ ဖတ်ယူသည်။ မရှိပါက Debian၊ RHEL၊ Alpine နှင့် အခြား paths တွင်ရှိသော ယေဘုယျ system bundle များကို အစဉ်လိုက် စစ်ဆေးပြီး နောက်ဆုံး fallback တွင် `SSL_CERT_DIR` directory သို့ ပြန်လည်ဆုတ်ယူသည်။

## သိရှိထားသော ကန့်သတ်ချက်များ

- `repl slot-status` သည် `pg_replication_slots` မှ raw LSN ကို ထုတ်ပြသည်။ `pgoutput` နှင့် TiKV `ResolvedTs` တို့၏ end-to-end latency ကို သိရှိရန် TiKV/CDC runtime သို့ တိုက်ရိုက်ချိတ်ဆက်မှု လိုအပ်သော်လည်း ဤ CLI က ထိုချိတ်ဆက်မှုကို မဖန်တီးပေးပါ။
- `doctor` သည် PD၊ keyspace၊ Region စုစုပေါင်းအရေအတွက်၊ Store ကျန်းမာရေးအခြေအနေ (PD က ထုတ်ပြသည့် `slow_score` ပါဝင်သည့်အထိ) နှင့် PG port ချိတ်ဆက်နိုင်မှုကို အစီရင်ခံသည်။ table တစ်ခုချင်းစီ၏ Region ဖြန့်ဝေမှုနှင့် hotspot detection များအတွက် PD statistics interfaces အပိုင်းအခြားများ လိုအပ်သည်။

## စမ်းသပ်မှုများ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

စမ်းသပ်မှု အကျုံးဝင်မှု-

- `clap_args` parsing၊ `serde_nt` configuration priority၊ `--sslmode` / `--no-tls` နှင့် `role@org` target formatting များ။
- SQL generation၊ duration parsing၊ JSON/CSV formatting နှင့် hash chunking logic များ။
- `pg/net` listener အပေါ် တည်ဆောက်ထားသော light-weight mock PG Wire responder- cleartext နှင့် SCRAM-SHA-256 authentication၊ `shell -c`၊ `billing current`၊ `org create` DDL pass-through validation နှင့် `42501` passthrough များ။
- `sslmode=allow` သည် plaintext ကို `28000` ဖြင့် ငြင်းပယ်ပြီးနောက် ပြန်လည်ချိတ်ဆက်ကာ TLS သို့ အဆင့်မြှင့်သည်။ `hash_page` error ဖြစ်ပေါ်ပြီးနောက်လည်း ချိတ်ဆက်မှုကို ပြန်လည်အသုံးပြုနိုင်ဆဲ ဖြစ်သည်။
- Store တစ်ခုသည် အော့ဖ်လိုင်းဖြစ်နေခြင်း၊ အလုပ်အပြည့်ဖြစ်နေခြင်း၊ Region အရေအတွက် မပါရှိခြင်း သို့မဟုတ် လိုအပ်သော TLS ကို ပယ်ချခြင်းတို့တွင် `doctor` က သုညမဟုတ်သော exit code တစ်ခုကို ပြန်ပေးကြောင်း စစ်ဆေးရန် PD နှင့် PG endpoint များကို simulate လုပ်သည်။
