# anydb_int

Nucleu de numere întregi cu lățime fixă, partajat de motorul anydb.

Acoperă `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, `u128`. Toate operațiile includ verificări: depășirea intervalului, împărțirea la zero și deplasările invalide returnează erori explicite.

Numele tipurilor de ambalare sunt definite în funcție de lățimea în biți: `Int16` reprezintă un număr cu semn pe 16 biți. În dialectele SQL, `int2`, `int4` și `int8` sunt denumite în funcție de numărul de octeți, spre deosebire de denumirea pe lățime în biți a acestui modul; faceți distincția la maparea între straturi.

Fără dependențe externe la rulare; se utilizează `#![no_std]`. Formatarea zecimală folosește un buffer pe stivă, iar destinația de ieșire este stabilită de apelant.

## Utilizare

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Depășirea intervalului returnează None; try_* păstrează motivul specific.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Codificarea și decodificarea binară folosesc formatul big-endian cu lățime fixă.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Textul zecimal este generat prin Display, reutilizând bufferul de pe stivă la nivel inferior.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Interfețe

- `ExtInt`: operații verificate, operații pe biți, deplasări, precum și codificare și decodificare text și binară, comune pentru cele zece lățimi.
- `checked_*`: returnează `None` în caz de depășire a intervalului sau împărțire la zero, în concordanță cu biblioteca standard.
- `try_*`: adunarea, scăderea, înmulțirea, împărțirea și restul returnează `ExtIntError`, distingând între `OutOfRange` și `DivisionByZero`.
- `parse_text`: analizează numere zecimale, acceptând un semn opțional plus sau minus; tipurile fără semn resping semnul minus, iar spațiile albe ASCII de la început și de la sfârșit sunt ignorate.
- `ExtIntError`: `InvalidInput` (text nevalid), `OutOfRange` (depășire a intervalului), `DivisionByZero`, `InvalidShift` și `BufferTooSmall` (bufferul de destinație este insuficient).
- `encode_be` / `decode_be`: codificare și decodificare de octeți big-endian cu lățime fixă; o lungime necorespunzătoare returnează o eroare.
- `encode_memcmp` / `decode_memcmp`: codificare big-endian care păstrează ordinea, reutilizabilă pentru chei de indexare și scenarii similare.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: conversii între lățimi diferite; depășirea intervalului returnează `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: tipuri concrete.
