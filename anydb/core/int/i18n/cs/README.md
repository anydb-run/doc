# anydb_int

Jádro pevně šířkových celočíselných typů sdílené enginem anydb.

Zahrnuje `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` a `u128`. Všechny operace jsou kontrolovány: překlopení, dělení nulou i neplatné posuny vracejí odlišnou chybu.

Názvy obalových typů odpovídají šířce v bitech; `Int16` je 16bitové celočíselné číslo se znaménkem. V SQL dialektech jsou `int2`, `int4` a `int8` pojmenovány podle počtu bajtů, což se liší od názvosloví tohoto modulu založeného na šířce v bitech — při mapování mezi vrstvami na tento rozdíl pamatujte.

Nulové externí závislosti v době běhu; vytvořeno s `#![no_std]`. Desetkové formátování používá zásobníkový buffer a cíl výstupu volí volající.

## Použití

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Překlopení vrací None; try_* zachovává konkrétní důvod.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binární kódování/dekodování používá pevně šířkové big-endian formátování.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Desetkový text je vypisován přes Display, přičemž v pozadí se opětovně využívá zásobníkový buffer.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: kontrolované aritmetické operace, bitové operace, posuny a textové/binární kódování/dekodování sdílené napříč všemi deseti šířkami.
- `checked_*`: vrací `None` při překlopení nebo dělení nulou, v souladu se standardní knihovnou.
- `try_*`: sčítání, odčítání, násobení, dělení a zbytek vracejí `ExtIntError`, přičemž rozlišují `OutOfRange` od `DivisionByZero`.
- `parse_text`: desetkové parsování s volitelným znaménkem; bez znaménka typy odmítnou mínus a počáteční i koncové ASCII mezery jsou ignorovány.
- `ExtIntError`: `InvalidInput` (neplatný text), `OutOfRange` (mimo rozsah), `DivisionByZero`, `InvalidShift` a `BufferTooSmall` (cílový buffer je příliš malý).
- `encode_be` / `decode_be`: pevně šířkové big-endian kódování/dekodování bajtů; nesoulad délek vrací chybu.
- `encode_memcmp` / `decode_memcmp`: big-endian kódování zachovávající pořadí, využitelné pro indexové klíče a podobné případy.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: převody mezi různými šířkami; hodnota mimo rozsah vrací `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrétní typy.
