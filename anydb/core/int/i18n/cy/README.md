# anydb_int

Craidd cyfanrifau lled cyson a rennir gan beiriant anydb.

Mae'n cwmpasu `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` a `u128`. Gwirir pob gweithrediad: mae gorlif, rhannu â sero a symudiad annilys bob un yn dychwelyd gwahanol wall.

Mae enwau'r mathau pecynnu wedi'u henwi yn ôl lled y bitiau; mae `Int16` yn dynodi cyfanrif 16-bit â signal. Mewn dialektau SQL, enwir `int2`, `int4` a `int8` yn ôl nifer y byciau, sy'n wahanol i'r ffordd y mae'r modiwl hwn yn enwi yn ôl lled y bitiau—dylid talu sylw i'r gwahaniaeth hwn wrth fapio rhwng haenau.

Dim dibyniaethau rhedeg allanol; caiff ei adeiladu gyda `#![no_std]`. Defnyddir bwffer stac ar gyfer fformatio degol, a pennir y targed allbynnu gan y galwr.

## Defnydd

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Dychwelyd None pan fydd gorlif; cadw try_* y rheswm penodol am y wall.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Defnyddir fformat mawr-ben lled cyson ar gyfer codio/dadgodio binaraidd.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Mae testun degol yn cael ei allbynnu trwy Display, gan aildefnyddio bwffer stac ar y lefel isaf.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: gweithrediadau arithmetig a gwiriad, gweithrediadau bit, symudiadau, a chodio/dadcodio testun/binaraidd a rennir gan y deg lled.
- `checked_*`: dychwelyd `None` pan fydd gorlif neu rhannu â sero, yn gyson ag ymddygiad y llyfrgell safonol.
- `try_*`: mae adio, tynnu, lluosi, rhannu a modiwlo yn dychwelyd `ExtIntError`, gan wahaniaethu rhwng `OutOfRange` a `DivisionByZero`.
- `parse_text`: dadansoddiad degol sy'n cefnogi arwydd dewisol; mae mathau di-arwydd yn gwrthod arwydd negyddol, a chaiff gwagle ASCII ar y dechrau a'r diwedd eu hepgor.
- `ExtIntError`: `InvalidInput` (testun mewn fformat anghywir), `OutOfRange` (y tu hwnt i'r ystod), `DivisionByZero` (rhannu â sero), `InvalidShift` (symudiad annilys) a `BufferTooSmall` (bwffer targed yn rhy fach).
- `encode_be` / `decode_be`: codio/dadcodio byciau mawr-ben lled cyson; dychwelyd gwall os nad yw'r hyd yn cyd-fynd.
- `encode_memcmp` / `decode_memcmp`: codio mawr-ben sy'n cadw'r drefn, a all gael ei hailddefnyddio ar gyfer allweddau mynegai a senarios tebyg.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: trosiadau rhwng ledau; dychwelyd `OutOfRange` pan fydd y gwerth y tu hwnt i'r ystod.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: mathau penodol.
