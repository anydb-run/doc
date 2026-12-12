# anydb_int

Jádro pevně šírkových celočíselných typů sdílené mezi enginy anydb.

Obsahuje `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` a `u128`. Všechny operace probíhají s kontrolami: přetečení, dělení nulou a neplatný posun vracejí jasně definované chyby.

Názvy obalových typů vycházejí ze šířky v bitech: `Int16` je 16bitové číslo se znaménkem. Typy `int2`, `int4` a `int8` v SQL dialektech jsou pojmenovány podle počtu bajtů, což se liší od bitové konvence tohoto modulu. Při mapování mezi vrstvami je třeba oba systémy rozlišovat.

Žádné externí závislosti v době běhu, používá `#![no_std]`. Desítkové formátování využívá zásobníkový buffer a cíl výstupu určuje volající.

## Použití

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Přetečení vrací `None`; `try_*` zachovává konkrétní důvod.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binární kódování a dekódování probíhá v pevně šírkovém big-endian formátu.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Desítkový text se výstupuje přes `Display`, v pozadí se znovu využívá zásobníkový buffer.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Rozhraní

- `ExtInt`: kontrolované aritmetické operace, bitové operace, posuny a desítkové i binární kódování a dekódování společné pro všech deset šířek.
- `checked_*`: při přetečení nebo dělení nulou vrací `None`, v souladu se standardní knihovnou.
- `try_*`: sčítání, odčítání, násobení, dělení a zbytek vracejí `ExtIntError` a rozlišují `OutOfRange` a `DivisionByZero`.
- `parse_text`: desítkové parsování se zvolitelným znaménkem plus či mínus; bezznaménkové typy odmítají mínus a počáteční i koncové ASCII mezerníky se ignorují.
- `ExtIntError`: `InvalidInput` (neplatný text), `OutOfRange` (mimo rozsah), `DivisionByZero`, `InvalidShift` a `BufferTooSmall` (cílový buffer je nedostatečný).
- `encode_be` / `decode_be`: kódování a dekódování v pevně šírkovém big-endian formátu; nesoulad délky vrací chybu.
- `encode_memcmp` / `decode_memcmp`: big-endian kódování zachovávající pořadí, vhodné pro opakované použití např. v indexových klíčích.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: převody mezi různými šířkami; překročení rozsahu vrací `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrétní typy.
