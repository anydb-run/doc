# anydb_int

Nukli i numrave të plotë me gjerësi fikse, i përbashkëmuar nga motori anydb.

Përfshin `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` dhe `u128`. Të gjitha operacionet kontrollohen: mbipopullimi, pjesëtimi me zero dhe zhvendosjet e pavlefshme kthejnë gabime të ndryshme.

Emrat e llojeve mbështjellëse përcaktohen sipas gjerësisë në bitë; `Int16` shënon një numër të plotë me shenjë 16-bitësh. Në dialektet SQL, `int2`, `int4` dhe `int8` emërtohen sipas numrit të bajteve, ndryshe nga emërtimi sipas gjerësisë në bitë i këtij moduli—ky ndryshim duhet pasur parasysh gjatë hartimit ndërshtresor.

Pa varësi të jashtme në kohën e ekzekutimit; ndërtohet me `#![no_std]`. Formatimi dhjetor përdor një tampon në grumbull; destinacionin e daljes e përcakton thirrësi.

## Përdorimi

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Kur ndodh mbipopullim, kthehet None; try_* ruan arsyen konkrete të gabimit.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Kodimi/dekodimi binar përdor formatin big-endian me gjerësi fikse.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Teksti dhjetor jepet përmes Display; në thelb ripërdoret tamponi në grumbull.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: operacione aritmetike me kontroll, operacione bitore, zhvendosje si dhe kodim/dekodim tekstual/binar, të përbashkëta për të dhjetë gjerësitë.
- `checked_*`: kur ndodh mbipopullim ose pjesëtim me zero, kthehet `None`, në përputhje me sjelljen e bibliotekës standarde.
- `try_*`: mbledhja, zbritja, shumëzimi, pjesëtimi dhe moduli kthejnë `ExtIntError`, duke dalluar ndërmjet `OutOfRange` dhe `DivisionByZero`.
- `parse_text`: analizim dhjetor, me mbështetje për shenjën opsionale; llojet pa shenjë e refuzojnë shenjën minus, ndërsa hapësirat ASCII në fillim dhe në fund injorohen.
- `ExtIntError`: `InvalidInput` (tekst me format të pavlefshëm), `OutOfRange` (jashtë diapazonit), `DivisionByZero` (pjesëtim me zero), `InvalidShift` (zhvendosje e pavlefshme) dhe `BufferTooSmall` (tamponi i destinacionit është tepër i vogël).
- `encode_be` / `decode_be`: kodim/dekodim bajtesh big-endian me gjerësi fikse; kur gjatësia nuk përputhet, kthehet gabim.
- `encode_memcmp` / `decode_memcmp`: kodim big-endian që ruan rendin, i përshtatshëm për ripërdorim në çelësa indeksimi dhe skenare të ngjashme.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: shndërrime ndërmjet gjerësive; kur rezultati është jashtë diapazonit, kthehet `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: lloje konkrete.
