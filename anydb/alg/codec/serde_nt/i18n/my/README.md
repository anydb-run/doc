# serde_nt

[NestedText](https://nestedtext.org) သည် config ဖိုင်များနှင့် လူကိုယ်တိုင်တည်းဖြတ်သော စာသားများအတွက် ဖြစ်သည်။

[serde](https://serde.rs) ဂေဟစနစ်နှင့် ချိတ်ဆက်သောအခါ အလယ်အလတ် tree ကို အရင်တည်ဆောက်ပြီးမှ ပြောင်းလဲခြင်းသည် heap ခွဲဝေမှုနှင့် copy ကုန်ကျမှုကို တိုးစေသည်။

`serde_nt` သည် [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) ကို အခြေခံ၍ streaming deserialization နှင့် serialization ကို ပံ့ပိုးပေးသည်။

deserialize တွင် zero-copy ငှားယူမှုဖြင့် `&str` နှင့် `Cow<str>` ကို ပံ့ပိုးပြီး အရွက်တန်ဖိုးများကို စာသားအဖြစ် နံပါတ်၊ boolean၊ char နှင့် enum သို့ map လုပ်သည်။

## အသုံးပြုနည်း

ဥပမာကုဒ်ကို [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs) တွင် ကြည့်ရှုနိုင်သည်။

လုပ်ဆောင်ရန် command：`cargo run -p serde_nt --example conf`

```rust
//! NestedText ကို struct သို့ deserialize လုပ်ပြီး စာသားသို့ ပြန် serialize လုပ်ပါ

use serde::{Deserialize, Serialize};

#[derive(Debug, PartialEq, Serialize, Deserialize)]
struct Conf {
  host: String,
  port: u16,
  debug: bool,
  tag_li: Vec<String>,
}

fn main() -> serde_nt::Result<()> {
  let text = "host: example.com\nport: 8080\ndebug: no\ntag_li:\n  - alpha\n  - beta\n";
  let conf: Conf = serde_nt::from_str(text)?;
  assert_eq!(conf.port, 8080);

  let out = serde_nt::to_string(&conf)?;
  assert_eq!(serde_nt::from_str::<Conf>(&out)?, conf);
  Ok(())
}
```

## API

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

NestedText စာသားကို တစ်ကြိမ်တည်း streaming ဖြင့် `T` သို့ deserialize လုပ်ပြီး အလယ်အလတ် tree ကို မတည်ဆောက်ပါ၊ `&str` သို့မဟုတ် `Cow<'_, str>` ကို တိုက်ရိုက် ငှားယူနိုင်သည်။

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

ပိုင်းခြားပြီးသော `nt_syntax::Value` တန်ဖိုး tree မှ `T` သို့ deserialize လုပ်သည်။

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

တစ်ကြိမ်တည်း streaming ဖြင့် NestedText စာသားအဖြစ် serialize လုပ်ပြီး အလယ်အလတ် `Value` tree ကို မခွဲဝေပါ၊ ထွက်ရှိမှုအဆုံးတွင် newline ပါသည်။

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

`T` ကို ပိုင်ဆိုင်မှုအပြည့်ရှိသော `nt_syntax::Value<'static>` အဖြစ် serialize လုပ်သည်။

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

`nt_syntax::Value` တန်ဖိုး tree ကို စာသားသို့ ပြန်ရေးပြီး ဖော်မတ်စည်းမျဉ်းများသည် `to_string` နှင့် တူညီသည်။

### Error နှင့် Result

`Error` တွင် `Syntax(nt_syntax::SyntaxError)` နှင့် `Msg(String)` ပါဝင်ပြီး `Error::msg` ဖြင့် semantic error ကို တည်ဆောက်နိုင်သည်။

`Result<T>` သည် `Result<T, Error>` ၏ alias ဖြစ်သည်။

## မျိုးစဉ် mapping

- စာသားများကို မူရင်းအတိုင်း map လုပ်သည်၊ နံပါတ်၊ boolean (`true`/`yes` နှင့် `false`/`no`၊ အကြီးအသေး မခွဲခြား)၊ `char` နှင့် `FromStr` အမျိုးအစားများကို စာသားအဖြစ် parse လုပ်သည်
- `Option<T>`：အလွတ်တန်ဖိုးသည် `None` နှင့် ကိုက်ညီပြီး အလွတ်မဟုတ်သောတန်ဖိုးသည် `Some` နှင့် ကိုက်ညီသည်
- စာရင်း၊ tuple၊ map နှင့် struct များသည် NestedText ၏ စာရင်းနှင့် အဘိဓာန်နှင့် ကိုက်ညီသည်
- enum သည် စာသား သို့မဟုတ် single-key dict နှင့် ကိုက်ညီပြီး unit variant နှင့် data ပါသော variant များကို ပံ့ပိုးသည်
- `#[serde(untagged)]` နှင့် `#[serde(borrow)]` ကို ပံ့ပိုးသည်၊ ငှားယူ deserialize သည် zero-copy ဖြစ်သည်

## ပြန်ရေးသားခြင်း စည်းမျဉ်းများ

- အင်ဒန်တေးရှင်းကို space 2 ခုဖြင့် ပုံသေသတ်မှတ်သည်၊ newline ပါသော သို့မဟုတ် အစ/အဆုံးတွင် whitespace ရှိသော စာသားများကို `>` multiline block အဖြစ် ရေးသည်
- တစ်ကြောင်းတည်းဖြင့် မရေးနိုင်သော key (`: `၊ အစ/အဆုံး whitespace၊ newline ပါသည် သို့မဟုတ် syntax indicator ဖြင့် စတင်သည်) ကို `: ` multiline key အဖြစ် ပြန်ရေးသည်
- အလွတ်စာရင်းကို `[]`၊ အလွတ်အဘိဓာန်ကို `{}`၊ အလွတ်စာသားကို `key:` အဖြစ် ရေးသည်
- `\r\n` နှင့် bare `\r` ကို `\n` အဖြစ် တစ်ပြေးညီ ရေးသည်

## ဗလင်

NestedText တွင် schema ကန့်သတ်ချက် မရှိပါ၊ syntax error များကို လိုင်းအလိုက် အစီရင်ခံသည်။

စာသားများသည် တရားဝင် implementation နှင့် တစ်လုံးချင်း တူညီသည်၊ ဥပမာ `invalid indentation.`၊ `duplicate key: name.`၊ `expected ‘:’, found ‘}’.`။

`from_str` နှင့် `from_value` ၏ အမျိုးအစား မကိုက်ညီမှုကို `Error::Msg` အဖြစ် သတ်မှတ်ပြီး လိုင်းနံပါတ် မပါဝင်ပါ။

## စွမ်းဆောင်ရည်

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) လက်တွေ့စမ်းသပ်ချက်— nested dictionary 200 ခု၊ `aarch64`၊ `--profile bench`၊ လုပ်ဆောင်မှုတစ်ခုအတွက် ကုန်ဆုံးသောအချိန်နှင့် heap allocation အကြိမ်ရေ။

| လုပ်ဆောင်ချက်                 | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | ခွဲဝေအကြိမ်     |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| ဂရမ်မာစစ်ဆေးခြင်း             | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849     |
| တန်ဖိုးသစ်ပင်အဖြစ်ဖတ်ရှုခြင်း | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849   |
| ပြန်ဖန်တီးခြင်း（ပိုင်ဆိုင်） | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| ပြန်ဖန်တီးခြင်း（တည်းခို）    | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| စီးရီးပြုခြင်း                | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## ကန့်သတ်ချက်

- byte array ကို မပံ့ပိုးပါ၊ NestedText တွင် binary အမျိုးအစား မရှိပါ
- dict key များကို စာသားအဖြစ် serialize လုပ်ရမည်၊ စာရင်း သို့မဟုတ် အဘိဓာန်ကို key အဖြစ် အသုံးပြုပါက error ဖြစ်မည်

conformance test သည် တရားဝင် test set ၏ test case 148 ခုကို လွှမ်းခြုံပြီး တရားဝင်စာတမ်းကို ပြန်ရေးပြီးနောက် ပြန်လည် parse လုပ်သောအခါ value tree မပြောင်းလဲဘဲ ရှိနေသည်။

error စာသားနှင့် လိုင်းနံပါတ်များကို တစ်လုံးချင်း နှိုင်းယှဉ်ခြင်းကို `nt_syntax` test တွင် ကြည့်ပါ။
