# anydb_int

Craidd cyfanrifol lled-safonol a rannir gan jin anydb.

Cwmpasir `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` a `u128`. Mae pob gweithrediad yn gynnwys gwiriadau: mae gorlif, rhannu â sero a symudiad anghyfreithlon yn dychwelyd gwallau penodol yn eu tro.

Mae enwau mathau'r pecynnau wedi'u henwi yn ôl led bit; mae `Int16` yn rhif 16-bit â arwydd. Yn y daleg SQL, enwir `int2`, `int4` a `int8` yn ôl nifer y baidiau, sy'n wahanol i enwiad led-bit y modiwl hwn; gwahaniaethwch rhyngddynt wrth fapio rhwng haenau.

Dim dibyniaethau rhedeg allanol; defnyddir `#![no_std]`. Defnyddir bwffer stac ar gyfer fformatio degol, a phenderfynir y targed allbwn gan y galw.

## Defnydd

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Dychwelyd None ar orlif; mae try_* yn cadw'r rheswm penodol.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Mae codio a dadgodiad binaraidd yn defnyddio mawrder-baid safonol.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Mae testun degol yn cael ei allbwn trwy Display, gan ail-ddefnyddio bwffer stac ar y lefel is.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Rhyngwyneb

- `ExtInt`: gweithrediadau gwirio, gweithrediadau bit, symudiadau a chodio/dadgodiad testun a binaraidd a rannir gan y deg lled.
- `checked_*`: dychwelyd `None` ar orlif neu ranu â sero, yn unol â'r llyfrgell safonol.
- `try_*`: dychwelyd `ExtIntError` ar gyfer adio, tynnu, lluosi, rhannu a gweddillion, gan wahaniaethu rhwng `OutOfRange` a `DivisionByZero`.
- `parse_text`: dadansoddi testun degol, gan gefnogi arwydd positif neu negyddol dewisol; mae mathau di-arwydd yn gwrthod arwydd negyddol, ac mae gofod ASCII ar y dechrau a'r diwedd yn cael ei anwybyddu.
- `ExtIntError`: `InvalidInput` (testun anghyfreithlon), `OutOfRange` (allan o derfyn), `DivisionByZero`, `InvalidShift` a `BufferTooSmall` (bwffer targed yn rhy fach).
- `encode_be` / `decode_be`: codio a dadgodiad baidiau mawrder-baid safonol; dychwelyd gwall os nad yw'r hyd yn cyfateb.
- `encode_memcmp` / `decode_memcmp`: codiant mawrder-baid sy'n cadw'r drefn, ar gyfer ail-ddefnyddio mewn sefyllfaoedd fel allweddau mynegai.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: trosi rhwng ledau; dychwelyd `OutOfRange` pan fydd allan o derfyn.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: mathau penodol.
