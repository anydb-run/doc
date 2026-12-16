# anydb_int

Jezgra cjelobrojnih tipova fiksne širine zajednička anydb motoru.

Pokriva `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` i `u128`. Sve operacije su provjerene: preljev, dijeljenje s nulom i neispravni pomaci svaki vraćaju zasebnu grešku.

Nazivi omotača tipova prate širinu u bitovima; `Int16` je potpisan cjelobrojni tip od 16 bitova. U SQL dijalektima `int2`, `int4` i `int8` nazivani su po broju bajtova, što se razlikuje od imenovanja po širini bitova u ovom modulu—taju razliku imajte na umu prilikom mapiranja kroz slojeve.

Nema vanjskih runtime ovisnosti; izgrađeno uz `#![no_std]`. Decimalno formatiranje koristi buffer na stacku, a odredište izlaska bira pozivatelj.

## Uporaba

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Prelijev vraća None; try_* čuva specifičan razlog.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binarno enkodiranje/denkodiranje koristi fiksnu širinu big-endian.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Decimalni tekst se emitira putem Displaya, ponovno koristeći buffer na stacku.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: provjerena aritmetika, bitne operacije, pomaci te enkodiranje/denkodiranje teksta i binarnog prikaza zajedničko za svih deset širina.
- `checked_*`: vraća `None` pri prelijevu ili dijeljenju s nulom, u skladu sa standardnom knjižnicom.
- `try_*`: zbrajanje, oduzimanje, množenje, dijeljenje i ostatak vraćaju `ExtIntError`, razlikujući `OutOfRange` od `DivisionByZero`.
- `parse_text`: decimalno parsiranje s opcionalnim predznakom; tipi bez predznaka odbacuju predznak minusa, a vodeća i završna ASCII praznina se ignorira.
- `ExtIntError`: `InvalidInput` (neispravan tekst), `OutOfRange` (van raspona), `DivisionByZero`, `InvalidShift` i `BufferTooSmall` (odredišni buffer premalen).
- `encode_be` / `decode_be`: enkodiranje/denkodiranje bajtova fiksne širine big-endian; neusklađenost duljine vraća grešku.
- `encode_memcmp` / `decode_memcmp`: enkodiranje big-endian koje očuvava poredak, ponovno upotrijbljivo za ključeve indeksa i slične slučajeve.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: konverzije između širina; van raspona vraća `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkretni tipi.
