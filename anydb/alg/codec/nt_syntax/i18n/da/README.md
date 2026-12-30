# nt_syntax

Når [NestedText](https://nestedtext.org) parses, medfører det mange heap-allokeringer og kopier, hvis leksikalsk opdeling, indrykningsvalidering og opbygning af værditræ splittes op i flere gennemløb.

`nt_syntax` udfører syntaksvalidering, nul-kopi-parsing af værditræ, linjeniveau-streaming-scanning og udtræk af internationaliseringssubset i ét enkelt gennemløb.

Både nøgler og værdier på enkelte linjer låner input-slicen direkte.

De overordnede moduler [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) og [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) er alle baseret på dette syntaksniveau.

## Anvendelse

Eksempelkoden findes i [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Kør kommando: `cargo run -p nt_syntax --example parse`

```rust
//! Valider og parse NestedText, og udtræk et i18n-subsettræ med linjenumre

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("ikke-tomt dokument");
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

Validerer syntaksen i ét gennemløb og afviser desuden et bart CR midt på en linje for at forhindre forskydning ved linjevis tilbageskrivning.

Syntaksfejl har prioritet over fejl om subsetbegrænsninger; når input ikke er gyldigt, rapporteres det ikke fejlagtigt som en begrænsning på bart CR.

### validate

`pub fn validate(src: &str) -> Result<()>`

Validerer kun dokumentets syntaks, opbygger ikke containere og sammenkæder heller ikke flerlinjede strenge.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Parser dokumentet til `Value`; et tomt dokument eller input, der kun indeholder kommentarer og tomme linjer, returnerer `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Parser internationaliserings-subsettræet og returnerer en liste af `Entry` med 1-baserede linjenumre.

Understøtter roddictionary, indlejrede dictionaries, enkelt- eller flerlinjede strenge samt lister med rene strenge.

Skrivemåder uden for subsettet (topniveau, der ikke er en dictionary, inline-samlinger, flerlinjede nøgler, indlejrede lister, bart CR midt på en linje) gennemgår først en fuld syntaksvalidering.

Derefter rapporteres `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Kører først `check`, scanner derefter oversættelige værdisegmenter og returnerer byteintervaller, indrykning, linjestruktur og tekst; tomme værdier giver ingen poster.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Parser en enkeltlinje-inline-samling af typen `[...]` eller `{...}` til `Value` uden kopiering.

### line_iter og Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Streamer ikke-tomme `Line`-objekter, der ikke er kommentarer:

- `line_no`: linjenummer
- `start` / `end` / `after`: aktuel linjes start- og slutoffset og næste linjes start-byteoffset
- `depth` / `rest`: antal indrykningsmellemrum og tekst uden indrykning

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Tilbyder metoderne `empty_str`, `as_str`, `as_list`, `as_dict` og `into_owned`.

### Entry og Node

`Entry<'a>` gemmer dictionarynøglen `key`, linjenummeret `line_no` og værdinoden `node`.

`Node<'a>` skelner mellem `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` og `Dict(Vec<Entry<'a>>)`.

### Item og Kind

`Item<'a>` gemmer byteintervallet `span`, antallet af indrykningsmellemrum `indent`, linjestrukturen `kind` og teksten `text`.

`Kind<'a>` skelner mellem `Block` (`>` flerlinjet blok), `List` (`-` listeelement) og `Dict(&'a str)` (dictionary-label med kolon).

### render_inline, render_block og push_indent

Tilbageskrivningsprimitiver:

- `render_inline(out, indent, tag, text)`: skriver en enkeltlinje-label og -værdi; når `text` indeholder linjeskift, eller et listeelement har form som `key: val`, konverteres det til en `>`-blok
- `render_block(out, indent, text)`: skriver som en flerlinjet `>`-blok og normaliserer `\r\n` og `\r` til `\n`
- `push_indent(out, indent)`: skriver ledende indrykningsmellemrum i batch

### SyntaxError og Result

`SyntaxError` opdeles i syntaksfejlen `Line { line_no, msg }` og subsetbegrænsningen `Unsupported { line_no, msg }`.

Tilbyder metoderne `line`, `unsupported`, `is_unsupported` og `dup_key`.

`Result<T>` er et alias for `Result<T, SyntaxError>`.

## Semantik

- Tilstandsmaskinen udfører linjeklassificering, indrykningsvalidering, kontrol af duplikerede nøgler og træopbygning i ét enkelt gennemløb; `validate` bruger samme tilstandsmaskine, men allokerer ikke containere
- Enkeltlinje-nøgler og -værdier låner input-slicen, og der allokeres kun strenge, når flerlinjede `>`-blokke sammenkædes
- Alle 148 testcases i det officielle NestedText-testset består; for 66 UTF-8-testcases sammenlignes tekst og linjenumre enkeltvis, og 2 ikke-UTF-8-testcases afvises på dekodningslaget
- Maksimal indlejringsdydde er 256; når grænsen overskrides, returneres en fejl, uden at den kaldende tråds stak overløber
- Efter fjernelse af tomme linjer og kommentarer sammensmelttes tilstødende `>`-linjer med samme indrykning til én værdi; `scan`s `span` dækker hele den flerlinjede blok
- Udvidelsen understøtter inline-mapping i lister af formen `- <key>: <value>` (nøgler begrænset til ASCII-bogstaver, tal og `_`/`-`/`.`); `parse_tree` og `scan` afviser denne skrivemåde
