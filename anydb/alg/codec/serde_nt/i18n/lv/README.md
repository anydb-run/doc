# serde_nt

[NestedText](https://nestedtext.org) paredzēts konfigurācijas failiem un cilvēku rediģētiem tekstiem.

Integrējoties ar [serde](https://serde.rs) ekosistēmu, vispirms izveidot starpkoku un pēc tam pārveidot palielina kaudzes alokācijas un kopēšanas izmaksas.

`serde_nt` pamatojoties uz [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) nodrošina straumes dešerializāciju un serializāciju.

Deserializācija atbalsta bez kopēšanas aizņemšanos no `&str` un `Cow<str>`, lapu vērtības tiek kartētas no virknēm uz skaitļiem, loģiskajām vērtībām, rakstzīmēm un enumerācijām.

## Lietošana

Demo kodu skatīt [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Palaidēšanas komanda:`cargo run -p serde_nt --example conf`

```rust
//! Deserializē NestedText struktūrā un pēc tam serializē atpakaļ tekstā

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

## Saskarne

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Vienā piegājienā straumējot deserializē NestedText tekstu uz `T`, neveido starpkoku, var tieši aizņemties `&str` vai `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserializē uz `T` no jau parsētā `nt_syntax::Value` vērtību koka.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Vienā piegājienā straumējot serializē uz NestedText tekstu, nealoko starpēju `Value` koku, izvades beigās ir jauna rinda.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serializē `T` uz `nt_syntax::Value<'static>`, kam pieder īpašumtiesības.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Ieraksta `nt_syntax::Value` vērtību koku atpakaļ tekstā, formatēšanas noteikumi tādi paši kā `to_string`.

### Error un Result

`Error` ietver `Syntax(nt_syntax::SyntaxError)` un `Msg(String)`, nodrošina `Error::msg` semantisko kļūdu konstruēšanai.

`Result<T>` ir `Result<T, Error>` aizstājējs.

## Tipu attēlojums

- Virknes tiek kartētas tādas, kādas ir; skaitļi, loģiskās vērtības (`true`/`yes` un `false`/`no`, reģistrnejutīgi), `char` un `FromStr` tipi tiek parsēti no virknēm
- `Option<T>`:tukša vērtība atbilst `None`, ne-tukša vērtība atbilst `Some`
- Saraksti, korteži, kartes un struktūras atbilst NestedText sarakstiem un vārdnīcām
- Enumerācijas atbilst virknēm vai vienas atslēgas vārdnīcām, atbalsta vienības variantus un variantus ar datiem
- Atbalsta `#[serde(untagged)]` un `#[serde(borrow)]`; aizņemšanās deserializācija bez kopēšanas

## Atgriešanas (rakstīšanas) kārtulas

- Atkāpe fiksēta 2 atstarpes; virknes, kas satur jaunas rindas vai sākuma/beigu atstarpes, tiek rakstītas kā `>` daudzrindu bloks
- Atslēgas, ko nevar ierakstīt vienā rindā (satur `: `, sākuma/beigu atstarpes, jaunas rindas vai sākas ar sintakses ievadzīmi), tiek pārrakstītas kā `: ` daudzrindu atslēga
- Tukšs saraksts tiek rakstīts kā `[]`, tukša vārdnīca kā `{}`, tukša virkne kā `key:`
- `\r\n` un atsevišķs `\r` tiek vienoti rakstīti kā `\n`

## Kļūdas

NestedText nav shēmas ierobežojumu, sintakses kļūdas tiek ziņotas pa rindām.

Teksts ir burtiski identisks oficiālajai implementācijai, piem., `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

`from_str` un `from_value` tipu nesaderība tiek klasificēta kā `Error::Msg`, bez rindas numura.

## Veiktspēja

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) reālie testi: 200 ieliktas vārdnīcas, `aarch64`, `--profile bench` — katras darbības ilgums un kaudzes allokāciju skaits.

| Darbība                    | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Allokāciju skaits |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Sintāksas pārbaude         | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 vs 13,849       |
| Vērtību koka atšifrēšana   | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 vs 13,849     |
| Deserializācija (owned)    | 130 µs                   | 379 µs                                       | 2,438 vs 17,682   |
| Deserializācija (borrowed) | 101 µs                   | 379 µs                                       | 638 vs 17,682     |
| Seriālizācija              | 40 µs                    | 289 µs                                       | 2 vs 10,415       |

## Ierobežojumi

- Baitu masīvi netiek atbalstīti, NestedText nav bināra tipa
- Vārdnīcas atslēgām jābūt serializētām kā virknēm, ja atslēgai izmanto sarakstu vai vārdnīcu, tiek ziņota kļūda

Atbilstības testi aptver 148 oficiālā testu kopuma gadījumus; derīgi dokumenti pēc ierakstīšanas atpakaļ un atkārtotas parsēšanas saglabā vērtību koku nemainīgu.

Kļūdu teksta un rindu numuru burtisku salīdzināšanu skatīt `nt_syntax` testos.
