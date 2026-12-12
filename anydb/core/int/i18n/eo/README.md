# anydb_int

Fiks-larĝa entjero-kerno, komuna por ĉiuj anydb-motoroj.

Kovras `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, `u128`. Ĉiuj operacioj estas kontrolitaj: trofluo, divido per nulo kaj nevalida movado respektive redonas klaran eraron.

La nomoj de envolva tipo baziĝas sur bitlarĝo; `Int16` estas 16-bita signita nombro. En SQL-dialektoj, `int2`, `int4` kaj `int8` estas nomitaj laŭ baitekvo, kio diferencas de la bitlarĝa nomado de ĉi tiu modulo; atentu distingi ilin dum transversa mapado.

Nulaj eksteraj rultempaj dependoj; uzas `#![no_std]`. Dekuma formatado uzas stakan buferon; la eligo-celon determinas la alvokanto.

## Uzo

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Trofluo redonas None; try_* konservas la specifan kialon.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binara kodado kaj malkodado uzas fiks-larĝan grandendan ordon.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Dekuma teksto estas eligita per Display; la suba tavolo reuzas stakan buferon.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Interfaco

- `ExtInt`: kontrolitaj operacioj, bitaj operacioj, movadoj, teksta kaj binara kodado/malkodado, komuna por la dek larĝoj.
- `checked_*`: trofluo aŭ divido per nulo redonas `None`, kongru kun la norma biblioteko.
- `try_*`: adicio, subtraho, multipliko, divido kaj resto redonas `ExtIntError`, distingante `OutOfRange` kaj `DivisionByZero`.
- `parse_text`: dekuma parsado, subtenanta opcionan plusegon aŭ minusegon; sen-signaj tipoj rifuzas la minusegon, kaj komencaj kaj finaj ASCII-blankoj estas ignorataj.
- `ExtIntError`: `InvalidInput` (nevalida teksto), `OutOfRange` (ekster intervalo), `DivisionByZero` (divido per nulo), `InvalidShift` (nevalida movado) kaj `BufferTooSmall` (la celo-bufro estas tro malgranda).
- `encode_be` / `decode_be`: fiks-larĝa grandendia bajta kodado kaj malkodado; malkongrua longo redonas eraron.
- `encode_memcmp` / `decode_memcmp`: ordkonservanta grandendia kodado, reuzebla por scenaroj kiel indeksoŝlosiloj.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: inter-larĝaj konvertoj; trofluo redonas `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkretaj tipoj.
