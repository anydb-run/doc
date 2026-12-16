# anydb_int

Kernaŭa entjero kun fiksa longo, komuna por la anydb-motoro.

Kovras `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` kaj `u128`. Ĉiuj operacioj estas kontrolataj: trofluo, divido per nulo kaj nevalidaj ŝovoj ĉiu donas apartan eraron.

La nomoj de la envolvaĵaj tipoj sekvas la bitan larĝon; `Int16` estas 16-bita signata entjero. En SQL-dialektoj, `int2`, `int4` kaj `int8` estas nomataj laŭ baita nombro, kio diferencas de la bitlarĝa nomado de ĉi tiu modulo — tenu la distinkton en memo dum mapado inter tavoloj.

Nulaj eksteraj funkciodependecaĵoj; konstruita per `#![no_std]`. Dekuma formatado uzas stakan buferon, kaj la celon de la eligo elektas la vokanto.

## Uzado

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Trofluo donas None; try_* konservas la specifan kialon.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binara enkodado/dekodado uzas fiks-longan grand-endian formaton.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Dekuma teksto estas eligita per Display, reuzante stakan buferon sube.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: kontrolita aritmetiko, bitaj operacioj, ŝovoj kaj teksta/binara enkodado/dekodado komuna por ĉiuj dek larĝoj.
- `checked_*`: donas `None` ĉe trofluo aŭ divido per nulo, kongrue kun la norma biblioteko.
- `try_*`: adicio, subtraho, multipliko, divido kaj resto donas `ExtIntError`, distingante `OutOfRange` de `DivisionByZero`.
- `parse_text`: dekuma analizo kun opcia signo; nesajnitaj tipoj rifuzas minusan signon, kaj komencaj/finaj ASCII-blankajoj estas ignorataj.
- `ExtIntError`: `InvalidInput` (malforma teksto), `OutOfRange` (ekster intervalo), `DivisionByZero`, `InvalidShift` kaj `BufferTooSmall` (celbufero tro malgranda).
- `encode_be` / `decode_be`: fiks-longa grand-endiana baita enkodado/dekodado; longmalkongruo donas eraron.
- `encode_memcmp` / `decode_memcmp`: ordo-conserva grand-endiana enkodado, reuzebla por indeksoj kaj similaj aplikoj.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: interlarĝaj konvertoj; eksterintervala valoro donas `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkretaj tipoj.
