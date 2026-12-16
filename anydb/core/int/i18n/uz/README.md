# anydb_int

O'zgarmas kenglikdagi butun sonlar yadrosi anydb mexanizmi tomonidan birgalikda ishlatiladi.

`i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` va `u128` ni qamrab oladi. Barcha amallar tekshiriladi: oshib ketish, nolga bo'lish va noto'g'ri siljitishlar har biri alohida xatoni qaytaradi.

Qo'shimcha tur nomlari bit kengligiga asoslanadi; `Int16` — 16-bitli ishorali butun son. SQL dialektlarida `int2`, `int4` va `int8` bayt soniga ko'ra nomlanadi, bu esa ushbu modulning bit kengligiga asoslangan nomlanishidan farq qiladi — qatlamlar o'rtasida moslashtirishda bu farqni hisobga oling.

Tashqi runtime bog'liqliklari yo'q; `#![no_std]` bilan yozilgan. O'nlik formatlash stak buferidan foydalanadi, chiqish manbasi esa chaqiruvchi tomonidan tanlanadi.

## Foydalanish

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Oshib ketishda None qaytariladi; try_* aniq sababni saqlab qoladi.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Ikkilik kodlash/dekodlash o'zgarmas kenglikdagi katta-endian formatidan foydalanadi.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // O'nlik matn Display orqali chiqariladi, ichida stak buferi qayta ishlatiladi.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: barcha o'nta kenglik uchun umumiy tekshirilgan arifmetika, bit darajasidagi amallar, siljitishlar hamda matn/ikkilik kodlash/dekodlash.
- `checked_*`: oshib ketish yoki nolga bo'lishda `None` qaytariladi, standart kutubxona bilan mos ravishda.
- `try_*`: qo'shish, ayirish, ko'paytirish, bo'lish va qoldiq `ExtIntError` qaytaradi, `OutOfRange` va `DivisionByZero` farqlanadi.
- `parse_text`: o'nlik matnni tahlil qilish, ixtiyoriy ishora bilan; ishorasiz turlar minus belgisini rad etadi, boshidagi va oxiridagi ASCII bo'shliqlar esa e'tiborga olinmaydi.
- `ExtIntError`: `InvalidInput` (noto'g'ri shakldagi matn), `OutOfRange` (doiradan tashqari), `DivisionByZero` (nolga bo'lish), `InvalidShift` (noto'g'ri siljitish) va `BufferTooSmall` (manba buferi juda kichik).
- `encode_be` / `decode_be`: o'zgarmas kenglikdagi katta-endian bayt kodlash/dekodlash; uzunlik mos kelmasa, xato qaytariladi.
- `encode_memcmp` / `decode_memcmp`: tartibni saqlaydigan katta-endian kod
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: turli kenglikdagi konversiyalar; diapazon tashqarisida `OutOfRange` qaytariladi.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: aniq tiplar.
