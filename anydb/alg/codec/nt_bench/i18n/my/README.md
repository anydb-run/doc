# nt_bench

parser နှင့် serialization library များကို အကဲဖြတ်ရာတွင် အချိန်ကုန်ဆုံးမှုကို သာလျှင် စာရင်းပြုစုခြင်းသည် heap allocation ကြောင့် ဖြစ်ပေါ်သော memory ဖိအားကို ထင်ဟပ်နိုင်မည် မဟုတ်ပါ။

`nt_bench` သည် [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) နှင့် [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt) အတွက် နှိုင်းယှဉ်စံတိုင်းကို ပေးသည်။

[`nested-text`](https://docs.rs/nested-text) ကို အခြေခံလိုင်းအဖြစ် အသုံးပြု၍ ပျမ်းမျှအချိန်ကုန်ဆုံးမှုနှင့် လုပ်ဆောင်ချက်တစ်ခုလျှင် heap allocation အကြိမ်ရေကို တစ်ပြိုင်နက် တိုင်းတာပါသည်။

benchmark မပြီးဆုံးမီ deserialization နှင့် serialization လှည့်ပတ်မှုရလဒ်များကို အပြန်အလှန်စစ်ဆေးပြီး နှိုင်းယှဉ်သည့် နှစ်ဖက်စလုံး၏ အဓိပ္ပာယ်တူညီမှုကို သေချာစေပါသည်။

## အသုံးပြုနည်း

```bash
cargo run --profile bench -p nt_bench
```

နမူနာများကို memory ထဲတွင် ဖန်တီးပါသည်- nested dictionary ၂၀၀ ခု၊ တစ်ခုချင်းစီတွင် string နှစ်ခု၊ ဒြပ်စင်သုံးခုပါသော list တစ်ခုနှင့် key နှစ်ခုပါသော ခွဲ dictionary တစ်ခု ပါဝင်ပါသည် (ယင်းတွင် `desc` သည် သုံးလိုင်းပါ multi-line တန်ဖိုး ဖြစ်ပါသည်)။

လုပ်ဆောင်ချက်တစ်ခုစီကို ပထမဆုံး ၁၀ ကြိမ် အပူပေးပြီးနောက် ၂၀၀ ကြိမ် အချိန်တိုင်းတာကာ ပျမ်းမျှအချိန်ကုန်ဆုံးမှုနှင့် တစ်ကြိမ်လုပ်ဆောင်ချက်လျှင် allocation အကြိမ်ရေကို ပရင့်ထုတ်ပါသည်။

## စွမ်းဆောင်ရည် နှိုင်းယှဉ်ချက်

`aarch64` ဖြင့် လက်တွေ့တိုင်းတာမှု၊ `--profile bench`（`opt-level = 3`၊ `lto = "fat"`၊ `codegen-units = 1`）-

| လုပ်ဆောင်ချက်              | ယခု implementation             | [`nested-text`](https://docs.rs/nested-text) | allocation အရေအတွက် |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| syntax စစ်ဆေးခြင်း         | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849         |
| value tree အဖြစ် parse     | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849       |
| ဒီဆီရီယလ်လိုက်ခြင်း (ပိုင်ဆိုင်မှု) | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682 |
| ဒီဆီရီးယားလိုက်ခြင်း (ငှားယူခြင်း) | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 နှင့် 17,682 နှိုင်းယှဉ်ခြင်း   |
စီရီးယားလိုက်ခြင်း           | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415     |

အချိန်ကုန်ဆုံးမှု ပမာဏသည် hardware နှင့် compile parameter များအပေါ် မူတည်၍ ပြောင်းလဲနိုင်ပြီး အလျားလိုက် နှိုင်းယှဉ်သည့် အဆများက ပိုမို ကိုးကားစရာ ကောင်းပါသည်။

## ရှင်းလင်းချက်

- အခြေခံလိုင်းတွင် `nested-text` ၏ `loads`၊ `from_str` နှင့် `to_string` ကို အသုံးပြုထားပြီး ဤ repository နှင့် တူညီသော optimization build configuration တွင် ရှိပါသည်။
- allocation အကြိမ်ရေကို `GlobalAlloc` wrapper ဖြင့် စာရင်းပြုစုထားပြီး `alloc` နှင့် `realloc` နှစ်ခုစလုံးကို တစ်ကြိမ်စီ အဖြစ် ရေတွက်ပါသည်။
- နမူနာများကို memory ထဲတွင် ဖန်တီးထားပြီး disk သို့ မဖတ် မရေး ဖြစ်ကာ ဖိုင် ဖတ်ခြင်း/ရေးခြင်း အနှောင့်အယှက်ကို ဖယ်ထုတ်ထားပါသည်။
- မပြီးဆုံးမီ အကောင်အထည်ဖော်မှု နှစ်မျိုး၏ deserialization ရလဒ် တူညီမှု၊ borrowed version နှင့် owned version သည် field တစ်ခုချင်းစီ တူညီမှု၊ နှင့် serialization output ကို လှည့်ပတ် parse လုပ်နိုင်မှုတို့ကို စစ်ဆေးပါသည်။
