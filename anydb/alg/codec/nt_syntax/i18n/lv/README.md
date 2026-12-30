# nt_syntax

Analizējot [NestedText](https://nestedtext.org), leksēmiskās sadalīšanas, ievilces validācijas un vērtību koka izveides sadalīšana vairākās skenēšanas kārtās rada vairākas kārtes atmiņas piešķirtas un kopēšanas.

`nt_syntax` vienā skenēšanas kārtā pabeidz sintakses validāciju, nulles kopēšanas vērtību koka analīzi, rindu plūstošo skenēšanu un i18n apakškoka izveidi.

Vienrindiņu taustiņi un vērtības tieši izmanto ievades sagriezumus.

Augstākā līmeņa moduļi [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) un [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) visi balstās uz šo sintakses slāni.

## Lietošana

Demonstrācijas kodu skatīt failā [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Izpildes komanda: `cargo run -p nt_syntax --example parse`

```rust
//! Pārbauda un analizē NestedText, izņem i18n apakškoku ar rindu numuriem

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("nes tukšs dokuments");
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

## Saskarne

### check

`pub fn check(src: &str) -> Result<()>`

Viena kārta sintakses validācijai; papildus noraida plikā CR rindā, lai novērstu rindu pārakstīšanas noraidīšanu.

Sintakses kļūdas ir augstākas prioritātes par apakškoka ierobežojuma kļūdām; nelikumīgas ievades gadījumā netiek kļūdaini ziņots par plikas CR ierobežojumu.

### validate

`pub fn validate(src: &str) -> Result<()>`

Validē tikai dokumenta sintaksi, neveido konteinus un nesavieno vairākrindiņu virknes.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Analizē dokumentu par `Value`; tukšs dokuments vai ievade, kas satur tikai komentārus un tukšas rindas, atgriež `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Analizē i18n apakškoku, atgriežot `Entry` sarakstu ar 1 sākuma rindu numuru.

Atbalsta saknes vārdnīcu, iekļauto vārdnīcu, viena rinda vai vairāku rindiņu virknes un vienkāršu virkņu sarakstu.

Apakškokam nederīgas rakstīšanas formas (augstākā līmeņa nevārdnīca, rindiņas kolektīvi, vairākrindiņu taustiņi, saraksta iekļaušana, plikā CR rindā) vispirms pabeidz sintakses validāciju.

Pēc tam ziņo `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Vispirms izpilda `check`, pēc tam skenē tulkojamās vērtību sadaļas, atgriežot bajāta intervālu, ievildi, rindu struktūru un tekstu; tukšas vērtības nerada ierakstus.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Nulles kopēšanas analīze vienrindiņa `[...]` vai `{...}` rindiņas kolektīvam par `Value`.

### line_iter un Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Plūstoši ģenerē `Line`, kas nav ne tukši, ne komentāri:

- `line_no`: rindu numurs
- `start` / `end` / `after`: pašreizējās rindas sākuma un beigu nobīde un nākamās rindas sākuma bajāta nobīde
- `depth` / `rest`: ievilces atstaru skaits un teksts bez ievilces

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Paredzēt `empty_str`, `as_str`, `as_list`, `as_dict` un `into_owned` metodes.

### Entry un Node

`Entry<'a>` fiksē vārdnīcas taustiņu `key`, rindu numuru `line_no` un vērtības mezglu `node`.

`Node<'a>` atšķir `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` un `Dict(Vec<Entry<'a>>)`.

### Item un Kind

`Item<'a>` saglabā bajāta intervālu `span`, ievilces atstaru skaitu `indent`, rindu struktūru `kind` un tekstu `text`.

`Kind<'a>` atšķir `Block` (`>` vairākrindiņu bloks), `List` (`-` saraksta elements) un `Dict(&'a str)` (vārdnīcas etiķete ar divpunktu zīmi).

### render_inline, render_block un push_indent

Pārakstīšanas primitīvi:

- `render_inline(out, indent, tag, text)`: raksta vienrindiņu etiķeti un vērtību; ja `text` satur pārneses vai saraksta elementu formā `key: val`, pārvērš `>` blokā
- `render_block(out, indent, text)`: raksta kā vairākrindiņu `>` bloku, unificējot `\r\n` un `\r` par `\n`
- `push_indent(out, indent)`: raksta vadājošās ievilces atstarpes

### SyntaxError un Result

`SyntaxError` iedalās sintakses kļūdā `Line { line_no, msg }` un apakškoka ierobežojumā `Unsupported { line_no, msg }`.

Paredzēt `line`, `unsupported`, `is_unsupported` un `dup_key` metodes.

`Result<T>` ir `Result<T, SyntaxError>` pseidvārds.

## Semantika

- Stāvokļu mašīna viena iterācija gaitā pabeidz rindu klasificēšanu, ievilces validāciju, dubultu taustiņu pārbaudi un koka izveidi; `validate` izmanto to pašu stāvokļu mašīnu, bet nepiešķir konteinus
- Vienrindiņu taustiņi un vērtības izmanto ievades sagriezumus; virknes piešķir tikai sapēdot vairākrindiņu `>` blokus
- Oficiālajā NestedText testu kolekcijā visi 148 gadījumi noklusēti; 66 UTF-8 gadījumos teksts un rindu numuri salīdzināti elementāri, un 2 ne UTF-8 gadījumi noraidīti dekodēšanas slānī
- Iekļaušanas dziļuma ierobežojums ir 256; pārsniedzot to, atgriež kļūdu, nenotiek izsaukuma steka plūstošā pārplūde
- Noņemot tukšas rindas un komentārus, blakus esošas `>` rindas ar vienādu ievildi apvieno par vienu vērtību; `scan` `span` aptver visu vairākrindiņu bloku
- Paplašināts atbalsts `- <key>: <value>` saraksta iekļautajai kartējšanai (taustiņi ierobežoti ar ASCII burtiem, cipariem un `_`/`-`/`.`); `parse_tree` un `scan` noraida šo formu
