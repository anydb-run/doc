# anydb_int

Jezgra za cijele brojeve fikšne širine koju dijeli mehanizam anydb.

Obuhvaća `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` i `u128`. Sve operacije provjeravaju se: prelijevanje, dijeljenje nulom i nevaljani pomaci vraćaju različite pogreške.

Nazivi omotačkih tipova određeni su prema broju bitova; `Int16` označava 16-bitni potpisani cijeli broj. U SQL dijalektima `int2`, `int4` i `int8` nazvani su prema broju bajtova, što se razlikuje od načina nazivanja prema broju bitova u ovom modulu — pri preslikavanju između slojeva treba obratiti pozornost na tu razliku.

Nema vanjskih ovisnosti u vrijeme izvršavanja; izgrađuje se s `#![no_std]`. Decimalno oblikovanje koristi stanični međuspremnik, a odredište izlaza određuje pozivatelj.

## Upotreba

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Pri prelijevanju vraća None; try_* zadržava konkretan razlog pogreške.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binarno kodiranje/dekodiranje koristi big-endian format fikšne širine.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Decimalni tekst izlazi putem Displaya, a u pozadini se ponovno koristi stanični međuspremnik.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: provjerene aritmetičke operacije, bitne operacije i pomaci te tekstualno/binarno kodiranje i dekodiranje zajednički za svih deset širina.
- `checked_*`: pri prelijevanju ili dijeljenju nulom vraća `None`, u skladu s ponašanjem standardne biblioteke.
- `try_*`: zbrajanje, oduzimanje, množenje, dijeljenje i ostatak vraćaju `ExtIntError`, razlikujući `OutOfRange` i `DivisionByZero`.
- `parse_text`: parsisiranje decimalnog teksta s opcionalnim predznakom; bezpredznakni tipovi odbijaju znak minus, a početni i završni ASCII razmaci zanemaruju se.
- `ExtIntError`: `InvalidInput` (neispravan format teksta), `OutOfRange` (izvan raspona), `DivisionByZero` (dijeljenje nulom), `InvalidShift` (nevaljani pomak) i `BufferTooSmall` (ciljni međuspremnik premalen).
- `encode_be` / `decode_be`: kodiranje/dekodiranje big-endian bajtova fikšne širine; pri neusklađenoj duljini vraća pogrešku.
- `encode_memcmp` / `decode_memcmp`: big-endian kodiranje koje očuvava redoslijed, primjenjivo za indeksne ključeve i slične slučajeve.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: pretvaranje između različitih širina; pri izlasku iz raspona vraća `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkretni tipi.
