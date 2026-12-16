# anydb_pg_err

PostgreSQL 19 သင်္ချေတိ၊ SQLSTATE ဇယား၊ `db/pg/*` အောက်ရှိ မျှဝေသော type နှင့် built-in function မက်တာဒေတာများ။

## မော်ဂျူ ဖွဲ့စည်းပုံ

- `pg_err`: `PgDiag` သည် PostgreSQL ချိတ်ဆက်မှုများအတွက် သင်္ချေတိ payload ဖြစ်ပြီး မျှဝေသော `anydb_base::SqlDiag` နှင့် alias ဖြစ်သည်။
- `pg_err_gen`: မှတ်တမ်းမှတ်သားထားသော SQLSTATE ကိန်းသေများ၊ condition အမည်များနှင့် message template များ; `SQLSTATE_*`၊ `lookup_sqlstate`၊ `lookup_condition` နှင့် `lookup_errmsg_sqlstate` တို့ကို ဖော်ပြသည်။
- `oid`: `OidMap` သည် `pg_type` မှ OID များနှင့် array OID များကို ထိန်းသိမ်းထားပြီး workspace တစ်ခုလုံးတွင် PostgreSQL type နံပါတ်များ၏ တစ်ခုတည်းသော အရင်းအမြစ်အဖြစ် ဆောင်ရွက်သည်။
- `pg_type`: `PgTypeMeta` သည် type တစ်ခုစီ၏ `oid`၊ `typname`၊ `typlen`၊ `typalign`၊ `typbyval`၊ `typarray` နှင့် `typelem` တို့ကို တစ်သမတ်တည်း ပံ့ပိုးပေးပြီး extension type အမည် mapping များနှင့် type-name resolution ကိုလည်း ပေးသည်။
- `builtin`: built-in function အမည်များ၏ ပြည့်စုံသော registry ဖြစ်ပြီး binder၊ deparser နှင့် `pg_proc` dictionary တို့က မျှဝေအသုံးပြုသည်။

## အင်္ဂါရပ်များ

မည်သည့်အင်္ဂါရပ်မျှ default အနေဖြင့် enable မလုပ်ထားပါ။ `errmsg-lookup` သည် tool သို့မဟုတ် test တစ်ခုက PostgreSQL message template များကို SQLSTATE အရ reverse-lookup လုပ်ရန် လိုအပ်သည့်အခါတွင်သာ enable လုပ်သည်။ production image များတွင် ဤ table ကို default အနေဖြင့် ထည့်သွင်းထားခြင်းမရှိပါ။

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Type မက်တာဒေတာ

`OidMap` နှင့် `PgTypeMeta` တို့ကို `db/pg/proto`၊ `db/pg/repl`၊ `db/pg/binder`၊ `db/pg/deparse`၊ `db/pg/plpgsql` နှင့် `db/pg/sysview` တို့က မျှဝေအသုံးပြုကြသည်။ `pg_type` ဇယား row များနှင့် row description များရှိ `typlen` တန်ဖိုးများ၊ ထို့ပြင် logical replication အတွက် extension type ကြေညာချက်များအားလုံးကို ဤနေရာမှ ရယူသည်။ ယင်းသို့လုပ်ခြင်းဖြင့် layer တစ်ခုစီက ကိုယ်ပိုင် ကိန်းဂဏန်း table ကို ထိန်းသိမ်းရန် မလိုအပ်တော့ပါ။

Extension type များတွင် `i8`၊ `u8`၊ `u16`၊ `u32`၊ `u64`၊ `i128`၊ `u128`၊ `vector`၊ `year`၊ `set64`၊ `binary_float`၊ `binary_double`၊ `raw`၊ `blob` နှင့် `clob` တို့ ပါဝင်သည်။ scalar များနှင့် one-dimensional array များအတွက် OID များသည် `OidMap::EXT_BASE` အပြီးတွင် သတ်မှတ်ထားသော reserved range အတွင်း ရှိသည်။
