# nt_syntax

[NestedText](https://nestedtext.org) পার্স করার সময় লেক্সিকাল টোকেনাইজেশন, ইনডেন্টেশন যাচাই ও ভ্যালু ট্রি নির্মাণ একাধিক পাসে স্ক্যানে ভাগ করলে বহুবার হিপ অ্যালোকেশন ও কপি হয়。

`nt_syntax` একক পাস স্ক্যানে সিনট্যাক্স যাচাই, শূন্য-কপি ভ্যালু ট্রি পার্সিং, লাইন-স্তরের স্ট্রিমিং স্ক্যান ও আন্তর্জাতিকীকরণ সাবসেট নিষ্কাশন সম্পন্ন করে。

একক-লাইন কী ও ভ্যালু সরাসরি ইনপুট স্লাইস থেকে ধার করে।

উপরের স্তরের [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) এবং [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) সবই এই সিনট্যাক্স স্তরের ওপর ভিত্তি করে তৈরি।

## ব্যবহার

ডেমো কোডটি দেখুন [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs)।

চালনার কমান্ড：`cargo run -p nt_syntax --example parse`

```rust
//! NestedText যাচাই ও পার্স করে, লাইন নম্বরসহ i18n সাবসেট ট্রি নিষ্কাশন করে

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("অ-খালি ডকুমেন্ট");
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

## ইন্টারফেস

### check

`pub fn check(src: &str) -> Result<()>`

একক পাসে সিনট্যাক্স যাচাই করে, এবং অতিরিক্তভাবে লাইনের ভেতরে খালি CR প্রত্যাখ্যান করে, যাতে লাইনভিত্তিক রাইট-ব্যাক বেমিসমেন্ট না হয়।

সিনট্যাক্স ত্রুটি সাবসেট সীমাবদ্ধতার ত্রুটির চেয়ে অগ্রাধিকার পায়; ইনপুট অবৈধ হলে ভুলভাবে খালি CR সীমাবদ্ধতা হিসেবে রিপোর্ট করবে না।

### validate

`pub fn validate(src: &str) -> Result<()>`

শুধুমাত্র ডকুমেন্টের সিনট্যাক্স যাচাই করে, কোনো কনটেইনার তৈরি করে না, এবং বহু-লাইন স্ট্রিংও জোড়া দেয় না।

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

ডকুমেন্টকে `Value` হিসেবে পার্স করে; খালি ডকুমেন্ট বা শুধু মন্তব্য ও খালি লাইনযুক্ত ইনপুট `None` ফেরত দেয়।

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

আন্তর্জাতিকীকরণ সাবসেট ট্রি পার্স করে, 1 থেকে শুরু হওয়া লাইন নম্বরসহ `Entry` তালিকা ফেরত দেয়।

রুট ডিকশনারি, নেস্টেড ডিকশনারি, একক-বা-বহু-লাইন স্ট্রিং এবং শুধু-স্ট্রিং তালিকা সমর্থন করে।

সাবসেটের বাইরের লেখার ধরন (শীর্ষ-স্তর অ-ডিকশনারি, ইনলাইন কালেকশন, বহু-লাইন কী, তালিকা নেস্টিং, লাইনের ভেতরে খালি CR) প্রথমে সম্পূর্ণ সিনট্যাক্স যাচাই চালাবে।

এরপর `SyntaxError::Unsupported` রিপোর্ট করে।

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

প্রথমে `check` চালায়, তারপর অনুবাদযোগ্য ভ্যালু অংশ স্ক্যান করে, বাইট স্প্যান, ইনডেন্টেশন, লাইন স্ট্রাকচার ও টেক্সট ফেরত দেয়; খালি ভ্যালু কোনো এন্ট্রি তৈরি করে না।

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

শূন্য-কপিতে একক-লাইন `[...]` বা `{...}` ইনলাইন কালেকশনকে `Value` হিসেবে পার্স করে।

### line_iter এবং Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

স্ট্রিমিংভাবে অ-খালি ও অ-মন্তব্য `Line` উৎপন্ন করে：

- `line_no`：লাইন নম্বর
- `start` / `end` / `after`：বর্তমান লাইনের শুরু/শেষ অফসেট এবং পরবর্তী লাইনের শুরু বাইট অফসেট
- `depth` / `rest`：ইনডেন্টেশন স্পেস সংখ্যা ও ডি-ইনডেন্টেড বডি টেক্সট

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

`empty_str`, `as_str`, `as_list`, `as_dict` ও `into_owned` মেথড প্রদান করে।

### Entry এবং Node

`Entry<'a>` ডিকশনারি কী `key`, লাইন নম্বর `line_no` ও ভ্যালু নোড `node` সংরক্ষণ করে।

`Node<'a>` `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` ও `Dict(Vec<Entry<'a>>)` এর মধ্যে পার্থক্য করে।

### Item এবং Kind

`Item<'a>` বাইট স্প্যান `span`, ইনডেন্টেশন স্পেস সংখ্যা `indent`, লাইন স্ট্রাকচার `kind` ও টেক্সট `text` সংরক্ষণ করে।

`Kind<'a>` `Block` (`>` বহু-লাইন ব্লক), `List` (`-` তালিকা আইটেম) ও `Dict(&'a str)` (কোলনযুক্ত ডিকশনারি ট্যাগ) এর মধ্যে পার্থক্য করে।

### render_inline、render_block এবং push_indent

রাইট-ব্যাক প্রিমিটিভ：

- `render_inline(out, indent, tag, text)`：একক-লাইন ট্যাগ ও ভ্যালু লেখে; `text`-এ নতুন লাইন থাকলে বা তালিকা আইটেম `key: val` আকারে থাকলে `>` ব্লকে রূপান্তর করে
- `render_block(out, indent, text)`：বহু-লাইন `>` ব্লক হিসেবে লেখে, `\r\n` ও `\r`-কে `\n`-এ একীভূত করে
- `push_indent(out, indent)`：ব্যাচে অগ্রণী ইনডেন্টেশন স্পেস লেখে

### SyntaxError এবং Result

`SyntaxError` সিনট্যাক্স ত্রুটি `Line { line_no, msg }` ও সাবসেট সীমাবদ্ধতা `Unsupported { line_no, msg }`-এ বিভক্ত।

`line`, `unsupported`, `is_unsupported` ও `dup_key` মেথড প্রদান করে।

`Result<T>` হলো `Result<T, SyntaxError>` এর উপনাম।

## সেম্যান্টিক্স

- স্টেট মেশিন একক পাসে লাইন শ্রেণীবিভাগ, ইনডেন্টেশন যাচাই, ডুপ্লিকেট কী পরীক্ষা ও ট্রি নির্মাণ সম্পন্ন করে; `validate` একই স্টেট মেশিন ব্যবহার করে কিন্তু কনটেইনার অ্যালোকেট করে না
- একক-লাইন কী ও একক-লাইন ভ্যালু ইনপুট স্লাইস ধার করে, শুধুমাত্র বহু-লাইন `>` ব্লক একত্র করার সময় স্ট্রিং অ্যালোকেট করে
- অফিসিয়াল NestedText টেস্ট সেটের 148টি কেস সম্পূর্ণ পাস করেছে; 66টি UTF-8 কেসে টেক্সট ও লাইন নম্বর একে একে মিলিয়ে দেখা হয়েছে, অন্য 2টি অ-UTF-8 কেস ডিকোডিং স্তরে প্রত্যাখ্যাত হয়েছে
- নেস্টিং গভীরতার সর্বোচ্চ সীমা 256; সীমা অতিক্রম হলে ত্রুটি ফেরত দেওয়া হবে এবং কলিং থ্রেডের স্ট্যাক ওভারফ্লো হবে না
- খালি লাইন ও মন্তব্য বাদ দেওয়ার পর, একই ইনডেন্টেশনের পাশাপাশি `>` লাইন একটি ভ্যালুতে একত্রিত হয়; `scan`-এর `span` সম্পূর্ণ বহু-লাইন ব্লক কভার করে
- `- <key>: <value>` তালিকা ইনলাইন ম্যাপিং সমর্থন সম্প্রসারিত করে (কী সীমিত ASCII অক্ষর, সংখ্যা ও `_`/`-`/`.`); `parse_tree` ও `scan` এই লেখার ধরন প্রত্যাখ্যান করে
