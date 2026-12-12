# anydb_int

De gedeelde vaste-breedte gehele getallen-kern voor de anydb-engine.

Ondersteunt `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` en `u128`. Alle bewerkingen bevatten controles: overflow, delen door nul en ongeldige verschuivingen geven elk een expliciete foutmelding terug.

De namen van de omhulde typen zijn gebaseerd op de bitbreedte: `Int16` is een 16-bits getekend getal. De SQL-dialecttypen `int2`, `int4` en `int8` zijn naar aantal bytes vernoemd, wat afwijkt van de bitbreedte-naming in deze module. Let bij cross-layer mapping op dit onderscheid.

Geen externe runtime-afhankelijkheden; gebruikt `#![no_std]`. Voor decimale formattering wordt een stackbuffer gebruikt, waarbij het uitvoerdoel door de aanroeper wordt bepaald.

## Gebruik

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Overflow geeft None terug; try_* behoudt de specifieke reden.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binaire codering en decodering gebruiken vaste breedte en big-endian.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Decimale tekst wordt via Display uitgevoerd; de onderliggende stackbuffer wordt hergebruikt.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Interfaces

- `ExtInt`: gedeelde gecontroleerde bewerkingen, bitwise bewerkingen, verschuivingen en tekst- en binaire codering/decodering voor alle tien breedtes.
- `checked_*`: geeft `None` terug bij overflow of delen door nul, in overeenstemming met de standaardbibliotheek.
- `try_*`: optellen, aftrekken, vermenigvuldigen, delen en modulo geven `ExtIntError` terug, waarbij onderscheid wordt gemaakt tussen `OutOfRange` en `DivisionByZero`.
- `parse_text`: parseert decimale getallen en ondersteunt een optioneel plus- of minteken; ongetekende typen weigeren een minteken, en ASCII-witte ruimte aan het begin en einde wordt genegeerd.
- `ExtIntError`: `InvalidInput` (ongeldige tekst), `OutOfRange` (buiten bereik), `DivisionByZero`, `InvalidShift` en `BufferTooSmall` (onvoldoende buffer voor het doel).
- `encode_be` / `decode_be`: coderen en decoderen naar/van vaste-breedte big-endian bytes; een onjuiste lengte geeft een foutmelding terug.
- `encode_memcmp` / `decode_memcmp`: volgordebehoudend big-endian-coderen, herbruikbaar voor onder meer indexsleutels.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: conversies tussen verschillende breedtes; overflow geeft `OutOfRange` terug.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: de concrete typen.
