# serde_nt

[NestedText](https://nestedtext.org) është i destinuar për skeda konfigurimi dhe tekste të redaktuara nga njeriu.

Kur integrohet me ekosistemin [serde](https://serde.rs), ndërtimi i parë i një pemë mesatare dhe pastaj shndërrimi rrit shpenzimin e ndarjes dhe kopjimit të heap-it.

`serde_nt` bazohet në [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) dhe ofron deserializim dhe serializim rrjedhës。

Deserializimi mbështet huazimin pa kopjim `&str` dhe `Cow<str>`; vlerat e gjetheve interpretohen si varësi dhe mbesin si numër, bolean, karakter dhe enumerim.

## Përdorimi

Kodi demonstrues gjendet në [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs)。

Komanda e ekzekutimit: `cargo run -p serde_nt --example conf`

```rust
//! Deserializon NestedText në strukturë, pastaj e serializon përsëri në tekst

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

## Ndërfaqja

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Me një kalim të vetëm me rrjedhë, deserializon tekstin NestedText në `T`, pa ndërtuar pemë mesatare, me mundësi huazimi direkt `&str` ose `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserializon nga pemja e vlerave `nt_syntax::Value` e tashmë e analizuar në `T`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Serializimi me një kalim të vetëm me rrjedhë në tekst NestedText, pa ndarje pemëje mesatare `Value`, me rresht të ri në fund të daljes.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serializon `T` në `nt_syntax::Value<'static>` me të drejtë të plotë.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Shkruan përsëri pemën e vlerave `nt_syntax::Value` në tekst, me rregulla formatimi të njëjta me `to_string`.

### Error dhe Result

`Error` përmban `Syntax(nt_syntax::SyntaxError)` dhe `Msg(String)`, ofron `Error::msg` për ndërtimin e gabimeve semantike.

`Result<T>` është alias i `Result<T, Error>`.

## Mapimi i tipave

- Varësit mbesin siç janë; numrat, boleanet (`true`/`yes` dhe `false`/`no`, pa dallim shkronjash), `char` dhe tipet `FromStr` interpretohen si varësi
- `Option<T>`: vlera bosh përket `None`, vlera jo-bosh përket `Some`
- Listat, tupletat, hartat dhe strukturat mbesin si lista dhe fjalorët NestedText
- Enumerimet mbesin si varësi ose fjalorë me një çelës, mbështesin variante njësi dhe variante me të dhëna
- Mbështet `#[serde(untagged)]` dhe `#[serde(borrow)]`; deserializimi me huazim është pa kopjim

## Rregullat e shkrimit prapa

- Hyrja është fikse 2 hapësira; varësit me rresht të ri ose hapësira në fillim/fund shkruhen si bllok shumërreshtash `>`
- Çelësit që nuk shkruhen në një rresht (përmbajnë `: `, hapësira në fillim/fund, rresht të ri, ose fillojnë me shenje syntaktike) rishkruhen si çelës shumërreshtash `: `
- Lista bosh shkruhet `[]`, fjalori bosh shkruhet `{}`, varësia bosh shkruhet `key:`
- `\r\n` dhe `\r` i rrjedhshëm shkruhen uniformisht si `\n`

## Gabimet

NestedText nuk ka kufizime shablloni; gabimet sintaktike raportohen sipas rreshtit.

Tekstet e mesazheve përputhen fjalë për fjalë me implementimin zyrtar, p.sh. `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`。

Mos përputhja e tipeve në `from_str` dhe `from_value` klasifikohet si `Error::Msg`, pa numër rreshti.

## Performanca

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) testuar në praktikë: 200 fjalorë të ngjizur, `aarch64`, `--profile bench`, kohëzgjatja për çdo operacion dhe numri i alokimeve në grumbull。

| Veprimi                    | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Numri i alokimave |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Vlerësimi i sintaksës      | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 vs 13,849       |
| Thjeshtimi në pemë vlerash | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 vs 13,849     |
| Dezerializimi (i zotuar)   | 130 µs                   | 379 µs                                       | 2,438 vs 17,682   |
| Dezerializimi (i huazuar)  | 101 µs                   | 379 µs                                       | 638 vs 17,682     |
| Serializimi                | 40 µs                    | 289 µs                                       | 2 vs 10,415       |

## Kufizimet

- Nuk mbështeten varësi bajtesh; NestedText nuk ka tip binar
- Çelësit e fjalorit duhet të serializohen si varësi; përdorimi i listave ose fjalorëve si çelës dhënjë gabim

Testet e konsistencës mbulojnë 148 raste nga grupi zyrtar i testimeve; dokumentet e vlefshme, pas shkrimit përsëri dhe ripërthitjes, ruajnë pemën e vlerave të papërritur.

Krahasimi fjorsi fjore i tekstëve të gabimeve dhe numrave të rreshteve shihet në testet e `nt_syntax`.
