# serde_nt

[NestedText](https://nestedtext.org) är avsett för konfigurationsfiler och text som redigeras manuellt.

Vid integration med [serde](https://serde.rs)-ekosystemet medför det extra heapallokeringar och kopieringskostnader att först bygga ett mellanträd och sedan konvertera.

`serde_nt` tillhandahåller strömbaserad deserialisering och serialisering baserat på [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax).

Deserialiseringen stöder nollkopieringslån av `&str` och `Cow<str>`; lövvärden mappas som strängar till tal, booleaner, tecken och enum.

## Användning

Exempelkod finns i [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Körkommando: `cargo run -p serde_nt --example conf`

```rust
//! Deserialiserar NestedText till en struct och serialiserar sedan tillbaka till text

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

## Gränssnitt

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Deserialiserar NestedText-text till `T` i ett enda strömmande pass, utan att bygga ett mellanträd; kan låna `&str` eller `Cow<'_, str>` direkt.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserialiserar till `T` från ett redan tolkat `nt_syntax::Value`-värdeträd.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Serialiserar i ett enda strömmande pass till NestedText-text, utan att allokera ett mellanliggande `Value`-träd; utdata avslutas med en radbrytning.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serialiserar `T` till ett ägande `nt_syntax::Value<'static>`.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Skriver tillbaka `nt_syntax::Value`-värdeträdet till text; formateringsreglerna är desamma som för `to_string`.

### Error och Result

`Error` innehåller `Syntax(nt_syntax::SyntaxError)` och `Msg(String)` samt tillhandahåller `Error::msg` för att konstruera semantiska fel.

`Result<T>` är ett alias för `Result<T, Error>`.

## Typmappning

- Strängar mappas oförändrat; tal, booleaner (`true`/`yes` och `false`/`no`, skiftlägesokänsligt), `char` samt `FromStr`-typer tolkas från strängar
- `Option<T>`: tomt värde motsvarar `None`, icke-tomt värde motsvarar `Some`
- Listor, tupler, mappningar och structar motsvarar NestedText-listor och NestedText-ordböcker
- Enum motsvarar en sträng eller en ordbok med en enda nyckel och stöder enhetsvarianter och varianter med data
- Stöder `#[serde(untagged)]` och `#[serde(borrow)]`; lånande deserialisering är nollkopiering

## Regler för återskrivning

- Indenteringen är fast 2 mellanslag; strängar som innehåller radbrytningar eller inledande/avslutande blanksteg skrivs som `>`-flerradsblock
- Nycklar som inte kan skrivas på en rad (innehåller `: `, inledande/avslutande blanksteg, radbrytning eller börjar med ett syntaxinledande tecken) skrivs om som `: `-flerradsnycklar
- Tomma listor skrivs `[]`, tomma ordböcker `{}` och tomma strängar som `key:`
- `\r\n` och ensamt `\r` skrivs enhetligt som `\n`

## Fel

NestedText har inga schemabegränsningar; syntaxfel rapporteras rad för rad.

Texterna är ordagrant identiska med den officiella implementationen, t.ex. `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Typmissmatchningar i `from_str` och `from_value` klassificeras som `Error::Msg` utan radnummer.

## Prestanda

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) mätning: 200 nästlade dictionaryer, `aarch64`, `--profile bench`, tid per operation och antal heap-allokeringar.

| Operation               | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Antal allokeringar |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Syntaxvalidering        | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 vs 13,849        |
| Parsning till värdeträd | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 vs 13,849      |
| Deserialisering (ägd)   | 130 µs                   | 379 µs                                       | 2,438 vs 17,682    |
| Deserialisering (lånad) | 101 µs                   | 379 µs                                       | 638 vs 17,682      |
| Serialisering           | 40 µs                    | 289 µs                                       | 2 vs 10,415        |

## Begränsningar

- Bytearrayer stöds inte, NestedText har ingen binär typ
- Ordbooksnycklar måste serialiseras till strängar; att använda listor eller ordböcker som nycklar ger fel

Konsistensproven täcker 148 testfall i den officiella testsviten; giltiga dokument behåller samma värdeträd efter återskrivning och nytolkning.

Ordagrann jämförelse av feltexter och radnummer finns i `nt_syntax`-testerna.
