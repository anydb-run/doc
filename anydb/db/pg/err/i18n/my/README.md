# anydb_pg_err

PostgreSQL 19 ရဲ့ စစ်ဆေးမှုအချက်အလက်များ၊ SQLSTATE ကက်တဲလော့ဂ်၊ နဲ့ `db/pg/*` အောက်မှာ မျှဝေထားတဲ့ အမျိုးအစားများနှင့် အတွင်းသုံးဖန်ရှင် မက်တာဒေတာများ။

## မော်ဂျူ ဖွဲ့စည်းပုံ

- `pg_err`：`PgDiag` ဆိုတာ PostgreSQL ချိတ်ဆက်မှုရဲ့ စစ်ဆေးမှု payload ဖြစ်ပြီး၊ မျှဝေထားတဲ့ `anydb_base::SqlDiag` ရဲ့ alias ဖြစ်တယ်။
- `pg_err_gen`：မောင်းနှင် ထုတ်လုပ်ထားတဲ့ SQLSTATE ကိန်းသေများ၊ အခြေအနေအမည်များနှင့် မက်ဆေ့ချ်ပုံစံများ။ `SQLSTATE_*`၊ `lookup_sqlstate`၊ `lookup_condition` နဲ့ `lookup_errmsg_sqlstate` တွေကို ပံ့ပိုးပေးတယ်။
- `oid`：`OidMap` က `pg_type` ကနေ ရတဲ့ OID တွေနဲ့ array OID တွေကို ထိန်းသိမ်းပြီး၊ လုပ်ငန်းခွင်တစ်ခုလုံးမှာ PostgreSQL အမျိုးအစားနံပါတ်များရဲ့ တစ်ခုတည်းသော အရင်းအမြစ်ဖြစ်တယ်။
- `pg_type`：`PgTypeMeta` က အမျိုးအစားတစ်ခုချင်းစီအတွက် `oid`၊ `typname`၊ `typlen`၊ `typalign`၊ `typbyval`၊ `typarray` နဲ့ `typelem` တွေကို တစ်စုတည်း ပံ့ပိုးပေးတယ်၊ extended type name mapping နဲ့ type name resolution ကိုလည်း ပေးတယ်။
- `builtin`：အတွင်းသုံးဖန်ရှင်အမည်များရဲ့ အပြည့်အစုံ registry ဖြစ်ပြီး၊ binder၊ unparser နဲ့ `pg_proc` dictionary တွေက မျှဝေအသုံးပြုတယ်။

## လုပ်ဆောင်ချက်များ

မူလအားဖြင့် လုပ်ဆောင်ချက်တစ်ခုမှ မဖွင့်ထားဘူး။ `errmsg-lookup` က ကိရိယာ သို့မဟုတ် စမ်းသပ်မှုတစ်ခုက SQLSTATE ကနေ PostgreSQL မက်ဆေ့ချ်ပုံစံကို ပြန်ရှာဖို့ လိုအပ်တဲ့အခါမှသာ ဖွင့်ထားတယ်။ ထုတ်လုပ်မှု image များမှာ မူလအားဖြင့် ဒီ table ကို မပါဝင်ဘူး။

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Type မက်တာဒေတာ

`OidMap` နဲ့ `PgTypeMeta` တွေကို `db/pg/proto`၊ `db/pg/repl`၊ `db/pg/binder`၊ `db/pg/deparse`၊ `db/pg/plpgsql` နဲ့ `db/pg/sysview` တွေက မျှဝေအသုံးပြုကြတယ်။ `pg_type` catalog row များနဲ့ row description များထဲက `typlen` တန်ဖိုးများ၊ နဲ့ logical replication ရဲ့ extended type declaration များဟာ ဒီနေရာကနေပဲ ရရှိတာဖြစ်လို့ အလွှာတစ်ခုချင်းစီက ကိုယ်ပိုင် value table များကို ထိန်းသိမ်းနေစရာ မလိုတော့ဘူး။

extended type များမှာ `i8`၊ `u8`၊ `u16`၊ `u32`၊ `u64`၊ `i128`၊ `u128`၊ `vector`၊ `year`၊ `set64`၊ `binary_float`၊ `binary_double`၊ `raw`၊ `blob` နဲ့ `clob` တွေ ပါဝင်တယ်။ scalar တွesnဲ့ 1-D array တွေရဲ့ OID များဟာ `OidMap::EXT_BASE` နောက်မှာ ရှိတဲ့ reserved range ထဲမှာ တည်ရှိကြတယ်။
