# anydb_int

anydb motoreak partekatutako zabalera finkoko zenbaki osoko nuklea.

Kubritu egiten du `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` eta `u128`. Operazio guztiak egiaztatuta daude: gehiegipena, zerorekin zatiketa eta lerraketa baliogabeak bakoitzak errore desberdina ematen du.

Balustatzaile moten izenak bit-zabalera jarraitzen dute; `Int16` 16 biteko zenbaki osoko sinatua da. SQL dialektoetan, `int2`, `int4` eta `int8` byte-kopuruaren arabera izendatzen dira, modulu honen bit-zabalera izendapenetik desberdina; mantendu bereizketa hori geruza arteko mapeaketan.

Ez da dependentzia kanpoko exekuziorik; `#![no_std]`rekin eraikita. Zenbaki hamartarrak formatatzeko pilako buffer erabiltzen da, irteeraren helburua deilek aukeratuta.

## Erabilera

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Gehiegipenak None ematen du; try_* arrazoi zehatza mantentzen du.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Kodeketa/dekodetegi bitarrak zabalera finkoko big-endian erabiltzen du.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Testu hamartarra Display bidez emititzen da, azpian pilako buffer berrabiliz.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: zabalera diezatan guztietan partekatutako aritmetika egiaztatua, bit-eragiketak, lerraketak eta testu/zenbakizkoroen kodeketa/dekodetegi.
- `checked_*`: `None` ematen du gehiegipenean edo zerorekin zatiketean, liburutegi estandarrekin bat etorriz.
- `try_*`: batuketa, kenketa, biderketa, zatiketa eta gainerak `ExtIntError` ematen dute, `OutOfRange` eta `DivisionByZero` bereiziz.
- `parse_text`: seinale aukerako hamartar-maileketa; mota zein gabeek minus-seinala ukatzen dute, eta aurreko/behineko ASCII espazio zuriak baztertzat hartzen dira.
- `ExtIntError`: `InvalidInput` (testu okerra), `OutOfRange` (mugaketen kanpoan), `DivisionByZero`, `InvalidShift` eta `BufferTooSmall` (helburu-buffer txikiegia).
- `encode_be` / `decode_be`: zabalera finkoko big-endian byte-kodeketa/dekodetegi; luzera desadinketa errorea ematen du.
- `encode_memcmp` / `decode_memcmp`: ordena gordetzen duen big-endian kodeketa, indize-gakuekin eta erabilera antzekoetarako berrabilgai.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: zabalera arteko bikoizketak; muga kanpokoa `OutOfRange` ematen du.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: mota konkretuak.
