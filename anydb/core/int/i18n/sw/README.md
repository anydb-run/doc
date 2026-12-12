# anydb_int

Kiini cha inta za upana thabiti kinachoshirikiwa na injini zote za anydb.

Hufunika `i8`、`u8`、`i16`、`u16`、`i32`、`u32`、`i64`、`u64`、`i128`、`u128`. Operesheni zote hufanywa na ukaguzi: kuzidi uwezo, kugawanya kwa sifuri, na uhamishaji usio halali hurejesha hitilafu wazi zuri.

Majina ya aina zilizofungashwa hutegemea upana wa biti; `Int16` ni namba yenye alama ya biti 16. Katika dialekta za SQL, `int2`、`int4` na `int8` hutegemea idadi ya baiti, tofauti na majina ya upana wa biti katika moduli hii; tahadhari wakati wa uwasimu kati ya tabaka.

Haina utegemezi wowote wa nje wa wakati wa utekelezaji, hutumia `#![no_std]`. Uandikishaji wa namba za kimsingi hutumia kumbukumbu ya staki; lengo la tokeo likiamuliwa na mshughulikia.

## Matumizi

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Kuzidi uwezo hurejesha None; try_* hushikilia sababu mahususi.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Ukodishaji na udekodishaji wa binari hutumia upana thabiti na utaratibu wa baiti bora.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Maandishi ya kimsingi hutolewa kupitia Display; kiwango cha chini hutumia tena kumbukumbu ya staki.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Kiolesura

- `ExtInt`: Operesheni za ukaguzi zinazoshirikiwa na upana kumi wote, operesheni za biti, uhamishaji, na uandikishaji na udekodishaji wa maandishi na binari.
- `checked_*`: Kuzidi uwezo au kugawanya kwa sifuri hurejesha `None`, sawa na maktaba sanifu.
- `try_*`: Kuongeza, kutoa, kuzidisha, kugawanya na kuchukua baki hurejesha `ExtIntError`, huku kutofautisha kati ya `OutOfRange` na `DivisionByZero`.
- `parse_text`: Uchanganuzi wa namba za kimsingi, unaothubutu ishara hiari ya chanya au hasi; aina zisizo na alama zikataa ishara ya hasi, na nafasi za ASCII mwanzoni na mwishoni hupuuzwa.
- `ExtIntError`: `InvalidInput` (maandishi yasiyo halali)、`OutOfRange` (namba iliyozidi mipaka)、`DivisionByZero`、`InvalidShift` na `BufferTooSmall` (kumbukumbu ya lengo haitoshi).
- `encode_be` / `decode_be`: Ukodishaji na udekodishaji wa baiti za upana thabiti na utaratibu wa baiti bora; urefu usiolingana hurejesha hitilafu.
- `encode_memcmp` / `decode_memcmp`: Ukodishaji wa utaratibu wa baiti bora unaolinganisha mpangilio, unaoendelea kutumiwa katika mazingira kama vile ufunguo wa fahirisi.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Ubadilishaji kati ya upana tofauti; namba iliyozidi mipaka hurejesha `OutOfRange`.
- `Int8`、`Uint8`、`Int16`、`Uint16`、`Int32`、`Uint32`、`Int64`、`Uint64`、`Int128`、`Uint128`: Aina mahususi.
