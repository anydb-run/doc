# anydb_int

Delkernetype med

Dækker `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` og `u128`. Alle operationer kontrolleres: overflow, division med nul og ugyldige skift returnerer hver en specifik fejl.

Typebetegnelser for wrapper følger bitbredde; `Int16` er et 16-bit tegnet heltal. I SQL-dialekter navngives `int2`, `int4` og `int8` efter byteantal, hvilket adskiller sig fra denne modules bitbredde-navngivning—hold forskellen for øje ved kortlægning mellem lag.

Ingen eksterne runtime-afhængigheder; bygget med `#![no_std]`. Decimalformatering bruger en stakbuffer, hvor outputdestinationen vælges af kalderen.

## Brug

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Overflow returnerer None; try_* bevarer den specifikke grund.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binær kodning/afkodning bruger fast bredde big-endian.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Decimaltekst udsendes via Display, hvor en stakbuffer genbruges undervejs.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: kontrolleret aritmetik, bitvise operationer, skift og tekst/binær kodning/afkodning fælles for alle ti bredder.
- `checked_*`: returnerer `None` ved overflow eller division med nul, i overensstemmelse med standardbiblioteket.
- `try_*`: addition, subtraktion, multiplikation, division og rest returnerer `ExtIntError`, hvor `OutOfRange` skelnes fra `DivisionByZero`.
- `parse_text`: decimal parsing med valgfrit fortegn; ulignede typer afviser et minustegn, og for- og bagvedliggende ASCII-hvidt rum ignoreres.
- `ExtIntError`: `InvalidInput` (fejlformateret tekst), `OutOfRange` (uden for interval), `DivisionByZero`, `InvalidShift` og `BufferTooSmall` (destinationens buffer for lille).
- `encode_be` / `decode_be`: fast bredde big-endian byte-kodning/afkodning; en længdemismatch returnerer en fejl.
- `encode_memcmp` / `decode_memcmp`: ordensbevarende big-endian-kodning, genbrugelig til indeksnøgler og tilsvarende brugsscenarier.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: konverteringer tværs over bredder; uden for interval returneres `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrete typer.
