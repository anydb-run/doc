# Oqimli takrorlanmagan hisoblash

`sampled_ndv` tekis taqsimotdagi 64 bitli xeshlarni qabul qilib, sig'im chegarasigacha namunalarni saqlaydi. Ziyonlar, indeks kalitlari yoki hodisa turlari bo'yicha parcha statistikasi uchun mos.

## Foydalanish

Ikki parchada qisman bir xil kalitlar mavjud. Birlashtirishdan so'ng har bir xesh faqat bir marta hisoblanadi.

```rust
use sampled_ndv::Sketch;

fn main() {
  let mut left = Sketch::<1024>::default();
  let mut right = Sketch::<1024>::default();
  for key in 0_u64..500 {
    left.insert(ihash::hash64(&key.to_le_bytes()));
  }
  for key in 250_u64..750 {
    right.insert(ihash::hash64(&key.to_le_bytes()));
  }
  left.merge(&right);
  assert_eq!(left.ndv(), 750);
}
```

## Aniqlik va birlashtirish

Birinchi marta sig'imdan oshgunga qadar natija farqli xeshlar soniga teng. Xesh to'qnashuvi turli kalitlarni birlashtiradi. Chegaradan oshgandan so'ng, pastki bitlardagi ketma-ket nollarga talab bosqichma-bosqich oshiriladi va baza saqlangan soni samplash stavkasining teskari qiymatiga ko'paytirib baholanadi. Sig'im juda kichik bo'lsa, namunalar bo'sh bo'lishi va natija nolga teng bo'lishi mumkin. Ortib boruvchi raqamlarni to'g'ridan-to'g'ri kiritmang.

Parchalar bir xil sig'im, kalit kodlash, xesh algoritmi va urug'dan foydalanadi. `merge` qat'iyroq samplash shartini olib, keyin takrorlanmagan hisoblaydi. Bir xil namunani qayta-qayta birlashtirish qo'shimcha hisobga olib kelmaydi.

`mask()` va `sample()` orqali holatni saqlang; iteratsiya tartibi aniq bo'lmagan. `Sketch::restore` uzluksiz bo'lmagan pastki bitlar maskasini, takror xeshlarni, samplash shartlarini qondaymagan xeshlarni va sig'imi oshgan snapshotlarni rad etadi. Chaqiruvchi algorit, urug' va sig'imni yozib qolishdan javobgar.
