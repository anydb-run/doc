# serde_nt

[NestedText](https://nestedtext.org) je určen pro konfigurační soubory a ručně upravovaný text.

Při integraci s ekosystémem [serde](https://serde.rs) zvyšuje nejprve vytvoření mezilehlého stromu a následná konverze režii alokací na haldě a kopírování.

`serde_nt` poskytuje streamovou deserializaci a serializaci na základě [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax).

Deserializace podporuje zero-copy půjčování `&str` a `Cow<str>`; listové hodnoty se mapují z řetězců na čísla, booleovské hodnoty, znaky a výčty.

## Použití

Ukázkový kód najdete v [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Příkaz pro spuštění: `cargo run -p serde_nt --example conf`

```rust
//! Deserializuje NestedText do struktury a poté jej serializuje zpět do textu

use serde::{Deserialize, Serialize};

#[derive(Debug, PartialEq, Serialize, Deserialize)]
struct Conf {
  host: String,
  port: u16,
  debug: bool,
  tag_li: Vec<String>,
}

fn main() -> serde_nt::Result<()> {
  let text = "host: example.com\nport: 8080\ndebug: no\ntag_li:\n  - alpha\n  - beta\n";
  let conf: Conf = serde_nt::from_str(text)?;
  assert_eq!(conf.port, 8080);

  let out = serde_nt::to_string(&conf)?;
  assert_eq!(serde_nt::from_str::<Conf>(&out)?, conf);
  Ok(())
}
```

## Rozhraní

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

V jediném průchodu proudově deserializuje text NestedText do `T` bez vytváření mezilehlého stromu; může přímo půjčovat `&str` nebo `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserializuje do `T` z již naparsovaného stromu hodnot `nt_syntax::Value`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Serializuje v jediném průchodu proudově do textu NestedText bez alokace mezilehlého stromu `Value`; výstup je zakončen novým řádkem.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serializuje `T` do vlastněného `nt_syntax::Value<'static>`.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Zapíše strom hodnot `nt_syntax::Value` zpět do textu; pravidla formátování jsou stejná jako u `to_string`.

### Error a Result

`Error` obsahuje `Syntax(nt_syntax::SyntaxError)` a `Msg(String)`; `Error::msg` slouží k vytvoření sémantické chyby.

`Result<T>` je alias pro `Result<T, Error>`.

## Mapování typů

- Řetězce se mapují beze změny; čísla, booleovské hodnoty (`true`/`yes` a `false`/`no`, nerozlišuje se velikost písmen), `char` a typy `FromStr` se parsují z řetězce
- `Option<T>`: prázdná hodnota odpovídá `None`, neprázdná hodnota odpovídá `Some`
- Seznamy, n-tice, mapy a struktury odpovídají seznamům a slovníkům NestedText
- Výčty odpovídají řetězci nebo slovníku s jediným klíčem; jsou podporovány jednotkové varianty i varianty s daty
- Jsou podporovány `#[serde(untagged)]` a `#[serde(borrow)]`; půjčující deserializace je zero-copy

## Pravidla zápisu zpět

- Odsazení je pevně 2 mezery; řetězce obsahující nový řádek nebo úvodní a koncové mezery se zapisují jako víceřádkový blok `>`
- Klíče, které nelze zapsat na jeden řádek (obsahují `: `, úvodní a koncové mezery, nový řádek nebo začínají syntaktickým úvodním znakem), se přepisují jako víceřádkový klíč `: `
- Prázdný seznam se zapisuje jako `[]`, prázdný slovník jako `{}`, prázdný řetězec jako `key:`
- `\r\n` a samostatné `\r` se jednotně zapisují jako `\n`

## Chyby

NestedText nemá omezení schématu; syntaktické chyby se hlásí po řádcích.

Texty jsou shodné s oficiální implementací slovo od slova, např. `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Neshoda typů u `from_str` a `from_value` se klasifikuje jako `Error::Msg` bez čísla řádku.

## Výkon

Skutečný test pomocí [`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): 200 vnořených slovníků, `aarch64`, `--profile bench`, doba každé operace a počet alokací v haldu.

| Operace                   | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Počet alokací   |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Validace syntaxe          | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 vs 13,849     |
| Parsování na strom hodnot | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 vs 13,849   |
| Deserializace (vlastněná) | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| Deserializace (zapůjčená) | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| Serializace               | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## Omezení

- Nepodporuje pole bajtů; NestedText nemá binární typ
- Klíče slovníku musí být serializovány jako řetězce; použití seznamu nebo slovníku jako klíče způsobí chybu

Testy konzistence pokrývají 148 případů z oficiální testovací sady; platné dokumenty po zpětném zápisu a opětovném parsování zachovají strom hodnot nezměněný.

Doslovné porovnání textů chyb a čísel řádků naleznete v testech `nt_syntax`.
