# anydb_int

Fast-breidd heiltalskjerne som delast av anydb-motoren.

Omfattar `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` og `u128`. Alle operasjonar er kontrollerte: overflyt, divisjon med null og ugyldige skift gjev kvar sin eigen feil.

Namn på innpakningstypar følgjer bitbreidd; `Int16` er eit 16-bit signert heiltal. I SQL-dialektar blir `int2`, `int4` og `int8` nemnde etter bytetal, noko som skil seg frå bitbreiddsnemninga i denne modulen — held skilnaden i tankane ved kartlegging mellom laga.

Ingen eksterne køyringsavhengnader; bygd med `#![no_std]`. Desimalformatering bruker ein stabelbuffer, og mottaksstedet for utdata vel kallaren.

## Bruk

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Overflyt gjev None; try_* bevarer den spesifikke grunnen.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binær koding/avkoding bruker fast breidd med big-endian.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Desimal tekst blir skrive ut via Display, og gjenbrukar ein stabelbuffer under.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: kontrollert aritmetikk, bitvise operasjonar, skift og tekst-/binærkoding/avkoding som delast mellom alle dei ti breiddene.
- `checked_*`: gjev `None` ved overflyt eller divisjon med null, i samsvar med standardbiblioteket.
- `try_*`: addisjon, subtraksjon, multiplikasjon, divisjon og rest gjev `ExtIntError`, og skil `OutOfRange` frå `DivisionByZero`.
- `parse_text`: desimal avkoding med valfritt forteikn; teiknlause typar avviser minustekn, og førrekkjande og etterfølgjande ASCII-mellomrom blir ignorerte.
- `ExtIntError`: `InvalidInput` (feilforma tekst), `OutOfRange` (utanfor område), `DivisionByZero`, `InvalidShift` og `BufferTooSmall` (målbufferen er for liten).
- `encode_be` / `decode_be`: bytekoding/avkoding med fast breidd og big-endian; lengd som ikkje samsvarar gjev ein feil.
- `encode_memcmp` / `decode_memcmp`: big-endian-koding som bevarar rekkjefølgja, gjenbrukbar for indekssel og liknande brukstilfelle.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: konverteringar mellom breiddar; utanfor område gjev `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrete typar.
