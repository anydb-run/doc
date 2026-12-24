# anydb_int

Kjernen for fastbredde-heltall som deles av anydb-motoren.

Dekker `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` og `u128`. Alle operasjoner er kontrollert: overflyt, divisjon med null og ugyldig skifting returnerer hver sin feil.

Navnene på pakningstypene er basert på bitbredde; `Int16` betyr et signert 16-bits-heltall. I SQL-dialekter er `int2`, `int4` og `int8` navngitt etter antall byte, i motsetning til dette modulens bitbredde-baserte navngivning – merk denne forskjellen ved kartlegging mellom lag.

Ingen eksterne kjørerumsavhengigheter; bygges med `#![no_std]`. Desimal formatering bruker en stabelbuffer, og utskriftsmålet angis av kalleren.

## Bruk

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Returnerer None ved overflyt; try_* bevarer den konkrete feilårsaken.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binær kodering/avkoding bruker fastbredde stor-endian-format.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Desimal tekst skrives ut via Display, og den underliggende stabelbufferen gjenbrukes.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: Felles kontrollert aritmetikk, bitoperasjoner, skifting samt tekst-/binærkodering og -avkoding for alle ti bredder.
- `checked_*`: Returnerer `None` ved overflyt eller divisjon med null, i tråd med standardbibliotekets atferd.
- `try_*`: Addisjon, subtraksjon, multiplikasjon, divisjon og modulo returnerer `ExtIntError`, og skiller mellom `OutOfRange` og `DivisionByZero`.
- `parse_text`: Desimal parsing som støtter valgfritt fortegn; usignerte typer avviser minustegn, og ledende og etterfølgende ASCII-mellomrom ignoreres.
- `ExtIntError`: `InvalidInput` (feilformet tekst), `OutOfRange` (utenfor området), `DivisionByZero` (divisjon med null), `InvalidShift` (ugyldig skifting) og `BufferTooSmall` (målbuffer for liten).
- `encode_be` / `decode_be`: Fastbredde stor-endian bytekodering/-avkoding; returnerer feil dersom lengden ikke samsvarer.
- `encode_memcmp` / `decode_memcmp`: Stor-endian-kodering som bevarer rekkefølgen, kan gjenbrukes for indeksnøkler og lignende brukstilfeller.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Konvertering mellom bredder; returnerer `OutOfRange` dersom verdien er utenfor området.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrete typer.
