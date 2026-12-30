# nt_syntax

Kapag nag-parse ng [NestedText](https://nestedtext.org), ang paghahati ng lexical segmentation, indentation validation, at value tree construction sa maraming pass ay nagdudulot ng maraming heap allocation at pagkopya.

Ang `nt_syntax` ay gumagawa ng syntax validation, zero-copy value tree parsing, line-level streaming scanning, at i18n subset extraction sa loob ng isang pass.

Ang single-line key at value ay direktang nagbo-borrow mula sa input slice

Ang mga [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse), at [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) sa itaas ay lahat nakabatay sa antas ng syntax na ito。

## Paggamit

Makikita ang demo code sa [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs)。

Utos sa pagpapatakbo:`cargo run -p nt_syntax --example parse`

```rust
//! I-validate at i-parse ang NestedText, kunin ang i18n subset tree na may line number

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("dokumentong hindi blangko");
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

## Interface

### check

`pub fn check(src: &str) -> Result<()>`

Sa isang pass, nagva-validate ng syntax at dagdag na tinatanggihan ang bare CR sa loob ng linya, upang maiwasan ang misalignment sa line-oriented na pagsusulat pabalik.

Mas nauuna ang syntax error kaysa sa subset restriction error, at kapag hindi compliant ang input, hindi ito mali-maling nire-report bilang bare CR restriction.

### validate

`pub fn validate(src: &str) -> Result<()>`

Nagva-validate lamang ng syntax ng dokumento, hindi gumagawa ng container, at hindi rin nagsasama-sama ng multi-line string.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

I-parse ang dokumento bilang `Value`; ang empty na dokumento o input na may comment at blank lines lamang ay nagbabalik ng `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

I-parse ang i18n subset tree, at ibalik ang listahan ng `Entry` na may 1-based line number.

Sinusuportahan ang root dictionary, nested dictionary, single-line o multi-line string, at pure string list.

Ang mga construct na lampas sa subset (top-level na hindi dictionary, inline collection, multi-line key, nested list, bare CR sa loob ng linya) ay dadaan muna sa buong syntax validation.

Pagkatapos ay ire-report ang `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Unahing isagawa ang `check`, pagkatapos i-scan ang mga translatable value segment, at ibalik ang byte span, indentation, line structure, at text, at ang empty value ay hindi gumagawa ng item.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Zero-copy na i-parse ang single-line na `[...]` o `{...}` inline collection bilang `Value`.

### line_iter at Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Streaming na naglalabas ng `Line` na hindi blangko at hindi comment:

- `line_no`: Numero ng linya
- `start` / `end` / `after`: Offset ng simula at katapusan ng kasalukuyang linya at byte offset ng simula ng susunod na linya
- `depth` / `rest`: Bilang ng indentation space at dedented na body

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Nagbibigay ng mga method na `empty_str`, `as_str`, `as_list`, `as_dict`, at `into_owned`.

### Entry at Node

Ang `Entry<'a>` ay nagtatala ng dictionary key na `key`, line number na `line_no`, at value node na `node`.

Ang `Node<'a>` ay nagdidistinguish ng `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)`, at `Dict(Vec<Entry<'a>>)`.

### Item at Kind

Ang `Item<'a>` ay nag-iimbak ng byte span na `span`, bilang ng indentation space na `indent`, line structure na `kind`, at text na `text`.

Ang `Kind<'a>` ay nagdidistinguish ng `Block` (`>` multi-line block), `List` (`-` list item), at `Dict(&'a str)` (dictionary label na may colon).

### render_inline, render_block, at push_indent

Mga write-back primitive:

- `render_inline(out, indent, tag, text)`: Isinusulat ang single-line label at value; kapag ang `text` ay may newline o list item na parang `key: val`, ginagawa itong `>` block
- `render_block(out, indent, text)`: Isinusulat bilang multi-line `>` block, at pinag-iisa ang `\r\n` at `\r` sa `\n`
- `push_indent(out, indent)`: Nagsusulat nang batch ng leading indentation spaces

### SyntaxError at Result

Ang `SyntaxError` ay nahahati sa syntax error na `Line { line_no, msg }` at subset restriction na `Unsupported { line_no, msg }`.

Nagbibigay ng mga method na `line`, `unsupported`, `is_unsupported`, at `dup_key`.

Ang `Result<T>` ay alias ng `Result<T, SyntaxError>`.

## Semantika

- Ang state machine ay nagsasagawa ng line classification, indentation validation, duplicate key checking, at tree construction sa isang traversal; ang `validate` ay dumadaan sa parehong state machine ngunit hindi nag-aallocate ng container
- Ang single-line key at single-line value ay nagbo-borrow mula sa input slice, at nag-aallocate lamang ng string kapag pinagsasama-sama ang multi-line `>` block
- Lahat ng 148 na test case sa official NestedText test suite ay pumasa; 66 na UTF-8 case ang inihambing isa-isa ang mensahe at line number, at ang 2 pang non-UTF-8 case ay tinanggihan sa decoding layer
- Ang nesting depth limit ay 256, kapag lumampas ay nagbabalik ng error, at hindi nag-o-overflow sa stack ng calling thread
- Pagkatapos alisin ang blank lines at comments, ang magkakatabing `>` line na pareho ang indentation ay pinagsasama-sama bilang isang value; ang `span` ng `scan` ay sumasaklaw sa buong multi-line block
- Pinalawak ang suporta para sa `- <key>: <value>` list inline mapping (ang key ay limitado sa ASCII letters, digits, at `_`/`-`/`.`); tinatanggihan ng `parse_tree` at `scan` ang construct na ito
