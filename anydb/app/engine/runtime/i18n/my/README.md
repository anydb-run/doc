# anydb_runtime

core တစ်ခုလက်ရှိ protocol-agnostic cluster runtime ကိုမျှဝေအသုံးပြုသည်။ PostgreSQL၊ MariaDB၊ Oracle နှင့် Valkey frontends များသည် ဤလွှာကိုအတူသုံးပြီး၊ frontends အနက်မှတစ်ခုခုက protocol packages အနက်မှအခြားတစ်ခုခုကို reverse dependency မမှမဖြစ်အောင် ကာကွယ်ထားသည်။

## ၎င်းကပြဿနာဘာကိုဖြေရှင်းလဲ

compute node တစ်ခု၏ core တစ်ခုစီတွင် Keyspace ကို parse လုပ်ရန်၊ catalog ကိုမည်၊ org နှင့် usage ကိုဖတ်ရှုရန်၊ catalog changes ကို subscribe လုပ်ရန်၊ GC safe point ကို advance လုပ်ရန် လိုအပ်သည်။ ဤ capability များသည် wire protocol နှင့်လွတ်လပ်ပြီး၊ protocol package အတွင်းထည့်ရှိလျှင် engines များအချင်းချင်း mutual dependency ဖြစ်စေမည်။

ဤ crate သည် protocol-agnostic အပိုင်းများသာရယူထားသည်-

- five-view Keyspace parsing (`<prefix>_sys` နှင့် `<prefix>_<engine>` လေးခု)
- catalog၊ org plane နှင့် cross-engine usage aggregation
- ordered catalog change subscription နှင့် cross-core invalidation projection
- PD safe point registration နှင့် catalog GC queue advancement

## အသုံးပြုနည်း

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

real cluster များအတွက် `CoreClusterRuntime::connect_real` သို့ပြောင်းအသုံးပြုပြီး၊ အခြား interfaces များအားလုံးတူညီသည်။

## Features

- default (no features): real TiKV/PD path များသာ
- `mock`: in-process TiKV/PD simulator ကိုဖွင့်ပြီး testing နှင့် single-node debugging အတွက်သုံး
- `sql`: protocol-agnostic SQL runtime environment `SqlRuntimeEnv` ကိုပါဝင်စေပြီး SQL dialect frontends များအတွက် reuse လုပ်နိုင်

`mock` သည် release build များထဲမပါဝင်၊ `sql` သည် execution context၊ dialect၊ tokenization၊ partitioning နှင့် tuple key များသာ include လုပ်ပြီး protocol parser မည်သို့မှမပါဝင်။
