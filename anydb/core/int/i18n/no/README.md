# anydb_int

Delkjerne for fastbredde-heltall som deles av anydb-motoren.

Omfatter `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` og `u128`. Alle operasjoner kontrolleres: overflow, divisjon med null og ugyldige skift returnerer hver sin distinkte feil.

Navnene på wrapper-typer følger bitbredden; `Int16` er et 16-bits signert heltall. I SQL-dialekter navngis `int2`, `int4` og `int8` etter antall byte, noe som avviker fra denne modulens navngivning basert på bitbredde – husk forskjellen når du mapper mellom lagene.

Ingen eksterne runtime-avhengigheter; bygd med `#![no_std]`. Desimal formatering bruker en stabelbuffer, og mottakeren for utdata velges av anropende kode.

## Bruk

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Overflow returnerer None; try_* bevarer den spesifikke årsaken.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binær kodering/avkoding bruker fastbredde big-endian.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Desimal tekst skrives via Display, og gjenbruker en stabelbuffer internt.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: kontrollert aritmetikk, bitvise operasjoner, skift samt tekst- og binærkodering/avkoding som deles av alle de ti breddene.
- `checked_*`: returnerer `None` ved overflow eller divisjon med null, i tråd med standardbiblioteket.
- `try_*`: addisjon, subtraksjon, multiplikasjon, divisjon og rest returnerer `ExtIntError`, og skiller `OutOfRange` fra `DivisionByZero`.
- `parse_text`: desimal avkoding med valgfritt fortegn; uliketype avviser minustegn, og ledende/etterfølgende ASCII-mellomrom ignoreres.
- `ExtIntError`: `InvalidInput` (ugyldig formatert tekst), `OutOfRange` (utenfor området), `DivisionByZero`, `InvalidShift` og `BufferTooSmall` (mottaksbuffer for liten).
- `encode_be` / `decode_be`: binær kodering/avkoding med fastbredde big-endian; lengde-mismatch returnerer en feil.
- `encode_memcmp` / `decode_memcmp`: ordningsbevarende big-endian-kodering, gjenbrukbar for indeksnøkler og lignende bruksområder.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: konverteringer mellom bredder; verdier utenfor området returnerer `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrete typer.
