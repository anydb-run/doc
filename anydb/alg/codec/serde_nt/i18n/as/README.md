# serde_nt

[NestedText](https://nestedtext.org) ৰাৱৰ কনফিগুৰেচন ফাইল আৰু মানুহে সম্পৰ্কিত টেক্সটৰ বাবে নিৰ্মিত।

[serde](https://serde.rs) ঈক'চিষ্টেমৰ সৈতে সংযোগ কৰাৰ সময়ত, প্ৰথমাৱস্থানীয়া ত্ৰি গঠন কৰি তাৰ পৰা ৰূপান্তৰ কৰিলে হীৱৰ প্ৰাৰৰণ আৰু কপাৰ উপৰিভাৰ বৃদ্ধি পায়।

`serde_nt`-এই [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) ৰ ভিত্তিত ষ্ট্ৰীমিং ডিছজিৰিএলিজেচন আৰু ছিৰিএলিজেচন প্ৰদান কৰে।

বি-সংকোদনে শূন্য-কপাৰ বৰং পৰিচয় `&str` আৰু `Cow<str>` চিনাক্ত কৰে; পাতৰ মানসমূহ স্ট্ৰিংৰ দ্বাৰা সংখ্যা, বুলিয়ান, অক্ষৰ আৰু এনুমলৈ মানচিত্ৰিত কৰা হয়।

## ব্যৱহাৰ

প্ৰদৰ্শনী ক'ডটো [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs) -ত চাওক।

চলাই ক'মাণ্ড: `cargo run -p serde_nt --example conf`

```rust
//! NestedText ক স্ট্ৰাকচাৰলৈ বি-সংকোদন কৰি, তাৰ পিছত পুনৰ টেক্সটলৈ সংকোদন কৰে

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

## ইণ্টাৰফেচ

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

একবাৰ প্ৰবাহ-ধৰ্মীভাৱে NestedText টেক্সটক `T` লৈ বি-সংকোদন কৰে, মাজৰ ত্ৰি গঠন নকৰে, প্ৰত্যক্ষভাৱে `&str` বা `Cow<'_, str>` বৰং কৰিব পাৰি।

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

বিলম্বিত `nt_syntax::Value` মান ত্ৰিৰ পৰা `T` লৈ বি-সংকোদন কৰে।

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

একবাৰ প্ৰবাহ-ধৰ্মীভাৱে NestedText টেক্সটলৈ সংকোদন কৰে, মাজৰ `Value` ত্ৰি প্ৰাৰ নকৰে, আউটপুটৰ শেষত এটা ৰৈন-ন'য়ল থাকে।

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

`T` ক স্বতন্ত্ৰ আৱাৰণৰ `nt_syntax::Value<'static>` লৈ সংকোদন কৰে।

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

`nt_syntax::Value` মান ত্ৰিক টেক্সটলৈ পুনৰ লিখি আনে, বিন্যাস নিয়ম `to_string` ৰ সৈতে একে।

### Error আৰু Result

`Error` ত `Syntax(nt_syntax::SyntaxError)` আৰু `Msg(String)` থাকে; `Error::msg` ৰে অৰ্থাত্মক ত্ৰুটি গঠন কৰিব পাৰি।

`Result<T>` হৈছে `Result<T, Error>` ৰ আনুমানিক নাম।

## প্ৰকাৰৰ মেপিং

- স্ট্ৰিং প্ৰথমৰূপত মানচিত্ৰিত হয়; সংখ্যা, বুলিয়ান (`true`/`yes` আৰু `false`/`no`, বৰ্ণ প্ৰকৃতি চিনাক্ত নকৰে), `char` আৰু `FromStr` প্ৰকাৰ স্ট্ৰিংৰ পৰা ব্যাখ্যা কৰা হয়
- `Option<T>`: খালী মান `None`-ৰ সৈতে, অ-খালী মান `Some`-ৰ সৈতে সম্পৰ্কিত
- সকল, টাৰ্প, মেপিং আৰু স্ট্ৰাকচাৰ NestedText সকল আৰু প্ৰাচুৰীৰ সৈতে সম্পৰ্কিত
- এনুম স্ট্ৰিং বা এক-কী প্ৰাচুৰীৰ সৈতে সম্পৰ্কিত; ইউনিট ভেৰিয়েণ্ট আৰু ডাটা-যুক্ত ভেৰিয়েণ্ট সহ্য কৰা হয়
- `#[serde(untagged)]` আৰু `#[serde(borrow)]` সহ্য কৰা হয়; বৰং বি-সংকোদন শূন্য-কপা

## লিখি উভতোৱাৰ নিয়ম

- ইণ্ডেণ্টেশ্যন স্থিৰ ২ স্পেছ; ৰৈন-ন'য়ল বা সৰু-শেষত খালী ঠাই থকা স্ট্ৰিং `>` বহু-শাৰি ব্লকৰূপে লিখা হয়
- এক শাৰিত লিখিব নোৱাৰা কী (যি `: `, সৰু-শেষত খালী ঠাই, ৰৈন-ন'য়ল, বা গ্ৰামাৰ চিনৰে সৰু) `: ` বহু-শাৰি কীৰূপে পুনৰলিখা হয়
- খালী সকল `[]`, খালী প্ৰাচুৰী `{}`, খালী স্ট্ৰিং `key:` ৰূপে লিখা হয়
- `\r\n` আৰু খালি `\r` একেবাৰে `\n` ৰূপে লিখা হয়

## ত্ৰুটি

NestedText ত প্ৰকাৰ পৰিৱৰ্তন নাই; গ্ৰামাৰ ত্ৰুটি শাৰি অনুসৰি অৰ্থপূৰ্ণ হয়।

বক্তব্য আৰু অফিশিয়াল প্ৰত্যয়ন অক্ষৰ-দেৰা অক্ষৰ-দেৰা মিলি যায়, যেনে `invalid indentation.`、`duplicate key: name.`、`expected ‘:’, found ‘}’.`।

`from_str` আৰু `from_value` ৰ প্ৰকাৰ অসংগতি `Error::Msg` ত সংকুচিত; শাৰি নং নথাকে।

## পৰিৱেশন

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) ৰ প্ৰকৃত পৰীক্ষা: 200 টা নেষ্টেড ডিক'চনাৰী, `aarch64`, `--profile bench`, প্ৰতিটো অপাৰেচনৰ সময় আৰু হিপ এল'কাচনৰ সংখ্যা।

| অপাৰেচন                        | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | বিতৰণৰ সংখ্যা   |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| চিনটেক্স বৈধতা পৰীক্ষা         | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849     |
| মান ট্ৰিলৈ পাৰ্চ কৰা           | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849   |
| ডিচিৰিয়েলাইজেচন (মালিকানাধীন) | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| ডিচিৰিয়েলাইজেচন (ধাৰ কৰা)     | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| চিৰিয়েলাইজেচন                 | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## সীমাবদ্ধতা

- বাইট আৰেহি সমৰ্থিত নহয়; NestedText ত দ্বিতীয়ক প্ৰকাৰ নাই
- প্ৰাচুৰী কী স্ট্ৰিংলৈ সংকোদন কৰিব লাগিব; সকল বা প্ৰাচুৰী কী হিচাপে ব্যৱহাৰ কৰিলে ত্ৰুটি আহিব

একতা পৰীক্ষাই অফিশিয়াল পৰীক্ষা সংগ্ৰহৰ ১৪৮ টা কেস ধৰি থ'লে; বৈধ দস্তাবেজ পুনৰ-লিখি পুনৰ-ব্যাখ্যা কৰিলে মান ত্ৰি অপৰিবৰ্তিত থাকে।

ত্ৰুটি বক্তব্য আৰু শাৰি নংৰ অক্ষৰ-দেৰা অক্ষৰ-দেৰা তুলনা `nt_syntax` পৰীক্ষাত চাওক।
