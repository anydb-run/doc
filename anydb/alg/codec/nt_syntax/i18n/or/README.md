# nt_syntax

[NestedText](https://nestedtext.org) ବିଶ୍ଳେଷଣ ସମୟରେ, ସାଂକେତିକ ବିଭାଜନ, ଆଣ୍ଟି-ଇନ୍ଡେନ୍ସ ପ୍ରମାଣୀକରଣ ଓ ମୂଲ୍ୟ-ବୃକ୍ଷ ନିର୍ମାଣକୁ ଅନେକ ପାସ୍ ସ୍କାନରେ ବିଭକ୍ତ କଲେ ଅନେକ ହିପ୍ ଆଲୋକେସନ ଓ କପିଂ ସୃଷ୍ଟି ହୁଏ।

`nt_syntax` ଏକକ ପାସ୍ ସ୍କାନ ମଧ୍ୟରେ ସାଂକେତିକ ପ୍ରମାଣୀକରଣ, ଶୂନ-କପି ମୂଲ୍ୟ-ବୃକ୍ଷ ବିଶ୍ଳେଷଣ, ଲାଇନ୍-ସ୍ତରୀୟ ଫ୍ଲୋଇଂ ସ୍କାନ ଓ ଆନ୍ତର୍ଜାତୀୟୀକରଣ ଅବ-ସେଟ୍ ନିର୍ଗମନ ସମ୍ପୂର୍ଣ୍ଣ କରେ।

ଇକ-ଲାଇନ୍ କି ଓ ମୂଲ୍ୟ ଉଭୟ ପ୍ରବେଶ ସ୍ଲାଇସ୍-କୁ ସ୍ୱଳ୍ପରେ ଅଧିକାର କରେ।

ଉପର ସ୍ତରର [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) ଏବଂ [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) ସମସ୍ତେ ଏହି ସିଣ୍ଟାକ୍ସ ସ୍ତର ଉପରେ ଆଧାରିତ।

## ବ୍ୟବହାର

ଡେମୋ କୋଡ୍ ପାଇଁ [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) ଦେଖନ୍ତୁ।

ଚାଲାଇବା କମାଣ୍ଡ: `cargo run -p nt_syntax --example parse`

```rust
//! NestedText ପ୍ରମାଣୀକରଣ ଓ ବିଶ୍ଳେଷଣ, ଲାଇନ୍ ନମ୍ବର ସହ i18n ଅବ-ସେଟ୍ ବୃକ୍ଷ ନିରୂପଣ

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("ଖାଲି ନୁହେଁ ଡକ୍ୟୁମେଣ୍ଟ");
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

## ଇଣ୍ଟରଫେସ୍

### check

`pub fn check(src: &str) -> Result<()>`

ଏକକ ପାସ୍ ସାଂକେତିକ ପ୍ରମାଣୀକରଣ, ଏବଂ ଲାଇନ୍ ମଧ୍ୟରେ ଖାଲି CR-କୁ ପ୍ରତିସେଧ କରେ, ଲାଇନ୍-ଦିଗରେ ଲେଖା-ପାଠ ଚୁକ୍ତି ରୋକିବା ପାଇଁ।

ସାଂକେତିକ ତ୍ରୁଟି ଅବ-ସେଟ୍ ସୀମା ତ୍ରୁଟି ପାଇଁ ପ୍ରାଧାନ୍ୟ ପ୍ରାପ୍ତ; ପ୍ରବେଶ ଅବିଧିମାନ ଥିଲେ ଖାଲି CR ସୀମା ଭାବରେ ଭୁଲ୍ ଅବଗତ ହେବ ନାହିଁ।

### validate

`pub fn validate(src: &str) -> Result<()>`

କେବଳ ଡକ୍ୟୁମେଣ୍ଟ ସାଂକେତିକ ପ୍ରମାଣୀକରଣ କରେ, କଣ୍ଟେନର ନ ତିଆରେ, ମଲ୍ଟି-ଲାଇନ୍ ସ୍ଟ୍ରିଂ ମଧ୍ୟ ନ ଯୋଡ଼େ।

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

ଡକ୍ୟୁମେଣ୍ଟକୁ `Value` ଭାବରେ ବିଶ୍ଳେଷଣ କରେ; ଖାଲି ଡକ୍ୟୁମେଣ୍ଟ କିମ୍ବା କେବଳ ମେମୋ ଓ ଖାଲି ଲାଇନ୍ ଥିବା ପ୍ରବେଶ ପାଇଁ `None` ଫେରାଏ।

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

ଆନ୍ତର୍ଜାତୀୟୀକରଣ ଅବ-ସେଟ୍ ବୃକ୍ଷ ବିଶ୍ଳେଷଣ କରେ, 1-ଆରମ୍ଭ ଲାଇନ୍ ନମ୍ବର ସହ `Entry` ଲିଷ୍ଟ ଫେରାଏ।

ମୂଳ ଡିକ୍ଟ, ସମ୍ଭୁକ୍ତ ଡିକ୍ଟ, ଇକ-ଲାଇନ୍ କିମ୍ବା ମଲ୍ଟି-ଲାଇନ୍ ସ୍ଟ୍ରିଂ ଓ ଶୁଦ୍ଧ ସ୍ଟ୍ରିଂ ଲିଷ୍ଟର ସହାୟତା ଦିଏ।

ଅବ-ସେଟ୍ ବାହାର ଲେଖା (ମୂଳ ଡିକ୍ଟ-ଭିନ୍ଟ, ଲାଇନ୍-ଆନ୍ତରୀୟ ସେଟ୍, ମଲ୍ଟି-ଲାଇନ୍ କି, ଲିଷ୍ଟ ସମ୍ଭୁକ୍ତ, ଲାଇନ୍ ମଧ୍ୟରେ ଖାଲି CR) ପାଇଁ ପ୍ରଥମେ ସାଂକେତିକ ପ୍ରମାଣୀକରଣ ସମ୍ପୂର୍ଣ୍ଣ ହୁଏ।

ତା'ପରେ `SyntaxError::Unsupported` ଅବଗତ।

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

ପ୍ରଥମେ `check` ଚାଳନା, ତା'ପରେ ଅନୁବାଦଯୋଗ୍ୟ ମୂଲ୍ୟ ଅଂଶ ସ୍କାନ କରେ, ବାଇଟ୍ ଅଞ୍ଚଳ, ଆଣ୍ଟି-ଇନ୍ଡେନ୍ସ, ଲାଇନ୍ ଗଠନ ଓ ପାଠ ପ୍ରଦାନ କରେ; ଖାଲି ମୂଲ୍ୟ ପାଇଁ ପ୍ରବେଶ ନ ହୁଏ।

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

ଶୂନ-କପିରେ ଇକ-ଲାଇନ୍ `[...]` କିମ୍ବା `{...}` ଲାଇନ୍-ଆନ୍ତରୀୟ ସେଟ୍-କୁ `Value` ଭାବରେ ବିଶ୍ଳେଷଣ କରେ।

### line_iter ଏବଂ Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

ଖାଲି ନୁହେଁ ଓ ମେମୋ ନୁହେଁ `Line` ଫ୍ଲୋଇଂ-ଆବହାରରେ ପ୍ରଦାନ କରେ:

- `line_no`: ଲାଇନ୍ ନମ୍ବର
- `start` / `end` / `after`: ବର୍ତ୍ତମାନ ଲାଇନ୍ ଆରମ୍ଭ-ଶେଷ ଅଫ୍ସେଟ୍ ଓ ପରବର୍ତ୍ତୀ ଲାଇନ୍ ଆରମ୍ଭ ବାଇଟ୍ ଅଫ୍ସେଟ୍
- `depth` / `rest`: ଆଣ୍ଟି-ଇନ୍ଡେନ୍ସ ଖାଲି-ସ୍ଥାନ ସଂଖ୍ୟା ଓ ଆଣ୍ଟି-ଇନ୍ଡେନ୍ସ-ହଟାଯାଇଥିବା ମୁଖ୍ୟ ପାଠ

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

`empty_str`, `as_str`, `as_list`, `as_dict` ଓ `into_owned` ପଦ୍ଧତି ପ୍ରଦାନ କରେ।

### Entry ଏବଂ Node

`Entry<'a>` ଡିକ୍ଟ କି `key`, ଲାଇନ୍ ନମ୍ବର `line_no` ଓ ମୂଲ୍ୟ ନୋଡ୍ `node` ରେକର୍ଡ କରେ।

`Node<'a>` `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` ଓ `Dict(Vec<Entry<'a>>)` ମଧ୍ୟରେ ପାର୍ଥକ୍ୟ ପୂରଣ କରେ।

### Item ଏବଂ Kind

`Item<'a>` ବାଇଟ୍ ଅଞ୍ଚଳ `span`, ଆଣ୍ଟି-ଇନ୍ଡେନ୍ସ ଖାଲି-ସ୍ଥାନ ସଂଖ୍ୟା `indent`, ଲାଇନ୍ ଗଠନ `kind` ଓ ପାଠ `text` ରଖେ।

`Kind<'a>` `Block` (`>` ମଲ୍ଟି-ଲାଇନ୍ ବ୍ଲକ୍), `List` (`-` ଲିଷ୍ଟ ଆଇଟମ୍) ଓ `Dict(&'a str)` (କୋଲନ୍ ସହ ଡିକ୍ଟ ଲେବଲ୍) ମଧ୍ୟରେ ପାର୍ଥକ୍ୟ ପୂରଣ କରେ।

### render_inline、render_block ଏବଂ push_indent

ଲେଖା-ପାଠ ପ୍ରମିତ୍ୱ:

- `render_inline(out, indent, tag, text)`: ଇକ-ଲାଇନ୍ ଲେବଲ୍ ଓ ମୂଲ୍ୟ ଲେଖେ; `text` ରେ ନୂତନ-ଲାଇନ୍ କିମ୍ବା ଲିଷ୍ଟ ଆଇଟମ୍ `key: val` ରୂପରେ ଥିଲେ `>` ବ୍ଲକ୍-ରେ ପରିଣତ ହୁଏ
- `render_block(out, indent, text)`: ମଲ୍ଟି-ଲାଇନ୍ `>` ବ୍ଲକ୍ ଭାବରେ ଲେଖେ, `\r\n` ଓ `\r`-କୁ `\n`-ରେ ଏକୀକରଣ କରେ
- `push_indent(out, indent)`: ଆଗ-ଆଣ୍ଟି-ଇନ୍ଡେନ୍ସ ଖାଲି-ସ୍ଥାନ ବ୍ୟାଚ୍ ଲେଖିବା

### SyntaxError ଏବଂ Result

`SyntaxError` ସାଂକେତିକ ତ୍ରୁଟି `Line { line_no, msg }` ଓ ଅବ-ସେଟ୍ ସୀମା `Unsupported { line_no, msg }`-ରେ ବିଭକ୍ତ।

`line`, `unsupported`, `is_unsupported` ଓ `dup_key` ପଦ୍ଧତି ପ୍ରଦାନ କରେ।

`Result<T>` ହେଉଛି `Result<T, SyntaxError>`ର ସମ-ନାମ।

## ଅର୍ଥବିଜ୍ଞାନ

- ସ୍ଥିତି-ଯନ୍ତ୍ର ଏକକ ପରିବାହରେ ଲାଇନ୍ ବର୍ଗୀକରଣ, ଆଣ୍ଟି-ଇନ୍ଡେନ୍ସ ପ୍ରମାଣୀକରଣ, ଦୂହରଣ କି ଯାଞ୍ଚ ଓ ବୃକ୍ଷ ନିର୍ମାଣ ସମ୍ପୂର୍ଣ୍ଣ କରେ; `validate` ସେହି ସ୍ଥିତି-ଯନ୍ତ୍ରରେ ଚାଲେ କିନ୍ତୁ କଣ୍ଟେନର ଆଲୋକେଟ୍ କରେ ନାହିଁ
- ଇକ-ଲାଇନ୍ କି ଓ ଇକ-ଲାଇନ୍ ମୂଲ୍ୟ ପ୍ରବେଶ ସ୍ଲାଇସ୍ ଅଧିକାର କରେ, କେବଳ ମଲ୍ଟି-ଲାଇନ୍ `>` ବ୍ଲକ୍ ମିଶ୍ରଣ ସମୟରେ ସ୍ଟ୍ରିଂ ଆଲୋକେସନ ହୁଏ
- ଅଫିସିଆଲ୍ NestedText ପରୀକ୍ଷା ସମୂହର 148 ଟି କେସ୍ ସମସ୍ତ ପାସ୍; 66 ଟି UTF-8 କେସ୍ ପାଠ ଓ ଲାଇନ୍ ନମ୍ବର ଉପରେ କ୍ରମିକ ତୁଳନା, ପର 2 ଟି ଅ-UTF-8 କେସ୍ ଡିକୋଡିଂ ସ୍ତରରେ ଅସ୍ୱୀକୃତ
- ସମ୍ଭୁକ୍ତ ଗଭୀରତା ଉଚ୍ଚସୀମା 256, ଅତିକ୍ରମ କଲେ ତ୍ରୁଟି ଫେରାଏ, କଲ-ଥିରେଡ୍ ଷ୍ଟେକ୍ ଅତିସୀମା ନ ହୁଏ
- ଖାଲି ଲାଇନ୍ ଓ ମେମୋ ବାଦ୍ ଦେଲେ, ସମାନ ଆଣ୍ଟି-ଇନ୍ଡେନ୍ସର ପାଖାପାଖି `>` ଲାଇନ୍ ଗୋଟିଏ ମୂଲ୍ୟ-ରେ ମିଶିଯାଏ; `scan`ର `span` ପୂର୍ଣ୍ଣ ମଲ୍ଟି-ଲାଇନ୍ ବ୍ଲକ୍ ଅବ୍ଧାୱିକ୍ତ କରେ
- ପ୍ରସାର ସହାୟତା `- <key>: <value>` ଲିଷ୍ଟ ଇନଲାଇନ୍ ମେପ୍ (କି ASCII ଅକ୍ଷର, ସଂଖ୍ୟା ଓ `_`/`-`/`.` ସୀମାବଦ୍ଧ); `parse_tree` ଓ `scan` ଏହି ଲେଖା ଅସ୍ୱୀକାର କରେ
