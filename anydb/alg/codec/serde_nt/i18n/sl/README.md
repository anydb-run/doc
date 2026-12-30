# serde_nt

[NestedText](https://nestedtext.org) je namenjen konfiguracijskim datotekam in besedilom za ročno urejanje.

Pri integraciji z ekosistemom [serde](https://serde.rs) gradnja vmesnega drevesa in nato pretvorba povečata stroške dodeljevanja na kopici in kopiranja.

`serde_nt` na podlagi [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) zagotavlja pretakanjsko deserializacijo in serializacijo.

Deserializacija podpira brezkopijsko izposojo `&str` in `Cow<str>`; listne vrednosti se preslikajo iz nizov v števila, logične vrednosti, znake in našteve.

## Uporaba

Vzorčno kodo najdete v [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Ukaz za zagon: `cargo run -p serde_nt --example conf`

```rust
//! Deserializiraj NestedText v strukturo in nato serializiraj nazaj v besedilo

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

## Vmesnik

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

V enem prehodu pretočno deserializira besedilo NestedText v `T`, ne zgradi vmesnega drevesa in lahko neposredno izposodi `&str` ali `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserializira v `T` iz že razčlenjenega drevesa vrednosti `nt_syntax::Value`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

V enem prehodu pretočno serializira v besedilo NestedText, ne dodeli vmesnega drevesa `Value`, izhod pa se konča z novo vrstico.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serializira `T` v lastniško `nt_syntax::Value<'static>`.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Zapiše drevo vrednosti `nt_syntax::Value` nazaj v besedilo; pravila oblikovanja so enaka kot pri `to_string`.

### Error in Result

`Error` vsebuje `Syntax(nt_syntax::SyntaxError)` in `Msg(String)`; `Error::msg` omogoča ustvarjanje pomenske napake.

`Result<T>` je alias za `Result<T, Error>`.

## Preslikava tipov

- Nizi se preslikajo nespremenjeni; števila, logične vrednosti (`true`/`yes` in `false`/`no`, ne glede na velikost črk), `char` in tipi `FromStr` se razčlenijo iz nizov
- `Option<T>`: prazna vrednost ustreza `None`, neprazna pa `Some`
- Seznami, terke, preslikave in strukture ustrezajo seznamom in slovarjem NestedText
- Naštevi ustrezajo nizu ali slovarju z enim ključem; podprte so enotne variante in variante s podatki
- Podpira `#[serde(untagged)]` in `#[serde(borrow)]`; izposojena deserializacija je brezkopijska

## Pravila zapisovanja nazaj

- Odmik je fiksno 2 presledka; nizi z novo vrstico ali vodilnimi/končnimi presledki se zapišejo kot večvrstični blok `>`.
- Ključi, ki jih ni mogoče zapisati v eni vrstici (vsebujejo `: `, vodilne/končne presledke, novo vrstico ali se začnejo s sintaktičnim uvodnim znakom), se prepišejo v večvrstični ključ `: `.
- Prazen seznam se zapiše kot `[]`, prazen slovar kot `{}`, prazen niz kot `key:`.
- `\r\n` in samostojni `\r` se poenoteno zapišeta kot `\n`.

## Napake

NestedText nima omejitev sheme; sintaktične napake se poročajo po vrsticah.

Besedila so dobesedno enaka uradni implementaciji, npr. `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Neskladja tipov pri `from_str` in `from_value` se uvrstijo v `Error::Msg`, brez številke vrstice.

## Zmogljivost

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) merjeno v praksi: 200 gnezdenih slovarjev, `aarch64`, `--profile bench`, čas izvedbe na operacijo in število alokacij na kupu.

| Operacija                      | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Število alokacij |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Preverjanje sintakse           | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 vs 13.849      |
| Razčlanjanje v drevo vrednosti | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 vs 13.849    |
| Deserializacija (lastnik)      | 130 µs                   | 379 µs                                       | 2.438 vs 17.682  |
| Deserializacija (posojeno)     | 101 µs                   | 379 µs                                       | 638 vs 17.682    |
| Serializacija                  | 40 µs                    | 289 µs                                       | 2 vs 10.415      |

## Omejitve

- Bajtna polja niso podprta; NestedText nima binarnega tipa
- Ključi slovarjev morajo biti serializirani kot nizi; uporaba seznama ali slovarja kot ključa povzroči napako

Testi skladnosti pokrivajo 148 primerov uradnega nabora testov; veljavni dokumenti po zapisu nazaj in ponovnem razčlenjevanju ohranijo drevo vrednosti nespremenjeno.

Dobesedna primerjava sporočil o napakah in številk vrstic je v testih `nt_syntax`.
