# anydb_int

Thelb i numrave të plotë me gjerësi të fiksuar, i përbashkët për motorin anydb.

Përfshin `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` dhe `u128`. Të gjitha operacionet janë të kontrolluara: mbipopullimi, pjesëtimi me zero dhe zhvendosjet e pavlefshme secili kthen një gabim të veçantë.

Emrat e llojeve mbështjellëse ndjekin gjerësinë në bitë; `Int16` është numër i plotë me shenjë 16-bitësh. Në dialektet SQL, `int2`, `int4` dhe `int8` emërtohen sipas numrit të baitëve, gjë që ndryshon nga emërtimi sipas gjerësisë në bitë i këtij moduli—mbajini këtë dallim parasysh kur bëni përputhjen ndërshtresor.

Pa varësi të jashtme në kohën e ekzekutimit; i ndërtuar me `#![no_std]`. Formatimi dhjetor përdor një tampon në grumbull, ndërsa destinacionin e daljes e zgjedh thirrësi.

## Përdorimi

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Mbipopullimi kthen None; try_* e ruaj arsyen specifike.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Kodimi/dekodimi binar përdor formatin big-endian me gjerësi të fiksuar.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Teksti dhjetor emetohet përmes Display, duke ripërdorur nën shtresë një tampon në grumbull.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: aritmetikë e kontrolluar, operacione bitore, zhvendosje dhe kodim/dekodim tekstual/binar, të përbashkët për të dhjetë gjerësitë.
- `checked_*`: kthen `None` në rast mbipopullimi ose pjesëtimi me zero, në përputhje me bibliotekën standarde.
- `try_*`: mbledhja, zbritja, shumëzimi, pjesëtimi dhe mbetja kthejnë `ExtIntError`, duke dalluar `OutOfRange` nga `DivisionByZero`.
- `parse_text`: analizim dhjetor me shenjë opsionale; llojet pa shenjë e refuzojnë shenjën minus, ndërsa hapësirat e bardha ASCII në fillim dhe në fund shpërfillen.
- `ExtIntError`: `InvalidInput` (tekst i keqformuar), `OutOfRange` (jashtë intervalit), `DivisionByZero`, `InvalidShift` dhe `BufferTooSmall` (tamponi i destinacionit është tepër i vogël).
- `encode_be` / `decode_be`: kodim/dekodim i baitëve në formatin big-endian me gjerësi të fiksuar; mosmarrëveshja e gjatësisë kthen një gabim.
- `encode_memcmp` / `decode_memcmp`: kodim big-endian që ruan rendin, i ripërdorshëm për çelësat e indekseve dhe raste të ngjashme përdorimi.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: shndërrime ndërmjet gjerësive; jashtë intervalit kthen `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: lloje konkrete.
