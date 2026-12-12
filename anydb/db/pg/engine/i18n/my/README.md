# anydb_pg_engine

ပရိုဆက်အတွင်း PostgreSQL 19 အင်ဂျင်။ ၎င်းသည် ကာတယ်လော့ဂ်၊ ဆက်ရှင်၊ DDL၊ DML၊ ရိုက်တင်များ၊ ဒုတိယအဆင့်အခြေအနေနှင့် လောဂျစ်ပေါင်းစပ်မှုတို့ကို မျဉ်းပရိုတိုကောဆာဗာဖြင့် မောင်းနှင်နိုင်သော တည်ငြိမ်မော်ဂျူးအဖြစ် ပေါင်းစပ်ဖွဲ့စည်းထားသည်။

## ၎င်းသည် မည်သည့်ပြဿနာကို ဖြေရှင်းသနည်း

PostgreSQL ၏ အကောင်အထည်ဖော်မှုစတက်သည် မျဉ်းပရိုတိုကောကိုယ်တိုင်ထက် အလွန်ကျယ်ပြန့်သည်။ အင်ဂျင်နှင့် ပရိုတိုကောဆာဗာတို့ကို အက်ပ်လေယာပက်ကေ့ချ်တစ်ခုတည်းတွင် ရောထွေးထားခြင်းက အခြားအင်ဂျင်များကို ဤ parser နှင့် executor တို့နှင့် ချိတ်ဆက်ရန် အတင်းအကျပ်လိုအပ်စေပြီး အက်ပ်လေယာကိုလည်း စစ်ဆေးရန်ခက်ခဲအောင် တိုးပွားစေသည်။

ဤ crate တွင် PostgreSQL အင်ဂျင်အပိုင်းကိုသာ ထားရှိသည်။

- ကာတယ်လော့ဂ် အမြဲတမ်းသိမ်းဆည်းမှု၊ tenant ကာတယ်လော့ဂ်နှင့် descriptor cache
- ဆက်ရှင်တွင် `parser -> plan -> exec -> sysview -> gen` လမ်းကြောင်းလျှောက်လုံး အကောင်အထည်ဖော်မှု
- DDL၊ DML၊ ချိတ်လွှတ်မှု၊ index များ၊ trigger များနှင့် PL/pgSQL ရိုက်တင်များ
- ဒုတိယအဆင့်အခြေအနေများ (HNSW၊ GIN၊ full-text search၊ spill)
- နှစ်ဘက်သဘော လောဂျစ်ပေါင်းစပ်မှုနှင့် plugin extension host

ပရိုတိုကောနှင့် မသက်ဆိုင်သော Keyspace၊ ကာတယ်လော့ဂ်ပြောင်းလဲမှု subscribe များ၊ GC နှင့် configuration တို့ကို [`anydb_runtime`](https://crates.io/crates/anydb_runtime) မှ ရရှိသည်။ မျဉ်းပရိုတိုကောဆာဗာကို `anydb_pg_server` မှ ရရှိသည်။

## အသုံးပြုပုံ

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` သည် တကယ့် tenant ချစ်စစ်မှု၊ inbound replication၊ `pgoutput` outbound နှင့် မျဉ်းပရိုတိုကောဆာဗာအမျိုးအစားတို့ကို ချိတ်ဆက်ပေးသဖြင့် အက်ပ်လေယာတွင် placeholder အကောင်အထည်ဖော်မှု မလိုဘဲ တိုက်ရိုက် register လုပ်နိုင်သည်။

## လက္ခဏာများ

- လက္ခဏာမရှိ: အင်ဂျင်ကိုယ်တိုင်
- `mock`: ပရိုဆက်အတွင်း TiKV/PD စမ်းသပ်ကိရိယာကို အသက်ဝင်စေပြီး စမ်းသပ်မှုနှင့် single-node debug အတွက် အသုံးပြုရန်
- `pg_abi`: မူလ C extension host နှင့် ချိတ်ဆက်သည်
- `builtin_all` နှင့် တစ်ခုချင်းစီသော extension လက္ခဏာများ (`pg_trgm`၊ `pgcrypto`၊ `uuid_ossp`၊ `citext`၊ `unaccent`၊ `fuzzystrmatch`၊ `pgvector`၊ `hstore`): အတွင်းသွင်း extension များကို အသက်ဝင်စေသည်

`mock` သည် release build တွင် ပါဝင်မည်မဟုတ်ပေ။
