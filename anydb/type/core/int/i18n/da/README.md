# anydb_int

Kernen for fastbredde-heltal, som deles af anydb-motoren.

Omfatter `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` og `u128`. Alle operationer kontrolleres: Overløb, division med nul og ugyldige skift returnerer hver sin fejl.

Wrapper-typernes navne angiver bitbredden; `Int16` betegner et tegnet 16-bit-heltal. I SQL-dialekter navngives `int2`, `int4` og `int8` efter antal bytes, hvilket adskiller sig fra denne moduls bitbredde-navngivning – denne forskel bør tages i betragtning ved kortlægning på tværs af lag.

Ingen eksterne runtime-afhængigheder; bygges med `#![no_std]`. Decimalformatering anvender en stakbuffer, og outputmålet angives af kaldersiden.

## Anvendelse

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Returnerer None ved overløb; try_* bevarer den konkrete fejlårsag.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binær kodning/afkodning anvender et fastbredde big-endian-format.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Decimal tekst sendes via Display, og den underliggende stakbuffer genbruges.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: Kontrollerede aritmetiske operationer, bitoperationer og skift samt tekst- og binær kodning og afkodning, som deles af alle ti bredder.
- `checked_*`: Returnerer `None` ved overløb eller division med nul, i overensstemmelse med standardbibliotekets adfærd.
- `try_*`: Addition, subtraktion, multiplikation, division og modulo returnerer `ExtIntError` og skelner mellem `OutOfRange` og `DivisionByZero`.
- `parse_text`: Decimal fortolkning med understøttelse af et valgfrit fortegn; usignede typer afviser et minusfortegn, og ASCII-blankrum i både begyndelsen og slutningen ignoreres.
- `ExtIntError`: `InvalidInput` (forkert formateret tekst), `OutOfRange` (uden for intervallet), `DivisionByZero` (division med nul), `InvalidShift` (ugyldigt skift) og `BufferTooSmall` (målbuffer for lille).
- `encode_be` / `decode_be`: Fastbredde big-endian byte-kodning/afkodning; returnerer en fejl ved uoverensstemmende længde.
- `encode_memcmp` / `decode_memcmp`: Big-endian-kodning, der bevarer rækkefølgen, og som kan genbruges til indeksnøgler og lignende.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Konvertering mellem bredder; returnerer `OutOfRange` ved værdi uden for intervallet.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrete typer.
