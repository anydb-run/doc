# anydb_fts_core

SQL dialects နှင့် storage engine များမှ လွတ်လပ်စွာ ခွဲထားသော ဘာသာစကားအမျိုးမျိုးအတွက် full-text tokenization နှင့် query core ဖြစ်သည်။ အောက်ခြေအခြေခံအားဖြင့် တရုတ်ဘာသာနှင့် ရောစပ်ဘာသာစကားသားများကို tokenization လုပ်ရန် [mcut](https://crates.io/crates/mcut) ကို အသုံးပြုထားပြီး၊ morphological normalization အတွက် [lexf](https://crates.io/crates/lexf) နှင့် ပေါင်းစပ်အသုံးပြုသည်။ `core/expr`၊ `engine/fts` နှင့် Valkey full-text search module တို့တွင် မျှဝေအသုံးပြုသည်။

## အဓိကစွမ်းဆောင်ရည်များ

- ပေါင်းစည်းထားသော `TsConfig` (ဘာသာစကားကို အလိုအလျောက်ခွဲခြားနိုင်ခြင်း၊ ရိုးရှင်း/ရိုးရာတရုတ်ဘာသာ၊ အင်္ဂလိပ်၊ ပြင်သစ်၊ ဂျာမန်၊ စပိန်၊ ရုရှား၊ အာရဗီ၊ ဟီဗရူး၊ ဂျပန်နှင့် ကိုရီးယားဘာသာများ ပါဝင်သော ဘာသာစကားများကို ထောက်ပံ့ခြင်း)
- `TsVector` တည်ဆောက်ခြင်းနှင့် serialization (phrase proximity retrieval အတွက် `<->` နှင့် `<N>` ကို ထောက်ပံ့ရန် 1-based term positions များကို ထိန်းသိမ်းထားခြင်း)
- `TsQuery` ကို parsing နှင့် evaluation လုပ်ခြင်း (prefix matching၊ weight-based filtering၊ Boolean နှင့် phrase operators များ၊ ထို့ပြင် `ts_rank` relevance scoring)
