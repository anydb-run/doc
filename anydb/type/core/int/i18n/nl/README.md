# anydb_int

De kern voor gehele getallen met vaste breedte, gedeeld door de anydb-engine.

Omvat `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` en `u128`. Alle bewerkingen worden gecontroleerd: overflow, delen door nul en ongeldige verschuivingen geven elk een afzonderlijke fout terug.

De namen van de wrapper-types zijn gebaseerd op de bitbreedte; `Int16` staat voor een 16-bits getekend geheel getal. In SQL-dialecten worden `int2`, `int4` en `int8` benoemd naar het aantal bytes, in tegenstelling tot de bitbreedte-nomenclatuur van deze module — houd hier rekening mee bij het mappen tussen lagen.

Geen externe runtime-afhankelijkheden; gebouwd met `#![no_std]`. Decimale formattering gebruikt een stackbuffer; het uitvoerdoel wordt door de aanroeper gespecificeerd.

## Gebruik

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Geeft None terug bij overflow; try_* behoudt de specifieke foutoorzaak.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binaire codering/decodering maakt gebruik van een big-endianformaat met vaste breedte.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Decimale tekst wordt via Display uitgevoerd, waarbij onderliggend een stackbuffer wordt hergebruikt.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: gecontroleerde rekenkundige bewerkingen, bitbewerkingen, verschuivingsoperaties en tekst-/binaire codering en decodering, gedeeld door alle tien breedtes.
- `checked_*`: geeft `None` terug bij overloop of deling door nul, in overeenstemming met het gedrag van de standaardbibliotheek.
- `try_*`: optellen, aftrekken, vermenigvuldigen, delen en modulo geven een `ExtIntError` terug, met onderscheid tussen `OutOfRange` en `DivisionByZero`.
- `parse_text`: decimale parsing met ondersteuning voor een optioneel teken; ongetekende typen wijzen een minteken af, en ASCII-witruimte aan het begin en einde wordt genegeerd.
- `ExtIntError`: `InvalidInput` (tekst met onjuist formaat), `OutOfRange` (buiten bereik), `DivisionByZero` (deling door nul), `InvalidShift` (ongeldige verschuiving) en `BufferTooSmall` (doelbuffer is te klein).
- `encode_be` / `decode_be`: big-endian bytecodering en -decodering met vaste breedte; geeft een fout terug bij lengtemismatch.
- `encode_memcmp` / `decode_memcmp`: big-endian codering die de volgorde behoudt, hergebruikbaar voor indexsleutels en vergelijkbare scenario's.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: conversie tussen breedtes; geeft `OutOfRange` terug bij overschrijding van het bereik.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: concrete types.
