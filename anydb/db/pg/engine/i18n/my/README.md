# anydb_pg_engine

ပရိုဆက်စ်တွင်း PostgreSQL 19 အင်ဂျင်ဖြစ်သည်။ ၎င်းသည် ကတ်တလော့ဂ်၊ ဆက်ရှင်၊ DDL၊ DML၊ ရူတင်များ၊ ဒုတိယအဆင့် အခြေအနေများနှင့် လော့ဂျစ်ကယ် ရီပလီကေးရှင်းတို့ကို ဝါယာ-ပရိုတိုကော ဆာဗာမှ လှုံ့ဆော်ပေးသည့် စတေတစ်မော်ဂျူးတစ်ခုအဖြစ် စုစည်းထားသည်။

## ဖြေရှင်းပေးသည့် ပြဿနာ

PostgreSQL ၏ အက်ဆက်ရှင်း စတက်သည် ဝါယာ-ပရိုတိုကောကိုယ်တိုင်ထက် များစွာကြီးမားသည်။ အင်ဂျင်နှင့် ပရိုတိုကော ဆာဗာတို့ကို တစ်ခုတည်းသော အက်ပလီကေးရှင်းအလွှာ ကရိတ်တစ်ခုအတွင်း ရောစပ်ထားခြင်းသည် အခြားအင်ဂျင်များအား ဤ parser နှင့် executor ကို ချိတ်ဆက်ရအောင် လုပ်စေပြီး အက်ပလီကေးရှင်းအလွှာကို audit လုပ်ရန်ခက်ခဲလာသည်အထိ ကျယ်ပြန့်သွားစေသည်။

ဤကရိတ်သည် PostgreSQL အင်ဂျင်ပိုင်းကိုသာ ထိန်းသိမ်းထားသည်-

- ကတ်တလော့ဂ် ထာဝစ္စသိမ်းဆည်းမှု၊ အော်ဂဲနိုက်ဇေးရှင်း ကတ်တလော့ဂ်နှင့် descriptor cache
- ဆက်ရှင် အက်ဆက်ရှင်း- `parser -> plan -> exec -> sysview -> gen` pipeline အပြည့်အစုံ
- DDL၊ DML၊ partitioning၊ indexes၊ triggers နှင့် PL/pgSQL ရူတင်များ
- ဒုတိယအဆင့် အခြေအနေများ (HNSW၊ GIN၊ full-text search၊ spill)
- နှစ်ဖက်သဘော လော့ဂျစ်ကယ် ရီပလီကေးရှင်းနှင့် plugin extension host

ပရိုတိုကောနှင့် မသက်ဆိုင်သော Keyspace၊ ကတ်တလော့ဂ် ပြောင်းလဲမှု subscription၊ GC နှင့် configuration တို့ကို [`anydb_runtime`](https://crates.io/crates/anydb_runtime) မှ ရရှိပြီး- ဝါယာ-ပရိုတိုကော ဆာဗာကိုမူ `anydb_pg_server` မှ ရရှိသည်။

## အသုံးပြုပုံ

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` သည် အော်ဂဲနိုက်ဇေးရှင်း အတည်ပြုမှု၊ ဝင်ရောက်ရီပလီကေးရှင်း၊ `pgoutput` ထွက်ရှိရီပလီကေးရှင်းနှင့် ဝါယာ-ပရိုတိုကော ဆာဗာအမျိုးအစားများကို ချိတ်ဆက်ပေးသည်- အက်ပလီကေးရှင်းအလွှာက ၎င်းကို တိုက်ရိုက် မှတ်ပုံတင်နိုင်သဖြင့် placeholder stub များ မလိုအပ်ပေ။

## အင်္ဂါရပ်များ

- အင်္ဂါရပ် မဖွင့်ထားပါက- အင်ဂျင်၏ core ပိုင်း
- `mock`: စမ်းသပ်မှုနှင့် single-node debugging အတွက် ပရိုဆက်စ်တွင်း TiKV/PD simulator ကို ဖွင့်ပေးသည်
- `pg_abi`: မူရင်း C extension host ကို ချိတ်ဆက်ပေးသည်
- `builtin_all` နှင့် တစ်ခုချင်းစီသော extension အင်္ဂါရပ်များ (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): built-in extension များကို ဖွင့်ပေးသည်

`mock` ကို release build များတွင် ထည့်သွင်းထားခြင်း မရှိပေ။
