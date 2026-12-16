# anydb_int

Kiini cha nambari kamili zenye upana uliowekwa, kinachoshirikiwa na injini ya anydb.

Hujumuisha `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, na `u128`. Shughuli zote hupimwa: kupindukia, kugawanya kwa sifuri, na uhamishaji usio halali kila moja hurudisha hitilafu tofauti.

Majina ya aina za vifuniko hufuata upana wa biti; `Int16` ni nambari kamili yenye ishara ya biti 16. Katika dialekti za SQL, `int2`, `int4`, na `int8` hupewa majina kulingana na idadi ya baiti, tofauti na uainishaji wa upana wa biti wa moduli hii—kumbuka tofauti hiyo unapopanga kati ya tabaka.

Haina utegemezi wowote wa nje wa muda wa utekelezaji; imeundwa kwa `#![no_std]`. Uundaji wa desimali hutumia bufferi ya msimamo, huku mahali pa kutoa matokeo yakichaguliwa na maitaji.

## Matumizi

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Kupindukia hurudisha None; try_* hudumisha sababu mahususi.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Uandikishaji/utafuzi wa binari hutumia big-endian wenye upana uliowekwa.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Maandishi ya desimali hutolewa kupitia Display, huku bufferi ya msimamo ikikatumika tena chini yake.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: hesabu zilizopimwa, shughuli za biti, uhamishaji, na uandikishaji/utafuzi wa maandishi/binari zinazoshirikiwa katika upana wote kumi.
- `checked_*`: hurudisha `None` inapotokea kupindukia au kugawanya kwa sifuri, kufuata mfumo wa maktaba sanifu.
- `try_*`: kuongeza, kutoa, kuzidisha, kugawanya, na kushusha hurudisha `ExtIntError`, huku zikitofautisha `OutOfRange` na `DivisionByZero`.
- `parse_text`: utafuzi wa desimali wenye ishara hiari; aina zisizo na ishara hukataa ishara ya hasi, na nafasi za ziada za ASCII mwanzoni na mwishoni hupuuzwa.
- `ExtIntError`: `InvalidInput` (maandishi yaliyopangwa vibaya), `OutOfRange` (namba iliyopita kikomo), `DivisionByZero`, `InvalidShift`, na `BufferTooSmall` (bufferi ya malengo ilikuwa ndogo mno).
- `encode_be` / `decode_be`: uandikishaji/utafuzi wa baiti wa big-endian wenye upana uliowekwa; kutolingana kwa urefu hurudisha hitilafu.
- `encode_memcmp` / `decode_memcmp`: uandikishaji wa big-endian unaoendeleza mpangilio, unaoweza kutumiwa tena kwa ufunguo wa fahirisi na matumizi yanayofanana.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: ubadilishaji kati ya upana tofauti; namba iliyopita kikomo hurudisha `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: aina halisi.
