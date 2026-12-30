# serde_nt

[NestedText](https://nestedtext.org) بۆ فایلی ڕێکخستن و دەقی دەستە.

لەگەڵ [serde](https://serde.rs) کارکردندا، پەرواسازی دروستکردنی دارێکی ناوەندی و دڵکردنەوەی ئەو دەبێتە هۆی زیادکردنی دابەشکردنی heap و تێچووی کۆپیکردن.

`serde_nt` بە پشتیوانی [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) دێسێریالایز و سێریالایزی ڕەوتی پێشکەش دەکات.

دێژاڵکردن پشتگیری بەکارهێنانی بێ کۆپیکردن بە `&str` و `Cow<str>` دەکات، گەڵاکانی دەرەوە بە وەک نووسین بۆ ژمارە، بوولیان، تەنەو و ژێبەڵگە دەگۆڕدرێن.

## بەکارهێنان

کۆدی نموونە لە [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs) ببینە.

فرمانی جێبەجێکردن: `cargo run -p serde_nt --example conf`

```rust
//! NestedText بۆ struct دێژاڵ بکە، پاشان بۆ دەق سێریال بکەوە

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

## نەرێن

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

بە ڕووبەرو یەک جارەوە دەقی NestedText دێژاڵکرا بۆ `T`، دارەی ناوەند دروست ناکرێت، دەتوانرێت ڕاستەوخۆ `&str` یان `Cow<'_, str>` بەکاربهێنرێت.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

دێژاڵکردن لە دارە ئەگەرەیی `nt_syntax::Value` ی پێشتر شیکراوە بۆ `T`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

بە ڕووبەرو یەک جارەوە سێریالکردن بۆ دەقی NestedText، دابەشکردنی دار `Value` ی ناوەند ناکات، کۆتایی دەرچەکە newline هەڵدەگرێت.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

`T` سێریالکرا بۆ `nt_syntax::Value<'static>` ی خاوەن مالکێتی.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

دارە ئەگەرەیی `nt_syntax::Value` نوسراوەتەوە بۆ دەق، ڕێساکانی ڕیزکردنەوە وەک `to_string` یە.

### هەڵە و ئەنجام

`Error` لەخۆدەگرێت `Syntax(nt_syntax::SyntaxError)` و `Msg(String)`، و `Error::msg` بۆ دروستکردنی هەڵەی مێعۆی بەردەستە.

`Result<T>` ناوی ترێ بۆ `Result<T, Error>` یە.

## ناساندنی جۆرەکان

- نووسین وەک خۆی نابرێتەوە؛ ژمارە، بوولیان (`true`/`yes` و `false`/`no`، بێ جیاوازی مەزن/بچووک)، `char` و جۆری `FromStr` بە وەک نووسین شیکرەوە دەکرێن
- `Option<T>`: بەتاڵی بە `None` و نابەتاڵی بە `Some` وەرگیراوەتەوە
- لیست، تۆپڵ، مەپ و struct بۆ لیست و دیکشنەری NestedText وەرگیراوەتەوە
- ژێبەڵگە بە نووسین یان دیکشنەری تکیایی ڕاستەوخۆ وەرگیراوەتەوە، پشتگیری variant ی یەکەکی و variant ی لەگەڵ داتای هەیە
- پشتگیری `#[serde(untagged)]` و `#[serde(borrow)]`؛ دێژاڵکردنی سێفرۆ بێ کۆپیکردنە

## یاساکانی نووسینەوە

- ڕەهەمکردن ٢ بۆشایی ڕاستەوخۆیە؛ نووسینەکانی newline یان بۆشایی لە سەرەوە/کۆتایی هەیە بە `>` بلۆکی چەند لایینەکی نوسران
- کلیلەکانی نەمێت لە یەک هێڵدا بنوسرێن (لەخۆدەگرێن `: `، بۆشایی لە سەرەوە/کۆتایی، newline، یان لە بەڵگەی سینتاکسەوە دەست پێدەکەن) بە `: ` کیلی چەند لایینەکی نووسران
- لیستی بەتاڵ `[]`، دیکشنەری بەتاڵ `{}`، نووسینی بەتاڵ `key:` نوسران
- `\r\n` و تەنها `\r` هەموو بە `\n` نوسران

## هەڵە

NestedText هیچ بەستنەوەی پترنێ نییە، هەڵەکانی سینتاکس بە هێڵ ڕاپۆرت دەکرێن.

دەقەکان لەگەڵ پێکهاتەی فەرمی وشە بە وشە یەکدەگرن، وەک `invalid indentation.`، `duplicate key: name.`، `expected ‘:’, found ‘}’.`.

ناتەواوی جۆر لە `from_str` و `from_value` بە `Error::Msg` دابنێن، بەبێ ژمارەی هێڵ.

## خێرایی

بە تاقیکردنەوەی ڕاستەقینەی [`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): 200 دیکشنەری ناوچەپێکراو، `aarch64`، `--profile bench`، کاتی هەر کردارێک و ژمارەی دابەشکردنی هێپ.

| ۆپەراسیۆن                  | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | ژمارەى وەشاندنەکان |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| ڕاپرسینى ڕوونامە           | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849        |
| شیکردنەوە بۆ درەختى بەها   | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849      |
| دەسەریلەزکردن (خاوەن)      | 130 µs                   | 379 µs                                       | 2,438 vs 17,682    |
| دەسەریلەزکردن (بەکارهێنان) | 101 µs                   | 379 µs                                       | 638 vs 17,682      |
| زنجیرەکردن                 | 40 µs                    | 289 µs                                       | 2 vs 10,415        |

## سنوورەکان

- پشتگیری array ی بایت نییە، NestedText جۆری binary نییە
- کلیلی دیکشنەری دەبێت بۆ نووسین سێریال بکرێت، بەکارهێنانی لیست یان دیکشنەری وەک کلیل هەڵە دروست دەکات

تەستی یەکدەستیکردن ١٤٨ ڕیسا لە کۆمەڵە تەستی فەرمییەوە دایگرێت، دوای نوسینەوەی بارگیری ڕەسمی شیکردنەوەی نوێ دارە ئەگەرەیی نوێ ناکات.

بەراوردکردنی دەقی هەڵەکان و ژمارەی هێڵەکان وەک وەکە لە تەستی `nt_syntax` دەدۆزێنرێتەوە.
