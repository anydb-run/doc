# anydb_int

Zajedničko jezgro fiksne širine za cele brojeve u anydb mehanizmu.

Obuhvata `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` i `u128`. Sve operacije su proveravane: prelivanje, deljenje nulom i nevažeće pomeranje vraćaju različite greške.

Imena obavljačkih tipova određena su brojem bitova; `Int16` označava 16-bitni označeni ceo broj. U SQL dijalektima, `int2`, `int4` i `int8` nazvani su prema broju bajtova, za razliku od imenovanja po broju bitova u ovom modulu — prilikom mapiranja između slojeva treba obratiti pažnju na ovu razliku.

Nema spoljnih zavisnosti u vreme izvršavanja; gradi se sa `#![no_std]`. Decimalno formatiranje koristi bafer na stacku, a odredište izlaza određuje pozivalac.

## Upotreba

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Vraća None pri prelivanju; try_* zadržava konkretan uzrok greške.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binarno kodiranje/dekodiranje koristi fiksne širine big-endian format.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Decimalni tekst se izlazi preko Display-a, pri čemu se u pozadini ponovo koristi bafer na stacku.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: proveravane aritmetičke operacije, bitne operacije, operacije pomeranja, kao i kodiranje/dekodiranje teksta i binarnih podataka zajedničke za svih deset širina.
- `checked_*`: vraća `None` pri prelivanju ili deljenju nulom, u skladu sa ponašanjem standardne biblioteke.
- `try_*`: sabiranje, oduzimanje, množenje, deljenje i ostatak vraćaju `ExtIntError`, razlikujući `OutOfRange` i `DivisionByZero`.
- `parse_text`: decimalna parsaža sa podrškom za opcionu oznaku; bezoznačeni tipovi odbijaju znak minus, a ASCII razmaci na početku i kraju se zanemaravaju.
- `ExtIntError`: `InvalidInput` (tekst pogrešnog formata), `OutOfRange` (izvan dometa), `DivisionByZero` (deljenje nulom), `InvalidShift` (nevažeće pomeranje) i `BufferTooSmall` (bafer odredišta je premali).
- `encode_be` / `decode_be`: kodiranje/dekodiranje fiksne širine big-endian bajtova; vraća grešku ako dužine ne odgovaraju.
- `encode_memcmp` / `decode_memcmp`: big-endian kodiranje koje čuva redosled, može se ponovo koristiti za indeksne ključeve i slične scenarije.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: konverzije između širina; vraća `OutOfRange` ako vrednost izlazi iz dometa.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkretni tipovi.
