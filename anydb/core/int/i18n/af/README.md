# anydb_int

Die vaste-breedte-hele getalle-kern wat deur die anydb-enjin gedeel word.

Beslaan `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` en `u128`. Alle operasies word nagegaan: oorloop, deling deur nul en ongeldige verskuiwing lewer elk 'n verskillende fout.

Die naam van die verpakk-tipes word volgens die bitbreedte bepaal; `Int16` dui 'n 16-bis-getekende hele getal aan. In SQL-dialekte word `int2`, `int4` en `int8` volgens die aantal grepe benoem, wat verskil van hierdie module se benoeming volgens bitbreedte—let hierop wanneer jy tussen lae mapp.

Geen eksterne uitvoertyd-afhanklikhede nie; gebou met `#![no_std]`. Desimale formatering gebruik 'n stapelbuffer, en die uitvoerdoelworder word deur die aanroeper aangedui.

## Gebruik

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Lewer `None` by oorloop; `try_*` bewaar die spesifieke foutrede.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binêre kodeering/ontkodeering gebruik 'n vaste-breedte-big-endian-formaat.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Desimale teks word deur `Display` uitgevoer; die onderliggende stapelbuffer word hergebruik.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: Kontroleerde rekenkundige operasies, bitoperasies, verskuiwingsoperasies en teks/binêre kodeering en ontkodeering wat deur alle tien breedtes gedeel word.
- `checked_*`: Lewer `None` by oorloop of deling deur nul, in ooreenstemming met die standaardbibliotheek se gedrag.
- `try_*`: Optelling, aftrekking, vermenigvuldiging, deling en modulo lewer `ExtIntError`, en onderskei tussen `OutOfRange` en `DivisionByZero`.
- `parse_text`: Desimale ontleding met opsionele teken; ongetekende tipes verwerp 'n minteken, en ASCII-leespasie aan die begin en einde word geïgnoreer.
- `ExtIntError`: `InvalidInput` (teks met 'n ongeldige formaat), `OutOfRange` (buite die bereik), `DivisionByZero` (deling deur nul), `InvalidShift` (ongeldige verskuiwing) en `BufferTooSmall` (teikenbuffer te klein).
- `encode_be` / `decode_be`: Vaste-breedte-big-endian-baitkodeering/-ontkodeering; lewer 'n fout by lengte-onooreenstemming.
- `encode_memcmp` / `decode_memcmp`: Volgordebehoudende big-endian-kodeering, herbruikbaar vir indeksleutels en soortgelyke gebruikgevalle.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Omskakeling tussen breedtes; lewer `OutOfRange` by buite-bereik.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrete tipes.
