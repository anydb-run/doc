# serde_nt

[NestedText](https://nestedtext.org) skirta konfigūracijos failams ir rankiniu būdu redaguojamam tekstui.

Integruojantis su [serde](https://serde.rs) ekosistema, pirmiausia sukuriant tarpinį medį ir tada konvertuojant padidėja krūvos paskirstymo ir kopijavimo sąnaudos.

`serde_nt` remiantis [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) teikia srautinę deserializaciją ir serializaciją.

Deserializavimas palaiko nulinės kopijos skolinimąsi `&str` ir `Cow<str>`, o lapų reikšmės pagal eilutę atvaizduojamos į skaičius, loginius dydžius, simbolius ir išvardijimus.

## Naudojimas

Demonstracinis kodas: [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Vykdymo komanda: `cargo run -p serde_nt --example conf`

```rust
//! Deserializuoti NestedText į struktūrą, tada serializuoti atgal į tekstą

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

## Sąsaja

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Vienu praėjimu srautu deserializuoja NestedText tekstą į `T`, nesukurdamas tarpinio medžio; galima tiesiogiai skolintis `&str` arba `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserializuoja į `T` iš jau išanalizuoto `nt_syntax::Value` reikšmių medžio.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Vienu praėjimu srautu serializuoja į NestedText tekstą, nepaskirstydamas tarpinio `Value` medžio; išvesties pabaigoje yra naujos eilutės simbolis.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serializuoja `T` į nuosavybę turintį `nt_syntax::Value<'static>`.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Rašo `nt_syntax::Value` reikšmių medį atgal į tekstą; formatavimo taisyklės atitinka `to_string`.

### Error ir Result

`Error` apima `Syntax(nt_syntax::SyntaxError)` ir `Msg(String)`, teikia `Error::msg` semantinėms klaidoms konstruoti.

`Result<T>` yra `Result<T, Error>` aliasas.

## Tipų susiejimas

- Eilutės atvaizduojamos tokios, kokios yra; skaičiai, loginiai dydžiai (`true`/`yes` ir `false`/`no`, neatsižvelgiant į didžiąsias ir mažąsias raides), `char` ir `FromStr` tipai analizuojami kaip eilutės
- `Option<T>`: tuščia reikšmė atitinka `None`, netuščia reikšmė atitinka `Some`
- Sąrašai, kortežai, žemėlapiai ir struktūros atitinka NestedText sąrašus ir žodynus
- Išvardijimai atitinka eilutę arba vieno rakto žodyną, palaiko vienetinius variantus ir variantus su duomenimis
- Palaikomi `#[serde(untagged)]` ir `#[serde(borrow)]`; skolinamasis deserializavimas vyksta be kopijavimo

## Rašymo atgal taisyklės

- Įtrauka fiksuota 2 tarpai; eilutės, turinčios naujos eilutės simbolį arba pradžios/pabaigos tarpus, rašomos kaip `>` daugiaeilis blokas
- Raktai, kurių negalima užrašyti vienoje eilutėje (kuriuose yra `: `, pradžios/pabaigos tarpai, naujos eilutės simbolis arba kurie prasideda sintaksės vedliu), perrašomi kaip `: ` daugiaeilis raktas
- Tuščias sąrašas rašomas `[]`, tuščias žodynas rašomas `{}`, tuščia eilutė rašoma `key:`
- `\r\n` ir plikas `\r` vienodai rašomi kaip `\n`

## Klaidos

NestedText neturi schemos apribojimų; sintaksės klaidos pranešamos pagal eilutes.

Pranešimų tekstai pažodžiui atitinka oficialų įgyvendinimą, pvz., `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

`from_str` ir `from_value` tipų neatitikimai priskiriami `Error::Msg` be eilutės numerio.

## Našumas

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) faktiniai matavimai: 200 įdėtų žodynų, `aarch64`, `--profile bench` – kiekvienos operacijos trukmė ir krūvos skirstinių skaičius.

| Veiksma                     | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Priskyrimų skaičius |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Sintaksės validavimas       | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 vs 13,849         |
| Parskaitymas į vertės medį  | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 vs 13,849       |
| Deserializavimas (savas)    | 130 µs                   | 379 µs                                       | 2,438 vs 17,682     |
| Deserializavimas (nuomotas) | 101 µs                   | 379 µs                                       | 638 vs 17,682       |
| Serializavimas              | 40 µs                    | 289 µs                                       | 2 vs 10,415         |

## Apribojimai

- Nepalaikomi baitų masyvai; NestedText neturi dvejetainio tipo
- Žodyno raktai turi būti serializuojami kaip eilutės; naudojant sąrašą arba žodyną kaip raktą bus sukeliama klaida

Suderinamumo testai apima 148 oficialaus testų rinkinio atvejus; teisėti dokumentai po atgalinio rašymo ir pakartotinės analizės išlaiko nepakitusį reikšmių medį.

Pažodinis klaidų pranešimų ir eilučių numerių palyginimas pateiktas `nt_syntax` testuose.
