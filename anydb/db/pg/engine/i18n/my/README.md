# anydb_pg_engine

အတွင်းပါး PostgreSQL 19 အင်ဂျင်။ ၎င်းသည် catalog၊ session၊ DDL၊ DML၊ routine များ၊ ဒုတိယအဆင့်အခြေအနေနှင့် logical replication တို့ကို wire protocol ဆာဗာဖြင့် မောင်းနှင်ရသော တည်ငြိမ်သည့် မော်ဂျူးတစ်ခုအဖြစ် ပေါင်းစပ်ပေးသည်။

## ဖြေရှင်းရန် လိုအပ်သော ပြဿနာ

PostgreSQL ၏ execution stack သည် wire protocol ကိုယ်တိုင်ထက် များစွာကြီးမားသည်။ အင်ဂျင်နှင့် protocol ဆာဗာတို့ကို application-layer crate တစ်ခုတည်းတွင် ရောထွေးထားခြင်းသည် အခြားအင်ဂျင်များအားလည်း ဤ parser နှင့် executor တို့နှင့် link လုပ်ရန် အတင်းအကျပ်ပြုစေပြီး၊ application layer သည် အဆက်မပြတ် ကျယ်ပြန့်လာကာ audit လုပ်ရန် ခက်ခဲစေသည်။

ဤ crate တွင် PostgreSQL အင်ဂျင်ပိုင်းကိုသာ ထိန်းသိမ်းထားသည်—

- catalog persistence၊ catalog စီမံခန့်ခွဲမှုနှင့် descriptor cache
- session execution—`parser -> plan -> exec -> sysview -> gen` pipeline ပြည့်စုံမှု
- DDL၊ DML၊ partition များ၊ index များ၊ trigger များနှင့် PL/pgSQL routine များ
- ဒုတိယအဆင့်အခြေအနေများ (HNSW၊ GIN၊ full-text search၊ spill)
- နှစ်ဖက်သဘော လော့ဂျစ်ကယ် ရီပလီကေးရှင်းနှင့် plugin extension host

protocol နှင့်မသက်ဆိုင်သော Keyspace၊ catalog ပြောင်းလဲမှု subscription၊ GC နှင့် configuration တို့ကို [`anydb_runtime`](https://crates.io/crates/anydb_runtime) မှ ရရှိသည်။ wire protocol ဆာဗာကိုမူ `anydb_pg_server` မှ ရရှိသည်။

## အသုံးပြုနည်း

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` သည် တကယ့်အဖွဲ့အစည်း authentication၊ inbound replication၊ `pgoutput` outbound နှင့် wire protocol ဆာဗာအမျိုးအစားများကို ချိတ်ဆက်ပေးသည်။ application layer မှ placeholder stub code မလိုဘဲ တိုက်ရိုက် register လုပ်နိုင်သည်။

## အင်္ဂါရပ်များ

- အင်္ဂါရပ်တစ်ခုမျှ မဖွင့်ထားခြင်း—အင်ဂျင် core ပိုင်း
- `mock`—စမ်းသပ်မှုနှင့် single-node debugging အတွက် အတွင်းပါး TiKV/PD simulator ကို ဖွင့်ထားသည်
- `pg_abi`: မူရင်း C extension host ကို ချိတ်ဆက်ပေးသည်
- `builtin_all` နှင့် သီးခြား extension အင်္ဂါရပ်များ (`pg_trgm`၊ `pgcrypto`၊ `uuid_ossp`၊ `citext`၊ `unaccent`၊ `fuzzystrmatch`၊ `pgvector`၊ `hstore`)—built-in extension များကို ဖွင့်ထားသည်

`mock` ကို release build တွင် ထုတ်ပယ်ထားသည်။
