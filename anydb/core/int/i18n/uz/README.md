# anydb_int

anydb dvigateli uchun umumiy o'zgarmas uzunlikdagi butun son yadrosi.

`i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, `u128` tiplarini qoplaydi. Barcha amallar tekshiruv bilan bajariladi: oshib ketish, nolga bo'lish va nojo'ya siljitish holatlarida aniq xatolar qaytariladi.

Qadoqlash tiplari bit uzunligiga ko'ra nomlanadi: `Int16` — 16 bitli ishorali son. SQL dialektlaridagi `int2`, `int4`, `int8` bayt soniga ko'ra nomlangan bo'lib, bu modulning bit uzunligiga asoslangan nomlanishidan farq qiladi; qatlamlararo moslashtirishda bu farqni hisobga oling.

Tashqi ish vaqti qaramliklari yo'q, `#![no_std]` ishlatiladi. O'nlik formatlash uchun yig'ma buferdan foydalaniladi, natija manbasini chaqiruvchi tomon belgilaydi.

## Ishlatish

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Oshib ketishda `None` qaytariladi; `try_*` aniq sababni saqlab qoladi.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Ikkilik kodlash va dekodlash o'zgarmas uzunlikdagi katta-end formatda bajariladi.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // O'nlik matn `Display` orqali chiqariladi, pastki qatlamda yig'ma bufer qayta ishlatiladi.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Interfeys

- `ExtInt`: o'nta uzunlik uchun umumiy tekshiruv amallari, bit amallari, siljitish, matn hamda ikkilik kodlash va dekodlash.
- `checked_*`: oshib ketish yoki nolga bo'lishda `None` qaytariladi; standart kutubxonadagi xatti-harakat bilan bir xil.
- `try_*`: qo'shish, ayirish, ko'paytirish, bo'lish va qoldiqni topish amallari `ExtIntError` qaytaradi; `OutOfRange` va `DivisionByZero` farqlanadi.
- `parse_text`: o'nlik sonni talqin qiladi, ixtiyoriy musbat yoki manfiy ishorani qo'llab-quvvatlaydi; ishorasiz tiplar manfiy ishorani qabul qilmaydi, boshidagi va oxiridagi ASCII bo'shliqlar e'tiborga olinmaydi.
- `ExtIntError`: `InvalidInput` (nojo'ya matn), `OutOfRange` (chegara tashqarisida), `DivisionByZero` (nolga bo'lish), `InvalidShift` (nojo'ya siljitish) va `BufferTooSmall` (natija buferi yetarli emas).
- `encode_be` / `decode_be`: o'zgarmas uzunlikdagi katta-end baytlarni kodlash va dekodlash; uzunlik mos kelmasa, xato qaytariladi.
- `encode_memcmp` / `decode_memcmp`: tartibni saqlaydigan katta-end kodlash; indeks kalitlari kabi holatlar uchun qayta ishlatiladi.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: turli uzunliklar o'rtasida o'tkazish; chegaradan tashqarida `OutOfRange` qaytariladi.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: aniq tiplar.
