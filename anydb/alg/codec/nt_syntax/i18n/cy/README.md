# nt_syntax

Wrth ddadansoddi [NestedText](https://nestedtext.org), mae rhannu tocio geirfaol, dilysu mewnoliad ac adeiladu coeden werthoedd yn sganiau lluosog yn achosi dyraniadau a chopïau lluosog ar y pentwr.

Mae `nt_syntax` yn cwblhau dilysu cystrawen, dosrannu coeden werthoedd copi-sero, sgan ffrydiol ar lefel llinell ac echdynnu is-set rhyngwladoli mewn un pas sgan.

Mae allweddi a gwerthoedd un llinell ill dau yn benthyca'r sleisen fewnbwn yn uniongyrchol.

Mae'r haenau uchaf [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) a [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) i gyd yn seiliedig ar haen gramer hon.

## Defnydd

Gweler [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) am y cod enghraifft.

Gorchymyn rhedeg: `cargo run -p nt_syntax --example parse`

```rust
//! Dilysu a dosrannu NestedText, echdynnu coeden is-set i18n gyda rhifau llinell

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("dogfen nad yw'n wag");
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

## Rhyngwyneb

### check

`pub fn check(src: &str) -> Result<()>`

Dilysu cystrawen mewn un pas, a hefyd gwrthod CR noeth o fewn llinell, i atal camalinio wrth ysgrifennu'n ôl fesul llinell.

Mae gwallau cystrawen yn cael blaenoriaeth dros wallau cyfyngiad is-set; pan fo'r mewnbwn yn annilys, ni chaiff ei gamadrodd fel cyfyngiad CR noeth.

### validate

`pub fn validate(src: &str) -> Result<()>`

Dim ond dilysu cystrawen y ddogfen, heb adeiladu cynwysyddion na chyfuno llinynnau aml-linell.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Dosrannu'r ddogfen yn `Value`; mae dogfen wag neu fewnbwn sy'n cynnwys dim ond sylwadau a llinellau gwag yn dychwelyd `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Dosrannu coeden is-set rhyngwladoli, gan ddychwelyd rhestr o `Entry` gyda rhifau llinell yn dechrau o 1.

Yn cefnogi geiriadur gwraidd, geiriaduron wedi'u nythu, llinynnau un llinell neu aml-linell, a rhestrau o linnynnau'n unig.

Bydd ffurfiau y tu allan i'r is-set (lefel uchaf nad yw'n eiriadur, casgliadau mewn-linell, allweddi aml-linell, nythu rhestrau, CR noeth o fewn llinell) yn cwblhau'r dilysu cystrawen yn gyntaf.

Wedi hynny, adroddir `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Gweithredu `check` yn gyntaf, yna sganio segmentau gwerth cyfieithadwy, gan ddychwelyd ystod beitiau, mewnoliad, strwythur llinell a thestun; nid yw gwerthoedd gwag yn cynhyrchu cofnodion.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Dosrannu casgliad mewn-linell `[...]` neu `{...}` ar un llinell yn `Value` heb gopi.

### line_iter a Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Cynhyrchu `Line` nad yw'n wag ac nad yw'n sylw ar ffurf ffrydiol:

- `line_no`: rhif llinell
- `start` / `end` / `after`: gwrthbwyso dechrau a diwedd y llinell gyfredol a gwrthbwyso beitiau dechrau'r llinell nesaf
- `depth` / `rest`: nifer y bylchau mewnoli a'r corff heb fewnoli

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Mae'n darparu dulliau `empty_str`, `as_str`, `as_list`, `as_dict` ac `into_owned`.

### Entry a Node

Mae `Entry<'a>` yn cofnodi allwedd geiriadur `key`, rhif llinell `line_no` a nod gwerth `node`.

Mae `Node<'a>` yn gwahaniaethu rhwng `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` a `Dict(Vec<Entry<'a>>)`.

### Item a Kind

Mae `Item<'a>` yn cadw ystod beitiau `span`, nifer y bylchau mewnoli `indent`, strwythur llinell `kind` a thestun `text`.

Mae `Kind<'a>` yn gwahaniaethu rhwng `Block` (bloc aml-linell `>`), `List` (eitem rhestr `-`) a `Dict(&'a str)` (label geiriadur â cholon).

### render_inline, render_block a push_indent

Cyntefigion ysgrifennu'n ôl:

- `render_inline(out, indent, tag, text)`: ysgrifennu label a gwerth un llinell; pan fo `text` yn cynnwys torriad llinell neu eitem rhestr ar ffurf `key: val`, troi'n floc `>`
- `render_block(out, indent, text)`: ysgrifennu fel bloc aml-linell `>`, gan unioni `\r\n` a `\r` yn `\n`
- `push_indent(out, indent)`: ysgrifennu bylchau mewnoli blaenllaw mewn swp

### SyntaxError a Result

Mae `SyntaxError` wedi'i rannu'n wall cystrawen `Line { line_no, msg }` a chyfyngiad is-set `Unsupported { line_no, msg }`.

Mae'n darparu dulliau `line`, `unsupported`, `is_unsupported` a `dup_key`.

Mae `Result<T>` yn enw arall ar `Result<T, SyntaxError>`.

## Semanteg

- Mae'r peiriant cyflwr yn cwblhau dosbarthu llinellau, dilysu mewnoli, gwirio allweddi dyblyg ac adeiladu coeden mewn un daith; mae `validate` yn defnyddio'r un peiriant cyflwr ond heb ddyrannu cynwysyddion
- Mae allweddi un llinell a gwerthoedd un llinell yn benthyca'r sleisen fewnbwn, gan ddyrannu llinynnau dim ond wrth gyfuno blociau `>` aml-linell
- Mae 148 o achosion prawf y set brofion NestedText swyddogol i gyd yn pasio; cymharwyd 66 o achosion UTF-8 fesul un ar gyfer testun a rhif llinell, a gwrthodwyd 2 achos arall nad ydynt yn UTF-8 ar haen dadgodio
- Y terfyn uchaf ar ddyfnder nythu yw 256; pan gaiff ei ragori, dychwelir gwall, ac ni fydd yn gorlifo stac yr edefyn galw
- Ar ôl tynnu llinellau gwag a sylwadau, mae llinellau `>` cyfagos â'r un mewnoliad yn cael eu cyfuno'n un gwerth; mae `span` `scan` yn cwmpasu'r bloc aml-linell cyfan
- Mae estyniad yn cefnogi mapio mewn-linell o fewn rhestr `- <key>: <value>` (allwedd wedi'i chyfyngu i lythrennau ASCII, digidau a `_`/`-`/`.`); mae `parse_tree` a `scan` yn gwrthod y ffurf hon
