# anydb_int

Kiinteäleveyksisten kokonaislukujen ydin, jota anydb-moottori jakaa.

Kattaa tyypit `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` ja `u128`. Kaikki operaatiot ovat tarkistettuja: ylivuoto, nollalla jakaminen ja virheellinen siirtäminen palauttavat kukin erillisen virheen.

Pakkaustyyppien nimet perustuvat bittileveyteen; `Int16` tarkoittaa 16-bittistä merkillistä kokonaislukua. SQL-dialekteissa `int2`, `int4` ja `int8` nimetään tavumäärän perusteella, mikä poikkeaa tämän moduulin bittileveyspohjaisesta nimeämisestä — tämä ero on huomioitava kerrosten välisessä kartoituksessa.

Ei ulkoisia ajoaikariippuvuuksia; rakennetaan `#![no_std]`-flagilla. Kymmenjärjestelmän muotoilu käyttää pinopuskuria, ja tulostuskohde määräytyy kutsujan mukaan.

## Käyttö

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Palauttaa None, jos tapahtuu ylivuoto; try_* säilyttää tarkemman virhesyyn.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binaarinen koodaus/dekoodaus käyttää kiinteäleveyksistä big-endian-muotoa.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Kymmenjärjestelmän teksti tulostetaan Display-rajapinnan kautta; taustalla käytetään uudelleen pinopuskuria.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: Kaikkien kymmenen leveyden yhteiset tarkistetut aritmeettiset operaatiot, bittitoiminnot, siirtöoperaatiot sekä tekstin ja binaarikoodauksen koodaus ja dekoodaus.
- `checked_*`: Palauttaa `None`-arvon ylivuodossa tai nollalla jakamisessa, samoin kuin standardikirjastossa.
- `try_*`: Yhteenlasku, vähennyslasku, kertolasku, jakolasku ja modulo palauttavat `ExtIntError`-virheen ja erottavat `OutOfRange`- ja `DivisionByZero`-virheet toisistaan.
- `parse_text`: Kymmenjärjestelmän jäsennys, jossa tuetaan valinnainen etumerkki; merkitsemättömät tyypit hylkäävät miinusmerkin, ja alku- ja lopun ASCII-tyhjuismerkit jätetään huomiotta.
- `ExtIntError`: `InvalidInput` (virheellisesti muotoiltu teksti), `OutOfRange` (alueen ulkopuolella), `DivisionByZero` (nollalla jakaminen), `InvalidShift` (virheellinen siirtäminen) ja `BufferTooSmall` (kohdepuskuri liian pieni).
- `encode_be` / `decode_be`: Kiinteäleveyksinen big-endian-tavukoodaus/-dekoodaus; pituuden epäsopivuus palauttaa virheen.
- `encode_memcmp` / `decode_memcmp`: Järjestyksen säilyttävä big-endian-koodaus, jota voidaan käyttää uudelleen esimerkiksi indeksiavaimissa ja vastaavissa tilanteissa.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Leveyksien välinen muunnos; alueen ylitys palauttaa `OutOfRange`-virheen.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkreettiset tyypit.
