# serde_nt

[NestedText](https://nestedtext.org) on mõeldud konfiguratsioonifailidele ja käsitsi redigeeritavale tekstile.

Kui integreerida [serde](https://serde.rs) ökosüsteemiga, suurendab vahepuu ehitamine enne teisendamist hunnieralduste ja kopeerimise kulu.

`serde_nt` pakub [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) põhjal voogedastatavat deserialiseerimist ja serialiseerimist.

Deserialiseerimine toetab nullkopeerivat `&str` ja `Cow<str>` laenamist; lehtväärtused kaardistatakse stringidest numbriteks, tõeväärtusteks, tähemärkideks ja enumiteks.

## Kasutamine

Näitekoodi leiate failist [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Käivituskäsk: `cargo run -p serde_nt --example conf`

```rust
//! NestedTexti deserialiseerimine struktuuri ja seejärel tagasi tekstiks serialiseerimine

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

## Liides

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Deserialiseerib NestedTexti teksti ühe läbimisega voogavalt `T`-ks, ilma vahepuud ehitamata; saab otse laenata `&str` või `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserialiseerib juba parsitud `nt_syntax::Value` väärtuspuust `T`-ks.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Serialiseerib ühe läbimisega voogavalt NestedTexti tekstiks, eraldamata vahepealset `Value` puud; väljundi lõpus on reavahetus.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serialiseerib `T` omandatud `nt_syntax::Value<'static>`-ks.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Kirjutab `nt_syntax::Value` väärtuspuu tekstiks tagasi; vormindusreeglid ühtivad `to_string`-ga.

### Error ja Result

`Error` sisaldab `Syntax(nt_syntax::SyntaxError)` ja `Msg(String)`; semantiliste vigade loomiseks on `Error::msg`.

`Result<T>` on `Result<T, Error>` aliass.

## Tüübivastendus

- Stringid kaardistatakse muutmata kujul; numbrid, tõeväärtused (`true`/`yes` ja `false`/`no`, suur- ja väiketähti eristamata), `char` ning `FromStr` tüübid parsitakse stringidest
- `Option<T>`: tühi väärtus vastab `None`-le, mittetühi väärtus `Some`-le
- Loendid, tuplid, mapid ja struktuurid vastavad NestedTexti loenditele ja sõnastikele
- Enumid vastavad stringidele või ühe võtmega sõnastikele; toetatakse ühikvariante ja andmetega variante
- Toetatakse `#[serde(untagged)]` ja `#[serde(borrow)]`; laenav deserialiseerimine on nullkopeeriv

## Tagasikirjutamise reeglid

- Taandus on fikseeritud 2 tühikuga; reavahetust või alguses/lõpus tühikuid sisaldavad stringid kirjutatakse `>` mitmerealisse plokki
- Võtmed, mida ei saa ühele reale kirjutada (sisaldavad `: `, alguses/lõpus tühikuid, reavahetust või algavad süntaksi sissejuhatava märgiga), kirjutatakse ümber `: ` mitmerealise võtmena
- Tühi loend kirjutatakse `[]`, tühi sõnastik `{}`, tühi string `key:`
- `\r\n` ja üksik `\r` kirjutatakse ühtselt `\n`-na

## Vead

NestedTextil puuduvad skeemipiirangud; süntaksivead raporteeritakse rea kaupa.

Teated on ametliku teostusega sõna-sõnalt identsed, näiteks `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

`from_str` ja `from_value` tüübide mittevastavus liigitatakse `Error::Msg`-ks, ilma reanumbrita.

## Jõudlus

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) praktiline mõõdetus: 200 pesastatud sõnastikku, `aarch64`, `--profile bench` – iga operatsiooni kestus ja mälukope eraldiste arv.

| Toiming                       | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Allokeerimiste arv |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Süntaksi valideerimine        | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849        |
| Väärtuspuuks parsimine        | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849      |
| Deserialiseerimine（omandus） | 130 µs                   | 379 µs                                       | 2,438 vs 17,682    |
| Deserialiseerimine（laen）    | 101 µs                   | 379 µs                                       | 638 vs 17,682      |
| Serialiseerimine              | 40 µs                    | 289 µs                                       | 2 vs 10,415        |

## Piirangud

- Baitimassiive ei toetata; NestedTextil puudub binaartüüp
- Sõnastiku võtmed tuleb serialiseerida stringidena; loendi või sõnastiku kasutamine võtmena annab vea

Vastavustestid katavad ametliku testikomplekti 148 juhtumit; kehtivate dokumentide tagasikirjutamisel ja uuesti parsimisel jääb väärtuspuu muutumatuks.

Vigade teadete ja reanumbrite sõna-sõnaline võrdlus on `nt_syntax` testides.
