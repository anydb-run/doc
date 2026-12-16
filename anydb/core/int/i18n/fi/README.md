# anydb_int

Kiinteän leveyden kokonaislukuynkteri, jonka anydb-moottori käyttää yhteisesti.

Kattaa `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` ja `u128`. Kaikki operaatiot ovat tarkistettuja: ylijaukaisu, jakaminen nollalla ja virheelliset siirrot palauttavat kunkin oman virheen.

Kääretyyppien nimet noudattavat bittileveyttä; `Int16` on 16-bittinen merkitty kokonaisluku. SQL-muurivariantteissa `int2`, `int4` ja `int8` nimetään tavumäärän mukaan, mikä eroaa tämän moduulin bittileveysnimeämisestä—huomioi ero, kun suoritetaan karttausta kerrosten välillä.

Ei ulkoisia ajonkerta-riippuvuuksia; rakennettu `#![no_std]`:llä. Desimaalimuotoilu käyttää pino-puskuria, ja tulostuskohteen valitsee kutsuja.

## Käyttö

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Ylijaukaisu palauttaa None:n; try_*-operaatiot säilyttävät konkreetisen syyn.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binäärikoodaus/dekoodaus käyttää kiinteän leveyden iso-endiasta muotoa.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Desimaalinen teksti luodaan Display-rajapinnan kautta, ja taustana käytetään uudelleen pino-puskuria.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: tarkistetut aritmeettiset laskutoimitukset, bittitoimitukset, siirrot sekä tekstin ja binäärin koodaus/dekoodaus, jotka ovat yhteisiä kaikille kymmenelle leveydelle.
- `checked_*`: palauttaa `None`:n ylijaukaisussa tai jakamisessa nollalla, vastaavasti standardikirjastoon.
- `try_*`: lisäys, vähennys, kertolasku, jakolasku ja jakojämä palauttavat `ExtIntError`:in, jossa `OutOfRange` erotetaan `DivisionByZero`:sta.
- `parse_text`: desimaaliparseeraus valinnaisella etumerkkillä; epämerkityt tyypit hylkäävät miinusmerkin, ja alku- ja loppu-ASCII-välilyönit jätetään huomiotta.
- `ExtIntError`: `InvalidInput` (virheellisesti muotoiltu teksti), `OutOfRange` (väliin kuulumaton arvo), `DivisionByZero`, `InvalidShift` ja `BufferTooSmall` (tavoitepuskuri on liian pieni).
- `encode_be` / `decode_be`: kiinteän leveyden iso-endiainen tavukoodaus/dekoodaus; pituusero palauttaa virheen.
- `encode_memcmp` / `decode_memcmp`: järjestystä säilyttävä iso-endiainen koodaus, joka soveltuu esimerkiksi indeksiavaimiin ja vastaaviin käyttökohteisiin.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: leveyksienvälistä muunnosta; väliin kuulumaton arvo palauttaa `OutOfRange`:n.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkreettiset tyypit.
