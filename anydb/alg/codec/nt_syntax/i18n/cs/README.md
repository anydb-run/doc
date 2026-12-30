# nt_syntax

Při parsování [NestedText](https://nestedtext.org) přináší rozdělení lexikálního členění, ověřování odsazení a sestavení stromu hodnot do více průchodů skenování více alokací na haldě a kopírování.

`nt_syntax` v jediném průchodu skenování provádí ověření syntaxe, zero-copy parsování stromu hodnot, řádkové streamovací skenování a extrakci internacionalizační podmnožiny.

Jednořádkové klíče i hodnoty přímo vypůjčují řezy vstupu.

Vyšší vrstvy [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) a [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) jsou založeny na této syntaxní vrstvě.

## Použití

Ukázkový kód najdete v [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Příkaz ke spuštění: `cargo run -p nt_syntax --example parse`

```rust
//! Ověří a parsuje NestedText, extrahuje strom i18n podmnožiny s čísly řádků.

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("neprázdný dokument");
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

## Rozhraní

### check

`pub fn check(src: &str) -> Result<()>`

Ověřuje syntaxi v jediném průchodu a navíc odmítá holý CR v řádku, aby se zabránilo chybnému zarovnání při zpětném zápisu po řádcích.

Chyby syntaxe mají přednost před chybami omezení podmnožiny; pokud je vstup neplatný, nebude chybně nahlášen jako omezení holého CR.

### validate

`pub fn validate(src: &str) -> Result<()>`

Pouze ověřuje syntaxi dokumentu, nesestavuje kontejnery ani nespojuje víceřádkové řetězce.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Parsuje dokument na `Value`; prázdný dokument nebo vstup obsahující pouze komentáře a prázdné řádky vrací `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Parsuje strom internacionalizační podmnožiny a vrací seznam `Entry` s čísly řádků počínajícími od 1.

Podporuje kořenový slovník, vnořené slovníky, jednořádkové nebo víceřádkové řetězce a seznamy složené pouze z řetězců.

U zápisů mimo podmnožinu (kořen, který není slovníkem, vložené kolekce, víceřádkové klíče, vnořené seznamy, holý CR v řádku) se nejprve dokončí ověření syntaxe.

Teprve poté ohlásí `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Nejprve provede `check`, poté skenuje přeložitelné úseky hodnot a vrací bajtové rozsahy, odsazení, strukturu řádku a text; prázdné hodnoty nevytvářejí položky.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Bez kopírování parsuje jednořádkovou vloženou kolekci `[...]` nebo `{...}` na `Value`.

### line_iter a Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Streamově vydává neprázdné `Line`, které nejsou komentářem:

- `line_no`: číslo řádku
- `start` / `end` / `after`: počáteční a koncový offset aktuálního řádku a počáteční bajtový offset následujícího řádku
- `depth` / `rest`: počet mezer odsazení a text bez odsazení

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Poskytuje metody `empty_str`, `as_str`, `as_list`, `as_dict` a `into_owned`.

### Entry a Node

`Entry<'a>` uchovává klíč slovníku `key`, číslo řádku `line_no` a uzel hodnoty `node`.

`Node<'a>` rozlišuje `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` a `Dict(Vec<Entry<'a>>)`.

### Item a Kind

`Item<'a>` uchovává bajtový rozsah `span`, počet mezer odsazení `indent`, strukturu řádku `kind` a text `text`.

`Kind<'a>` rozlišuje `Block` (víceřádkový blok `>`), `List` (položka seznamu `-`) a `Dict(&'a str)` (štítek slovníku s dvojtečkou).

### render_inline, render_block a push_indent

Primitiva zpětného zápisu:

- `render_inline(out, indent, tag, text)`: zapíše jednořádkový štítek a hodnotu; pokud `text` obsahuje nový řádek nebo položka seznamu má tvar `key: val`, převede se na blok `>`
- `render_block(out, indent, text)`: zapíše jako víceřádkový blok `>`, sjednotí `\r\n` a `\r` na `\n`
- `push_indent(out, indent)`: dávkově zapíše úvodní mezery odsazení

### SyntaxError a Result

`SyntaxError` se dělí na syntaktickou chybu `Line { line_no, msg }` a omezení podmnožiny `Unsupported { line_no, msg }`.

Poskytuje metody `line`, `unsupported`, `is_unsupported` a `dup_key`.

`Result<T>` je aliasem pro `Result<T, SyntaxError>`.

## Sémantika

- Stavový automat provádí klasifikaci řádků, ověřování odsazení, kontrolu duplicitních klíčů a sestavení stromu v jediném průchodu; `validate` prochází stejným stavovým automatem, ale nealokuje kontejnery
- Jednořádkové klíče a jednořádkové hodnoty si vypůjčují řezy vstupu a řetězce alokují pouze při slučování víceřádkových bloků `>`
- Oficiální testovací sada NestedText prochází všemi 148 případy; 66 případů UTF-8 je porovnáno položku po položce podle textu a čísla řádku, další 2 případy mimo UTF-8 jsou odmítnuty na dekódovací vrstvě
- Maximální hloubka vnoření je 256, při překročení se vrací chyba a zásobník volajícího vlákna nepřeteče
- Po odstranění prázdných řádků a komentářů se sousední `>` řádky se stejným odsazením sloučí do jedné hodnoty; `span` z `scan` pokrývá celý víceřádkový blok
- Rozšíření podporuje vložené mapování v seznamu `- <key>: <value>` (klíč omezen na ASCII písmena, číslice a `_`/`-`/`.`); `parse_tree` a `scan` tento zápis odmítají
