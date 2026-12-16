# anydb_int

'n Gedeelde vaste-breedte-heelgetalkern wat deur die anydb-enjin gebruik word.

Dek `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` en `u128`. Alle bewerkinge word nagegaan: oorloop, deling deur nul en ongeldige verskuiwings lewer elk 'n afsonderlike fout.

Die name van die omhul-tipes volg die bitbreedte; `Int16` is 'n 16-bis-geëtiketteerde heelgetal. In SQL-dialekte word `int2`, `int4` en `int8` volgens die aantal grepe benoem, wat verskil van hierdie module se benaming volgens bitbreedte—hou hierdie onderskeid in gedagte wanneer jy tussen lae oorskakel.

Geen eksterne tydkragafhanklikhede nie; gebou met `#![no_std]`. Desimale formatering gebruik 'n stapelbuffer, en die roeper kies die uitvoerbestemming.

## Gebruik

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Oorloop lewer None; try_* behou die spesifieke rede.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binêre kodeer/ontkodeer gebruik vaste-breedte-groot-einde.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Desimale teks word via Display uitgevoer, terwyl 'n stapelbuffer onderhuids hergebruik word.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: nagegaarde rekenkunde, bitgewyse bewerkinge, verskuiwings en teks-/binêre kodeer/ontkodeer wat oor al tien breedtes gedeel word.
- `checked_*`: lewer `None` by oorloop of deling deur nul, ooreenstemmend met die standaardbiblioteek.
- `try_*`: optelling, aftrekking, vermenigvuldiging, deling en res lewer `ExtIntError`, en onderskei `OutOfRange` van `DivisionByZero`.
- `parse_text`: desimale ontleding met 'n opsionele teken; ongetekende tipes verwerp 'n minteken, en voorafgaande/agterafgaande ASCII-leegtekens word geïgnoreer.
- `ExtIntError`: `InvalidInput` (sleg gevormde teks), `OutOfRange` (buite die bereik), `DivisionByZero`, `InvalidShift` en `BufferTooSmall` (bestemmingsbuffer te klein).
- `encode_be` / `decode_be`: vaste-breedte-groot-einde-baankodeer/ontkodeer; 'n lengte-ontkoppeling lewer 'n fout.
- `encode_memcmp` / `decode_memcmp`: ordebehoudende groot-einde-kodering, herbruikbaar vir indekse-sleutels en soortgelyke toepassinggevalle.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: oorskakelings tussen breedtes; buite-bereik lewer `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrete tipes.
