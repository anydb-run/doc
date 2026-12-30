# nt_syntax

Når [NestedText](https://nestedtext.org) analyseres, gir det flere heap-allokeringer og kopieringer å dele leksikalsk tokenisering, innrykksvalidering og verditrebygging i flere gjennomløp.

`nt_syntax` utfører syntaksvalidering, nullkopi-parsing av verditre, strømmende linjeskanning og uttrekk av i18n-delsett i ett gjennomløp.

Både nøkler og verdier på enkeltlinjer låner inndataskiven direkte.

De øvre modulene [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) og [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) er alle basert på dette syntaksnivået.

## Bruk

Demo-kode i [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Kjør kommandoen: `cargo run -p nt_syntax --example parse`

```rust
//! Validerer og parser NestedText, og trekker ut et i18n-delsett-tre med linjenumre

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

## Grensesnitt

### check

`pub fn check(src: &str) -> Result<()>`

Validerer syntaksen i ett gjennomløp og avviser i tillegg en bar CR midt i en linje, for å hindre forskyvning ved linjevis tilbakeskriving.

Syntaksfeil prioriteres foran feil om delsettbegrensninger, slik at ugyldig input ikke feilaktig rapporteres som en bar-CR-begrensning.

### validate

`pub fn validate(src: &str) -> Result<()>`

Validerer bare dokumentets syntaks, uten å bygge beholdere eller sette sammen flerlinjestrenger.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Parser dokumentet til `Value`; tomt dokument eller input som bare inneholder kommentarer og tomme linjer returnerer `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Parser i18n-delsettstreet og returnerer en liste med `Entry`-elementer med 1-baserte linjenumre.

Støtter rotordbok, nestede ordbøker, enkelt- eller flerlinjestrenger og lister med bare strenger.

Konstruksjoner utenfor delsettet (ikke-ordbok på toppnivå, innebygde samlinger på samme linje, flerlinjenøkler, nestede lister, bar CR midt i en linje) gjennomgår først full syntaksvalidering.

Deretter rapporteres `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Kjører `check` først, skanner deretter oversettbare verdisegmenter og returnerer byteområde, innrykk, linjestruktur og tekst; tomme verdier gir ingen oppføringer.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Parser enkeltlinjes innebygde samlinger `[...]` eller `{...}` til `Value` uten kopiering.

### line_iter og Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Produserer strømmende `Line`-elementer som ikke er tomme og ikke er kommentarer:

- `line_no`: linjenummer
- `start` / `end` / `after`: start- og sluttforskyvning for gjeldende linje og startbyteforskyvning for neste linje
- `depth` / `rest`: antall innrykksmellomrom og teksten uten innrykk

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Tilbyr metodene `empty_str`, `as_str`, `as_list`, `as_dict` og `into_owned`.

### Entry og Node

`Entry<'a>` registrerer ordboksnøkkelen `key`, linjenummeret `line_no` og verdinoden `node`.

`Node<'a>` skiller mellom `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` og `Dict(Vec<Entry<'a>>)`.

### Item og Kind

`Item<'a>` lagrer byteområdet `span`, antall innrykksmellomrom `indent`, linjestrukturen `kind` og teksten `text`.

`Kind<'a>` skiller mellom `Block` (`>`-flerlinjeblokk), `List` (`-`-listeelement) og `Dict(&'a str)` (ordboksetikett med kolon).

### render_inline, render_block og push_indent

Primitiver for tilbakeskriving:

- `render_inline(out, indent, tag, text)`: skriver ut etikett og verdi på én linje; når `text` inneholder linjeskift, eller listeelementet har formen `key: val`, konverteres det til en `>`-blokk
- `render_block(out, indent, text)`: skriver ut som en flerlinjeblokk med `>`, og normaliserer `\r\n` og `\r` til `\n`
- `push_indent(out, indent)`: skriver inn ledende innrykksmellomrom i bulk

### SyntaxError og Result

`SyntaxError` deles inn i syntaksfeil `Line { line_no, msg }` og delsettbegrensning `Unsupported { line_no, msg }`.

Tilbyr metodene `line`, `unsupported`, `is_unsupported` og `dup_key`.

`Result<T>` er et alias for `Result<T, SyntaxError>`.

## Semantikk

- Tilstandsmaskinen utfører linjeklassifisering, innrykksvalidering, kontroll av dupliserte nøkler og trebygging i én gjennomgang; `validate` bruker samme tilstandsmaskin, men allokerer ikke beholdere
- Enkeltlinjenøkler og -verdier låner inndataskiven; strenger allokeres bare når flerlinjede `>`-blokker slås sammen
- Alle 148 testtilfeller i det offisielle NestedText-testsettet består; 66 UTF-8-tilfeller sammenlignes enkeltvis på meldingsinnhold og linjenummer, og 2 ikke-UTF-8-tilfeller avvises i dekodingslaget
- Maksimal nestingdybde er 256; overskrides den, returneres en feil, uten å sprenge stakken til den kallende tråden
- Etter at tomme linjer og kommentarer er fjernet, slås tilstøtende `>`-linjer med samme innrykk sammen til én verdi; `span` fra `scan` dekker hele flerlinjeblokken
- Utvidelsen støtter innebygd mapping i lister av formen `- <key>: <value>` (nøkler begrenset til ASCII-bokstaver, tall og `_`/`-`/`.`); `parse_tree` og `scan` avviser denne formen
