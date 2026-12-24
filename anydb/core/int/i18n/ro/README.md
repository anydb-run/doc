# anydb_int

Nucleu de numere întregi cu lățime fixă, partajat de motorul anydb.

Acoperă `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` și `u128`. Toate operațiile sunt verificate: depășirea intervalului, împărțirea la zero și deplasările invalide returnează erori distincte.

Numele tipurilor wrapper sunt definite în funcție de lățimea în biți; `Int16` reprezintă un număr întreg cu semn de 16 biți. În dialectele SQL, `int2`, `int4` și `int8` sunt denumite în funcție de numărul de octeți, spre deosebire de sistemul de denumire bazat pe biți al acestui modul — această diferență trebuie luată în considerare la maparea între straturi.

Fără dependențe externe la rulare; se construiește folosind `#![no_std]`. Formatarea zecimală utilizează un buffer pe stivă, iar destinația de ieșire este specificată de apelant.

## Utilizare

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Returnează None în caz de depășire a intervalului; try_* păstrează motivul exact al erorii.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Codificarea/decodificarea binară folosește formatul big-endian cu lățime fixă.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Textul zecimal este generat prin Display, reutilizând un buffer pe stivă la nivel inferior.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: operații aritmetice verificate, operații pe biți, deplasări și codificare/decodificare text/binară partajate de toate cele zece lățimi.
- `checked_*`: returnează `None` în caz de depășire a intervalului sau împărțire la zero, în concordanță cu comportamentul bibliotecii standard.
- `try_*`: adunarea, scăderea, înmulțirea, împărțirea și modulo returnează `ExtIntError`, distingând între `OutOfRange` și `DivisionByZero`.
- `parse_text`: parsare zecimală, acceptând un semn opțional; tipurile fără semn resping semnul minus, iar spațiile albe ASCII de la început și de la sfârșit sunt ignorate.
- `ExtIntError`: `InvalidInput` (text cu format incorect), `OutOfRange` (în afara intervalului), `DivisionByZero` (împărțire la zero), `InvalidShift` (deplasare invalidă) și `BufferTooSmall` (bufferul de destinație este prea mic).
- `encode_be` / `decode_be`: codificare/decodificare big-endian cu lățime fixă; returnează o eroare dacă lungimile nu corespund.
- `encode_memcmp` / `decode_memcmp`: codificare big-endian care menține ordinea, reutilizabilă pentru chei de indexare și scenarii similare.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: conversii între lățimi; returnează `OutOfRange` în caz de depășire a intervalului.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: tipuri concrete.
