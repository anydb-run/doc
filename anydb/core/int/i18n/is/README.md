# anydb_int

Heildstætt heiltölukjarni með föstu lengd sem anydb-vélin deilir.

Náður yfir `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` og `u128`. Allar aðgerðir eru athugaðar: yfirflæði, deiling með núlli og ógildar skuffur skila hver sérstakri villu.

Nöfn umbúðagerða fylgja bitastærð; `Int16` er 16 bita undirritað heiltala. Í SQL-málum eru `int2`, `int4` og `int8` nefnd eftir fjölda baita, sem er frábrugðið bitastærðarnafngið í þessari einingu—hafðu muninn í huga þegar þú kortleggur milli laga.

Engar ytri keyrslutengsl; smíðað með `#![no_std]`. Tugatalaformgerð notar staflabuffur, en úttakstaðsetningin er valin af kallandanum.

## Notkun

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Yfirflæði skilar None; try_* varðveitir sérstaka ástæðuna.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Tvíundarinnritun/afkóðun notar föstu lengd með stórum endi (big-endian).
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Tugatalatexti er sendur út með Display og endurnýtir staflabuffur undir honum.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: athugaðar reikniaðgerðir, bitahliðarvirkni, skuffur og texta-/tvíundarinnritun/afkóðun sem eru sameiginlegar öllum tíu bitastærðum.
- `checked_*`: skilar `None` við yfirflæði eða deilingu með núlli, í samræmi við staðalbókina.
- `try_*`: samlagning, frádráttur, margföldun, deiling og leif skila `ExtIntError`, þar sem `OutOfRange` er aðgreint frá `DivisionByZero`.
- `parse_text`: tugatalugreining með valfrjálegu formerki; óundirritaðar gerðir hafna mínusmerki og for- og eftirspil í ASCII er hunsað.
- `ExtIntError`: `InvalidInput` (ósnyrður texti), `OutOfRange` (utan marka), `DivisionByZero`, `InvalidShift` og `BufferTooSmall` (afgangsbuffa of lítil).
- `encode_be` / `decode_be`: innritun/afkóðun baita með föstu lengd og stórum endi; lengdarmunur skilar villu.
- `encode_memcmp` / `decode_memcmp`: röðvarðveitandi big-endian-innritun, endurnýtanleg fyrir vísilýski og sambærileg notkunartilvik.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: umskipti milli bitastærða; utan marka skilar `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: ákveðnar gerðir.
