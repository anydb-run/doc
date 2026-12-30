# serde_nt

[NestedText](https://nestedtext.org) namijenjen je konfiguracijskim datotekama i tekstu za ručno uređivanje.

Pri povezivanju sa [serde](https://serde.rs) ekosustavom, najprije izgraditi posredničko stablo pa ga pretvoriti povećava troškove alokacije na hrpi i kopiranja.

`serde_nt` temelji se na [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) i pruža strujnu deserializaciju i serializaciju.

Deserijalizacija podržava posuđivanje bez kopiranja `&str` i `Cow<str>`; vrijednosti listova preslikavaju se iz stringova u brojeve, logičke vrijednosti, znakove i enumove.

## Korištenje

Primjer koda vidite u [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Naredba za pokretanje: `cargo run -p serde_nt --example conf`

```rust
//! Deserijaliziraj NestedText u strukturu, zatim serijaliziraj natrag u tekst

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

## Sučelje

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Streaming deserijalizacija u jednom prolazu pretvara NestedText tekst u `T`, bez izgradnje posredničkog stabla; može izravno posuđivati `&str` ili `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserijalizira u `T` iz već parsiranog stabla vrijednosti `nt_syntax::Value`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Serijalizira u NestedText tekst u jednom prolazu i streaming načinom, bez alokacije posredničkog `Value` stabla; izlaz završava novim redom.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serijalizira `T` u vlasnički `nt_syntax::Value<'static>`.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Zapisuje stablo vrijednosti `nt_syntax::Value` natrag u tekst, s pravilima oblikovanja istima kao kod `to_string`.

### Error i Result

`Error` sadrži `Syntax(nt_syntax::SyntaxError)` i `Msg(String)`; nudi `Error::msg` za konstruiranje semantičkih pogrešaka.

`Result<T>` je alias za `Result<T, Error>`.

## Mapiranje tipova

- Stringovi se preslikavaju nepromijenjeni; brojevi, logičke vrijednosti (`true`/`yes` i `false`/`no`, neovisno o velikim i malim slovima), `char` i tipovi `FromStr` parsiraju se iz stringova
- `Option<T>`: prazna vrijednost odgovara `None`, neprazna vrijednost odgovara `Some`
- Liste, tupleovi, mapiranja i strukture odgovaraju NestedText listama i rječnicima
- Enumovi odgovaraju stringu ili rječniku s jednim ključem; podržavaju unit varijante i varijante s podacima
- Podržava `#[serde(untagged)]` i `#[serde(borrow)]`; deserijalizacija posuđivanjem je bez kopiranja

## Pravila zapisivanja natrag

- Uvlačenje je fiksno 2 razmaka; stringovi koji sadrže nove redove ili početne/završne razmake zapisuju se kao višeredni blok s `>`
- Ključevi koji se ne mogu zapisati u jednom redu (sadrže `: `, početne/završne razmake, nove redove ili počinju sintaksnim uvodnikom) prepisuju se kao višeredni ključ s `: `
- Prazna lista zapisuje se kao `[]`, prazan rječnik kao `{}`, a prazan string kao `key:`
- `\r\n` i samostalni `\r` dosljedno se zapisuju kao `\n`

## Pogreške

NestedText nema shematskih ograničenja; sintaktičke pogreške prijavljuju se po retku.

Poruke su doslovno identične službenoj implementaciji, npr. `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Nepodudarnost tipova u `from_str` i `from_value` klasificira se kao `Error::Msg`, bez broja retka.

## Performanse

Mjerenje s [`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): 200 ugrouženih rječnika, `aarch64`, `--profile bench`, vrijeme po operaciji i broj dodjela na hrpi.

| Operacija                       | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Broj alocacija  |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Validacija sintakse             | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 vs 13.849     |
| Parsiranje u stablo vrijednosti | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 vs 13.849   |
| Dezinjerijalizacija (vlastita)  | 130 µs                   | 379 µs                                       | 2.438 vs 17.682 |
| Dezinjerijalizacija (posuđena)  | 101 µs                   | 379 µs                                       | 638 vs 17.682   |
| Serijalizacija                  | 40 µs                    | 289 µs                                       | 2 vs 10.415     |

## Ograničenja

- Ne podržava nizove bajtova; NestedText nema binarni tip
- Ključevi rječnika moraju se serijalizirati u stringove; korištenje liste ili rječnika kao ključa uzrokuje pogrešku

Testovi usklađenosti pokrivaju 148 slučajeva iz službenog skupa testova; valjani dokumenti nakon ponovnog zapisa i ponovnog parsiranja zadržavaju nepromijenjeno stablo vrijednosti.

Doslovna usporedba poruka o pogreškama i brojeva redaka nalazi se u testovima `nt_syntax`.
