# Teng chuqurlikli gistogramma

`equi_depth` sonli namunalarni tartiblangan kovaklarga siqib, bitta nuqta zichligi, oraliq ulushi va birlashtirilgan fragmentlar statistikasini baholash uchun ishlatiladi. Har bir kovak yuqori chegarasi va sonini qayd etadi, gistogramma esa alohida minimal qiymatni saqlaydi.

## Fragmentlarni birlashtirish

```rust
use core::num::NonZeroUsize;
use equi_depth::{Error, Histogram};

fn main() -> Result<(), Error> {
  let limit = NonZeroUsize::new(4).unwrap();
  let a = Histogram::from_sorted(&[1.0, 2.0, 3.0], limit);
  let b = Histogram::build(vec![4.0, 2.0, 2.0], limit);
  let hist = a.merge(&b, limit)?;
  assert_eq!(hist.total(), 6);
  assert_eq!(hist.lower(), Some(1.0));
  Ok(())
}
```

## Tanlanadigan interfeys

- `build` tartiblanmagan namunalarni qabul qiladi, chekli bo'lmagan qiymatlarni olib tashlagach, ularni joyida tartiblaydi. `from_sorted` avvaldan o'sish tartibida joylashtirilgan chekli namunalardan foydalanadi. Bir xil yuqori chegaralarga ega kovaklar birlashtiriladi, shu sababli amaldagi kovaklar soni yuqori chegara dan kam bo'lishi mumkin.
- `merge` ikkita kursordan foydalanib, yuqori chegaralar bo'yicha ketma-ket ilgarilaydi. Kovak ichida jami sonni tekis taqsimot asosida baholaydi, so'ng qo'shni kovaklar o'rtasidagi farqni hisoblaydi. Birlashtirish vaqti kirish kovaklari soniga chiziqli ravishda bog'liq bo'lib, faqat natija uchun joy ajratiladi. Umumiy son o'zgarmaydi; kovaklarni qayta taqsimlash aniqlikni yo'qotishga olib keladi, birlashtirish tartibi esa taqsimotga ta'sir ko'rsatishi mumkin.
- `selectivity_eq` son qaysi kovakka tegishli ekanini ikkilik qidiruv orqali aniqlaydi. Bitta nuqtali kovak faqat o'sha nuqtaga mos keladi, doiradan tashqarida esa chekka kovakning zichligidan foydalaniladi. `selectivity_range` yopiq oraliq qamrab oladigan ulushni baholaydi; yetishmayotgan uchi cheksizlikni bildiradi.
- `lower()` va `bucket_li()` yordamida minimal qiymat hamda kovaklarni o'qish mumkin. Bo'sh gistogramma `Histogram::default()` orqali yaratiladi. Bo'sh bo'lmagan gistogrammani tiklashda `restore` yuqori chegaralarning o'sib borishini, sonlarning musbatligini va umumiy miqdorning oshib ketmasligini tekshiradi.
