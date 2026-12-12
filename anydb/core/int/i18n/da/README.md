# anydb_int

En fælles kerne med fast bredde for heltal, som deles af alle anydb-motorer.

Dækker `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` og `u128`. Alle operationer er kontrollerede: overløb, division med nul og ugyldige skift returnerer hver især en tydelig fejl.

Pakningstyperne navngives efter bitbredde; `Int16` er et 16-bits heltal med fortegn. I SQL-dialekter navngives `int2`, `int4` og `int8` efter byteantal, hvilket adskiller sig fra dette moduls bitbreddebaserede navngivning; vær opmærksom på forskellen ved kortlægning på tværs af lag.

Ingen eksterne runtime-afhængigheder; anvender `#![no_std]`. Decimal formatering bruger en stakbuffer, og udgangsmålet bestemmes af den kaldende part.

## Anvendelse

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Overløb returnerer None; try_* bevarer den konkrete årsag.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binær kodning/afkodning bruger fast bredde, big-endian.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Decimal tekst udsendes via Display; underlaget genbruger stakbufferen.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Grænseflader

- `ExtInt`: Kontrollerede aritmetiske operationer, bitoperationer, skift samt tekst- og binær kodning/afkodning for alle ti bredder.
- `checked_*`: Returnerer `None` ved overløb eller division med nul, i overensstemmelse med standardbiblioteket.
- `try_*`: Addition, subtraktion, multiplikation, division og modulo returnerer `ExtIntError` og skelner mellem `OutOfRange` og `DivisionByZero`.
- `parse_text`: Decimal fortolkning med understøttelse for valgfrit plus- eller minustegn; uligevægtstyper afviser minustegn, og ASCII-blankrum i begyndelsen og slutningen ignoreres.
- `ExtIntError`: `InvalidInput` (ugyldig tekst), `OutOfRange` (værdien uden for intervallet), `DivisionByZero`, `InvalidShift` og `BufferTooSmall` (modtagerbufferen er for lille).
- `encode_be` / `decode_be`: Kodning og afkodning af bytes med fast bredde, big-endian; uoverensstemmende længde returnerer en fejl.
- `encode_memcmp` / `decode_memcmp`: Big-endian-kodning, der bevarer rækkefølgen, til genbrug i f.eks. indeksnøgler.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Konvertering mellem bredder; værdier uden for intervallet returnerer `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: De konkrete typer.
