# anydb_int

Yhteinen kiinteäleveyksisten kokonaislukujen ydin, jota käytetään kaikissa anydb-moottoreissa.

Tukee tyyppejä `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` ja `u128`. Kaikki operaatiot ovat tarkistettuja: ylivuoto, nollalla jakaminen ja virheellinen siirto palauttavat kunkin omaan tarkkaan virheeseen.

Pakkaustyyppien nimet perustuvat bittileveyteen: `Int16` tarkoittaa 16-bittistä merkillistä lukua. SQL-murrekielten `int2`, `int4` ja `int8` nimet perustuvat tavumäärään ja poikkeavat täten tämän moduulin bittileveyteen perustuvasta nimeämisestä. Huomioi erot kerrosten välisessä kartoituksessa.

Ei ulkoisia ajoaikariippuvuuksia; käytössä `#![no_std]`. Kymmenlukujen muotoilu käyttää pino-puskuria, ja tulostuskohteen määrää kutsuja.

## Käyttö

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Ylivuodon sattuessa palautetaan None; try_* -funktiot säilyttävät tarkemman virhesyyn.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binäärin koodaus ja dekoodaus käyttävät kiinteäleveyksistä big-endian-muotoa.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Kymmenlukuteksti tulostetaan Display-rajapinnan kautta; alustasona käytetään uudelleen pino-puskuria.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Rajapinnat

- `ExtInt`: kymmenelle leveydelle yhteiset tarkistusoperaatiot, bittitoiminnot, siirrot sekä tekstin ja binäärin koodaus ja dekoodaus.
- `checked_*`: palauttaa `None` ylivuodon tai nollalla jakamisen yhteydessä, samoin kuin standardikirjasto.
- `try_*`: yhteenlasku, vähennys, kertolasku, jakolasku ja palanne palauttavat `ExtIntError`-virheen, jossa erotellaan `OutOfRange` ja `DivisionByZero`.
- `parse_text`: kymmenlukujen tarkastelu, joka tukee valinnaista etumerkkiä; merkitsemättömät tyypit hylkäävät miinusmerkin, ja tekstin alussa ja lopussa olevat ASCII-välilyönnit ohitetaan.
- `ExtIntError`: `InvalidInput` (epäkelvollinen teksti), `OutOfRange` (arvo leviää rajan yli), `DivisionByZero`, `InvalidShift` ja `BufferTooSmall` (kohdepuskuri on liian pieni).
- `encode_be` / `decode_be`: kiinteäleveyksinen big-endian-tavujen koodaus ja dekoodaus; virhe palautetaan, jos pituus ei täsmää.
- `encode_memcmp` / `decode_memcmp`: järjestyksen säilyttävä big-endian-koodaus, tarkoitettu esimerkiksi indeksiavaimien kaltaisiin käyttökohteisiin.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: leveyksien välinen muunnos; ylivuodon sattuessa palautetaan `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkreettiset tyypit.
