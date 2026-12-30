# nt_syntax

Analizuojant [NestedText](https://nestedtext.org), leksinio skaidymo, įtraukos tikrinimo ir reikšmių medžio kūrimo išskaidymas į kelių ėjimų skenavimą sukelia daugkartinį krūvos paskirstymą ir kopijavimą.

`nt_syntax` vieno ėjimo skenavimo metu atlieka sintaksės tikrinimą, nulinio kopijavimo reikšmių medžio analizę, eilučių lygmens srautinį skenavimą ir internacionalizacijos poaibio išgavimą.

Vienos eilutės raktai ir reikšmės tiesiogiai skolinasi įvesties pjūvį.

Aukštesniojo lygio [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) ir [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) visi remiasi šiuo sintaksės sluoksniu.

## Naudojimas

Demonstracinį kodą galima rasti [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) faile.

Vykdymo komanda: `cargo run -p nt_syntax --example parse`

```rust
//! Tikrina ir analizuoja NestedText, išgauna i18n poaibio medį su eilučių numeriais

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("netuščias dokumentas");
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

## Sąsaja

### check

`pub fn check(src: &str) -> Result<()>`

Vienu ėjimu tikrina sintaksę ir papildomai atmeta pliką CR eilutėje, kad būtų išvengta eilučių rašymo atgal poslinkio.

Sintaksės klaida turi prioritetą prieš poaibio apribojimo klaidą; kai įvestis neatitinka taisyklių, ji nebus klaidingai pranešta kaip pliko CR apribojimas.

### validate

`pub fn validate(src: &str) -> Result<()>`

Tikrina tik dokumento sintaksę, nekuria konteinerių ir nesujungia kelių eilučių tekstų.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Analizuoja dokumentą kaip `Value`; tuščias dokumentas arba įvestis, kurioje yra tik komentarai ir tuščios eilutės, grąžina `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Analizuoja internacionalizacijos poaibio medį ir grąžina `Entry` sąrašą su eilučių numeriais, prasidedančiais nuo 1.

Palaiko šakninį žodyną, įdėtus žodynus, vienos ar kelių eilučių tekstus bei grynų tekstų sąrašus.

Už poaibio ribų esantys užrašai (ne žodynas viršutiniame lygmenyje, eilutės viduje esantys rinkiniai, kelių eilučių raktai, įdėti sąrašai, plikas CR eilutėje) pirmiau praeina visą sintaksės patikrą.

Po to pranešama `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Pirmiausia vykdo `check`, tada skenuoja verčiamų reikšmių segmentus, grąžina baitų intervalą, įtrauką, eilutės struktūrą ir tekstą; tuščios reikšmės nesukuria įrašų.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Nulinio kopijavimo būdu analizuoja vienos eilutės `[...]` arba `{...}` eilutės vidinius rinkinius kaip `Value`.

### line_iter ir Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Srautiniu būdu pateikia ne tuščias ir ne komentarų `Line`:

- `line_no`: eilutės numeris
- `start` / `end` / `after`: dabartinės eilutės pradžios ir pabaigos poslinkiai bei kitos eilutės pradžios baito poslinkis
- `depth` / `rest`: įtraukos tarpų skaičius ir tekstas be įtraukos

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Teikia `empty_str`, `as_str`, `as_list`, `as_dict` ir `into_owned` metodus.

### Entry ir Node

`Entry<'a>` įrašo žodyno raktą `key`, eilutės numerį `line_no` ir reikšmės mazgą `node`.

`Node<'a>` atskiria `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` ir `Dict(Vec<Entry<'a>>)`.

### Item ir Kind

`Item<'a>` saugo baitų intervalą `span`, įtraukos tarpų skaičių `indent`, eilutės struktūrą `kind` ir tekstą `text`.

`Kind<'a>` atskiria `Block` (`>` kelių eilučių blokas), `List` (`-` sąrašo elementas) ir `Dict(&'a str)` (žodyno žymė su dvitaškiu).

### render_inline, render_block ir push_indent

Atgalinio rašymo primityvai:

- `render_inline(out, indent, tag, text)`: išrašo vienos eilutės žymę ir reikšmę; kai `text` turi naujos eilutės simbolį arba sąrašo elementas yra formos `key: val`, paverčiama `>` bloku
- `render_block(out, indent, text)`: išrašo kaip kelių eilučių `>` bloką, `\r\n` ir `\r` suvienodina į `\n`
- `push_indent(out, indent)`: partijomis įrašo pradinės įtraukos tarpus

### SyntaxError ir Result

`SyntaxError` skirstoma į sintaksės klaidą `Line { line_no, msg }` ir poaibio apribojimą `Unsupported { line_no, msg }`.

Teikia `line`, `unsupported`, `is_unsupported` ir `dup_key` metodus.

`Result<T>` yra `Result<T, SyntaxError>` aliasas.

## Semantika

- Būsenos mašina vieno ėjimo metu atlieka eilučių klasifikavimą, įtraukos tikrinimą, pasikartojančių raktų patikrą ir medžio kūrimą; `validate` naudoja tą pačią būsenos mašiną, bet nepaskirsto konteinerių
- Vienos eilutės raktai ir reikšmės skolinasi įvesties pjūvį; tekstas paskirstomas tik sujungiant kelių eilučių `>` blokus
- Oficialaus NestedText testų rinkinio visi 148 atvejai praeina; 66 UTF-8 atvejai palyginti po vieną pagal tekstą ir eilutės numerį, o dar 2 ne UTF-8 atvejai atmetami dekodavimo sluoksnyje
- Įdėjimo gylio riba yra 256; ją viršijus grąžinama klaida, o iškvietimo gijos dėklas neperplūsta
- Pašalinus tuščias eilutes ir komentarus, gretimos vienodos įtraukos `>` eilutės sujungiamos į vieną reikšmę; `scan` `span` apima visą kelių eilučių bloką
- Papildomai palaikomas `- <key>: <value>` sąrašo eilutės vidinis susiejimas (raktui leidžiamos tik ASCII raidės, skaitmenys ir `_`/`-`/`.`); `parse_tree` ir `scan` atmeta šį užrašą
