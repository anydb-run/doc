# serde_nt

[NestedText](https://nestedtext.org) pre konfiguračné súbory a text upravovaný človekom.

Pri integrácii s ekosystémom [serde](https://serde.rs) vytvorenie medzistromu pred konverziou zvyšuje režijné náklady na alokácie na halde a kopírovanie.

`serde_nt` poskytuje streamové deserializovanie a serializáciu na základe [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax).

Deserializácia podporuje nulové kopírovanie požičiavaním `&str` a `Cow<str>`; listové hodnoty sa mapujú z reťazcov na čísla, booleovské hodnoty, znaky a enumerácie.

## Používanie

Ukázkový kód nájdete v [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Príkaz na spustenie: `cargo run -p serde_nt --example conf`

```rust
//! Deserializuje NestedText do štruktúry a potom ho serializuje späť do textu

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

## Rozhranie

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

V jednom prechode streamovo deserializuje text NestedText na `T` bez vytvorenia medzistromu; môže priamo požičiavať `&str` alebo `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserializuje na `T` z už parsovaného stromu hodnôt `nt_syntax::Value`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

V jednom prechode streamovo serializuje do textu NestedText bez alokácie medzistromu `Value`; výstup končí novým riadkom.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serializuje `T` na vlastnícky `nt_syntax::Value<'static>`.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Zapíše strom hodnôt `nt_syntax::Value` späť do textu; pravidlá formátovania sú rovnaké ako pri `to_string`.

### Error a Result

`Error` obsahuje `Syntax(nt_syntax::SyntaxError)` a `Msg(String)` a poskytuje `Error::msg` na vytvorenie sémantickej chyby.

`Result<T>` je alias pre `Result<T, Error>`.

## Mapovanie typov

- Reťazce sa mapujú bez zmeny; čísla, booleovské hodnoty (`true`/`yes` a `false`/`no`, bez rozlišovania veľkých a malých písmen), `char` a typy `FromStr` sa parsujú z reťazcov
- `Option<T>`: prázdna hodnota zodpovedá `None`, neprázdna hodnota zodpovedá `Some`
- Zoznamy, n-tice, mapovania a štruktúry zodpovedajú zoznamom a slovníkom NestedText
- Enumerácie zodpovedajú reťazcu alebo slovníku s jediným kľúčom; podporujú jednotkové varianty a varianty s dátami
- Podporuje `#[serde(untagged)]` a `#[serde(borrow)]`; deserializácia požičiavaním je bez kopírovania

## Pravidlá zápisu späť

- Zarovnanie má pevne 2 medzery; reťazce obsahujúce nový riadok alebo medzery na začiatku či konci sa zapisujú ako viacriadkový blok `>`
- Kľúče, ktoré nemožno zapísať na jednom riadku (obsahujú `: `, medzery na začiatku či konci, nový riadok alebo začínajú syntaktickým uvádzačom), sa prepisujú ako viacriadkový kľúč `: `
- Prázdny zoznam sa zapisuje ako `[]`, prázdny slovník ako `{}`, prázdny reťazec ako `key:`
- `\r\n` a samotné `\r` sa jednotne zapisujú ako `\n`

## Chyby

NestedText nemá obmedzenia schémy; syntaktické chyby sa hlásia po riadkoch.

Správy sú doslovne zhodné s oficiálnou implementáciou, napr. `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`

Nezhoda typov pri `from_str` a `from_value` sa klasifikuje ako `Error::Msg` bez čísla riadka.

## Výkon

Skutočné testovanie pomocou [`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): 200 vnorených slovníkov, `aarch64`, `--profile bench`, trvanie jednotlivých operácií a počet alokácií na kope.

| Operácia                   | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Počet alokácií  |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Kontrola syntáxy           | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 vs 13,849     |
| Analýza do stromu hodnôt   | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 vs 13,849   |
| Deserializácia (vlastnená) | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| Deserializácia (požičaná)  | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| Serializácia               | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## Obmedzenia

- Polia bajtov nie sú podporované; NestedText nemá binárny typ
- Kľúče slovníka sa musia serializovať ako reťazce; použitie zoznamu alebo slovníka ako kľúča spôsobí chybu

Testy konzistencie pokrývajú 148 prípadov z oficiálnej testovacej sady; po zapísaní platného dokumentu späť a opätovnom parsovaní zostáva strom hodnôt nezmenený.

Doslovné porovnanie chybových správ a čísel riadkov nájdete v testoch `nt_syntax`.
