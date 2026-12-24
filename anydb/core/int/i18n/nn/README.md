# anydb_int

Kjernen for heiltal med fast breidd som delast mellom alle anydb-databasemotorar.

Dekkar `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` og `u128`. Alle operasjonar er kontrollerte: overflyt, divisjon med null og ugyldig bitforskyving gjev kvar sin eiga feil.

Pakketypane er namngjevne etter bitbreidd; `Int16` står for eit 16-bits signert heiltal. I SQL-dialektar er `int2`, `int4` og `int8` namngjevne etter talet på byte, i motsetning til bitbreidd-namngjevinga i denne modulen – merk denne skilnaden ved kartlegging mellom lag.

Ingen eksterne køyretidsavhengnader; byggd med `#![no_std]`. Desimal formatering bruker ein stabelbuffer, og utdatamålet blir spesifisert av kallaren.

## Bruk

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Gjev None ved overflyt; try_* held fast på den konkrete feilgrunnen.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binær kodering/avkoding bruker fastbreidd big-endian-format.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Desimal tekst skrivast ut via Display og gjenbrukar stabelbufferen underlagst.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: Kontrollert aritmetikk, bitoperasjonar, bitforskyvingar og tekst-/binærkodering og -avkoding som er felles for alle dei ti breiddene.
- `checked_*`: Gjev `None` ved overflyt eller divisjon med null, i samsvar med atferda til standardbiblioteket.
- `try_*`: Addisjon, subtraksjon, multiplikasjon, divisjon og modulo gjev `ExtIntError`, og skil mellom `OutOfRange` og `DivisionByZero`.
- `parse_text`: Desimal parsing som støttar valfritt forteikn; utesignerte typar avviser minus, og ASCII-blankteikn i start og slutt blir ignorerte.
- `ExtIntError`: `InvalidInput` (tekst med feil format), `OutOfRange` (utanfor området), `DivisionByZero` (divisjon med null), `InvalidShift` (ugyldig bitforskyving) og `BufferTooSmall` (målbufferen er for liten).
- `encode_be` / `decode_be`: Kodering/avkoding med fastbreidd big-endian-byte; gjev feil dersom lengdene ikkje samsvarar.
- `encode_memcmp` / `decode_memcmp`: Big-endian-koding som held rekkjefølgja, og kan gjenbrukast til indeksnøklar og liknande scenarier.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Konvertering mellom breiddar; gjev `OutOfRange` dersom verdien er utanfor området.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrete typar.
