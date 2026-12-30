# phonetic_code

বাহ্যিক নিৰ্ভৰতা নথকা `no_std` ধ্ৰুপদী ধ্বনি-কোডিং এলগৰিদম লাইব্ৰেৰী; নিয়ম আৰু আউটপুটৰ ক্ৰম PostgreSQL `contrib/fuzzystrmatch`-ৰ সৈতে সম্পূৰ্ণ সামঞ্জস্যপূৰ্ণ, আৰু ইয়াত Soundex, একক Metaphone, Double Metaphone আৰু Daitch-Mokotoff-ৰ ছয়-বাইট ধ্বনি-কোড অন্তৰ্ভুক্ত।

- [বৈশিষ্ট্যসমূহ](#বৈশিষ্ট্যসমূহ)
- [ব্যৱহাৰৰ উদাহৰণ](#ব্যৱহাৰৰ-উদাহৰণ)
- [ইণ্টাৰফেচৰ বিৱৰণ](#ইণ্টাৰফেচৰ-বিৱৰণ)

## বৈশিষ্ট্যসমূহ

- বাহ্যিক নিৰ্ভৰতা শূন্য, `unsafe` কোড শূন্য, কেৱল `core` আৰু `alloc` প্ৰয়োজন
- `soundex`-এ চাৰি-বাইট কোড ঘূৰাই দিয়ে; ASCII অক্ষৰ নথকাৰ ক্ষেত্ৰত চাৰিটা শূন্য বাইট ঘূৰাই দিয়ে, আচৰণ PostgreSQL-ৰ সৈতে একে
- `soundex_difference`-এ দুটা Soundex কোডৰ বিট অনুসৰি একে স্থানৰ সংখ্যা গণনা কৰে (`0..=4`)
- `metaphone`-এ ইনপুট আৰু আউটপুটৰ দৈৰ্ঘ্যৰ 255 বাইটৰ সীমা কঠোৰভাৱে যাচাই কৰে, আৰু `PhoneticErr`-ৰ জৰিয়তে ত্ৰুটি ঘূৰাই দিয়ে
- `double_metaphone`-এ UTF-8 অক্ষৰ অনুসৰি `Ç`/`ç` আৰু `Ñ`/`ñ` ডিকোড কৰে আৰু লাটিন নহোৱা প্ৰথম বাইটৰ সংঘাত দূৰ কৰে, চাৰি-বাইট মূল কোড আৰু বিকল্প বিভিন্ন বিকল্প কোড ঘূৰাই দিয়ে
- `daitch_mokotoff`-এ প্ৰথম বাইটৰ বিন্টিং নিয়মৰ ভিত্তিত স্লাইচ কৰে আৰু PostgreSQL-ৰ ট্ৰী-ট্ৰেভাৰ্ছেল ক্ৰম অনুসৰি সকলো ছয়-বাইট ধ্বনি-কোড আউটপুট কৰে

## ব্যৱহাৰৰ উদাহৰণ

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // চাৰি-বাইট Soundex কোড আৰু বিট-অনুসৰি সাদৃশ্য গণনা কৰক।
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // একক Metaphone গণনা কৰক, আৰু 255 বাইট আৰু শূন্য নহোৱা আউটপুটৰ সীমা যাচাই কৰক।
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphone-ৰ মূল কোড, বিকল্প বিকল্প কোড আৰু UTF-8 নৰ্মেলাইজেচনৰ ফলাফল গণনা কৰক।
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("নমস্কাৰ"), (String::new(), None));

  // PostgreSQL-ৰ ক্ৰম অনুসৰি ছয়টা Daitch-Mokotoff ধ্বনি-কোড আউটপুট কৰক।
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## ইণ্টাৰফেচৰ বিৱৰণ

- `soundex(input: &str) -> [u8; 4]`: চাৰি-বাইট Soundex কোড তৈয়াৰ কৰে (ASCII অক্ষৰ নথকাৰ ক্ষেত্ৰত `[0; 4]` ঘূৰাই দিয়ে)
- `soundex_difference(left: &str, right: &str) -> u8`: দুটা Soundex কোডৰ একে স্থানৰ সংখ্যা গণনা কৰে (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: একক Metaphone তৈয়াৰ কৰে, ইনপুট আৰু আউটপুট 255 বাইটৰ বেছি হ'ব নোৱাৰে
- `double_metaphone(input: &str) -> (String, Option<String>)`: চাৰি-বাইট মূল কোড আৰু বিকল্প বিভিন্ন বিকল্প কোড তৈয়াৰ কৰে
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: PostgreSQL-ৰ ক্ৰম অনুসৰি সকলো ছয়-বাইট Daitch-Mokotoff ধ্বনি-কোড তৈয়াৰ কৰে
- `PhoneticErr`: ত্ৰুটি এনাম, ইয়াত `InputTooLong`, `OutputTooLong` আৰু `ZeroOutputLen` অন্তৰ্ভুক্ত, আৰু ই `Display` তথা `core::error::Error` বাস্তৱায়িত কৰে
