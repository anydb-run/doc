# nt_syntax

Pri parsovaní [NestedText](https://nestedtext.org) rozdelenie lexikálneho členenia, overovania odsadenia a zostavovania stromu hodnôt do viacerých prechodov skenovania spôsobuje viacero alokácií na halde a kopírovaní.

`nt_syntax` v rámci jedného prechodu skenovania vykonáva validáciu syntaxe, parsovanie stromu hodnôt bez kopírovania, streamované skenovanie po riadkoch a extrakciu internacionalizačnej podmnožiny.

Jednoriadkové kľúče a hodnoty si priamo požičiavajú vstupné slice.

Vyššie uvedené moduly [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) a [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) sú všetky založené na tejto vrstve syntaxe.

## Použitie

Ukážkový kód nájdete v súbore [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Príkaz na spustenie: `cargo run -p nt_syntax --example parse`

```rust
//! Validuje a parsuje NestedText, extrahuje i18n strom podmnožiny s číslami riadkov

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("Neprázdny dokument");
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

## Rozhranie

### check

`pub fn check(src: &str) -> Result<()>`

Validuje syntax v jedinom prechode a navyše odmieta holé CR v riadku, čím zabraňuje posunu pri spätnom zápise po riadkoch.

Syntaktické chyby majú prednosť pred chybami obmedzenia podmnožiny, takže nevyhovujúci vstup sa neohlási ako obmedzenie holého CR.

### validate

`pub fn validate(src: &str) -> Result<()>`

Validuje iba syntax dokumentu, nevytvára kontajnery a nezlučuje viacriadkové reťazce.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Parsuje dokument do `Value`; prázdny dokument alebo vstup obsahujúci iba komentáre a prázdne riadky vráti `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Parsuje strom internacionalizačnej podmnožiny a vracia zoznam `Entry` s číslami riadkov začínajúcimi od 1.

Podporuje koreňový slovník, vnorené slovníky, jednoriadkové alebo viacriadkové reťazce a zoznamy čistých reťazcov.

Zápisy mimo podmnožiny (nie slovník na najvyššej úrovni, inline kolekcie, viacriadkové kľúče, vnorené zoznamy, holé CR v riadku) najprv prejdú syntaktickou validáciou.

Až potom sa ohlási `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Najprv vykoná `check`, potom naskenuje prekladateľné segmenty hodnôt a vráti bajtové rozpätie, odsadenie, štruktúru riadku a text; prázdne hodnoty nevytvárajú záznamy.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Bez kopírovania parsuje jednoriadkové inline kolekcie `[...]` alebo `{...}` do `Value`.

### line_iter a Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Streamovane vytvára `Line` pre neprázdne a nekomentárové riadky:

- `line_no`: číslo riadku
- `start` / `end` / `after`: počiatočný a koncový posun aktuálneho riadku a bajtový posun začiatku nasledujúceho riadku
- `depth` / `rest`: počet odsadzovacích medzier a text bez odsadenia

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Poskytuje metódy `empty_str`, `as_str`, `as_list`, `as_dict` a `into_owned`.

### Entry a Node

`Entry<'a>` zaznamenáva kľúč slovníka `key`, číslo riadku `line_no` a uzol hodnoty `node`.

`Node<'a>` rozlišuje `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` a `Dict(Vec<Entry<'a>>)`.

### Item a Kind

`Item<'a>` uchováva bajtové rozpätie `span`, počet odsadzovacích medzier `indent`, štruktúru riadku `kind` a text `text`.

`Kind<'a>` rozlišuje `Block` (`>` viacriadkový blok), `List` (`-` položka zoznamu) a `Dict(&'a str)` (štítok slovníka s dvojbodkou).

### render_inline, render_block a push_indent

Primitívy spätného zápisu:

- `render_inline(out, indent, tag, text)`: zapíše jednoriadkový štítok a hodnotu; ak `text` obsahuje nový riadok alebo položka zoznamu má tvar `key: val`, prevedie sa na blok `>`
- `render_block(out, indent, text)`: zapíše ako viacriadkový blok `>`, pričom zjednotí `\r\n` a `\r` na `\n`
- `push_indent(out, indent)`: hromadne zapíše počiatočné odsadzovacie medzery

### SyntaxError a Result

`SyntaxError` sa delí na syntaktickú chybu `Line { line_no, msg }` a obmedzenie podmnožiny `Unsupported { line_no, msg }`.

Poskytuje metódy `line`, `unsupported`, `is_unsupported` a `dup_key`.

`Result<T>` je alias pre `Result<T, SyntaxError>`.

## Sémantika

- Stavový automat v jedinom prechode vykoná klasifikáciu riadkov, kontrolu odsadenia, kontrolu duplicitných kľúčov a zostavenie stromu; `validate` prechádza tým istým stavovým automatom, ale nealokuje kontajnery
- Jednoriadkové kľúče a jednoriadkové hodnoty si požičiavajú vstupné slice; reťazce sa alokujú iba pri zlučovaní viacriadkových blokov `>`
- Všetkých 148 prípadov oficiálnej testovacej sady NestedText prechádza; 66 UTF-8 prípadov sa po jednotlivých položkách porovnáva na text a číslo riadku, ďalšie 2 prípady mimo UTF-8 sú odmietnuté na úrovni dekódovania
- Hranica hĺbky vnorenia je 256; pri prekročení sa vráti chyba a nedôjde k pretečeniu zásobníka volajúceho vlákna
- Po odstránení prázdnych riadkov a komentárov sa susediace riadky `>` s rovnakým odsadením zlúčia do jednej hodnoty; `span` v `scan` pokrýva celý viacriadkový blok
- Rozšírenie podporuje inline mapovanie v zozname `- <key>: <value>` (kľúč obmedzený na ASCII písmená, číslice a `_`/`-`/`.`); `parse_tree` a `scan` tento zápis odmietajú
