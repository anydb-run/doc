# nt_syntax

Razčlanjanje [NestedText](https://nestedtext.org), kjer so leksikalno razbijanje, preverjanje zamika in gradnja drevesa vrednosti razdeljeni v več preiskav, povzroča večkratno razporejanje na kopici in kopiranje.

`nt_syntax` v eni sami preiskavi izvede preverjanje sintakse, analizo drevesa vrednosti brez kopiranja, pretočno pregledovanje na ravni vrstic in ekstrakcijo podskupa mednarodizacije.

Ključ in vrednost v eni vrstici neposredno posodabljata vhodni odsek.

Višji moduli [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) in [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) so temeljeni na tem sloju sintakse.

## Uporaba

Prikazno kodo najdete v [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Ukaz za zagon: `cargo run -p nt_syntax --example parse`

```rust
//! Preveri in analizira NestedText ter izloči i18n podskup drevo s številko vrstice

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("neprazen dokument");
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

## Vmesnik

### check

`pub fn check(src: &str) -> Result<()>`

V eni preiskavi preveri sintakso in dodatno zavrne goli CR v vrstici, da prepreči zamik pri vračanju vrstic.

Sintaktne napake imajo prednost pred omejitvami podskupa; nepravilni vhod ne bo napačno poročan kot omejitev golga CR.

### validate

`pub fn validate(src: &str) -> Result<()>`

Preveri samo sintakso dokumenta, ne gradi kontejnerjev in ne združuje večvrstičnih nizov.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Razčlani dokument v `Value`; prazen dokument ali vhod, ki vsebuje samo komentarje in prazne vrstice, vrne `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Razčlani podskup drevo mednarodizacije in vrne seznam `Entry` s številko vrstice, ki začenja z 1.

Podpira korenni slovar, gnezdene slovarje, enovrstične ali večvrstične nize in čiste sezname nizov.

Pisave zunaj podskupa (vrhnja raven ni slovar, vstavljeni zbirki, večvrstični ključi, gnezdenje seznamov, golt CR v vrstici) najprej končajo preverjanje sintakse.

Nato se poroča `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Najprej izvede `check`, nato pregleda prevodljive odseke vrednosti in vrne bajtno območje, zamik, strukturo vrstice in besedilo; prazne vrednosti ne ustvarijo vnosov.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Analiza brez kopiranja enovrstičnih vstavljenih zbirk `[...]` ali `{...}` v `Value`.

### line_iter in Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Pretočno izdaja `Line`, ki ni prazen in ni komentar:

- `line_no`: številka vrstice
- `start` / `end` / `after`: začetni in končni odmik trenutne vrstice ter bajtni odmik začetka naslednje vrstice
- `depth` / `rest`: število presledkov zamika in besedilo brez zamika

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Na voljo so metode `empty_str`, `as_str`, `as_list`, `as_dict` in `into_owned`.

### Entry in Node

`Entry<'a>` beleži ključ slovarja `key`, številko vrstice `line_no` in vozlišče vrednosti `node`.

`Node<'a>` razlikuje `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` in `Dict(Vec<Entry<'a>>)`.

### Item in Kind

`Item<'a>` shrani bajtno območje `span`, število presledkov zamika `indent`, strukturo vrstice `kind` in besedilo `text`.

`Kind<'a>` razlikuje `Block` (večvrstični blok `>`), `List` (predmet seznama `-`) in `Dict(&'a str)` (označba slovarja s dvopičjem).

### render_inline, render_block in push_indent

Primitivi za pisanje nazaj:

- `render_inline(out, indent, tag, text)`: zapiše enovrstično označbo in vrednost; če `text` vsebuje prelom ali predmet seznama v obliki `key: val`, se pretvori v blok `>`
- `render_block(out, indent, text)`: zapiše kot večvrstični blok `>`, pri čemer `\r\n` in `\r` uskladi na `\n`
- `push_indent(out, indent)`: skupno pisanje prednjih presledkov za zamik

### SyntaxError in Result

`SyntaxError` se razdeli na sintaktne napake `Line { line_no, msg }` in omejitve podskupa `Unsupported { line_no, msg }`.

Na voljo so metode `line`, `unsupported`, `is_unsupported` in `dup_key`.

`Result<T>` je ime za `Result<T, SyntaxError>`.

## Semantika

- Stanjna preverjanja v eni preiskavi izvede razvrščanje vrstic, preverjanje zamika, preverjanje podvojenih ključev in gradnjo drevesa; `validate` sledi isti stanjnici, a ne razporeja kontejnerjev
- Enovrstični ključi in enovrstične vrednosti posodabljajo vhodni odsek; nizi se razporejajo le pri združevanju večvrstičnih blokov `>`
- Vseh 148 primerov uradnega testnega nabora NestedText je uspešno prešlo; 66 UTF-8 primerov je postopno primerjanih glede besedila in številke vrstic, dodatna 2 ne-UTF-8 primera sta zavrnjena na ravni razkodiranja
- Gornja meja globine gnezdenja je 256; prekoračitev vrne napako in ne povzroči preliva klicnega stečka
- Po odstranitvi praznih vrstic in komentarjev se sosednje vrstice `>` z enakim zamikom združijo v eno vrednost; `span` funkcije `scan` pokriva celoten večvrstični blok
- Razširjena podpora za vstavljene preslikave v seznamu `- <key>: <value>` (ključ omejen na ASCII črke, številke in `_`/`-`/`.`); `parse_tree` in `scan` zavrneta ta zapis
