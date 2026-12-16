# anydb_int

Gedeelde kern voor gehele getallen met vaste breedte, gebruikt door de anydb-engine.

Omvat `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` en `u128`. Alle bewerkingen worden gecontroleerd: overflow, delen door nul en ongeldige verschuivingen leveren elk een afzonderlijke fout op.

De namen van de wrapper-types volgen de bitbreedte; `Int16` is een 16-bits getekend geheel getal. In SQL-dialecten worden `int2`, `int4` en `int8` benoemd op basis van het aantal bytes, wat verschilt van de bitbreedte-nomenclatuur van deze module. Houd hier rekening mee bij het mappen tussen lagen.

Geen externe runtime-afhankelijkheden; gebouwd met `#![no_std]`. Voor decimale opmaak wordt een stackbuffer gebruikt, waarbij de bestemmingslocatie door de aanroeper wordt gekozen.

## Gebruik

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Overflow levert None op; try_* behoudt de specifieke reden.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binaire codering/decodering gebruikt big-endian met vaste breedte.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Decimale tekst wordt via Display gegenereerd, waarbij onderhuids een stackbuffer wordt hergebruikt.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: gecontroleerde rekenkundige bewerkingen, bitwise-operaties, verschuivingen en tekst-/binaire codering/decodering, gedeeld over alle tien de breedtes.
- `checked_*`: levert `None` op bij overflow of delen door nul, in overeenstemming met de standaardbibliotheek.
- `try_*`: optellen, aftrekken, vermenigvuldigen, delen en rest leveren `ExtIntError` op, waarbij `OutOfRange` wordt onderscheiden van `DivisionByZero`.
- `parse_text`: decimale parsing met optioneel minteken; ongetekende types wijzen een minteken af, en voorafgaande of achtervolgende ASCII-witruimte wordt genegeerd.
- `ExtIntError`: `InvalidInput` (ongeldige tekst), `OutOfRange` (buiten bereik), `DivisionByZero`, `InvalidShift` en `BufferTooSmall` (bestemmingsbuffer te klein).
- `encode_be` / `decode_be`: codering/decodering naar byte-reeksen in big-endian met vaste breedte; een lengteverschil levert een fout op.
- `encode_memcmp` / `decode_memcmp`: ordebehoudende big-endian codering, herbruikbaar voor indexsleutels en vergelijkbare toepassingen.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: conversies tussen breedtes; een waarde buiten bereik levert `OutOfRange` op.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: concrete types.
