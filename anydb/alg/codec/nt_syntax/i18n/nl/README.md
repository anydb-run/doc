# nt_syntax

Bij het parseren van [NestedText](https://nestedtext.org) leidt het opsplitsen van lexicale tokenisering, inspringingsvalidatie en het opbouwen van de waardeboom over meerdere scans tot meerdere heapallocaties en kopieën.

`nt_syntax` voert syntaxisvalidatie, zero-copy-parsing van de waardeboom, streaming scanning op regelniveau en extractie van de internationaliseringssubset uit in één enkele scan.

Enkelregelige sleutels en waarden lenen rechtstreeks uit de invoerslice.

De bovenliggende modules [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) en [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) zijn allemaal gebaseerd op deze syntaxislaag.

## Gebruik

Voor voorbeeldcode, zie [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Uitvoercommando:`cargo run -p nt_syntax --example parse`

```rust
//! Valideer en parse NestedText, en extraheer een i18n-subsetboom met regelnummers

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("niet-lege document");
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

Valideert de syntaxis in één pass en weigert bovendien een kale CR midden in een regel, om verkeerde uitlijning bij het terugschrijven van regels te voorkomen.

Syntaxisfouten hebben voorrang op fouten door subsetbeperkingen; bij niet-conforme invoer wordt niet ten onrechte een kale-CR-beperking gerapporteerd.

### validate

`pub fn validate(src: &str) -> Result<()>`

Valideert alleen de documentsyntaxis, bouwt geen containers en voegt geen meerregelige strings samen.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Parseert het document naar `Value`; een leeg document of invoer met alleen opmerkingen en lege regels retourneert `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Parseert de internationaliseringssubset-boom en retourneert een lijst van `Entry` met 1-gebaseerde regelnummers.

Ondersteunt een root-dictionary, geneste dictionaries, enkel- of meerregelige strings en lijsten met alleen strings.

Constructies buiten de subset (niet-dictionary op topniveau, inline-collecties, meerregelige sleutels, geneste lijsten, kale CR midden in een regel) doorlopen eerst de volledige syntaxisvalidatie.

Daarna wordt `SyntaxError::Unsupported` gerapporteerd.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Voert eerst `check` uit, scant daarna vertaalbare waardesegmenten en retourneert bytebereik, inspringing, regelstructuur en tekst; lege waarden produceren geen items.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Parseert een inline-collectie van één regel `[...]` of `{...}` zero-copy naar `Value`.

### line_iter en Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Levert streamend `Line`-items op die niet leeg zijn en geen commentaar bevatten:

- `line_no`:regelnummer
- `start` / `end` / `after`:begin- en eindoffset van de huidige regel en de byte-offset van het begin van de volgende regel
- `depth` / `rest`:aantal inspringingsspaties en de tekst zonder inspringing

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Biedt de methoden `empty_str`, `as_str`, `as_list`, `as_dict` en `into_owned`.

### Entry en Node

`Entry<'a>` legt de dictionarysleutel `key`, het regelnummer `line_no` en het waardeknooppunt `node` vast.

`Node<'a>` onderscheidt `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` en `Dict(Vec<Entry<'a>>)`.

### Item en Kind

`Item<'a>` bevat het bytebereik `span`, het aantal inspringingsspaties `indent`, de regelstructuur `kind` en de tekst `text`.

`Kind<'a>` onderscheidt `Block` (`>`-meerregelblok), `List` (`-`-lijstitem) en `Dict(&'a str)` (dictionarylabel met dubbele punt).

### render_inline, render_block en push_indent

Terugschrijfprimitieven:

- `render_inline(out, indent, tag, text)`:schrijft een enkelregelig label en waarde; wanneer `text` een regeleinde bevat of een lijstitem van de vorm `key: val` is, wordt dit omgezet naar een `>`-blok
- `render_block(out, indent, text)`:schrijft uit als een meerregelig `>`-blok en normaliseert `\r\n` en `\r` naar `\n`
- `push_indent(out, indent)`:schrijft voorafgaande inspringingsspaties in bulk

### SyntaxError en Result

`SyntaxError` wordt onderverdeeld in een syntaxisfout `Line { line_no, msg }` en een subsetbeperking `Unsupported { line_no, msg }`.

Biedt de methoden `line`, `unsupported`, `is_unsupported` en `dup_key`.

`Result<T>` is een alias voor `Result<T, SyntaxError>`.

## Semantiek

- De toestandsmachine voert in één enkele traversal regelclassificatie, inspringingsvalidatie, controle op dubbele sleutels en boomopbouw uit; `validate` doorloopt dezelfde toestandsmachine maar alloceert geen containers
- Enkelregelige sleutels en waarden lenen uit de invoerslice; alleen bij het samenvoegen van meerregelige `>`-blokken worden strings gealloceerd
- De officiële NestedText-testsuite met 148 testgevallen slaagt volledig; voor 66 UTF-8-testgevallen zijn tekst en regelnummers item voor item vergeleken, en 2 niet-UTF-8-testgevallen worden op het decoderingsniveau geweigerd
- De maximale nestingsdiepte is 256; bij overschrijding wordt een fout geretourneerd, zonder dat de stack van de aanroepende thread overloopt
- Na verwijdering van lege regels en opmerkingen worden aangrenzende `>`-regels met dezelfde inspringing samengevoegd tot één waarde; de `span` van `scan` omvat het volledige meerregelige blok
- Uitbreiding ondersteunt inline mapping in lijsten `- <key>: <value>` (sleutels beperkt tot ASCII-letters, cijfers en `_`/`-`/`.`); `parse_tree` en `scan` weigeren deze notatie
