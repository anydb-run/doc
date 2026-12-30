# serde_nt

[NestedText](https://nestedtext.org) কনফিগারেশন ফাইল ও ম্যানুয়াল এডিটেড টেক্সটের জন্য।

[serde](https://serde.rs) ইকোসিস্টেমের সাথে সংযুক্ত করার সময়, মধ্যবর্তী গাছ তৈরি করে রূপান্তর দিলে হিপ অ্যালোকেশন ও কপি ওভারহেড বৃদ্ধি পায়।

`serde_nt` হলো [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax)-এর ওপর ভিত্তি করে স্ট্রিমভিত্তিক ডিজেরিয়ালাইজেশন ও সিরিয়ালাইজেশন প্রদান করে।

ডিসিরিয়ালাইজেশনে `&str` ও `Cow<str>`-এর জিরো-কপি বোরো সমর্থিত; পাতা মান স্ট্রিং হিসেবে সংখ্যা, বুলিয়ান, অক্ষর ও এনামে ম্যাপ করা হয়।

## ব্যবহার

উদাহরণ কোড দেখুন [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs)।

রান কমান্ড: `cargo run -p serde_nt --example conf`

```rust
//! NestedText-কে স্ট্রাক্টারে ডিসিরিয়ালাইজ করে, তারপর আবার টেক্সটে সিরিয়ালাইজ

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

## ইন্টারফেস

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

একক-পাস স্ট্রিমিংয়ে NestedText টেক্সটকে `T`-এ ডিসিরিয়ালাইজ করে, মধ্যবর্তী গাছ তৈরি করা হয় না, সরাসরি `&str` বা `Cow<'_, str>` বোরো নেওয়া যায়।

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

পার্স করা `nt_syntax::Value` মান-গাছ থেকে `T`-এ ডিসিরিয়ালাইজ করে।

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

একক-পাস স্ট্রিমিংয়ে NestedText টেক্সটে সিরিয়ালাইজ করে, মধ্যবর্তী `Value` গাছ অ্যালোকেশন হয় না, আউটপুটের শেষে নূ-লাইন থাকে।

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

`T`-কে অ্যাক্সড `nt_syntax::Value<'static>`-এ সিরিয়ালাইজ করে।

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

`nt_syntax::Value` মান-গাছকে আবার টেক্সটে লেখে, ফরম্যাটিং নিয়ম `to_string`-এর সাথে অভিন্ন।

### Error এবং Result

`Error`-এ `Syntax(nt_syntax::SyntaxError)` ও `Msg(String)` রয়েছে, `Error::msg` দিয়ে সেমান্টিক এরর তৈরি করা যায়।

`Result<T>` হলো `Result<T, Error>`-এর অ্যালিয়াস।

## টাইপ ম্যাপিং

- স্ট্রিং অপরিবর্তিত; সংখ্যা, বুলিয়ান (`true`/`yes` ও `false`/`no`, কেস-সংবেগী নয়), `char` ও `FromStr` টাইপ স্ট্রিং থেকে পার্স হয়
- `Option<T>`: খালি মান `None`, অখালি মান `Some`
- লিস্ট, টুপল, ম্যাপ ও স্ট্রাক্ট NestedText লিস্ট ও ডিক্ট-এর সাথে মিলে
- এনাম স্ট্রিং বা এক-কী ডিক্ট-এর সাথে মিলে, ইউনিট ভ্যারিয়েন্ট ও ডেটা-সহ ভ্যারিয়েন্ট সমর্থিত
- `#[serde(untagged)]` ও `#[serde(borrow)]` সমর্থিত; বোরোড ডিসিরিয়ালাইজেশনে জিরো-কপি

## রাইট-ব্যাক নিয়ম

- ইন্ডেন্ট নির্দিষ্ট ২ স্পেস; নূ-লাইন বা প্রারম্ভ/শেষ স্পেসযুক্ত স্ট্রিং `>` মাল্টি-লাইন ব্লক হিসেবে লেখা হয়
- এক লাইনে লেখা যায় না এমন কী (`: `, প্রারম্ভ/শেষ স্পেস, নূ-লাইন, বা গাম্বিত সংকেত দিয়ে শুরু) `: ` মাল্টি-লাইন কী হিসেবে লেখা হয়
- খালি লিস্ট `[]`, খালি ডিক্ট `{}`, খালি স্ট্রিং `key:`
- `\r\n` ও বাতুল `\r` একত্রিত `\n` হিসেবে লেখা হয়

## ত্রুটি

NestedText-এ স্কিমা সীমাবদ্ধতা নেই, সংকেত এরর লাইন-ভিত্তিক রিপোর্ট করা হয়।

বার্তা ও অফিসিয়াল ইমপ্লিমেন্টেশনের সাথে শব্দ-দর-শব্দ এক, যেমন `invalid indentation.`、`duplicate key: name.`、`expected ‘:’, found ‘}’.`।

`from_str` ও `from_value`-এর টাইপ অসম্মিলন `Error::Msg`-এ শ্রেণিভুক্ত, লাইন নম্বর থাকে না।

## পারফরম্যান্স

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench)-এর বাস্তব পরীক্ষা: 200টি নেস্টেড ডিকশনারি, `aarch64`, `--profile bench`—প্রতি অপারেশনের সময় ও হিপ অ্যালোকেশনের সংখ্যা।

| অপারেশন                         | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | বরাদ্দ সংখ্যা   |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| সিনট্যাক্স যাচাই                | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849     |
| মান-বৃক্ষে বিশ্লেষণ             | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849   |
| ডিসিরিয়ালাইজেশন（মালিকানাধীন） | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| ডিসিরিয়ালাইজেশন（ঋণগ্রহিত）    | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| সিরিয়ালাইজেশন                  | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## সীমাবদ্ধতা

- বাইট অ্যারি সমর্থিত নয়, NestedText-এ বাইনারি টাইপ নেই
- ডিক্ট কী অবশ্যই স্ট্রিং-এ সিরিয়ালাইজ করতে হবে, লিস্ট বা ডিক্ট কী হিসেবে ব্যবহার করলে এরর হবে

সামঞ্জস্যতা পরীক্ষা অফিসিয়াল টেস্ট সেটের ১৪৮টি কেস ঢাকে, বৈধ ডকুমেন্ট লেখা-ফেরতের পরে আবার পার্স করলে মান-গাছ অপরিবর্তিত থাকে।

এরর বার্তা ও লাইন নম্বরের শব্দ-দর-শব্দ তুলনা দেখুন `nt_syntax` টেস্টে।
