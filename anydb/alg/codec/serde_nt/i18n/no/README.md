# serde_nt

[NestedText](https://nestedtext.org) for konfigurasjonsfiler og tekst som redigeres manuelt.

Når man integrerer med [serde](https://serde.rs)-økosystemet, vil det å først bygge et mellomtre og deretter konvertere øke heapallokeringer og kopieringskostnader.

`serde_nt` tilbyr strømbasert deserialisering og serialisering basert på [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax).

Deserialisering støtter nullkopi-lån av `&str` og `Cow<str>`; bladverdier mappes som strenger til tall, boolske verdier, tegn og enum-typer.

## Bruk

Eksempelkode: se [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Kjør kommandoen: `cargo run -p serde_nt --example conf`

```rust
//! Deserialiser NestedText til en struct og serialiser deretter tilbake til tekst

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

## Grensesnitt

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Deserialiserer NestedText-tekst strømmende i én gjennomgang til `T`, uten å bygge et mellomtre, og kan låne `&str` eller `Cow<'_, str>` direkte.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserialiserer fra et allerede parset `nt_syntax::Value`-verditre til `T`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Serialiserer strømmende i én gjennomgang til NestedText-tekst, uten å allokere et mellomliggende `Value`-tre; utdataene avsluttes med en ny linje.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serialiserer `T` til en eid `nt_syntax::Value<'static>`.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Skriver `nt_syntax::Value`-verditreet tilbake til tekst; formateringsreglene er de samme som for `to_string`.

### Error og Result

`Error` inneholder `Syntax(nt_syntax::SyntaxError)` og `Msg(String)`, og tilbyr `Error::msg` for å konstruere semantiske feil.

`Result<T>` er et alias for `Result<T, Error>`.

## Typemapping

- Strenger mappes uendret; tall, boolske verdier (`true`/`yes` og `false`/`no`, uavhengig av store og små bokstaver), `char` og `FromStr`-typer parses som strenger
- `Option<T>`: tom verdi tilsvarer `None`, ikke-tom verdi tilsvarer `Some`
- Lister, tupler, mappinger og strukturer tilsvarer NestedText-lister og -ordbøker
- Enums tilsvarer strenger eller ordbøker med én nøkkel, og støtter enhetsvarianter og varianter med data
- Støtter `#[serde(untagged)]` og `#[serde(borrow)]`; lånebasert deserialisering er nullkopi

## Regler for tilbakeskriving

- Innrykk er fast 2 mellomrom; strenger som inneholder nylinje eller innledende/avsluttende blanke tegn, skrives som `>`-flerlinjeblokker
- Nøkler som ikke kan skrives på én linje (inneholder `: `, innledende/avsluttende blanke tegn, nylinje, eller starter med et syntaksledetegn) skrives om til `: `-flerlinjenøkler
- Tom liste skrives som `[]`, tom ordbok som `{}`, og tom streng skrives som `key:`
- `\r\n` og bart `\r` skrives konsekvent som `\n`

## Feil

NestedText har ingen skjemabegrensninger; syntaksfeil rapporteres per linje.

Feiltekstene er ordrett identiske med den offisielle implementasjonen, for eksempel `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Typeavvik i `from_str` og `from_value` klassifiseres som `Error::Msg`, uten linjenummer.

## Ytelse

Målt med [`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): 200 nestede ordbøker, `aarch64`, `--profile bench`, med tid per operasjon og antall heap-tilordninger.

| Operasjon               | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Antall alokeringer |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Syntaxvalidering        | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 vs 13,849        |
| Parsing til verditre    | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 vs 13,849      |
| Deserialisering (eidet) | 130 µs                   | 379 µs                                       | 2,438 vs 17,682    |
| Deserialisering (lånt)  | 101 µs                   | 379 µs                                       | 638 vs 17,682      |
| Serialisering           | 40 µs                    | 289 µs                                       | 2 vs 10,415        |

## Begrensninger

- Bytearrayer støttes ikke; NestedText har ingen binærtype
- Ordboknøkler må serialiseres som strenger; å bruke en liste eller ordbok som nøkkel gir feil

Konformitetstestene dekker 148 testtilfeller fra det offisielle testsettet; etter at et gyldig dokument er skrevet tilbake og parset på nytt, forblir verditreet uendret.

Ordrett sammenligning av feilmeldinger og linjenumre finnes i `nt_syntax`-testene.
