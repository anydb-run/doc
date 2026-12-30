# anydb_int

Kerno de fiks-larĝecaj entjeroj, kundividata de la anydb-motoro.

Kovras `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` kaj `u128`. Ĉiuj operacioj estas kontrolataj: trofluo, divido per nulo kaj nevalida movado ĉiu revenigas malsaman eraron.

La nomoj de la envolvaj tipoj baziĝas sur bitlarĝeco; `Int16` indikas 16-bitan signatan entjeron. En SQL-dialektoj, `int2`, `int4` kaj `int8` estas nomataj laŭ bajtnombro, male ol la bitlarĝeca nomado de ĉi tiu modulo — atentu ĉi tiun diferencon dum trans-tavola mapado.

Sen eksteraj rultemaj dependecoj; konstruata per `#![no_std]`. Dekuma formatado uzas stakan buferon; la elira celo estas specifata de la alvokanto.

## Uzo

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Ĉe trofluo revenigas None; try_* konservas la konkretan kialon de la eraro.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binara kodado/malkodado uzas fiks-larĝan grand-endan formaton.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Dekuma teksto estas eligata per Display, kaj la suba nivelo repeluzas stakan buferon.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: kontrolitaj aritmetikaj operacioj, bitaj operacioj, movadoj kaj teksta/binara kodado kaj malkodado, kundividataj de ĉiuj dek larĝecoj.
- `checked_*`: ĉe trofluo aŭ divido per nulo revenigas `None`, kongruante kun la kondukado de la norma biblioteko.
- `try_*`: adicio, subtraho, multipliko, divido kaj modulo revenigas `ExtIntError`, distingante `OutOfRange` de `DivisionByZero`.
- `parse_text`: dekuma parsado kun opcia signo; nesignataj tipoj rifuzas negativan signon, kaj komencaj kaj finaj ASCII-blankoj estas ignorataj.
- `ExtIntError`: `InvalidInput` (malformata teksto), `OutOfRange` (ekster la intervalo), `DivisionByZero` (divido per nulo), `InvalidShift` (nevalida movado) kaj `BufferTooSmall` (la celbufero estas tro malgranda).
- `encode_be` / `decode_be`: fiks-larĝa grand-endana baita kodado/malkodado; revenigas eraron ĉe malconforma longo.
- `encode_memcmp` / `decode_memcmp`: grand-endana kodado kiu konservas la ordon, reuzebla por indikaj ŝlosiloj kaj similaj scenaroj.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: trans-larĝeca konvertado; revenigas `OutOfRange` kiam la valoro estas ekster la intervalo.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkretaj tipoj.
