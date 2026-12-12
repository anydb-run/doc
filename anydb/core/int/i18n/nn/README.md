# anydb_int

Felles kjernetype for fastbreidd heiltal i anydb-motoren.

Dekker `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` og `u128`. Alle operasjonar er kontrollerte: overflyt, divisjon med null og ugyldig bitforskyving gjev kvar sin tydeleg feil.

Pakketypane er namngjevne etter bitbreidd; `Int16` er eit 16-bits teikna tal. I SQL-dialektar er `int2`, `int4` og `int8` namngjevne etter bytetal, noko som skil seg frå bitbreiddsnemningane i denne modulen. Ver merksam på skilnaden ved kartlegging mellom nivå.

Ingen ytre køyretidsavhengnader; brukar `#![no_std]`. Desimal formatering brukar ein stakkebuffer, medan utskriftsmålet blir bestemt av kallar.

## Bruk

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Overflyt gjev `None`; try_* held fast på den konkrete grunnen.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binær koding og dekoding er med fast breidd i stor endian.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Desimal tekst blir skriven via `Display`, medan stakkebufferen under blir gjenbrukt.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Grensesnitt

- `ExtInt`: Kontrollerte operasjonar, bitoperasjonar, bitforskyvingar og tekst- og binær koding/dekoding felles for dei ti breiddene.
- `checked_*`: Gjev `None` ved overflyt eller divisjon med null, i samsvar med standardbiblioteket.
- `try_*`: Addisjon, subtraksjon, multiplikasjon, divisjon og modulo gjev `ExtIntError` med skilnad mellom `OutOfRange` og `DivisionByZero`.
- `parse_text`: Desimal parsing som støttar valfritt pluss- eller minusteikn; uteslutne typar avslår minusteikn, og ASCII-blankteikn i start og slutt blir ignorerte.
- `ExtIntError`: `InvalidInput` (ugyldig tekst), `OutOfRange` (utanfor intervallet), `DivisionByZero`, `InvalidShift` og `BufferTooSmall` (målbuffer for liten).
- `encode_be` / `decode_be`: Koding og dekoding av byte med fast breidd i stor endian; feil gjevast dersom lengda ikkje stemmer.
- `encode_memcmp` / `decode_memcmp`: Stor-endian koding som bevarar rekkjefølgja, til gjenbruk i indeksnøklar og liknande samanhengar.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Konvertering mellom breiddar; overflyt gjev `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: Dei konkrete typane.
