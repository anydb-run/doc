# anydb_int

Sdílené jádro celočíselných hodnot pevné šířky pro engine anydb.

Zahrnuje `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` a `u128`. Všechny operace jsou kontrolovány: překročení rozsahu, dělení nulou i neplatný posun každý vrací odlišnou chybu.

Názvy obalových typů jsou odvozeny od šířky v bitech; `Int16` označuje 16bitové znaménkové celé číslo. V SQL dialektech jsou `int2`, `int4` a `int8` pojmenovány podle počtu bajtů, což se liší od způsobu pojmenování podle šířky v bitech používaného v tomto modulu – při mapování mezi vrstvami je třeba na tento rozdíl dbát.

Žádné externí závislosti v době běhu; kompiluje se pomocí `#![no_std]`. Desítkové formátování využívá zásobníkový buffer a cíl výstupu určuje volající.

## Použití

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Při překročení rozsahu vrací None; try_* zachovává konkrétní důvod chyby.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binární kódování/dekodování používá formát big-endian s pevnou šířkou.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Desítkový text se výstupuje prostřednictvím Display; podkladová vrstva opakováně využívá zásobníkový buffer.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: kontrolované aritmetické operace, bitové operace, posuny a kódování/dekodování textu i binárních dat sdílené všemi deseti šířkami.
- `checked_*`: při překročení rozsahu nebo dělení nulou vrací `None`, v souladu s chováním standardní knihovny.
- `try_*`: sčítání, odčítání, násobení, dělení a zbytek vracejí `ExtIntError` a rozlišují `OutOfRange` a `DivisionByZero`.
- `parse_text`: desítkové parsování s podporou volitelného znaménka; bezznaménkové typy odmítnou záporné znaménko, počáteční i koncové ASCII mezerníky se ignorují.
- `ExtIntError`: `InvalidInput` (text v nesprávném formátu), `OutOfRange` (mimo rozsah), `DivisionByZero` (dělení nulou), `InvalidShift` (neplatný posun) a `BufferTooSmall` (cílový buffer je příliš malý).
- `encode_be` / `decode_be`: kódování/dekodování bajtů v big-endianu s pevnou šířkou; při nesouladu délek vrací chybu.
- `encode_memcmp` / `decode_memcmp`: big-endianové kódování zachovávající pořadí, vhodné pro opakované použití například u indexových klíčů a podobných případů.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: převody mezi různými šířkami; při překročení rozsahu vrací `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrétní typy.
