# anydb_int

Fastebreidda heiltöuskjarni sem er sameignt öllum anydb-hreyflum.

Tekur um `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, `u128`. Allar reikningsaðgerðir innihalda athrifir: yfirföll, deiling með núlli og ógilt bitaskautun skila hver um sig skýrri villu.

Vafnistefnur eru nefndar eftir bitabreidd, `Int16` er 16-bita táknað heiltala. `int2`, `int4` og `int8` í SQL-málinu eru nefndar eftir byltum og eru ólíkar bitabreiddarnefningunni í þessari einingu; athugaðu greiningu við varp á milli laga.

Engar ytri keyrslutímahagstirðir, notar `#![no_std]`. Tíundarformun notar stoðpuff; úttaksmarkmið ákvarðar kalli.

## Notkun

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Yfirföll skila None; try_* varðveitir tiltekið ástæðu.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Tvífurkóðun og -afkóðun er fastebreidd með stóraenda.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Tíundartexti gefur út gegnum Display, undirlag endurnýtir stoðpuff.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Snúningur

- `ExtInt`: Athrifareikningur, bitafræðing, skautskifting, texta- og tvífurkóðun sameiginlegur fyrir tíu breiddir.
- `checked_*`: Yfirföll eða deiling með núlli skila `None`, í samræmi við staðlað safn.
- `try_*`: Söfthan, dráttur, margföldun, deiling og afgangur skila `ExtIntError`, greinir á `OutOfRange` og `DivisionByZero`.
- `parse_text`: Tíundargreining, styður valfrjálst plus eða mínus; ótáknaðar tegundir hafsa mínus, ASCII-bil á byrjun og endi er hunsað.
- `ExtIntError`: `InvalidInput` (ógilt texti), `OutOfRange` (út fyrir mörk), `DivisionByZero`, `InvalidShift` og `BufferTooSmall` (ekki næg stoðpuff).
- `encode_be` / `decode_be`: Fastebreidd stóraenda byltakóðun og -afkóðun, ósammisrunið lengd skilar villu.
- `encode_memcmp` / `decode_memcmp`: Raðvarðveitt stóraendakóðun, endurnýtanlegt í viðgangi eins og gagnvísibreytur.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Breytur milli breidda, út fyrir mörk skila `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: Tiltekna tegundir.
