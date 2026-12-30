# serde_nt

[NestedText](https://nestedtext.org) til konfigurationsfiler og manuelt redigerede tekster.

Ved integration med [serde](https://serde.rs)-økosystemet medfører det ekstra heapallokeringer og kopieringsomkostninger først at opbygge et mellemliggende træ og derefter konvertere.

`serde_nt` tilbyder strømbaseret deserialisering og serialisering baseret på [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax).

Deserialisering understøtter nulkopiering ved at låne `&str` og `Cow<str>`; løvværdier mappes som strenge til tal, boolske værdier, tegn og enums.

## Brug

Eksempelkoden findes i [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Kør kommandoen: `cargo run -p serde_nt --example conf`

```rust
//! Deserialiser NestedText til en struct og serialiser derefter tilbage til tekst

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

## Interface

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Deserialiserer NestedText-tekst til `T` som streaming i ét gennemløb uden at opbygge et mellemliggende træ; kan låne direkte fra `&str` eller `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserialiserer fra det allerede parsede `nt_syntax::Value`-værditræ til `T`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Streaming i ét gennemløb serialiserer til NestedText-tekst uden at allokere et mellemliggende `Value`-træ; outputtet afsluttes med en ny linje.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serialiserer `T` til en `nt_syntax::Value<'static>` med ejerskab.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Skriver `nt_syntax::Value`-værditræet tilbage til tekst med samme formateringsregler som `to_string`.

### Error og Result

`Error` indeholder `Syntax(nt_syntax::SyntaxError)` og `Msg(String)` og tilbyder `Error::msg` til at konstruere semantiske fejl.

`Result<T>` er et alias for `Result<T, Error>`.

## Typemapping

- Strenge mappes uændret; tal, boolske værdier (`true`/`yes` og `false`/`no`, uden forskel på store og små bogstaver), `char` og `FromStr`-typer parses som strenge
- `Option<T>`: tom værdi svarer til `None`, ikke-tom værdi svarer til `Some`
- Lister, tupler, maps og structs svarer til NestedText-lister og -ordbøger
- Enums svarer til strenge eller ordbøger med én nøgle og understøtter enhedsvarianter og varianter med data
- Understøtter `#[serde(untagged)]` og `#[serde(borrow)]`; lånebaseret deserialisering er nulkopiering

## Regler for tilbageskrivning

- Indrykning er fast 2 mellemrum; strenge med linjeskift eller indledende/afsluttende whitespace skrives som `>`-blokke over flere linjer
- Nøgler, der ikke kan skrives på én linje (indeholder `: `, indledende/afsluttende whitespace, linjeskift eller starter med et syntaksindledningstegn), omskrives til `: `-nøgler over flere linjer
- Tomme lister skrives som `[]`, tomme ordbøger som `{}`, og tomme strenge skrives som `key:`
- `\r\n` og bart `\r` skrives ensartet som `\n`

## Fejl

NestedText har ingen skemabegrænsninger; syntaksfejl rapporteres pr. linje.

Fejlteksterne er ordret identiske med den officielle implementering, f.eks. `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Typemismatch i `from_str` og `from_value` klassificeres som `Error::Msg` uden linjenummer.

## Ydeevne

Måling med [`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): 200 indlejrede ordbøger, `aarch64`, `--profile bench`, tid pr. operation og antal heap-allokeringer.

| Operation              | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Antal tilordninger |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Syntaksvalidering      | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849        |
| Parsing til værditræ   | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849      |
| Deserialisering (ejet) | 130 µs                   | 379 µs                                       | 2,438 vs 17,682    |
| Deserialisering (lånt) | 101 µs                   | 379 µs                                       | 638 vs 17,682      |
| Serialisering          | 40 µs                    | 289 µs                                       | 2 vs 10,415        |

## Begrænsninger

- Byte-arrays understøttes ikke, og NestedText har ingen binær type
- Ordbogsnøgler skal serialiseres som strenge; brug af lister eller ordbøger som nøgler giver fejl

Konformitetstestene dækker 148 testtilfælde fra det officielle testsæt; efter at et gyldigt dokument er skrevet tilbage og parset igen, forbliver værditræet uændret.

Ordret sammenligning af fejltekster og linjenumre findes i `nt_syntax`-testene.
