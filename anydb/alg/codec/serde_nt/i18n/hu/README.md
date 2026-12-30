# serde_nt

[NestedText](https://nestedtext.org) konfigurációs fájlokhoz és kézzel szerkeszthető szövegekhez.

A [serde](https://serde.rs) ökoszisztémával való integrációnál a köztes fa előzetes felépítése, majd átalakítása növeli a heap-allokáció és a másolás költségét.

A `serde_nt` a [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) alapján streaming deszerializálást és szerializálást biztosít.

A deszerializálás zero-copy kölcsönzést támogat `&str` és `Cow<str>` típusokkal; a levélértékeket szövegként képezi le számokra, logikai értékekre, karakterekre és enumokra.

## Használat

A demókód: [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Futtatási parancs: `cargo run -p serde_nt --example conf`

```rust
//! NestedText deszerializálása struktúrává, majd visszaszerializálása szöveggé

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

## Interface

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Egy menetben, streamelve deszerializálja a NestedText szöveget `T` típusra, köztes fa felépítése nélkül; közvetlenül kölcsönözhető `&str` vagy `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

A már elemzett `nt_syntax::Value` értékfából `T` típusra deszerializál.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Egy menetben, streamelve szerializál NestedText szöveggé, nem allokál köztes `Value` fát; a kimenet végén újsor található.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

A `T` típust tulajdonjogot birtokló `nt_syntax::Value<'static>` típusra szerializálja.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Az `nt_syntax::Value` értékfát szövegbe írja vissza; a formázási szabályok azonosak a `to_string` esetében.

### Error és Result

Az `Error` tartalmazza a `Syntax(nt_syntax::SyntaxError)` és `Msg(String)` változatokat, valamint biztosítja az `Error::msg`-t szemantikai hibák létrehozásához.

A `Result<T>` a `Result<T, Error>` típus álneve.

## Típusmapálás

- A stringek változatlanul képeződnek le; a számok, logikai értékek (`true`/`yes` és `false`/`no`, kis- és nagybetűtől függetlenül), a `char` és a `FromStr` típusok szövegként kerülnek elemzésre
- `Option<T>`: az üres érték `None`-nak, a nem üres érték `Some`-nak felel meg
- A listák, tuple-ök, leképezések és struktúrák NestedText-listáknak és -szótáraknak felelnek meg
- Az enumok stringnek vagy egykulcsos szótárnak felelnek meg; támogatottak az unit változatok és az adatot tartalmazó változatok
- Támogatja a `#[serde(untagged)]` és `#[serde(borrow)]` attribútumokat; a kölcsönző deszerializálás zero-copy

## Visszaírási szabályok

- A behúzás rögzítetten 2 szóköz; az újsort vagy kezdő/végi whitespace-t tartalmazó stringek `>` több soros blokként íródnak ki
- Az egy sorban ki nem írható kulcsok (`: `-t, kezdő/végi whitespace-t, újsort tartalmaznak, vagy szintaxis-vezérlő karakterrel kezdődnek) `: ` több soros kulcsként kerülnek kiírásra
- Az üres lista `[]`-ként, az üres szótár `{}`-ként, az üres string `key:`-ként íródik ki
- A `\r\n` és a csupasz `\r` egységesen `\n`-ként íródik ki

## Hibák

A NestedText nem rendelkezik sémakorlátokkal; a szintaxishibákat soronként jelenti.

A hibaüzenetek szó szerint megegyeznek a hivatalos implementációval, például `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

A `from_str` és `from_value` típuseltérései `Error::Msg` kategóriába esnek, sorszám nélkül.

## Teljesítmény

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) mérései: 200 beágyazott szótár, `aarch64`, `--profile bench`, műveletenkénti időigény és heap-allocációk száma.

| Művelet                       | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Helyfoglalások száma |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Szintaktikus érvényesítés     | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849          |
| Elemzés értékfává             | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849        |
| Deszerializálás (tulajdonosi) | 130 µs                   | 379 µs                                       | 2,438 vs 17,682      |
| Deszerializálás (kölcsönzött) | 101 µs                   | 379 µs                                       | 638 vs 17,682        |
| Szerializálás                 | 40 µs                    | 289 µs                                       | 2 vs 10,415          |

## Korlátok

- A bájtömbök nem támogatottak; a NestedTextnek nincs bináris típusa
- A szótárkulcsokat stringként kell szerializálni; lista vagy szótár kulcsként való használata hibát ad

A konzisztenciatesztek lefedik a hivatalos tesztkészlet 148 esetét; az érvényes dokumentumok visszaírás utáni újraelemzése változatlan értékfát eredményez.

A hibaüzenetek és sorszámok szó szerinti összehasonlítását lásd a `nt_syntax` tesztjeiben.
