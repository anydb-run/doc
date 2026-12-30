# anydb_int

anydb dvigini tomonidan umumiy ishlatiladigan musbat kenglikli butun sonlar yadrosi.

`i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` va `u128` turlarini qamrab oladi. Barcha amallar tekshirilgan: overflow, nolga bo'lish va noto'g'ri siljitish har biri alohida xatoni qaytaradi.

Wraper turlari nomlari bit kengligi bo'yicha atalgan; `Int16` 16-bitli belgili butun sonni bildiradi. SQL dialektlarida `int2`, `int4` va `int8` bayt soni bo'yicha atalgan bo'lib, bu modulning bit kengligi nomlash usulidan farq qiladi — qatlamlararo xaritalashda shu farqqa e'tibor bering.

Tashqi runtime bog'liqlik yo'q; `#![no_std]` bilan yig'iladi. O'nlik formatlash stack buferidan foydalanadi, chiqish manzili chaqiruvchi tomonidan belgilanadi.

## Ishlatish

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Overflow bo'lganda None qaytariladi; try_* aniq xatob sababini saqlab qoladi.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Ikkilik kodlash/dekodlash musbat kenglikli big-endian formatidan foydalanadi.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // O'nlik matn Display orqali chiqariladi, pastki qatlamda stack buferi qayta ishlatiladi.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: barcha o'nta kenglik uchun umumiy tekshiruvli arifmetik amallar, bit amallari, siljitish operatsiyalari hamda matn/ikkiлик kodlash va dekodlash.
- `checked_*`: overflow yoki nolga bo'lishda `None` qaytariladi, standart kutubxona davrlanishi bilan mos.
- `try_*`: qo'shish, ayirish, ko'paytirish, bo'lish va qoldiqlash `ExtIntError` qaytaradi va `OutOfRange` bilan `DivisionByZero`'ni farqlaydi.
- `parse_text`: o'nlik parslash, ixtiyoriy belgini qo'llab-quvvatlaydi; belgisiz turlar manfus belgini rad etadi, bosh va oxidagi bo'sh joylar e'tiborsiz qoldiriladi.
- `ExtIntError`: `InvalidInput` (noto'g'ri formatlangan matn), `OutOfRange` (oraliqdan tashqarida), `DivisionByZero` (nolga bo'lish), `InvalidShift` (noto'g'ri siljitish) va `BufferTooSmall` (maqsad buferi juda kichik).
- `encode_be` / `decode_be`: musbat kenglikli big-endian bayt kodlash/dekodlash; uzunlik mos kelmasa xato qaytariladi.
- `encode_memcmp` / `decode_memcmp`: tartibni saqlaydigan big-endian kodlash, indeks kalitlari va o'xshash holatlarda qayta ishlatish mumkin.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: kengliklararo konversiya; oraliqdan chiqqanda `OutOfRange` qaytariladi.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: aniq tiplar.
