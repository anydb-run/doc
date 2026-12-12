# anydb_int

Bërthama e numrave të plotë me gjerësi fikse, e përbashkët për motorin anydb.

Mbulon `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, `u128`. Të gjitha operacionet kryhen me kontrolle: mbipopullimi, pjesëtimi me zero dhe zhvendosjet e pavlefshme kthejnë veçmas një gabim të qartë.

Emrat e llojeve mbështjellëse përcaktohen sipas gjerësisë në bitë: `Int16` është një numër me shenjë 16-bitësh. `int2`, `int4` dhe `int8` në dialektet SQL emërtohen sipas numrit të baitëve dhe ndryshojnë nga emërtimi sipas bitëve i kësaj module; bëni kujdes t'i dallosh gjatë hartimit ndërshtresor.

Nuk ka varësi të jashtme në kohën e ekzekutimit dhe përdor `#![no_std]`. Formatimi dhjetor përdor një tampon në grumbull, ndërsa destinacionin e daljes e përcakton thirrësi.

## Përdorimi

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Mbipopullimi kthen None; try_* ruan arsyen konkrete.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Kodimi dhe dekodimi binar përdorin formatin me gjerësi fikse dhe renditje të madhe.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Teksti dhjetor jepet përmes Display; shtresa bazë ripërdor tamponin e grumbullit.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Interfaqet

- `ExtInt`: operacione me kontrolle, bitore, zhvendosje, si edhe kodim dhe dekodim tekstual e binar të përbashkëta për dhjetë gjerësitë.
- `checked_*`: kthejnë `None` kur ndodh mbipopullim ose pjesëtim me zero, në përputhje me bibliotekën standarde.
- `try_*`: mbledhja, zbritja, shumëzimi, pjesëtimi dhe mbetja kthejnë `ExtIntError`, duke dalluar `OutOfRange` nga `DivisionByZero`.
- `parse_text`: analizimi dhjetor mbështet një shenjë opsionale pozitive ose negative; llojet pa shenjë e refuzojnë shenjën negative, ndërsa hapësirat ASCII në fillim dhe në fund shpërfillen.
- `ExtIntError`: `InvalidInput` (tekst i pavlefshëm), `OutOfRange` (jashtë intervalit), `DivisionByZero`, `InvalidShift` dhe `BufferTooSmall` (tamponi i destinacionit është i pamjaftueshëm).
- `encode_be` / `decode_be`: kodimi dhe dekodimi i baitëve me gjerësi fikse dhe renditje të madhe; një gjatësi që nuk përputhet kthen gabim.
- `encode_memcmp` / `decode_memcmp`: kodimi me renditje të madhe që ruan rendin, i përshtatshëm për ripërdorim në skenarë si çelësat e indekseve.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: shndërrime ndërmjet gjerësive të ndryshme; jashtë intervalit kthehet `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: llojet konkrete.
