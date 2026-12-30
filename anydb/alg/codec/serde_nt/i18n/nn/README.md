# serde_nt

[NestedText](https://nestedtext.org) for konfigurasjonsfiler og tekst som blir redigert manuelt.

Når ein koplar seg til [serde](https://serde.rs)-økosystemet, vil det å først byggje eit mellomtre og deretter konvertere auke haugallokering og kopiering.

`serde_nt` byggjer på [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) og tilbyr strømbasert deserialisering og serialisering.

Deserialisering støttar nullkopi-lån av `&str` og `Cow<str>`; lauvverdiar blir kartlagde frå strengar til tal, boolske verdiar, teikn og enum.

## Bruk

Dømekoden finn du i [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Køyr kommandoen: `cargo run -p serde_nt --example conf`

```rust
//! Deserialiser NestedText til ein struktur og serialiser tilbake til tekst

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

Strøymande deserialisering i éin gjennomgang av NestedText-tekst til `T`, utan å byggje eit mellomtre; kan låne `&str` eller `Cow<'_, str>` direkte.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserialiserer frå eit allereie parsa `nt_syntax::Value`-verdtre til `T`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Strøymande serialisering i éin gjennomgang til NestedText-tekst, utan å allokere eit mellomliggjande `Value`-tre; utdata endar med linjeskift.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serialiserer `T` til ein eigd `nt_syntax::Value<'static>`.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Skriv eit `nt_syntax::Value`-verdtre tilbake til tekst; formateringsreglane er dei same som for `to_string`.

### Error og Result

`Error` inneheld `Syntax(nt_syntax::SyntaxError)` og `Msg(String)`, og tilbyr `Error::msg` for å konstruere semantiske feil.

`Result<T>` er eit alias for `Result<T, Error>`.

## Typekartlegging

- Strengar blir kartlagde uendra; tal, boolske verdiar (`true`/`yes` og `false`/`no`, utan skilnad på store og små bokstavar), `char` og `FromStr`-typar blir parsas frå strengar
- `Option<T>`：tom verdi svarar til `None`，ikkje-tom verdi til `Some`
- Listar, tuppel, mappingar og strukturar svarar til NestedText-lister og -ordbøker
- Enum svarar til strengar eller ordbøker med éin nøkkel, og støttar einingvariantar og variantar med data
- Støttar `#[serde(untagged)]` og `#[serde(borrow)]`; lånt deserialisering er nullkopi

## Reglar for tilbakeskriving

- Innrykk er fast 2 mellomrom; strengar som inneheld linjeskift eller blanke teikn i byrjinga/slutten, blir skrivne som `>`-fleirlinje blokker
- Nøklar som ikkje kan skrivast på éi linje (inneheld `: `, blanke teikn i byrjinga/slutten, linjeskift, eller byrjar med ein syntaksmarkør), blir skrivne om til `: `-fleirlinjenøklar
- Tom liste blir skriven `[]`, tom ordbok `{}`, og tom streng blir skriven `key:`
- `\r\n` og bart `\r` blir alltid skrivne som `\n`

## Feil

NestedText har ingen skjemabindingar; syntaksfeil blir rapporterte per linje.

Feilmeldingane er ordrett like den offisielle implementasjonen, til dømes `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Typeavvik i `from_str` og `from_value` blir klassifiserte som `Error::Msg`, utan linjenummer.

## Yting

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) målt: 200 inneleggde ordbøker, `aarch64`, `--profile bench`, tidsbruk og tal på haugalokasjonar per operasjon.

| Operasjon               | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Antal allokeringar |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Sintaksvalidering       | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 vs 13,849        |
| Parsing til verditre    | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 vs 13,849      |
| Deserialisering (eigd)  | 130 µs                   | 379 µs                                       | 2,438 vs 17,682    |
| Deserialisering (lendt) | 101 µs                   | 379 µs                                       | 638 vs 17,682      |
| Serialisering           | 40 µs                    | 289 µs                                       | 2 vs 10,415        |

## Avgrensningar

- Bytearray er ikkje støtta; NestedText har ingen binærtype
- Ordboknøklar må serialiserast som strengar; å bruke liste eller ordbok som nøkkel gir feil

Samsvarstestinga dekkjer 148 testtilfelle i det offisielle testsettet; gyldige dokument blir skrivne tilbake og parsast på nytt med uendra verditre.

Ordrett samanlikning av feilmeldingane og linjenummera finst i `nt_syntax`-testane.
