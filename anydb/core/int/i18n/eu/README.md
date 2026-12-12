# anydb_int

anydb motorrek partekatutako zabalera finkoko zenbaki osoen nukleoa.

`i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` eta `u128` ordezten du. Eragiketa guztiek egiaztapenak dute: gaindizketak, zerorengatik zatitzeak eta desplazamendu baliogabeek, hurrenez hurren, akats argiak itzultzen dituzte.

Mota-zaindarien izenak bit-zabaleraren arabera ematen dira: `Int16` 16 biteko zenbaki sinaduna da. SQL dialektoetako `int2`, `int4` eta `int8` byte-kopuruaren arabera izendatzen dira, eta ez dute moduluko bit-zabaleraren araberekiko izenarekin bat egiten; geruza arteko mapaketan, bereizita hartu behar dira.

Ez du kanpoko exekuzio-denborako mendekorik; `#![no_std]` erabiltzen du. Hamartar formatuak pilako bufer baten bidez egiten dira, eta irteera-helburua deitzaileak zehazten du.

## Erabilera

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Gaindizketak None itzultzen du; try_* funtzioek kausa zehatza gordetzen dute.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Kodeketa eta deskodeketa binarioak zabalera finkoko big-endian moduan egiten dira.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Testu hamartarra Display bidez ateratzen da, eta azpian pilako bufera berrerabiltzen du.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Interfazeak

- `ExtInt`: hamar zabalera guztietarako erabiltzen diren egiaztapen-eragiketak, bit-eragiketak, desplazamenduak, testu- eta binario-kodeketa.
- `checked_*`: gaindizketa edo zerorengatik zatitzea gertatuz gero `None` itzultzen du; estandar-liburutegiaren antzera.
- `try_*`: gehiketa, kenketa, biderkadura, zatiketa eta geruza-eragiketak `ExtIntError` itzultzen dute, `OutOfRange` eta `DivisionByZero` bereiziz.
- `parse_text`: hamartarretako analisia; positibo- edo negatibo-zeinua aukeran onartzen du. Motak sinadurik gabeek negatibo-zeinua baztertzen dute, eta hasierako eta amaierako ASCII zuriak baztertzen dira.
- `ExtIntError`: `InvalidInput` (testu baliogabea), `OutOfRange` (mugatik kanpo), `DivisionByZero`, `InvalidShift` eta `BufferTooSmall` (helburuko bufera txikiegia).
- `encode_be` / `decode_be`: zabalera finkoko big-endian byteen kodeketa eta deskodeketa; luzerak bat ez badatoz, akatsa itzultzen dute.
- `encode_memcmp` / `decode_memcmp`: ordena mantendutako big-endian kodeketa; indize-klabeak eta antzeko erabilpenetarako berrerabilgarria.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: zabalera desberdinen arteko bihurketak; mugatik kanpo geratuz gero, `OutOfRange` itzultzen dute.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128` eta `Uint128`: mota zehatzak.
