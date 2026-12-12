# anydb_int

Fastbreddeheltallskjernen som deles av alle anydb-motorer.

Dekker `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, `u128`. Alle operasjoner har sjekk: overflow, divisjon med null og ugyldig skift returnerer hver sin eksplisitt feil.

Pakningstypene navngis etter bitbredde; `Int16` er et 16-bits tall med fortegn. I SQL-dialektene navngis `int2`, `int4`, `int8` etter antall byte, i motsetning til dette modulens bitbreddebaserte navngivning. Vær oppmerksom på forskjellen ved kartlegging mellom lag.

Ingen eksterne kjøretidsavhengigheter; bruker `#![no_std]`. Desimal formatering bruker en stabelbuffer, og mål for utskrift bestemmes av kalleren.

## Bruk

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Overflow returnerer None; try_* beholder den konkrete årsaken.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binær kodering og dekoding bruker fast bredde med stor-endian.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Desimal tekst skrives via Display; den underliggende stabelbufferen gjenbrukes.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Grensesnitt

- `ExtInt`: Kontrollerte operasjoner, bitoperasjoner, skift, tekst- og binær kodering/dekoding felles for alle ti bredder.
- `checked_*`: Returnerer `None` ved overflow eller divisjon med null, i tråd med standardbiblioteket.
- `try_*`: Addisjon, subtraksjon, multiplikasjon, divisjon og modulo returnerer `ExtIntError`, med skille mellom `OutOfRange` og `DivisionByZero`.
- `parse_text`: Desimal parsing med valgfritt pluss- eller minusfortegn; ufortegnede typer avslår minusfortegn, og ledende og etterfølgende ASCII-mellomrom ignoreres.
- `ExtIntError`: `InvalidInput` (ugyldig tekst), `OutOfRange` (utenfor tillatt intervall), `DivisionByZero`, `InvalidShift` og `BufferTooSmall` (målbufferen er for liten).
- `encode_be` / `decode_be`: Kodering og dekoding av fastbreddebyte med stor-endian; feil returneres hvis lengden ikke stemmer.
- `encode_memcmp` / `decode_memcmp`: Stor-endian-kodering som bevarer rekkefølgen; kan gjenbrukes i f.eks. indeksnøkler.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Konvertering mellom bredder; grenseoverskridelse returnerer `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: De konkrete typene.
