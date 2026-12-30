# phonetic_code

শূন্য বহিঃনির্ভরতার `no_std` ধ্রুপদি ধ্বনিক ভোদন অ্যালগরিদম লাইব্রেরি, নিয়ম ও আউটপুট ক্রম পুরোপুরি PostgreSQL `contrib/fuzzystrmatch`-এর সাথে সামঞ্জস্যপূর্ণ; Soundex, সিঙ্গেল-কোড Metaphone, Double Metaphone এবং Daitch-Mokotoff ছয়-অঙ্ক ধ্বনিকোড অন্তর্ভুক্ত।

- [বৈশিষ্ট্য](#বৈশিষ্ট্য)
- [ব্যবহারের উদাহরণ](#ব্যবহারের_উদাহরণ)
- [ইন্টারফেস বর্ণনা](#ইন্টারফেস_বর্ণনা)

## বৈশিষ্ট্য

- শূন্য বহিঃনির্ভরতা, শূন্য `unsafe` কোড; কেবল `core` ও `alloc` প্রয়োজন
- `soundex` চার-বাইট ভোদন ফেরত দেয়; কোনো ASCII অক্ষর না থাকলে চারটি শূন্য বাইট ফেরত দেয়, আচরণ PostgreSQL-এর সাথে সামঞ্জস্যপূর্ণ
- `soundex_difference` দুটি Soundex ভোদনের অবস্থানভিত্তিক মিল সংখ্যা গণনা করে (`0..=4`)
- `metaphone` ইনপুট ও আউটপুট দৈর্ঘ্যের ২৫৫-বাইট সীমা কঠোরভাবে যাচাই করে, `PhoneticErr`-এর মাধ্যমে ত্রুটি ফেরত দেয়
- `double_metaphone` UTF-8 অক্ষর অনুযায়ী `Ç`/`ç` এবং `Ñ`/`ñ` ডিকোড করে, নন-ল্যাটিন প্রথম-বাইট সংঘাত দূর করে; চার-বাইট প্রাইমারি কোড ও ঐচ্ছিক বিকল্প কোড ফেরত দেয়
- `daitch_mokotoff` প্রথম-বাইট-ভিত্তিক বাটলিং নিয়মে স্লিস করে এবং PostgreSQL ট্রি-ট্র্যাভার্সাল ক্রমে সকল ছয়-অঙ্ক ধ্বনিকোড আউটপুট করে

## ব্যবহারের উদাহরণ

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // চার-বাইট Soundex ভোদন ও অবস্থানভিত্তিক সাদৃশ্য গণনা।
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // সিঙ্গেল-কোড Metaphone গণনা এবং ২৫৫-বাইট ও শূন্য-ছাড়া আউটপুট সীমা যাচাই।
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphone প্রাইমারি কোড, ঐচ্ছিক বিকল্প কোড ও UTF-8 নর্মালাইজেশন প্রভাব গণনা।
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("হ্যালো"), (String::new(), None));

  // PostgreSQL ক্রমে ছয়-অঙ্ক Daitch-Mokotoff ফোনেনটিক কোড আউটপুট করা হয়।
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## ইন্টারফেস বর্ণনা

- `soundex(input: &str) -> [u8; 4]`：চার-বাইট Soundex কোড তৈরি করে (কোনো ASCII অক্ষর না থাকলে `[0; 4]` রিটার্ন করে)
- `soundex_difference(left: &str, right: &str) -> u8`：দুটি Soundex কোডের মিলিত অবস্থানের সংখ্যা গণনা করে (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>` : একক-কোড Metaphone তৈরি করে, ইনপুট ও আউটপুট 255 বাইটের বেশি হবে না
- `double_metaphone(input: &str) -> (String, Option<String>)` : চার-বাইট প্রাইমারি কোড ও ঐচ্ছিক ভিন্ন বিকল্প কোড তৈরি করে
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>` : PostgreSQL ক্রমে সব ছয়-অঙ্ক Daitch-Mokotoff ফোনেনটিক কোড তৈরি করে
- `PhoneticErr` : এরর এনাম, যাতে `InputTooLong`, `OutputTooLong` ও `ZeroOutputLen` রয়েছে; `Display` ও `core::error::Error` ইমপ্লিমেন্ট করে
