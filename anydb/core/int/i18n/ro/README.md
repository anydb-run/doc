# anydb_int

Nucleu de întregi cu lățime fixă, partajat de motorul anydb.

Copere `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` și `u128`. Toate operațiile sunt verificate: depășirea intervalului, împărțirea la zero și deplasările invalide returnează fiecare o eroare distinctă.

Numele tipurilor wrapper urmează lățimea în biți; `Int16` este un întreg cu semn de 16 biți. În dialectele SQL, `int2`, `int4` și `int8` sunt denumite după numărul de octeți, ceea ce diferă de denumirea bazată pe lățimea în biți a acestui modul — țineți cont de această distincție la maparea între straturi.

Fără dependențe externe la rulare; construit cu `#![no_std]`. Formatarea zecimală utilizează un buffer pe stivă, destinația de ieșire fiind aleasă de apelant.

## Utilizare

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Depășirea intervalului returnează None; try_* păstrează motivul specific.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Codificarea/decodificarea binară utilizează formatul big-endian cu lățime fixă.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Textul zecimal este emis prin Display, reutilizând un buffer pe stivă în fundal.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: operații aritmetice verificate, operații pe biți, deplasări și codificare/decodificare text/binară partajate între toate cele zece lățimi.
- `checked_*`: returnează `None` în caz de depășire a intervalului sau împărțire la zero, în concordanță cu biblioteca standard.
- `try_*`: adunarea, scăderea, înmulțirea, împărțirea și restul returnează `ExtIntError`, distingând `OutOfRange` de `DivisionByZero`.
- `parse_text`: parsare zecimală cu semn opțional; tipurile fără semn resping semnul minus, iar spațiile albe ASCII de la început și sfârșit sunt ignorate.
- `ExtIntError`: `InvalidInput` (text formatat incorect), `OutOfRange` (în afara intervalului), `DivisionByZero`, `InvalidShift` și `BufferTooSmall` (bufferul de destinație este prea mic).
- `encode_be` / `decode_be`: codificare/decodificare de octeți big-endian cu lățime fixă; o neconcordanță a lungimii returnează o eroare.
- `encode_memcmp` / `decode_memcmp`: codificare big-endian care păstrează ordinea, reutilizabilă pentru chei de index și cazuri similare.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: conversii între lățimi; valorile în afara intervalului returnează `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: tipuri concrete.
