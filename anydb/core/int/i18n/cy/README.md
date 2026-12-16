# anydb_int

Crwmn gyfanrif hyd-safonol a rennir gan beiriant anydb.

Yn cwmpasu `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, a `u128`. Gwiriir pob gweithrediad: mae gorlif, rhannu â sero, a symudiadau annilys bob un yn dychwelyd camgymeriad unigryw.

Mae enwau'r mathau clorrin yn dilyn lled ymda; mae `Int16` yn gyfanrif arwyddedig 16-bit. Mewn dialektau SQL, enwir `int2`, `int4`, a `int8` yn ôl nifer y byciau, sy'n wahanol i enwogi lled ymda'r modiwl hwn—cofiwch y gwahaniaeth wrth fapio rhwng haenau.

Dim dibyniaethau rhedeg allanol; wedi'i adeiladu gyda `#![no_std]`. Mae fformatio degol yn defnyddio byffer stac, gyda'r targed allbwn yn cael ei ddewis gan y galwch.

## Defnydd

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Mae gorlif yn dychwelyd None; mae try_* yn cadw'r rheswm penodol.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Mae codio/dadgodio binaraidd yn defnyddio big-endian hyd-safonol.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Mae testun degol yn cael ei allyrru trwy Display, gan aildefnyddio byffer stac o dan y gwaelod.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: arithmeteg wedi'i gwirio, gweithrediadau bit, symudiadau, a chodio/dadgodio testun/binaraidd a rennir drwy'r ddeng lled.
- `checked_*`: yn dychwelyd `None` ar orlif neu rannu â sero, yn gyson â'r llyfrgell safonol.
- `try_*`: mae adio, tynnu, lluosi, rhannu, a gweddill yn dychwelyd `ExtIntError`, gan wahanu `OutOfRange` o `DivisionByZero`.
- `parse_text`: dadansoddi degol gydag arwydd dewisol; mae mathau di-arwydd yn gwrthod arwydd arnys, ac anwybyddir gwyntoedd ASCII ar y dechrau a'r diwedd.
- `ExtIntError`: `InvalidInput` (testun annilys), `OutOfRange` (y tu allan i'r ystod), `DivisionByZero`, `InvalidShift`, a `BufferTooSmall` (byffer targed yn rhy fach).
- `encode_be` / `decode_be`: codio/dadgodio byciau big-endian hyd-safonol; mae anghydweddiad hyd yn dychwelyd camgymeriad.
- `encode_memcmp` / `decode_memcmp`: codio big-endian sy'n cadw trefn, yn ailddefnyddiadwy ar gyfer allweddau mynegai a defnyddiau tebyg.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: trosiadau rhwng ledau; mae ystod allanol yn dychwelyd `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: mathau penodol.
