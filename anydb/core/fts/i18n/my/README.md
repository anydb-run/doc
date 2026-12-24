# anydb_fts_core

တစ်ခုချိန်းသော SQL dialect နှင့် storage engine မှ လွတ်လပ်သည့် multi-language full-text tokenization နှင့် query core ဖြစ်သည်။ အောက်ခံအဆင့်တွင် [mcut](https://crates.io/crates/mcut) ကို တရုတ်ဘာသာနှင့် ရောစပ်ဘာသာစကား စာသားများကို tokenization ပြုလုပ်ရန် အသုံးပြုပြီး [lexf](https://crates.io/crates/lexf) နှင့် ပေါင်းစပ်ကာ lemmatization ကို ဆောင်ရွက်သည်။ `core/expr`၊ `engine/fts` နှင့် Valkey ၏ full-text search module များအတွက် အတူအသုံးပြုရန် ပံ့ပိုးပေးသည်။

## အဓိက လုပ်ဆောင်ချက်များ

- ပေါင်းစည်းထားသော `TsConfig` (ဘာသာစကားကို အလိုအလျောက် ခွဲခြားနိုင်ခြင်း၊ တရုတ်စာ ရိုးရှင်းနှင့် ရိုးရာပုံစံ၊ ထို့ပြင် အင်္ဂလိပ်၊ ပြင်သစ်၊ ဂျာမန်၊ စပိန်၊ ရုရှား၊ အာရဗီ၊ ဟီဗရူး၊ ဂျပန်နှင့် ကိုရီးယား ဘာသာများကို ထောက်ပံ့ခြင်း)
- `TsVector` တည်ဆောက်ခြင်းနှင့် serialization (1-based entry position အချက်အလက်များကို ထိန်းသိမ်းထားသဖြင့် `<->` နှင့် `<N>` phrase proximity search များကို ထောက်ပံ့နိုင်သည်)
- `TsQuery` ဖတ်ရှုသုံးသပ်ခြင်းနှင့် evaluation (prefix matching၊ weight အခြေပြု filtering၊ boolean နှင့် phrase operator များ၊ ထို့ပြင် `ts_rank` relevance scoring)
