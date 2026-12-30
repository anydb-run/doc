# nt_syntax

Att dela upp lexikal tokenisering, indentationsvalidering och uppbyggnad av värdeträdet i flera svep när [NestedText](https://nestedtext.org) parsas leder till flera heapallokeringar och kopior.

`nt_syntax` utför syntaxvalidering, nollkopieringsparsning av värdeträdet, radvis strömmande genomsökning och extrahering av internationaliseringsdelmängd i ett enda svep.

Både nycklar och värden på en rad lånar direkt från indata-slicen.

De översta lagren [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) och [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) bygger alla på denna syntaxlag.

## Användning

Exempelkod finns i [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Körkommando: `cargo run -p nt_syntax --example parse`

```rust
//! Validera och parsa NestedText, extrahera ett i18n-delmängdsträd med radnummer

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("icke-tomt dokument");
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

## Gränssnitt

### check

`pub fn check(src: &str) -> Result<()>`

Validerar syntaxen i ett enda svep och avvisar dessutom naket CR i rader för att förhindra feljustering vid radvis återskrivning.

Syntaxfel prioriteras över fel för delmängdsbegränsningar, så ogiltig indata felrapporteras inte som en begränsning för naket CR.

### validate

`pub fn validate(src: &str) -> Result<()>`

Validerar endast dokumentets syntax, bygger inga containrar och sammanfogar inte flerradiga strängar.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Parsar dokumentet till `Value`; tomma dokument eller indata som endast innehåller kommentarer och tomma rader returnerar `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Parsar internationaliseringsdelmängdsträdet och returnerar en lista med `Entry` som har radnummer med start på 1.

Stöder rotordbok, nästlade ordböcker, enradiga eller flerradiga strängar samt listor med enbart strängar.

Skrivsätt utanför delmängden (icke-ordbok på toppnivå, samlingar på en rad, flerradiga nycklar, nästlade listor, naket CR i rader) genomgår först full syntaxvalidering.

Därefter rapporteras `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Kör först `check` och skannar sedan översättbara värdeavsnitt, returnerar byteintervall, indrag, radstruktur och text; tomma värden ger inga poster.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Parsar en enradig `[...]`- eller `{...}`-samling på en rad till `Value` utan kopiering.

### line_iter och Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Producerar strömmande `Line` som inte är tomma och inte är kommentarer:

- `line_no`: radnummer
- `start` / `end` / `after`: aktuell rads start- och slutoffset samt nästa rads startbyteoffset
- `depth` / `rest`: antal indragsspaces och text utan indrag

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Tillhandahåller metoderna `empty_str`, `as_str`, `as_list`, `as_dict` och `into_owned`.

### Entry och Node

`Entry<'a>` registrerar ordboksnyckeln `key`, radnumret `line_no` och värdenoden `node`.

`Node<'a>` skiljer mellan `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` och `Dict(Vec<Entry<'a>>)`.

### Item och Kind

`Item<'a>` lagrar byteintervallet `span`, antalet indragsspaces `indent`, radstrukturen `kind` och texten `text`.

`Kind<'a>` skiljer mellan `Block` (`>` flerradigt block), `List` (`-` listobjekt) och `Dict(&'a str)` (ordboksetikett med kolon).

### render_inline, render_block och push_indent

Återskrivningsprimitiver:

- `render_inline(out, indent, tag, text)`: skriver ut en enradig etikett och ett värde; när `text` innehåller radbrytning eller ett listobjekt av formen `key: val` konverteras det till ett `>`-block
- `render_block(out, indent, text)`: skriver ut som ett flerradigt `>`-block och normaliserar `\r\n` och `\r` till `\n`
- `push_indent(out, indent)`: skriver inledande indragsspaces i bulk

### SyntaxError och Result

`SyntaxError` delas upp i syntaxfel `Line { line_no, msg }` och delmängdsbegränsning `Unsupported { line_no, msg }`.

Tillhandahåller metoderna `line`, `unsupported`, `is_unsupported` och `dup_key`.

`Result<T>` är ett alias för `Result<T, SyntaxError>`.

## Semantik

- Tillståndsmaskinen utför radklassificering, indentationsvalidering, kontroll av dubblerade nycklar och trädbygge i en enda genomgång; `validate` använder samma tillståndsmaskin men allokerar inga containrar
- Enradiga nycklar och enradiga värden lånar indataskivan; strängar allokeras endast vid sammanfogning av flerradiga `>`-block
- Alla 148 testfall i den officiella NestedText-testuppsättningen går igenom; 66 UTF-8-testfall jämförs post för post avseende text och radnummer, och ytterligare 2 icke-UTF-8-testfall avvisas i avkodningslagret
- Maximalt nästlingsdjup är 256, ett fel returneras vid överskridande och anropstrådens stack svämmar inte över
- Efter att tomma rader och kommentarer tagits bort slås intilliggande `>`-rader med samma indrag samman till ett värde; `span` i `scan` täcker hela det flerradiga blocket
- Utökningen stöder inline-mappning i listor `- <key>: <value>` (nycklar begränsade till ASCII-bokstäver, siffror och `_`/`-`/`.`); `parse_tree` och `scan` avvisar detta skrivsätt
