# nt_syntax

[NestedText](https://nestedtext.org) ሲታተም፣ የቃል ማጣራት፣ የፍጥሻ ማረጋገጥ እና የዋጋ ጠል መገንባት ወደ ብዙ ዙሮች ሲከፋፈሉ ብዙ ሐይቅ ድርሻዎችን እና ምብጭቶችን ያስከትላል።

`nt_syntax` በአንድ ዙር ውስጥ የቋንቋ ማረጋገጥን፣ ዜሮ-ምብጭት የዋጋ ጠል ማቀናጸጥን፣ የሂደት-ደረጃ ስካንን እና የi18n ንክኪ ማውጣትን ያጠናቋል።

አንድ-ሂደት ቁልፎች እና ዋጋዎች ሁለቱም በቀጥታ የግቤት ክፍሎችን ይተግበራሉ።

ከላይ ያሉት [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt)፣ [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) እና [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) ሁሉም በዚህ የስነ-ቅርጽ ንብርብር ላይ የተመሠረቱ ናቸው።

## ጥቅም

የምሳሌ ኮዱን [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) ውስጥ ይመልከቱ።

የስሪት ትዕዛዝ፦ `cargo run -p nt_syntax --example parse`

```rust
//! NestedTextን ማረጋገጥና ማቀናጸጥ፣ ከሂደት ቁጥሮች ጋር i18n ንክኪ ጠልን መውጣት

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("ከባዶ የማይል ሰነድ");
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

## መገቢ

### check

`pub fn check(src: &str) -> Result<()>`

በአንድ ዙር የቋንቋ ማረጋገጥ፤ በተጨማሪም በሂደቶች ውስጥ ባዶ CRን ይገድባል፣ ለሂደት-ወደ-ግራ የጭረጃ መተግበሪያ ስህተትን ለመከላከል።

የቋንቋ ስህተቶች ከንክኪ ግደታ ስህተቶች በፊት ይመጣሉ፤ ግቤት ሲያይዝም ስለ ባዶ CR ግደታ ስህተት አይገለጽም።

### validate

`pub fn validate(src: &str) -> Result<()>`

የጽሑፍ ቋንቋ ብቻ ያረጋግጣል፣ አያጭነቶችን አያገንባም፣ የብዙ-ሂደት ጽሁፎችንም አያጣምርም።

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

ሰነድን ወደ `Value` ያቀናጥጣል፤ ባዶ ሰነድ ወይም አስረሚዎች እና ባዶ ሂደቶች ብቻ ያለባቸው ግቤት `None` ይመልሳል።

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

i18n ንክኪ ጠልን ያቀናጥጣል፣ ከ1 ጀምሮ ሂደት ቁጥሮች ያሉትን `Entry` ዝርዝር ይመልሳል።

የሥገሥጥ መስፈርት፣ የሥገሥጥ ነፍጣጭ፣ አንድ-ሂደት ወይም ብዙ-ሂደት ጽሁፎች እና ቀላል ጽሁፍ ዝርዝሮችን ያግዛል።

ከንክኪ ውጭ ያሉ ጽሁፎች (ላይኛው ደረጃ ማይ-መስፈርት፣ ቅጽ-አካል ስብስቦች፣ ብዙ-ሂደት ቁልፎች፣ ዝርዝር ነፍጣጭ፣ በሂደቶች ውስጥ ባዶ CR) በመጀመሪያ የቋንቋ ማረጋገጥ ያጠናቃቃሉ።

ከዚያ `SyntaxError::Unsupported` ይገለጻል።

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

መጀመሪያ `check` ያስገባል፣ ከዚያ ተተርጎሚ የሆኑ ዋጋ ክፍሎችን ያስከኛል፣ የባት አጠቃቀሞችን፣ ፍጥሻን፣ ሂደት መዋቅርን እና ጽሁፍን ይመልሳል፤ ባዶ ዋጋዎች መዝገብ አያፍጣሉም።

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

ዜሮ-ምብጭት አንድ-ሂደት `[...]` ወይም `{...}` ቅጽ-አካል ስብስቦችን ወደ `Value` ያቀናጥጣል።

### line_iter እና Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

ካልባዶና ካላስረሚ `Line` ይፍጠራል፦

- `line_no`፦ ሂደት ቁጥር
- `start` / `end` / `after`፦ የአሁን ሂደት መጀመሪያ/መጨረሻ ክፍል-ግዛቶች እና የቀጣይ ሂደት መጀመሪያ ባት ክፍል-ግዛት
- `depth` / `rest`፦ የፍጥሻ ቃጭራ ብዛት እና ያለ-ፍጥሻ ሥነ-ሥነት

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

`empty_str`፣ `as_str`፣ `as_list`፣ `as_dict` እና `into_owned` ዘዴዎችን ይሰጣል።

### Entry እና Node

`Entry<'a>` የመስፈርት ቁልፍ `key`ን፣ ሂደት ቁጥር `line_no`ን እና ዋጋ ነጥብ `node`ን ይመዝግባል።

`Node<'a>` `Str(Cow<'a, str>)`ን፣ `List(Vec<(u32, Cow<'a, str>)>)`ን እና `Dict(Vec<Entry<'a>>)`ን ይለያል።

### Item እና Kind

`Item<'a>` የባት አጠቃቀም `span`ን፣ የፍጥሻ ቃጭራ ብዛት `indent`ን፣ ሂደት መዋቅር `kind`ን እና ጽሁፍ `text`ን ያስቀምጣል።

`Kind<'a>` `Block`ን (`>` ብዙ-ሂደት ቦክስ)፣ `List`ን (`-` ዝርዝር አባል) እና `Dict(&'a str)`ን (በማስገደብ ያለ መስፈርት ማርከራ) ይለያል።

### render_inline, render_block እና push_indent

የመመለሻ መሠረታዊ ዘዴዎች፦

- `render_inline(out, indent, tag, text)`፦ አንድ-ሂደት ማርከራ እና ዋጋን ያስገባል፤ `text` ነሀተ-ግብር ወይም ስርዓት-አባል ቅርጽ `key: val` ሲሆን ወደ `>` ቦክስ ይቀይረዋል
- `render_block(out, indent, text)`፦ በብዙ-ሂደት `>` ቦክስ ያስገባል፣ `\r\n`ን እና `\r`ን ወደ `\n` ያጣጥማል
- `push_indent(out, indent)`፦ የቅድመ-ፍጥሻ ቃጭራዎችን በቡንዴ ያስገባል

### SyntaxError እና Result

`SyntaxError` ወደ የቋንቋ ስህተት `Line { line_no, msg }` እና ንክኪ ግደታ `Unsupported { line_no, msg }` ይከፈላል።

`line`፣ `unsupported`፣ `is_unsupported` እና `dup_key` ዘዴዎችን ይሰጣል።

`Result<T>` የ `Result<T, SyntaxError>` ቀሪ-ስም ነው።

## ሴማንቲክስ

- የከበዳ-መካከለኛ በአንድ ዙር የሂደት ምደባን፣ የፍጥሻ ማረጋገጥን፣ ተደጋጋሚ ቁልፍ ምርመራን እና ጠል መገንባትን ያጠናቋል፤ `validate` ተመሳሳይ ከበዳ-መካከለኛ ይጠቀማል ነገር ግን አያጭነቶችን አይመዝግብም
- አንድ-ሂደት ቁልፎች እና ዋጋዎች የግቤት ክፍሎችን ይተግበራሉ፤ ጽሁፎች ብቻ በብዙ-ሂደት `>` ቦክሶች ሲዋሃዱ ይመዘገባሉ
- ጠቅላላ NestedText ፈተና ወረቀት 148 ሁሉም ዓጅቦች ያለፉ፤ 66 UTF-8 ዓጅቦች ለእያንዳንዱ ጽሁፍና ሂደት ቁጥር ያነጻጽራሉ፣ ሌሎች 2 አይ-UTF-8 ዓጅቦች በመተርጎሚ ደረጃ ተደምሰዋል
- ነፍጣጭ ጥልቀት ወሰን 256 ነው፤ ሲያልፍ ስህተት ይመልሳል፣ የሚጠራውን ጊዜ መስኮት አይጠፋም
- ባዶ ሂደቶችና አስረሚዎች ከተታገዱ በኋላ፣ ተመሳሳይ ፍጥሻ ያላቸው አጎራባሪ `>` ሂደቶች ወደ አንድ ዋጋ ይዋሃዳሉ፤ `scan` `span` ሙሉውን ብዙ-ሂደት ቦክስ ያጠቃል
- የ `- <key>: <value>` ዝርዝር ቅጽ-አካል ማጣመር ተጨማሪ ድጋፍ (ቁልፍ ለASCII ፊደላት፣ አዴፊቶችና `_`/`-`/`.` ውስጥ ይገደባል)፤ `parse_tree` እና `scan` ይህን ጽሁፍ ይገድባሉ
