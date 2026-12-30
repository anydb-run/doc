# vacuum_filter

Dinamik Vacuum Filter — yuqori yuk ostida yozish, so'rov va o'chirishni qo'llab-quvvatlaydi; `no_std` hamda ko'chma vektorlash ssenariylari uchun mo'ljallangan.

Wang & Zhou (VLDB) tomonidan taklif etilgan Alternate Range manzillash va simmetrik involyutsion akslantirishiga asoslanadi; lokallikni saqlab qolgan holda yuqori o'rinlar band qilish darajasini ta'minlaydi. Haydov zanjiri chegaradan oshganda barcha almashtirishlar teskari tartibda qaytariladi va `Error::Full` qaytariladi; shu tariqa yozilgan kalitlarning yo'qolmasligi kafolatlanadi.

`Vf8` va `Vf16` — turli imzo kengliklarini taklif etadi; ikkalasida ham `unsafe` ishlamasdan vektorli kovak moslash yadrosi o'rnatilgan. `no_std` muhitida avtomatik ravishda maqsad platforma bazaviy orqa qismi ishlatiladi.

${ ./bench.md }

## Ishlatish

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Bir kalitni o'chiradi; qolgan yozilgan kalitlar hamon qo'lda kiritilishi mumkin bo'lib qoladi.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Ommaviy so'rovda oldindan hisoblangan gash qiymatlaridan qayta foydalanadi va chigallangan vektorli moslashtirishdan foydalanadi.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 noto'g'ri musbat natijalar ehtimolini kamaytiradi; interfeysi Vf8 bilan simmetrik bo'lib qoladi.
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## Interfeys

`Vf8` va `Vf16` simmetrik usullar to'plamini taqdim etadi:

- `with_capacity(item_n)`: maqsadli sig'imga muvofiq kovaklar massivini ajratadi; bo'sh va o'ta kichik sig'im chegaralarini avtomatik ishlaydi.
- `insert_hash(hash)` / `insert_key(key)`: oldindan hisoblangan gash qiymatini yoki asl kalitni yozadi; haydov chegarasidan oshganda to'liq qaytaradi va `Error::Full` qaytaradi.
- `contains_hash(hash)` / `contains_key(key)`: asosiy va zaxira kovaklardagi imzo o'rinlarini parallel moslashtiradi.
- `contains_batch(hash_li, out)`: kirish va chiqish kesimlarining umumiy prefiksi asosida ommaviy so'rov bajaradi.
- `delete_hash(hash)` / `delete_key(key)`: mos keladigan imzo nusxasini o'chiradi; o'chirish muvaffaqiyatli yoki yo'qligini qaytaradi.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: joriy holatni hamda imzolar saqlash xarajatini o'qiydi.
- `clear()`: barcha o'rinlarni tozalaydi, ajratilgan xotirani saqlab qoladi.

## Xatolik turlari

- `Error::Full`: haydov chegarasiga yetgani sababli kiritishni davom ettirishning iloji yo'q; barcha qaytarishlar bajarilgan.
- `Error::CapacityOverflow`: sig'im hisobi manzilash mumkin bo'lgan xotira doirasidan oshib ketgan.

## Xususiyatlar va bog'liqliklar

Standart ravishda `std` xususiyati yoqiladi va bu ish vaqtida vektor ko'rsatmalarini tanlab berishni ochadi; standart xususiyatlar o'chirilganda faqat `alloc` ga bog'liqlik saqlanadi.

- [ihash](https://crates.io/crates/ihash): asl kalitlar uchun gash hisoblash.
- [fearless_simd](https://crates.io/crates/fearless_simd): xavfsiz va ko'chma vektorli moslashtirish.
