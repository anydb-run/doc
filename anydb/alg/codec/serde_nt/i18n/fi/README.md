# serde_nt

[NestedText](https://nestedtext.org) on tarkoitettu asetustiedostoille ja ihmisen muokattaville teksteille.

Kun integroidaan [serde](https://serde.rs)-ekosysteemiin, välipuun rakentaminen ennen muunnosta lisää kekomuistin varausten ja kopiointien kustannuksia.

`serde_nt` tarjoaa suoratoimisen deserialisoinnin ja serialisoinnin [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) -kirjaston pohjalta.

Deserialisointi tukee nollakopioista lainaamista `&str`- ja `Cow<str>`-tyypeille; lehtiarvot kartoitetaan merkkijonoista lukuihin, totuusarvoihin, merkkeihin ja enumeraatioihin.

## Käyttö

Esimerkkikoodi löytyy osoitteesta [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Suorita komento: `cargo run -p serde_nt --example conf`

```rust
//! Deserialisoi NestedTextin structiksi ja serialisoi takaisin tekstiksi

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

## Rajapinta

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Deserialisoi NestedText-tekstin yhdellä virtaavalla läpikäynnillä tyypiksi `T` rakentamatta välipuuta; voi lainata suoraan `&str`- tai `Cow<'_, str>`-tyyppiä.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserialisoi tyypiksi `T` jo jäsennetystä `nt_syntax::Value`-arvopuusta.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Serialisoi NestedText-tekstiksi yhdellä virtaavalla läpikäynnillä varaamatta välipuuta `Value`; tulosteen lopussa on rivinvaihto.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serialisoi `T` omistavaksi `nt_syntax::Value<'static>`-arvoksi.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Kirjoittaa `nt_syntax::Value`-arvopuun takaisin tekstiksi; asettelusäännöt ovat samat kuin funktiolla `to_string`.

### Error ja Result

`Error` sisältää `Syntax(nt_syntax::SyntaxError)` ja `Msg(String)`; `Error::msg` luo semanttisen virheen.

`Result<T>` on `Result<T, Error>`-aliaskyyppi.

## Tyyppimäppäys

- Merkkijonot kartoitetaan sellaisenaan; luvut, totuusarvot (`true`/`yes` ja `false`/`no`, kirjainkoosta riippumatta), `char` ja `FromStr`-tyypit jäsennetään merkkijonoista
- `Option<T>`: tyhjä arvo vastaa `None`; ei-tyhjä arvo vastaa `Some`
- Listat, tuplet, mapit ja structit vastaavat NestedTextin listoja ja sanakirjoja
- Enumeraatiot vastaavat merkkijonoa tai yhden avaimen sanakirjaa; tukee yksikkövariantteja ja tietoa sisältäviä variantteja
- Tukee `#[serde(untagged)]` ja `#[serde(borrow)]`; lainaava deserialisointi on nollakopioista

## Takaisinkirjoitussäännöt

- Sisennys on kiinteästi 2 välilyöntiä; merkkijonot, joissa on rivinvaihtoja tai alussa tai lopussa olevia välilyöntejä, kirjoitetaan `>`-monirivisenä lohkona
- Avaimet, joita ei voi kirjoittaa yhdelle riville (sisältävät `: `, alussa tai lopussa olevia välilyöntejä tai rivinvaihtoja, tai alkavat syntaksin johdinmerkillä), kirjoitetaan `: `-monirivisenä avaimena
- Tyhjä lista kirjoitetaan `[]`, tyhjä sanakirja `{}` ja tyhjä merkkijono `key:`
- `\r\n` ja paljas `\r` kirjoitetaan yhdenmukaisesti muodossa `\n`

## Virheet

NestedTextissä ei ole skeemarajoitteita; syntaksivirheet raportoidaan riveittäin.

Virheviestit ovat sanatarkasti samat kuin virallisessa toteutuksessa, esim. `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

`from_str`- ja `from_value`-funktioiden tyyppien yhteensopimattomuus palautetaan muodossa `Error::Msg` ilman rivinumeroa.

## Suorituskyky

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) -suorituskykytesti: 200 sisäkkäistä sanakirjaa, `aarch64`, `--profile bench` – operaatioiden kesto ja pinon allokointien määrä.

| Toiminto                     | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Allokaatiot     |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Syntaxin validointi          | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849     |
| Jäsennys arvopuuksi          | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849   |
| Deserialisointi (omisteleva) | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| Deserialisointi (lainaava)   | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| Serialisointi                | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## Rajoitukset

- Tavutaulukoita ei tueta; NestedTextissä ei ole binäärityyppiä
- Sanakirjan avaimet on serialisoitava merkkijonoiksi; listan tai sanakirjan käyttö avaimena aiheuttaa virheen

Yhdenmukaisuustestit kattavat virallisen testisarjan 148 tapausta; kelvollisten dokumenttien arvopuu pysyy muuttumattomana, kun ne kirjoitetaan takaisin ja jäsennetään uudelleen.

Virheviestien ja rivinumeroiden sanatarkka vertailu on `nt_syntax`-testeissä.
