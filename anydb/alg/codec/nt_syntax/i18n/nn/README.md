# nt_syntax

Når ein parsar [NestedText](https://nestedtext.org), gir leksikalsk tokenisering, innrykksvalidering og verditrebygging delt opp i fleire skannepass fleire heap-allokeringar og kopieringar。

`nt_syntax` fullfører syntaksvalidering, nullkopi verditreparsing, linjenivå straumskann og uttrekk av i18n-delmengde i eitt skannepass。

Éinlinjes nøklar og verdiar låner inndata-utdraget direkte。

Dei øvste [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) og [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) byggjer alle på denne syntaksen.

## Bruk

Sjå demonstrasjonskoden i [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Køyr kommandoen: `cargo run -p nt_syntax --example parse`

```rust
//! Valider og parse NestedText, trekk ut eit i18n-delmengdetre med linjenummer

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("ikkje-tomt dokument");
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

Validerer syntaksen i eitt pass og avviser i tillegg bart CR midt i linja, for å hindre forskyving ved linjevis tilbakestrivning。

Syntaksfeil går føre feil om delmengdeavgrensing, og ugyldig inndata blir ikkje feilaktig rapportert som avgrensinga mot bart CR。

### validate

`pub fn validate(src: &str) -> Result<()>`

Validerer berre dokumentsyntaksen, byggjer ikkje behaldarar og slår ikkje saman strengar over fleire linjer。

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Parsar dokumentet som `Value`; tomme dokument eller inndata som berre inneheld kommentarar og tomme linjer, returnerer `None`。

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Parsar i18n-delmengdetreet og returnerer ei liste med `Entry` der linjenummeret byrjar på 1。

Støttar rotordbok, nøsta ordbøker, éin- eller fleirlinjes strengar og lister med berre strengar。

Skrivemåtar utanfor delmengda (ikkje-ordbok på toppnivå, samlingar på linja, nøklar over fleire linjer, nøsta lister, bart CR midt i linja) køyrer først gjennom heile syntaksvalideringa。

Deretter blir `SyntaxError::Unsupported` rapportert。

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Køyrer `check` først, skannar deretter omsetjbare verdisegment og returnerer byteområde, innrykk, linjestruktur og tekst; tomme verdiar gir ingen oppføringar。

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Parsar éinlinjes samlingar i form av `[...]` eller `{...}` til `Value` utan kopiering。

### line_iter og Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Straumar ut `Line` for linjer som korkje er tomme eller kommentarar:

- `line_no`: linjenummer
- `start` / `end` / `after`: start- og sluttforskyving for gjeldande linje og startbyteforskyving for neste linje
- `depth` / `rest`: tal på innrykksmellomrom og teksten utan innrykk

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Tilbyr metodane `empty_str`, `as_str`, `as_list`, `as_dict` og `into_owned`。

### Entry og Node

`Entry<'a>` registrerer ordboksnøkkelen `key`, linjenummeret `line_no` og verdinoden `node`。

`Node<'a>` skil mellom `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` og `Dict(Vec<Entry<'a>>)`。

### Item og Kind

`Item<'a>` lagrar byteområdet `span`, talet på innrykksmellomrom `indent`, linjestrukturen `kind` og teksten `text`。

`Kind<'a>` skil mellom `Block` (`>` fleirlinjes blokk), `List` (`-` listeelement) og `Dict(&'a str)` (ordboksetikett med kolon)。

### render_inline、render_block og push_indent

Tilbakestrivingsprimitive:

- `render_inline(out, indent, tag, text)`: skriv ut éinlinjes etikett og verdi; når `text` inneheld linjeskift eller listeelement forma som `key: val`, blir det gjort om til ei `>`-blokk
- `render_block(out, indent, text)`: skriv ut som fleirlinjes `>`-blokk og normaliserer `\r\n` og `\r` til `\n`
- `push_indent(out, indent)`: skriv inn leia innrykksmellomrom samla

### SyntaxError og Result

`SyntaxError` blir delt i syntaksfeil `Line { line_no, msg }` og delmengdeavgrensing `Unsupported { line_no, msg }`。

Tilbyr metodane `line`, `unsupported`, `is_unsupported` og `dup_key`。

`Result<T>` er eit alias for `Result<T, SyntaxError>`。

## Semantikk

- Tilstandsmaskinen utfører linjeklassifisering, innrykksvalidering, kontroll av dupliserte nøklar og trebygging i éin gjennomgang; `validate` går gjennom same tilstandsmaskin, men allokerer ikkje behaldarar
- Éinlinjes nøklar og verdiar låner inndata-utdraget; strengar blir berre allokerte når fleirlinjes `>`-blokker blir slått saman
- Alle 148 testtilfella i den offisielle NestedText-testpakka går gjennom; 66 UTF-8-testtilfelle blir samanlikna punkt for punkt på tekst og linjenummer, medan 2 testtilfelle som ikkje er UTF-8, blir avviste i dekodingslaget
- Maksimal nøstingsdjupne er 256; ved overskriding blir det returnert ein feil, utan å overflyte stakken til kallartråden
- Etter at tomme linjer og kommentarar er fjerna, blir tilgrensande `>`-linjer med same innrykk slått saman til éin verdi; `span` i `scan` dekkjer heile fleirlinjesblokka
- Utvidinga støttar `- <key>: <value>` som inline-mapping i lister (nøklar er avgrensa til ASCII-bokstavar, tal og `_`/`-`/`.`); `parse_tree` og `scan` avviser denne skrivemåten
