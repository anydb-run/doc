# phonetic_code

Külső függőségektől mentes `no_std` környezetben használható klasszikus hangalapú kódolási algoritmusok könyvtára, amely szabályai és kimeneti sorrendje tekintetében teljes mértékben összhangban áll a PostgreSQL `contrib/fuzzystrmatch` moduljával; tartalmazza a Soundexet, az egykódszámú Metaphonet, a Double Metaphonet, valamint a Daitch-Mokotoff hatjegyű hangkódját.

- [Jellemzők](#Jellemzők)
- [Használati példák](#Használati_példák)
- [Interfészleírás](#Interfészleírás)

## Jellemzők

- Külső függőségek és `unsafe` kód nélkül, csupán a `core` és az `alloc` szükséges.
- A `soundex` négybájtos kódot ad vissza; ha nincs ASCII-ábra, négy nullabájtot ad vissza, viselkedése megegyezik a PostgreSQLével.
- A `soundex_difference` megszámolja, hány pozícióban egyezik a két Soundex-kód (`0..=4`).
- A `metaphone` szigorúan ellenőrzi a bemenet és a kimenet 255 bájtos hosszkorlátját, a hibát a `PhoneticErr` révén adja vissza.
- A `double_metaphone` UTF-8 karakterenként dekódolja a `Ç`/`ç` és a `Ñ`/`ñ` jeleket, kiküszöböli a nem latin első bájtok ütközését, majd négybájtos főkódot és opcionálisan eltérő alternatív kódot ad vissza.
- A `daitch_mokotoff` az első bájt szerinti kategóriaszabály alapján szeletezi a bemenetet, majd a PostgreSQL faeljárásának sorrendjében kiírja mind a hatjegyű hangkódokat.

## Használati példák

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Négybájtos Soundex-kód és bitenkénti hasonlóság kiszámítása.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Egykódszámú Metaphone kiszámítása, valamint a 255 bájtos és a nem nulla kimeneti hossz korlátjának ellenőrzése.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphone-főkód, opcionális alternatív kód és az UTF-8 normalizálás hatása kiszámítása.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // A hatjegyű Daitch-Mokotoff-hangkódok kiírása a PostgreSQL sorrendjében.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Interfészleírás

- `soundex(input: &str) -> [u8; 4]`: négybájtos Soundex-kódot állít elő (ha nincs ASCII-ábra, `[0; 4]` értéket ad vissza)
- `soundex_difference(left: &str, right: &str) -> u8`: kiszámítja a két Soundex-kód megegyező pozícióinak számát (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: egykódszámú Metaphonet állít elő, a bemenet és a kimenet hossza sem haladhatja meg a 255 bájtot
- `double_metaphone(input: &str) -> (String, Option<String>)`：Négybájtos főkód és opcionális, eltérő alternatív kód generálása
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`：Az összes hatjegyű Daitch-Mokotoff-fonetikus kód generálása PostgreSQL-sorrendben
- `PhoneticErr`：Hibaelnevezés, amely az `InputTooLong`, az `OutputTooLong` és a `ZeroOutputLen` értékeket tartalmazza, valamint megvalósítja a `Display` és a `core::error::Error` traitet
