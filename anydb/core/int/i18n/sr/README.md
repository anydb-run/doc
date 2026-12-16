# anydb_int

Jezgro ceobroja fiksne širine, zajedničko za anydb motor.

Obuhvata `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` i `u128`. Sve operacije su proveravane: prelazak granice, deljenje nulom i nevažeći pomaci svaki vraćaju svoju grešku.

Imena omotačkih tipova prate širinu u bitovima; `Int16` je potpisani ceo broj od 16 bitova. U SQL dijalektima, `int2`, `int4` i `int8` se nazivaju prema broju bajtova, što se razlikuje od nazivljeva po širini u bitovima ovog modula — držite razliku na umu pri mapiranju između slojeva.

Nula spoljnih zavisnosti za vreme rada; izgrađeno sa `#![no_std]`. Dekimalno formatiranje koristi stekovski bafer, a odredište izlaza bira pozivač.

## Korisćenje

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Prelazak granice vraća None; try_* čuva specifičan razlog.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binarno kodiranje/dekodiranje koristi fiksnu širinu big-endian.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Dekimalni tekst se emituje putem Display, ponovno koristeći stekovski bafer.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: proveravane aritmetičke operacije, bitovne operacije, pomaci i kodiranje/dekodiranje teksta/bajtova zajedničke za svih deset širina.
- `checked_*`: vraća `None` pri prelasku granice ili deljenju nulom, u skladu sa standardnom bibliotekom.
- `try_*`: adicija, subtrakcija, multiplikacija, deljenje i ostatak vraćaju `ExtIntError`, razlikujući `OutOfRange` od `DivisionByZero`.
- `parse_text`: pariranje decimalnog teksta sa opcionim predznakom; nesignirani tipovi odbacuju minus, a vodeći i tražeći ASCII razmaci se ignorišu.
- `ExtIntError`: `InvalidInput` (neispravan tekst), `OutOfRange` (van opsega), `DivisionByZero`, `InvalidShift` i `BufferTooSmall` (ciljni bafer premalen).
- `encode_be` / `decode_be`: kodiranje/dekodiranje bajtova fiksne širine u big-endian formátu; neusklađenost dužine vraća grešku.
- `encode_memcmp` / `decode_memcmp`: big-endian kodiranje koje čuva redosled, ponovno iskoristljivo za ključeve indeksa i slična upotreba.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: konverzije između širina; prelazak opsega vraća `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkretni tipovi.
