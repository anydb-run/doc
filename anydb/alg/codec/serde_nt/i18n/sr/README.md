# serde_nt

[NestedText](https://nestedtext.org) je za konfiguracione datoteke i tekst za ručno uređivanje.

Kada se povezuje sa ekosistemom [serde](https://serde.rs), prvo konstruisanje intermedijarnog stabla pa konverzija povećava troškove alokacije na heap-u i kopiranja.

`serde_nt` zasniva se na [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) i omogućava strimsku deserializaciju i serializaciju.

Deserijalizacija podržava pozajmljivanje bez kopiranja `&str` i `Cow<str>`, a vrednosti listova se mapiraju iz stringa u brojeve, bulove vrednosti, karaktere i enumeracije.

## Коришећење

Primer koda pogledajte u [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Komanda za pokretanje: `cargo run -p serde_nt --example conf`

```rust
//! Deserijalizuje NestedText u strukturu, zatim je serijalizuje nazad u tekst.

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

## Интерфејс

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

U jednom prolazu streaming deserijalizuje NestedText tekst u `T`, ne gradi intermedijarno stablo i može direktno pozajmiti `&str` ili `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserijalizuje u `T` iz već parsiranog stabla vrednosti `nt_syntax::Value`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

U jednom prolazu streaming serijalizuje u NestedText tekst, ne alocira intermedijarno stablo `Value`, a izlaz se završava novim redom.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serijalizuje `T` u `nt_syntax::Value<'static>` sa vlasništvom.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Upisuje stablo vrednosti `nt_syntax::Value` nazad u tekst, po pravilima formatiranja istim kao kod `to_string`.

### Error и Result

`Error` sadrži `Syntax(nt_syntax::SyntaxError)` i `Msg(String)` i pruža `Error::msg` za konstruisanje semantičkih grešaka.

`Result<T>` je alias za `Result<T, Error>`.

## Мапирање типова

- Stringovi se mapiraju kao što jesu; brojevi, bulove vrednosti (`true`/`yes` i `false`/`no`, neosetljivo na veličinu slova), `char` i tipovi `FromStr` parsiraju se iz stringa
- `Option<T>`: prazna vrednost odgovara `None`, neprazna vrednost odgovara `Some`
- Liste, tuple, mape i strukture odgovaraju NestedText listama i rečnicima
- Enumeracije odgovaraju stringu ili rečniku sa jednim ključem; podržavaju unit varijante i varijante sa podacima
- Podržava `#[serde(untagged)]` i `#[serde(borrow)]`; deserijalizacija pozajmljivanjem je bez kopiranja

## Правила уписивања

- Uvlačenje je fiksno 2 razmaka; stringovi koji sadrže novi red ili vodeći/završni razmak pišu se kao višeredni blok `>`
- Ključevi koji se ne mogu napisati u jednom redu (sadrže `: `, vodeći/završni razmak, novi red ili počinju sintaksnim uvodnikom) prepisuju se kao višeredni ključ `: `
- Prazna lista se piše `[]`, prazan rečnik `{}`, prazan string se piše `key:`
- `\r\n` i samostalno `\r` ujednačeno se pišu kao `\n`

## Грешке

NestedText nema ograničenja šeme; sintaksne greške se prijavljuju po redu.

Poruke se od reči do reči poklapaju sa zvaničnom implementacijom, npr. `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Nepodudaranje tipova u `from_str` i `from_value` svrstava se u `Error::Msg`, bez broja reda.

## Перформансе

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) merenje: 200 ugnjezdanih rečnika, `aarch64`, `--profile bench`, vreme po operaciji i broj alociranja na stubu.

| Операција                     | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Број алокација  |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Валидација синтаксе           | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 vs 13.849     |
| Парсирање у стабло вредности  | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 vs 13.849   |
| Десеријализација (власни)     | 130 µs                   | 379 µs                                       | 2.438 vs 17.682 |
| Десеријализација (позајмљени) | 101 µs                   | 379 µs                                       | 638 vs 17.682   |
| Серијализација                | 40 µs                    | 289 µs                                       | 2 vs 10.415     |

## Ограничења

- Nizovi bajtova nisu podržani, NestedText nema binarni tip
- Ključevi rečnika moraju biti serijalizovani kao stringovi, a korišćenje liste ili rečnika kao ključa izaziva grešku

Testovi usklađenosti pokrivaju 148 slučajeva iz zvaničnog skupa testova; nakon upisivanja validnog dokumenta i ponovnog parsiranja stablo vrednosti ostaje nepromenjeno.

Upoređivanje poruka grešaka i brojeva redova od reči do reči nalazi se u testovima `nt_syntax`.
