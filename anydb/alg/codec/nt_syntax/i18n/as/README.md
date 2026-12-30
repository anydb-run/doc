# nt_syntax

[NestedText](https://nestedtext.org) বিশ্লেষণ কৰোঁতে লেক্সিকেল টোকেনাইজেচন, ইন্ডেন্টেচন যাচাই আৰু ভেল্যু ট্ৰি নিৰ্মাণক বহু পাছৰ স্কেনত ভাগ কৰিলে বহুবাৰ হিপ এলোকেচন আৰু কপি হয়।

`nt_syntax` এ একক পাছ স্কেনতে ব্যাকৰণ যাচাই, শূন্য-কপি ভেল্যু ট্ৰি বিশ্লেষণ, শাৰী-স্তৰৰ ষ্ট্ৰিমিং স্কেন আৰু আন্তৰ্জাতিকীকৰণ উপসেট উদ্ধাৰ সম্পূৰ্ণ কৰে।

একক শাৰীৰ কী আৰু মান দুয়োটা পোনপটীয়াকৈ ইনপুট স্লাইচ ধাৰ কৰে।

উপৰীয়া [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) আৰু [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) সকলেই এই ব্যাকৰণ স্তৰৰ ওপৰত আধাৰিত।

## ব্যৱহাৰ

ডেম'ব'ন' ক'ড [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs)ত পোৱা যায়।

চলোৱা কামাণ্ড: `cargo run -p nt_syntax --example parse`

```rust
//! NestedText যাচাই আৰু বিশ্লেষণ কৰি শাৰী নম্বৰসহ i18n উপসেট ট্ৰি উদ্ধাৰ কৰক

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("অশূন্য নথিপত্ৰ");
  assert!(matches!(value, Value::Dict(_)));
  let dict = value.as_dict().unwrap();
  assert_eq!(dict[0].1.as_str(), Some("example.com"));
  assert_eq!(dict[2].1.as_list().unwrap().len(), 2);

  let entry_li = parse_tree(src)?;
  assert_eq!(entry_li[0].key, "host");
  assert_eq!(entry_li[2].key, "tag_li");
  Ok(())
}
```

## ইণ্টাৰফেচ

### check

`pub fn check(src: &str) -> Result<()>`

একক পাছত ব্যাকৰণ যাচাই কৰে, আৰু অতিৰিক্তভাৱে শাৰীত নগ্ন CR নাকচ কৰে, যাতে শাৰী ঘূৰাই লিখোঁতে অফছেট নহয়।

ব্যাকৰণ ত্ৰুটি উপসেট সীমাবদ্ধতাৰ ত্ৰুটিতকৈ অগ্ৰাধিকাৰ পায়; ইনপুট অবৈধ হ'লে নগ্ন CR সীমাবদ্ধতা বুলি ভুলকৈ নজনায়।

### validate

`pub fn validate(src: &str) -> Result<()>`

কেৱল নথিপত্ৰৰ ব্যাকৰণ যাচাই কৰে, কণ্টেইনাৰ নিৰ্মাণ নকৰে, আৰু বহু-শাৰী স্ট্ৰিং জোৰাও নকৰে।

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

নথিপত্ৰক `Value` লৈ বিশ্লেষণ কৰে; খালী নথিপত্ৰ বা কেৱল মন্তব্য আৰু খালী শাৰী থকা ইনপুটে `None` ঘূৰাই দিয়ে।

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

আন্তৰ্জাতিকীকৰণ উপসেট ট্ৰি বিশ্লেষণ কৰে, 1-ৰ পৰা আৰম্ভ হোৱা শাৰী নম্বৰসহ `Entry` তালিকা ঘূৰাই দিয়ে।

মূল অভিধান, নেষ্টেড অভিধান, একক বা বহু-শাৰী স্ট্ৰিং আৰু কেৱল স্ট্ৰিংৰ তালিকা সমৰ্থন কৰে।

উপসেটৰ বাহিৰৰ লিখনশৈলী (শীৰ্ষ-স্তৰ অ-অভিধান, ইনলাইন সংগ্ৰহ, বহু-শাৰী কী, তালিকা নেষ্টিং, শাৰীত নগ্ন CR) হ'লে প্ৰথমে সম্পূৰ্ণ ব্যাকৰণ যাচাই চলিব।

তাৰ পিছত `SyntaxError::Unsupported` ৰিপৰ্ট কৰে।

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

প্ৰথমে `check` চলায়, তাৰ পিছত অনুবাদযোগ্য মান অংশ স্কেন কৰে, বাইট ব্যাপ্তি, ইন্ডেন্টেচন, শাৰী গঠন আৰু পাঠ ঘূৰাই দিয়ে; খালী মানে কোনো এণ্ট্ৰি নিদিয়ে।

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

শূন্য-কপিৰে একক শাৰীৰ `[...]` বা `{...}` ইনলাইন সংগ্ৰহক `Value` লৈ বিশ্লেষণ কৰে।

### line_iter আৰু Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

খালী নোহোৱা আৰু মন্তব্য নোহোৱা `Line` ষ্ট্ৰিমিংভাৱে উৎপন্ন কৰে:

- `line_no`: শাৰী নম্বৰ
- `start` / `end` / `after`: বৰ্তমান শাৰীৰ আৰম্ভণি-শেষ অফছেট আৰু পৰৱৰ্তী শাৰীৰ আৰম্ভণি বাইট অফছেট
- `depth` / `rest`: ইন্ডেন্টেচন স্পে'চ সংখ্যা আৰু ইন্ডেন্টেচন বাদ দিয়া মূল পাঠ

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

`empty_str`, `as_str`, `as_list`, `as_dict` আৰু `into_owned` পদ্ধতি প্ৰদান কৰে।

### Entry আৰু Node

`Entry<'a>` এ অভিধান কী `key`, শাৰী নম্বৰ `line_no` আৰু মান ন'ড `node` ৰেকৰ্ড কৰে।

`Node<'a>` এ `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` আৰু `Dict(Vec<Entry<'a>>)` পৃথক কৰে।

### Item আৰু Kind

`Item<'a>` এ বাইট ব্যাপ্তি `span`, ইন্ডেন্টেচন স্পে'চ সংখ্যা `indent`, শাৰী গঠন `kind` আৰু পাঠ `text` সংৰক্ষণ কৰে।

`Kind<'a>` এ `Block` (`>` বহু-শাৰী ব্লক), `List` (`-` তালিকা আইটেম) আৰু `Dict(&'a str)` (কোলনযুক্ত অভিধান টেগ) পৃথক কৰে।

### render_inline, render_block আৰু push_indent

ঘূৰাই লিখাৰ প্ৰিমিটিভ:

- `render_inline(out, indent, tag, text)`: একক-শাৰী টেগ আৰু মান লিখে; `text` ত নতুন শাৰী থাকিলে বা তালিকা আইটেম `key: val` ৰ দৰে হ'লে `>` ব্লকলৈ সলনি কৰে
- `render_block(out, indent, text)`: বহু-শাৰী `>` ব্লক হিচাপে লিখে, `\r\n` আৰু `\r` ক `\n` লৈ একত্ৰিত কৰে
- `push_indent(out, indent)`: আগতীয়া ইন্ডেন্টেচন স্পে'চ বেট্চভাৱে লিখে

### SyntaxError আৰু Result

`SyntaxError` ক ব্যাকৰণ ত্ৰুটি `Line { line_no, msg }` আৰু উপসেট সীমাবদ্ধতা `Unsupported { line_no, msg }` লৈ ভাগ কৰা হয়।

`line`, `unsupported`, `is_unsupported` আৰু `dup_key` পদ্ধতি প্ৰদান কৰে।

`Result<T>` হৈছে `Result<T, SyntaxError>` ৰ উপনাম।

## অৰ্থবিজ্ঞান

- ষ্টেট মেচিনে একক পাছ ভ্ৰমণতে শাৰী শ্ৰেণীবিভাগ, ইন্ডেন্টেচন যাচাই, পুনৰাবৃত্তি কী পৰীক্ষা আৰু ট্ৰি নিৰ্মাণ সম্পূৰ্ণ কৰে; `validate` একে ষ্টেট মেচিনেৰে যায় কিন্তু কণ্টেইনাৰ এলোকেট নকৰে
- একক-শাৰী কী আৰু একক-শাৰী মানে ইনপুট স্লাইচ ধাৰ কৰে, কেৱল বহু-শাৰী `>` ব্লক একত্ৰিত কৰোঁতে স্ট্ৰিং এলোকেট কৰে
- অফিচিয়েল NestedText টেষ্ট চুটৰ 148 টা কেছ সম্পূৰ্ণৰূপে পাছ হয়; 66 টা UTF-8 কেছৰ পাঠ্য আৰু শাৰী নম্বৰ একে একে মিলোৱা হয়, অন্য 2 টা অ-UTF-8 কেছ ডিকোডিং স্তৰত নাকচ হয়
- নেষ্টিং গভীৰতাৰ সৰ্বোচ্চ সীমা 256, অতিক্ৰম কৰিলে ত্ৰুটি ঘূৰাই দিয়ে, কলিং থ্ৰেড ষ্টেক অভাৰফ্ল' নহয়
- খালী শাৰী আৰু মন্তব্য বাদ দিয়াৰ পিছত, একে ইন্ডেন্টেচনৰ ওচৰা-ওচৰি `>` শাৰী এটা মানলৈ একত্ৰিত হয়; `scan` ৰ `span` এ গোটেই বহু-শাৰী ব্লক সামৰি লয়
- বিস্তাৰ সমৰ্থন `- <key>: <value>` তালিকা ইনলাইন মেপিং (কী কেৱল ASCII আখৰ, অংক আৰু `_`/`-`/`.` লৈ সীমাবদ্ধ); `parse_tree` আৰু `scan` এই লিখনশৈলী নাকচ কৰে
