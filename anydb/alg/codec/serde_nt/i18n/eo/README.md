# serde_nt

[NestedText](https://nestedtext.org) estas destinita por konfiguraj dosieroj kaj hom-redaktataj tekstoj.

Kiam oni integriĝas kun la [serde](https://serde.rs) ekosistemo, konstrui interan arbon kaj poste konverti pliigas amasajn asignojn kaj kopi-kostojn.

`serde_nt` bazas sur [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) por provizi fluigan deserialigon kaj serialigon.

Malserialigado subtenas nul-kopian pruntadon de `&str` kaj `Cow<str>`; foliaj valoroj estas mapataj kiel ĉenoj al nombroj, buleaj valoroj, signoj kaj enumoj.

## Uzo

La demonstra kodo troviĝas en [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Rulu komandon: `cargo run -p serde_nt --example conf`

```rust
//! Malserialigi NestedText en strukturon, poste serialigi reen al teksto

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

## Interfaco

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Unupase flueme malserialigas NestedText-tekston al `T`, ne konstruante interan arbon; povas rekte prunti `&str` aŭ `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Malserialigas al `T` el la jam analizita valora arbo `nt_syntax::Value`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Unupase flueme serialigas al NestedText-teksto, ne asignas interan `Value`-arbon; la eligo finiĝas per linifino.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serialigas `T` al posedanta `nt_syntax::Value<'static>`.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Skribas la valoran arbon `nt_syntax::Value` reen al teksto; aranĝaj reguloj samas kiel ĉe `to_string`.

### Error kaj Result

`Error` enhavas `Syntax(nt_syntax::SyntaxError)` kaj `Msg(String)`, kaj provizas `Error::msg` por konstrui semantikajn erarojn.

`Result<T>` estas aliaso de `Result<T, Error>`.

## Mapado de tipoj

- Ĉenoj mapiĝas senŝanĝe; nombroj, buleaj valoroj (`true`/`yes` kaj `false`/`no`, ne distingante usklecon), `char` kaj `FromStr`-tipoj analiziĝas kiel ĉenoj
- `Option<T>`: malplena valoro respondas al `None`, ne-malplena valoro respondas al `Some`
- Listoj, opoj, mapoj kaj strukturoj respondas al NestedText-listoj kaj vortaroj
- Enumoj respondas al ĉenoj aŭ unu-ŝlosilaj vortaroj, subtenas senargumentajn variantojn kaj datumhavajn variantojn
- Subtenas `#[serde(untagged)]` kaj `#[serde(borrow)]`; prunta malserialigado estas nul-kopia

## Reguloj pri retroskribo

- Deŝovo fiksita je 2 spacoj; ĉenoj kun linifinoj aŭ komencaj/finaj blankoj skribiĝas kiel `>`-plurlinia bloko
- Ŝlosiloj, kiuj ne povas esti skribitaj unulinie (kiuj enhavas `: `, komencajn/finajn blankojn, linifinojn, aŭ komenciĝas per sintaksa enkondukilo), reskribiĝas kiel `: `-plurlinia ŝlosilo
- Malplena listo skribiĝas kiel `[]`, malplena vortaro kiel `{}`, malplena ĉeno kiel `key:`
- `\r\n` kaj nuda `\r` unuece skribiĝas kiel `\n`

## Eraroj

NestedText ne havas skemajn limigojn; sintaksaj eraroj raportiĝas laŭlinie.

La erartekstoj kongruas laŭvorte kun la oficiala efektivigo, ekz. `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Tipaj malkongruoj de `from_str` kaj `from_value` klasifikiĝas kiel `Error::Msg`, sen lininombro.

## Efikeco

Praktika mezuro per [`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): 200 enplektitaj vortaroj, `aarch64`, `--profile bench`, daŭro de ĉiu operacio kaj nombro de stakaj alokoj.

| Ago                     | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Nombro da alokoj     |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Sintaksa valido         | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 kontraŭ 13,849     |
| Prizento al valara arbo | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 kontraŭ 13,849   |
| Seriadismo (memorita)   | 130 µs                   | 379 µs                                       | 2,438 kontraŭ 17,682 |
| Seriadismo (pruntita)   | 101 µs                   | 379 µs                                       | 638 kontraŭ 17,682   |
| Serialigo               | 40 µs                    | 289 µs                                       | 2 kontraŭ 10,415     |

## Limigoj

- Ne subtenas bitokajn tabelojn; NestedText ne havas binarajn tipojn
- Vortaraj ŝlosiloj devas esti serialigitaj kiel ĉenoj; uzi liston aŭ vortaron kiel ŝlosilon kaŭzas eraron

Konformecaj testoj kovras 148 kazojn de la oficiala testaro; post reskribo de validaj dokumentoj kaj reanalizo la valora arbo restas senŝanĝa.

Laŭvorta komparo de erartekstoj kaj lininombroj troviĝas en la testoj de `nt_syntax`.
