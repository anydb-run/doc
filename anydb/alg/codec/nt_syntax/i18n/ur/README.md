# nt_syntax

[NestedText](https://nestedtext.org) کو پارس کرتے وقت، لغوی تقسیم، انڈینٹیشن کی توثیق اور ویلیو ٹری کی تعمیر کو متعدد پاس اسکین میں تقسیم کرنے سے کئی بار ہیپ ایلوکیشن اور کاپی ہوتی ہے۔

`nt_syntax` ایک ہی پاس اسکین میں گرامر کی توثیق، زیرو کاپی ویلیو ٹری پارس، لائن لیول اسٹریمنگ اسکین اور i18n ذیلی مجموعہ نکالنا مکمل کرتا ہے۔

سنگل لائن کیز اور ویلیوز دونوں براہ راست ان پٹ سلائس سے مستعار لیتے ہیں۔

اوپری سطح کے [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt)، [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) اور [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) سبھی اس گرامر لیئر پر مبنی ہیں۔

## استعمال

نمائشی کوڈ کے لیے [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) دیکھیں۔

چلانے کا کمانڈ: `cargo run -p nt_syntax --example parse`

```rust
//! NestedText کی توثیق اور پارس کریں، لائن نمبر کے ساتھ i18n ذیلی مجموعہ درخت نکالیں

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("غیر خالی دستاویز");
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

## انٹرفیس

### check

`pub fn check(src: &str) -> Result<()>`

ایک پاس میں گرامر کی توثیق کرتا ہے، اور اضافی طور پر لائن میں برہنہ CR کو مسترد کرتا ہے تاکہ لائن وائز رائٹ بیک میں بے ترتیبی نہ ہو۔

گرامر کی خرابی ذیلی مجموعہ کی پابندی کی خرابی پر مقدم ہے، جب ان پٹ غیر موزوں ہو تو اسے غلطی سے برہنہ CR کی پابندی نہیں بتایا جائے گا۔

### validate

`pub fn validate(src: &str) -> Result<()>`

صرف دستاویز کے گرامر کی توثیق کرتا ہے، کنٹینر نہیں بناتا، اور ملٹی لائن اسٹرنگز کو جوڑتا نہیں۔

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

دستاویز کو `Value` میں پارس کرتا ہے؛ خالی دستاویز یا صرف تبصرے اور خالی لائنوں پر مشتمل ان پٹ `None` واپس کرتا ہے۔

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

i18n ذیلی مجموعہ درخت پارس کرتا ہے، 1 سے شروع ہونے والے لائن نمبر کے ساتھ `Entry` کی فہرست واپس کرتا ہے۔

روٹ ڈکشنری، نیسٹڈ ڈکشنری، سنگل یا ملٹی لائن اسٹرنگز اور خالص اسٹرنگ لسٹ کی حمایت کرتا ہے۔

ذیلی مجموعہ سے باہر کی شکلیں (ٹاپ لیول غیر ڈکشنری، ان لائن کلیکشن، ملٹی لائن کیز، لسٹ نیسٹنگ، لائن میں برہنہ CR) پہلے مکمل گرامر توثیق چلاتی ہیں۔

اس کے بعد `SyntaxError::Unsupported` رپورٹ کرتا ہے۔

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

پہلے `check` چلاتا ہے، پھر قابل ترجمہ ویلیو سیگمنٹس اسکین کرتا ہے، بائٹ رینج، انڈینٹیشن، لائن اسٹرکچر اور متن واپس کرتا ہے، خالی ویلیوز کے لیے اندراج پیدا نہیں ہوتا۔

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

زیرو کاپی کے ساتھ سنگل لائن `[...]` یا `{...}` ان لائن کلیکشن کو `Value` میں پارس کرتا ہے۔

### line_iter اور Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

غیر خالی اور غیر تبصرہ `Line` کو اسٹریمنگ انداز میں پیدا کرتا ہے:

- `line_no`: لائن نمبر
- `start` / `end` / `after`: موجودہ لائن کی ابتدا اور اختتام آفسیٹ اور اگلی لائن کے آغاز کا بائٹ آفسیٹ
- `depth` / `rest`: انڈینٹیشن خالی جگہوں کی تعداد اور انڈینٹ ہٹایا گیا متن

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

`empty_str`، `as_str`، `as_list`، `as_dict` اور `into_owned` میتھڈز فراہم کرتا ہے۔

### Entry اور Node

`Entry<'a>` ڈکشنری کلید `key`، لائن نمبر `line_no` اور ویلیو نوڈ `node` ریکارڈ کرتا ہے۔

`Node<'a>` `Str(Cow<'a, str>)`، `List(Vec<(u32, Cow<'a, str>)>)` اور `Dict(Vec<Entry<'a>>)` میں فرق کرتا ہے۔

### Item اور Kind

`Item<'a>` بائٹ رینج `span`، انڈینٹیشن خالی جگہوں کی تعداد `indent`، لائن اسٹرکچر `kind` اور متن `text` محفوظ کرتا ہے۔

`Kind<'a>` `Block` (`>` ملٹی لائن بلاک)، `List` (`-` لسٹ آئٹم) اور `Dict(&'a str)` (کولن والا ڈکشنری لیبل) میں فرق کرتا ہے۔

### render_inline، render_block اور push_indent

رائٹ بیک پرائمٹوز:

- `render_inline(out, indent, tag, text)`: سنگل لائن لیبل اور ویلیو لکھتا ہے؛ `text` میں نیو لائن ہو یا لسٹ آئٹم `key: val` کی شکل میں ہو تو `>` بلاک میں تبدیل کرتا ہے
- `render_block(out, indent, text)`: ملٹی لائن `>` بلاک کے مطابق لکھتا ہے، `\r\n` اور `\r` کو `\n` میں یکساں کرتا ہے
- `push_indent(out, indent)`: بیچ میں آگے کی انڈینٹیشن اسپیسز لکھتا ہے

### SyntaxError اور Result

`SyntaxError` گرامر کی خرابی `Line { line_no, msg }` اور ذیلی مجموعہ کی پابندی `Unsupported { line_no, msg }` میں تقسیم ہوتا ہے۔

`line`، `unsupported`، `is_unsupported` اور `dup_key` میتھڈز فراہم کرتا ہے۔

`Result<T>` `Result<T, SyntaxError>` کا عرف ہے۔

## سیمنٹکس

- اسٹیٹ مشین ایک ہی پاس کے دوران لائن کی درجہ بندی، انڈینٹیشن کی توثیق، ڈپلیکیٹ کیز کی جانچ اور درخت کی تعمیر مکمل کرتی ہے؛ `validate` اسی اسٹیٹ مشین سے گزرتا ہے لیکن کنٹینر ایلوکیٹ نہیں کرتا
- سنگل لائن کیز اور سنگل لائن ویلیوز ان پٹ سلائس سے مستعار لیتے ہیں، صرف ملٹی لائن `>` بلاک کو جوڑتے وقت اسٹرنگ ایلوکیٹ ہوتی ہے
- سرکاری NestedText ٹیسٹ سیٹ کے 148 کیسز مکمل طور پر پاس ہوئے؛ 66 UTF-8 کیسز کا متن اور لائن نمبر ایک ایک کر کے موازنہ کیا گیا، جبکہ دیگر 2 غیر UTF-8 کیسز ڈی کوڈنگ لیئر میں مسترد ہوئے
- نیسٹنگ کی گہرائی کی حد 256 ہے، حد سے تجاوز پر خرابی واپس کرتا ہے، کالنگ تھریڈ اسٹیک اوور فلو نہیں ہوگا
- خالی لائنوں اور تبصروں کو ہٹانے کے بعد، ایک ہی انڈینٹیشن والی متصل `>` لائنیں ایک ویلیو میں ضم ہو جاتی ہیں؛ `scan` کا `span` پورے ملٹی لائن بلاک کا احاطہ کرتا ہے
- توسیعی طور پر `- <key>: <value>` لسٹ ان لائن میپنگ کی حمایت کرتا ہے (کیز صرف ASCII حروف، ہندسے اور `_`/`-`/`.` تک محدود)؛ `parse_tree` اور `scan` اس طرز کو مسترد کرتے ہیں
