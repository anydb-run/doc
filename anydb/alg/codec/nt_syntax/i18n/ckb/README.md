# nt_syntax

کاتێک [NestedText](https://nestedtext.org) پارس دەکرێت، دابەشکردنی وشەیی، پشکنینی چوونەژوورەوە و دروستکردنی درەختی بەها بە چەند خولی پشکنین دابەش بکرێن، دەبێتە هۆی چەندین جار تەرخانکردن و کۆپیکردنی هیپ.

`nt_syntax` لە یەک خولی پشکنیندا پشکنینی ڕێزمان، پارسکردنی درەختی بەها بەبێ کۆپی، پشکنینی ستریمی ئاستی هێڵ و دەرهێنانی ژێرکۆمەڵی نێونەتەوەیی تەواو دەکات.

کلیل و بەهای هێڵی تاک بە ڕاستەوخۆ لە بڕگەی ئینپووت قەرز دەگرن.

لە لایەنی سەرەوە، [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt)، [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) و [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) هەموویان لەسەر ئەم چینی ڕستەسازییە بنەڕەت دەکەن.

## بەکارهێنان

کۆدی نموونە لە [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) ببینە.

فەرمانی جێبەجێکردن: `cargo run -p nt_syntax --example parse`

```rust
//! پشکنین و پارسکردنی NestedText، دەرهێنانی درەختی ژێرکۆمەڵی i18n لەگەڵ ژمارەی هێڵ

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("دۆکیومێنتی نا-بەتاڵ");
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

## ڕوکار

### check

`pub fn check(src: &str) -> Result<()>`

ڕێزمان بە یەک خول پشکنین دەکات، و بە زیادەوە CR ی ڕووت لە ناو هێڵ ڕەت دەکاتەوە، بۆ ڕێگریکردن لە هەڵەی جێگا لە نووسینەوەی ئاراستەی هێڵ.

هەڵەی ڕێزمان پێش هەڵەی سنووری ژێرکۆمەڵ ڕاپۆرت دەکرێت؛ کاتێک ئینپووت ناڕێک نییە، بە هەڵە وەک سنووری CR ی ڕووت ڕاپۆرت ناکرێت.

### validate

`pub fn validate(src: &str) -> Result<()>`

تەنها ڕێزمانی دۆکیومێنت پشکنین دەکات، کۆنتەینەر دروست ناکات و سترینگی چەند-هێڵیش پێکەوە نالکێنێت.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

دۆکیومێنت وەک `Value` پارس دەکات؛ دۆکیومێنتی بەتاڵ یان ئینپووتی تەنها لە کۆمێنت و هێڵی بەتاڵ پێکهاتوو `None` دەگەڕێنێتەوە.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

درەختی ژێرکۆمەڵی نێونەتەوەیی پارس دەکات و لیستی `Entry` بە ژمارەی هێڵی دەستپێک لە 1 دەگەڕێنێتەوە.

پشتگیری لە فەرهەنگی ڕەگ، فەرهەنگی ناوخۆیی، سترینگی تاک-هێڵ یان چەند-هێڵ و لیستی سترینگی خاڵی دەکات.

شێوازەکانی دەرەوەی ژێرکۆمەڵ (ئاستی سەرەوەی نا-فەرهەنگ، کۆمەڵەی ناوهێڵ، کلیلی چەند-هێڵ، نەخشانی لیست، CR ی ڕووت لە ناو هێڵ) سەرەتا پشکنینی ڕێزمان تەواو دەکەن.

دواتر `SyntaxError::Unsupported` ڕاپۆرت دەکات.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

سەرەتا `check` جێبەجێ دەکات، پاشان پشکنینی بەشە بەها وەرگێڕدراوەکان دەکات، بڕگەی بایت، چوونەژوورەوە، پێکهاتەی هێڵ و دەق دەگەڕێنێتەوە؛ بەهای بەتاڵ تۆمار بەرهەم ناهێنێت.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

کۆمەڵەی ناوهێڵی تاک-هێڵی `[...]` یان `{...}` بەبێ کۆپی وەک `Value` پارس دەکات.

### line_iter و Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

بە شێوەی ستریم `Line` ی نا-بەتاڵ و نا-کۆمێنت بەرهەم دەهێنێت:

- `line_no`: ژمارەی هێڵ
- `start` / `end` / `after`: لادانی دەستپێک/کۆتایی هێڵی ئێستا و لادانی بایتی دەستپێکی هێڵی داهاتوو
- `depth` / `rest`: ژمارەی بۆشایی چوونەژوورەوە و دەقی بێ چوونەژوورەوە

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

میسۆدەکانی `empty_str`، `as_str`، `as_list`، `as_dict` و `into_owned` پێشکەش دەکات.

### Entry و Node

`Entry<'a>` کلیلی فەرهەنگ `key`، ژمارەی هێڵ `line_no` و گرێی بەها `node` تۆمار دەکات.

`Node<'a>` جیاکاری دەکات لە نێوان `Str(Cow<'a, str>)`، `List(Vec<(u32, Cow<'a, str>)>)` و `Dict(Vec<Entry<'a>>)`.

### Item و Kind

`Item<'a>` بڕگەی بایت `span`، ژمارەی بۆشایی چوونەژوورەوە `indent`، پێکهاتەی هێڵ `kind` و دەق `text` پاشەکەوت دەکات.

`Kind<'a>` جیاکاری دەکات لە نێوان `Block` (بلۆکی چەند-هێڵی `>`)، `List` (بەندی لیست `-`) و `Dict(&'a str)` (تاگی فەرهەنگ لەگەڵ دوو خاڵ).

### render_inline، render_block و push_indent

پریمیتیڤەکانی نووسینەوە:

- `render_inline(out, indent, tag, text)`: تاگ و بەهای تاک-هێڵ دەنووسێت؛ کاتێک `text` هێڵی نوێ یان بەندی لیست بە شێوەی `key: val` لەخۆدەگریت، دەگۆڕدرێت بۆ بلۆکی `>`
- `render_block(out, indent, text)`: بەپێی بلۆکی چەند-هێڵی `>` دەنووسێت، `\r\n` و `\r` یەکدەخات بۆ `\n`
- `push_indent(out, indent)`: بە کۆمەڵ بۆشایی پێشەوەی چوونەژوورەوە دەنووسێت

### SyntaxError و Result

`SyntaxError` دابەش دەبێت بۆ هەڵەی ڕێزمان `Line { line_no, msg }` و سنووری ژێرکۆمەڵ `Unsupported { line_no, msg }`.

میسۆدەکانی `line`، `unsupported`، `is_unsupported` و `dup_key` پێشکەش دەکات.

`Result<T>` ناوی جێگرەوەی `Result<T, SyntaxError>` ە.

## مانا

- ماشینی دۆخ لە یەک گەڕاندا پۆلێنکردنی هێڵ، پشکنینی چوونەژوورەوە، پشکنینی کلیلی دووبارە و دروستکردنی درەخت تەواو دەکات؛ `validate` بە هەمان ماشینی دۆخ دەڕوات بەڵام کۆنتەینەر تەرخان ناکات
- کلیل و بەهای تاک-هێڵ لە بڕگەی ئینپووت قەرز دەگرن، تەنها کاتێک بلۆکی چەند-هێڵی `>` یەکدەخرێت سترینگ تەرخان دەکرێت
- کۆمەڵەی تاقیکردنەوەی فەرمی NestedText لە 148 حاڵەت هەموویان تێپەڕین؛ 66 حاڵەتی UTF-8 بە بەراوردی بابەت بە بابەت لەگەڵ دەق و ژمارەی هێڵ پشکنراون، هەروەها 2 حاڵەتی نا-UTF-8 لە چینی دیکۆدکردن ڕەتکراونەتەوە
- سنووری قووڵی ناوخۆیی 256 ە؛ کاتێک تێپەڕێت هەڵە دەگەڕێنێتەوە و ستاکی ترێدی بانگکەر تێناپەڕێت
- دوای لابردنی هێڵی بەتاڵ و کۆمێنتەکان، هێڵەکانی `>` ی دراوسێی هەمان چوونەژوورەوە یەکدەخرێن بۆ یەک بەها؛ `span` ی `scan` تەواوی بلۆکی چەند-هێڵ دەگرێتەوە
- پشتگیریەکی زیادە بۆ نەخشانی ناوهێڵی لیست بە شێوەی `- <key>: <value>` (کلیل سنووردارە بە پیتەکانی ASCII، ژمارە و `_`/`-`/`.`); `parse_tree` و `scan` ئەم شێوازە ڕەت دەکەنەوە
