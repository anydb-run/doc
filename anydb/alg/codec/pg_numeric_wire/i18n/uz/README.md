# O‘nlik sonlarni ikkilik kodlash va dekodlash

PostgreSQL’ning ikkilik son formati bilan o‘nlik koeffitsiyentlar o‘rtasida o‘zgartirish. Faqat maydon mazmunini o‘qish va yozish bilan shug‘ullanadi, uzunlik prefiksini chaqiruvchi tomon ishlaydi. Odatdagi butun sonli koeffitsiyentlar to‘g‘ridan-to‘g‘ri stekda guruhlanadi, dekodlash kirish ma’lumotlaridan foydalanadi, faqat butun sonlar diapazonidan oshganda o‘nlik satr tuziladi.

Bu paket `NUMERIC` bilan ishlaydi. Sana, vaqt va oraliqlarni ayni ish maydonidagi [pg_temporal_wire](../../../pg_temporal_wire) ishlaydi. Ma’lumotlar bazasi turlarini o‘zgartirish va protokol xatolarini aks ettirish `db/pg/proto` da qoladi.

## Ishlatish

```rust
use pg_numeric_wire::Numeric;

fn main() {
  let mut buf = Vec::new();
  Numeric::write_i128(&mut buf, -12345, 2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(-12345, 2));
  buf.clear();
  Numeric::write_coefficient(&mut buf, "123", -2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(12300, 0));
}
```

Koeffitsiyentni o‘nning manfiy ko‘rsatkich darajasiga ko‘paytirib, haqiqiy qiymat olinadi. `write_i128` manfiy bo‘lmagan ko‘rsatkichni qabul qiladi, `write_coefficient` esa ixtiyoriy musbat yoki manfiy belgili o‘nlik butun son satrini qabul qiladi hamda manfiy ko‘rsatkichni ham qo‘llab-quvvatlaydi. `Special::write` son emaslik yoki musbat/manfiy cheksizlikni yozadi. Yozish mavjud buferga qo‘shiladi, parametrlar nojo‘ya bo‘lsa, avvalgi mazmun saqlanib qoladi.

`Numeric::decode` butun ma’lumotlar to‘plamini tekshirib, butun koeffitsiyent va ko‘rsatkichni, aniq o‘nlik matnni yoki maxsus qiymatni qaytaradi. Ko‘rsatiladigan ko‘rsatkich eng ko‘pi bilan 16383 bo‘lib, vazni belgili qisqa butun son, guruhlar soni esa belgisiz qisqa butun son hisoblanadi. Ortiqcha baytlar, nojo‘ya guruhlar va ko‘rsatiladigan aniqlikdan oshgan noldan farqli raqamlarning barchasi xatoga olib keladi.
