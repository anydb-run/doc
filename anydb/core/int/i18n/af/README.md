# anydb_int

Die gedeelde vaste-breedte-heeltal-kern vir die anydb-enjin.

Oorskry `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, `u128`. Alle bewerings word gemonitor: oorloop, deling deur nul en ongeldige verskuiwing lewer onderskeidelik duidelike foute.

Omhultipe word volgens bitbreedte benoem; `Int16` is ’n 16-bis getekende heelgetal. In SQL-dialekte word `int2`, `int4` en `int8` volgens grepetaal benoem, wat verskil van hierdie module se bitbreedtebenaming; let daarop by tussenlaagemapping.

Geen eksterne uittydsafhanklikhede nie; gebruik `#![no_std]`. Desimale formatering gebruik ’n stakbuffer; die uitdoelwit word deur die aanroeper bepaal.

## Gebruik

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Oorloop lewer None; try_* behou die spesifieke rede.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binêre kodeer- en ontkodeering is vaste groot-einde.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Desimale teks word via Display uitgevoer; die onderlaag hergebruik die stakbuffer.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Koppelvlak

- `ExtInt`: gedeelde gemonitorde rekenkundige bewerings, bitbewerings, verskuiwings, asook teks- en binêre kodeer- en ontkodeering vir al tien breedtes.
- `checked_*`: lewer `None` by oorloop of deling deur nul, ooreenkomstig die standaardbiblioteek.
- `try_*`: optelling, aftrekking, vermenigvuldiging, deling en res lewer `ExtIntError`, met onderskeid tussen `OutOfRange` en `DivisionByZero`.
- `parse_text`: ontleed desimale getalle en ondersteun ’n opsionele plus- of minteken; ongetekende tipes weier ’n minteken, en ASCII-leer tekens aan begin en einde word geïgnoreer.
- `ExtIntError`: `InvalidInput` (ongeldige teks), `OutOfRange` (buite bereik), `DivisionByZero`, `InvalidShift` en `BufferTooSmall` (doelbuffer onvoldoende).
- `encode_be` / `decode_be`: kodeer en ontkodeer vaste groot-einde grepe; ’n lengte-ooreenstemmingsfout word teruggegee as die lengtes nie pas nie.
- `encode_memcmp` / `decode_memcmp`: volgordebewarende groot-einde-kodering, herbruikbaar vir scenario’s soos indeks sleutels.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: skakel tussen breedtes; oorloop lewer `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: die spesifieke tipes.
