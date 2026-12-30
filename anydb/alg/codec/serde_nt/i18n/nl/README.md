# serde_nt

[NestedText](https://nestedtext.org) is bedoeld voor configuratiebestanden en handmatig bewerkte tekst.

Bij integratie met het [serde](https://serde.rs)-ecosysteem leidt het eerst opbouwen van een tussentijdse boom en daarna converteren tot extra heapallocaties en kopieeroverhead.

`serde_nt` biedt gestroomde deserialisatie en serialisatie op basis van [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax).

Deserialisatie ondersteunt zero-copy lenen van `&str` en `Cow<str>`; bladwaarden worden als string gemapt naar getallen, booleans, tekens en enums.

## Gebruik

Voor demonstratiecode, zie [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Uitvoeringscommando:`cargo run -p serde_nt --example conf`

```rust
//! Deserialiseer NestedText naar een struct en serialiseer het vervolgens terug naar tekst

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

## Interfaces

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Deserialiseert NestedText-tekst streamend in één pass naar `T`, zonder een tussentijdse boom op te bouwen; kan rechtstreeks `&str` of `Cow<'_, str>` lenen.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserialiseert vanuit een reeds geparseerde `nt_syntax::Value`-waardeboom naar `T`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Serialiseert streamend in één pass naar NestedText-tekst, zonder een tussentijdse `Value`-boom te alloceren; de uitvoer eindigt met een nieuwe regel.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serialiseert `T` naar een `nt_syntax::Value<'static>` met eigendom.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Schrijft een `nt_syntax::Value`-waardeboom terug naar tekst; de opmaakregels zijn gelijk aan die van `to_string`.

### Error en Result

`Error` bevat `Syntax(nt_syntax::SyntaxError)` en `Msg(String)` en biedt `Error::msg` om semantische fouten te construeren.

`Result<T>` is een alias voor `Result<T, Error>`.

## Typeafbeelding

- Strings worden ongewijzigd gemapt; getallen, booleans (`true`/`yes` en `false`/`no`, hoofdletterongevoelig), `char` en `FromStr`-typen worden als string geparseerd
- `Option<T>`: een lege waarde komt overeen met `None`, een niet-lege waarde met `Some`
- Lijsten, tuples, maps en structs komen overeen met NestedText-lijsten en -woordenboeken
- Enums komen overeen met een string of een woordenboek met één sleutel; zowel unit-varianten als varianten met data worden ondersteund
- Ondersteunt `#[serde(untagged)]` en `#[serde(borrow)]`; lenende deserialisatie is zero-copy

## Terugschrijfregels

- Inspringing is vast 2 spaties; strings met een nieuwe regel of voorloop-/achterloopspaties worden als `>`-meerregelig blok geschreven
- Sleutels die niet op één regel kunnen worden geschreven (met `: `, voorloop-/achterloopspaties, een nieuwe regel, of beginnend met een syntaxleider) worden herschreven als een `: `-multiline-sleutel
- Een lege lijst wordt als `[]` geschreven, een leeg woordenboek als `{}`, een lege string als `key:`
- `\r\n` en losse `\r` worden uniform als `\n` geschreven

## Fouten

NestedText heeft geen schemabeperkingen; syntaxfouten worden per regel gerapporteerd.

Foutmeldingen zijn woord voor woord identiek aan de officiële implementatie, zoals `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Type-mismatches van `from_str` en `from_value` worden als `Error::Msg` gerapporteerd, zonder regelnummer.

## Prestaties

Testresultaten van [`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): 200 geneste dictionaries, `aarch64`, `--profile bench`, met de doorlooptijd en het aantal heap-allocaties per operatie.

| Operatie                       | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Aantal allocaties |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Syntaxisvalidatie              | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849       |
| Parseren naar boom van waarden | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849     |
| Deserialisatie (eigenaar)      | 130 µs                   | 379 µs                                       | 2,438 vs 17,682   |
| Deserialisatie (geleend)       | 101 µs                   | 379 µs                                       | 638 vs 17,682     |
| Serialisatie                   | 40 µs                    | 289 µs                                       | 2 vs 10,415       |

## Beperkingen

- Byte-arrays worden niet ondersteund; NestedText heeft geen binair type
- Woordenboeksleutels moeten als string worden geserialiseerd; een lijst of woordenboek als sleutel geeft een fout

De conformiteitstests dekken 148 gevallen uit de officiële testset; geldige documenten behouden na terugschrijven en opnieuw parsen dezelfde waardeboom.

De woord-voor-woord-vergelijking van foutmeldingen en regelnummers staat in de tests van `nt_syntax`.
