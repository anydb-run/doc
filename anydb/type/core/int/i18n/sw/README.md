# anydb_int

Kiini cha nambari kamili zenye upana thabiti kinachoshirikiwa na injini ya anydb.

Hujumuisha `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` na `u128`. Operesheni zote hupimwa: kuzidi uwezo, kugawanya kwa sifuri na uhamishaji usio halali kila moja hurudisha hitilafu tofauti.

Majina ya aina za vifungashio hutegemea upana wa biti; `Int16` inamaanisha nambari kamili yenye alama ya biti 16. Katika dialekta za SQL, `int2`, `int4` na `int8` hutegemea idadi ya baiti, tofauti na mfumo wa upana wa biti wa moduli hii—tofauti hii inapaswa kuzingatiwa wakati wa kuunganisha tabaka.

Haina utegemezi wowote wa nje wa wakati wa utekelezaji; inajengwa kwa kutumia `#![no_std]`. Ufomati wa decimali hutumia kumbukumbu ya staki, huku lengo la toleo likibainishwa na mteule.

## Matumizi

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Hurudisha None wakati wa kuzidi uwezo; try_* huhifadhi sababu halisi ya hitilafu.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Ufichuaji/ufichuzi wa binari hutumia fomati ya big-endian yenye upana thabiti.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Maandishi ya decimali hutolewa kupitia Display, huku chini kumbukumbu ya staki ikitumiwa tena.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: Operesheni za hisabi zenye uchunguzi, operesheni za biti, uhamishaji, pamoja na ufichuaji/ufichuzi wa maandishi/binari zinazoshirikiwa na upana wote kumi.
- `checked_*`: Hurudisha `None` wakati wa kuzidi uwezo au kugawanya kwa sifuri, sawa na tabia ya maktaba sanifu.
- `try_*`: Kujumlisha, kutoa, kuzidisha, kugawanya na kubaki hurudisha `ExtIntError` na kutofautisha kati ya `OutOfRange` na `DivisionByZero`.
- `parse_text`: Ufichuzi wa decimali unaounga mkono ishara hiari; aina zisizo na alama hukataa ishara hasi, na nafasi tupu za ASCII mwanzoni na mwishoni hupuuzwa.
- `ExtIntError`: `InvalidInput` (maandishi yenye muundo usio sahihi), `OutOfRange` (nje ya upeo), `DivisionByZero` (kugawanya kwa sifuri), `InvalidShift` (uhamishaji usio halali) na `BufferTooSmall` (kumbukumbu ya lengo ni ndogo mno).
- `encode_be` / `decode_be`: Ufichuaji/ufichuzi wa baiti ya big-endian yenye upana thabiti; hitilafu hurudishwa wakati urefu haulingani.
- `encode_memcmp` / `decode_memcmp`: Ufichuaji wa big-endian unaoendeleza mpangilio, unaoweza kutumiwa tena kwa ufunguo wa fahirisi na hali zinazofanana.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Ubadilishaji kati ya upana tofauti; `OutOfRange` hurudishwa wakati iko nje ya upeo.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: aina halisi.
