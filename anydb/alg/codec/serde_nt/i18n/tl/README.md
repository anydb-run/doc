# serde_nt

[NestedText](https://nestedtext.org) ay nakatuon sa mga configuration file at teksto na pinapag-ayos ng tao.

Sa pagsasanay sa [serde](https://serde.rs) ecosystem, ang pagbuo ng intermediate tree bago ang conversion ay naidadaagdag ang heap allocation at copy overhead.

Ang `serde_nt` ay nag-aalok ng stream-based na deserialization at serialization batay sa [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax).

Ang deserialization ay sumusuporta sa zero-copy borrowing ng `&str` at `Cow<str>`; ang mga leaf value ay naka-mapping bilang string tungo sa numero, boolean, character at enum.

## Paggamit

Tingnan ang [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs) para sa demonstrasyong code.

Run command: `cargo run -p serde_nt --example conf`

```rust
//! I-deserialize ang NestedText tungo sa struct, pagkatapos i-serialize pabalik sa teksto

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

## Mga interface

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Isang single-pass streaming na nag-deserialize ng NestedText text tungo sa `T`, walang pagbuo ng intermediate tree, maaaring direktang i-borrow ang `&str` o `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Mula sa na-parse na `nt_syntax::Value` value tree, i-deserialize tungo sa `T`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Isang single-pass streaming na nag-serialize tungo sa NestedText text, walang pag-allocate ng intermediate `Value` tree, may newline sa dulo ng output.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

I-serialize ang `T` tungo sa owning `nt_syntax::Value<'static>`.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Ibalik ang `nt_syntax::Value` value tree sa teksto; ang mga formatting rules ay pareho sa `to_string`.

### Error at Result

Ang `Error` ay naglalaman ng `Syntax(nt_syntax::SyntaxError)` at `Msg(String)`, nagbibigay ng `Error::msg` upang gumawa ng semantic error.

Ang `Result<T>` ay type alias ng `Result<T, Error>`.

## Pagmamapa ng uri

- Ang string ay naka-mapping nang buo; ang mga numero, boolean (`true`/`yes` at `false`/`no`, case-insensitive), `char` at mga `FromStr` type ay na-parse bilang string
- `Option<T>`: ang empty value ay kumakatawan sa `None`, ang non-empty value ay kumakatawan sa `Some`
- Ang mga list, tuple, map at struct ay kumakatungkol sa NestedText list at dictionary
- Ang enum ay kumakatungkol sa string o single-key dictionary, sumusuporta sa unit variant at data-carrying variant
- Sumusuporta sa `#[serde(untagged)]` at `#[serde(borrow)]`; ang borrowed deserialization ay zero-copy

## Mga patakaran sa pagsulat pabalik

- Ang indentation ay nakatali sa 2 spaces; ang mga string na may newline o leading/trailing spaces ay isinusulat bilang `>` multi-line block
- Ang mga key na hindi maaaring isulat sa isang linya (may `: `, leading/trailing spaces, newline, o nagsisimula sa syntax delimiter) ay isinusulat bilang `: ` multi-line key
- Ang empty list ay isinusulat bilang `[]`, ang empty dictionary ay isinusulat bilang `{}`, ang empty string ay isinusulat bilang `key:`
- Ang `\r\n` at standalone `\r` ay isang-isang isinusulat bilang `\n`

## Mga error

Walang schema constraint sa NestedText, ang syntax errors ay na-uulat per line.

Ang mga error message ay salitang-salita na katulad ng official implementation, hal. `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Ang type mismatch sa `from_str` at `from_value` ay naka-uugnay sa `Error::Msg`, walang line number.

## Pagganap

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) — aktwal na pagsusukat: 200 na nested na dictionary, `aarch64`, `--profile bench`, oras na ginugol at bilang ng heap allocation sa bawat operasyon.

| Operasyon                      | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Bilang ng paglalaan |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Pagpapatunay ng syntax         | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 vs 13,849         |
| Pag-parse sa puno ng halaga    | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 vs 13,849       |
| Deserialisasyon (pagmamay-ari) | 130 µs                   | 379 µs                                       | 2,438 vs 17,682     |
| Deserialisasyon (paghiram)     | 101 µs                   | 379 µs                                       | 638 vs 17,682       |
| Serialisasyon                  | 40 µs                    | 289 µs                                       | 2 vs 10,415         |

## Mga limitasyon

- Hindi sumusuporta sa byte array, walang binary type sa NestedText
- Ang mga dictionary key ay dapat i-serialize bilang string; kung gamitin ang list o dictionary bilang key, may error

Ang consistency test ay saklaw sa 148 cases ng official test set; ang valid documents pagkatapos i-write-back at i-reparse ay panatay ang value tree.

Ang word-for-word comparison ng error messages at line numbers ay nakikita sa `nt_syntax` tests.
