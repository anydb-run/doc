# nt_syntax

Nuair a thèid [NestedText](https://nestedtext.org) a pharsadh, bidh sgoltadh faclaireil, dearbhadh inntrigidh agus togail craoibhe luach air an roinn thairis air iomadh sganadh, a' toirt iomadh riarachadh cruaiche agus lethbhreac.

Bidh `nt_syntax` a' coileanadh dearbhadh co-chòrdadh, parsadh craoibhe luach gun lethbhreac, sganadh sruthach aig ìre loidhne agus tarraing fo-sheata eadar-nàiseanta ann an aon sganadh.

Bidh iuchraichean agus luachan aon-loidhne a' faighinn iasad dìreach bhon t-slice cuir a-steach.

Tha na modulan nas àirde [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) agus [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) uile stèidhichte air an ìre chumhach seo.

## Cleachdadh

Faic [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) airson còd eisimpleir.

Ruith an àithne: `cargo run -p nt_syntax --example parse`

```rust
//! Dearbhaich agus pars NestedText, agus tarraing craobh fo-sheata i18n le àireamhan loidhne

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("sgrìobhainn neo-fholamh");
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

## Eadar-aghaidh

### check

`pub fn check(src: &str) -> Result<()>`

Dearbhaich an co-chòrdadh ann an aon sganadh, agus diùlt CR lom ann an loidhne a bharrachd, gus casg a chuir air mì-chothromachadh nuair a thèid a sgrìobhadh air ais a rèir loidhne.

Tha mearachdan co-chòrdadh a' faighinn prìomhachas thairis air mearachdan cuingealachadh fo-sheata; nuair nach eil an cuir a-steach iomchaidh, cha tèid aithris ceàrr mar chuingealachadh CR lom.

### validate

`pub fn validate(src: &str) -> Result<()>`

Chan eil e ach a' dearbhadh co-chòrdadh na sgrìobhainn, gun a bhith a' togail shoitheach no a' ceangal sreangan ioma-loidhne.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Pars an sgrìobhainn mar `Value`; bidh sgrìobhainn falamh no cuir a-steach anns nach eil ach beachdan agus loidhnichean falamh a' tilleadh `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Pars craobh fo-sheata eadar-nàiseanta, a' tilleadh liosta de `Entry` le àireamhan loidhne a' tòiseachadh aig 1.

A' toirt taic do fhaclair fhreumh, faclairean neadaichte, sreangan aon-loidhne no ioma-loidhne agus liostaichean de shreangan a-mhàin.

Thèid cruth sgrìobhaidh a tha a-muigh air an fho-sheata (mullach nach eil na fhaclair, cruinneachaidhean in-loidhne, iuchraichean ioma-loidhne, liostaichean neadaichte, CR lom ann an loidhne) a dhearbhadh airson co-chòrdadh an toiseach.

An dèidh sin, thèid `SyntaxError::Unsupported` a thogail.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Ruith `check` an toiseach, an uair sin sgan earrannan luach a ghabhas eadar-theangachadh, a' tilleadh raon bàite, inntrigeadh, structar loidhne agus teacsa; cha toir luachan falamh a-mach nithean.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Pars gun lethbhreac air cruinneachadh in-loidhne aon-loidhne `[...]` no `{...}` mar `Value`.

### line_iter agus Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

A' toirt a-mach `Line` ann an sruth nach eil falamh agus nach eil nam beachd:

- `line_no`: àireamh loidhne
- `start` / `end` / `after`: offset tòiseachaidh is deiridh na loidhne làithreach agus offset bàite tòiseachaidh na h-ath loidhne
- `depth` / `rest`: àireamh nan beàrnan inntrigidh agus an teacsa às dèidh inntrigidh a thoirt air falbh

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

A' solarachadh dòighean `empty_str`, `as_str`, `as_list`, `as_dict` agus `into_owned`.

### Entry agus Node

Tha `Entry<'a>` a' clàradh iuchair an fhaclair `key`, àireamh loidhne `line_no` agus nód luach `node`.

Tha `Node<'a>` a' dèanamh eadar-dhealachadh air `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` agus `Dict(Vec<Entry<'a>>)`.

### Item agus Kind

Tha `Item<'a>` a' gleidheadh raon bàite `span`, àireamh nam beàrnan inntrigidh `indent`, structar loidhne `kind` agus teacsa `text`.

Tha `Kind<'a>` a' dèanamh eadar-dhealachadh air `Block` (`>` bloca ioma-loidhne), `List` (`-` nì liosta) agus `Dict(&'a str)` (leubail faclair le colon).

### render_inline, render_block agus push_indent

Bunaitean sgrìobhaidh air ais:

- `render_inline(out, indent, tag, text)`: sgrìobh leubail agus luach aon-loidhne; nuair a tha `text` a' gabhail a-steach briseadh loidhne no nì liosta ann an cruth `key: val`, tionndaidh e gu bloca `>`
- `render_block(out, indent, text)`: sgrìobh mar bloca `>` ioma-loidhne, agus nì `\r\n` agus `\r` co-ionann ri `\n`
- `push_indent(out, indent)`: sgrìobh beàrnan inntrigidh tòiseachaidh ann am baidse

### SyntaxError agus Result

Tha `SyntaxError` air a roinn ann am mearachd co-chòrdadh `Line { line_no, msg }` agus cuingealachadh fo-sheata `Unsupported { line_no, msg }`.

A' solarachadh dòighean `line`, `unsupported`, `is_unsupported` agus `dup_key`.

Tha `Result<T>` na alias de `Result<T, SyntaxError>`.

## Brìgh

- Bidh an inneal-stàite a' coileanadh seòrsachadh loidhne, dearbhadh inntrigidh, sgrùdadh iuchraichean dùblaichte agus togail craoibhe ann an aon turas; bidh `validate` a' dol tron aon inneal-stàite ach gun soitheach a riarachadh
- Bidh iuchraichean aon-loidhne agus luachan aon-loidhne a' faighinn iasad bhon t-slice cuir a-steach, agus cha tèid sreang a riarachadh ach nuair a thèid bloca `>` ioma-loidhne a choimeasgadh
- Tha 148 cùis de sheata deuchainn oifigeil NestedText a' dol seachad gu lèir; chaidh 66 cùis UTF-8 a choimeas aon ri aon air teacsa agus àireamhan loidhne, agus chaidh 2 chùis nach eil UTF-8 a dhiùltadh aig ìre dì-chòdachaidh
- Tha crìoch doimhneachd neadaichte aig 256; nuair a thèid thairis air, tillidh mearachd, agus cha tèid e thairis air stac an t-snàthainn a tha ag iarraidh
- An dèidh loidhnichean falamh agus beachdan a thoirt air falbh, thèid loidhnichean `>` faisg air a chèile leis an aon inntrigeadh a choimeasgadh ann an aon luach; tha `span` aig `scan` a' còmhdach a' bhloca ioma-loidhne gu lèir
- A' toirt taic leudachaidh do mhapa in-loidhne liosta `- <key>: <value>` (iuchair cuingichte gu litrichean ASCII, àireamhan agus `_`/`-`/`.`); tha `parse_tree` agus `scan` a' diùltadh an t-sgrìobhaidh seo
