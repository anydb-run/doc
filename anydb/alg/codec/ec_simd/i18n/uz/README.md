# ec_simd

Obyektlarga yo‘naltirilgan saqlash uchun tizimli Reed–Solomon o‘chirishni tuzatish kodi. Yozish paytida dastlabki ma’lumot fragmentlari saqlanib qoladi, tekshiruv fragmentlari esa yaratiladi. O‘qish so‘rovi disklar oflayn bo‘lib qolganida faqat zarur bayt diapazonini tiklash mumkin. Fonda tuzatish jarayoni barcha yetishmayotgan fragmentlarni bir martada to‘ldirishi mumkin.

## Ishlatish

Fragmentlarni ma’lumot fragmentlari oldinda, tekshiruv fragmentlari orqada bo‘ladigan tartibda uzatish kerak. Misolda `b` ma’lumot fragmenti va `q` tekshiruv fragmenti mavjud emas.

```rust
use ec_simd::{Codec, Result};

fn main() -> Result<()> {
  let codec = Codec::new(3, 2)?;
  let mut a = [0x11; 4096];
  let b = [0x22; 4096];
  let mut c = [0x44; 4096];
  let mut p = [0; 4096];
  let mut q = [0; 4096];
  codec.encode(&[&a, &b, &c], &mut [&mut p, &mut q])?;

  // Pasaytirilgan o‘qish faqat so‘ralgan diapazonni tiklaydi va yetishmayotgan tekshiruv fragmentlarini o‘tkazib yuboradi.
  let mut out = [0; 512];
  let present = [true, false, true, true, false];
  codec.reconstruct_data(
    &mut [
      &mut a[512..1024],
      &mut out,
      &mut c[512..1024],
      &mut p[512..1024],
      &mut [],
    ],
    &present,
  )?;
  assert_eq!(out, b[512..1024]);

  // Fonda tuzatish ikkala fragmentni to‘ldiradi.
  let mut data = [0; 4096];
  let mut parity = [0; 4096];
  codec.reconstruct(
    &mut [&mut a, &mut data, &mut c, &mut p, &mut parity],
    &present,
  )?;
  assert_eq!(data, b);
  assert_eq!(parity, q);
  Ok(())
}
```

## Yozish va o‘qish

- `Codec::new(k, p)` ma’lumot fragmentlari va tekshiruv fragmentlari sonini belgilaydi; ularning har ikkisi musbat son bo‘lib, yig‘indisi 255 dan oshmasligi kerak. Instansni turli tasmalar bo‘ylab qayta ishlatish mumkin.
- `encode` barcha fragmentlar bir xil uzunlikda bo‘lishini talab qiladi. Oxirgi tasma to‘liq to‘ldirilmasa, chaqiruvchi uni to‘ldirib, dastlabki uzunlikni qayd etadi.
- `reconstruct_data` pasaytirilgan o‘qish uchun ishlatiladi. Barcha mavjud fragmentlar va maqsadli bufer fragment ichidagi bir xil diapazonni qamrab olishi kerak. O‘qilmagan yoki tekshiruvi muvaffaqiyatsiz bo‘lgan fragmentlar `false` deb belgilanadi. Tiklanishi talab etilmaydigan yetishmayotgan fragmentlar uchun bo‘sh slice uzatiladi, tekshiruv fragmentlari esa o‘zgartirilmasdan qoladi.
- `reconstruct` tuzatish uchun ishlatiladi; barcha yetishmayotgan fragmentlar uchun bir xil uzunlikdagi yoziladigan buferlar taqdim etilishi kerak. Yetishmayotgan fragmentlar umumiy soni `p` dan oshsa, ikkala tiklash interfeysi ham `TooManyMissing` qaytaradi.

O‘chirishni tuzatish kodi noto‘g‘ridan-to‘g‘ri mavjud deb belgilangan nosog‘lom fragmentlarni aniqlay olmaydi. O‘qish paytida avval fragmentning tekshiruv yig‘indisi tekshiriladi; diapazonli o‘qish tegishli tekshiruv birliklarini ham qamrab olishi kerak.

## Saqlash formati

GF(2⁸) ishlatiladi, dastlabki ko‘phad esa `0x11d`. `j` ma’lumot ustunining koordinatasi `z = p + j`, `i` tekshiruv qatorining koeffitsiyenti esa `z / (i XOR z)` bo‘ladi; bo‘lish chekli maydonda bajariladi, qatorlar va ustunlar esa nol dan boshlanadi.

Birinchi tekshiruv fragmenti barcha ma’lumot fragmentlarining XOR natijasidir. Bu format normalashtirilmagan eski tekshiruv fragmentlari bilan mos kelmaydi. Obyekt metama’lumotlari kodlash formati, fragmentlar joylashuvi va tasma hajmini qayd etishi kerak. Migratsiya paytida tekshiruv fragmentlari to‘liq ma’lumotlar asosida qayta yaratilishi lozim.

## Hisoblash xarajatlari

Konstruksiya, kodlash va tiklash jarayonlarida heap alokatsiyasi amalga oshirilmaydi. Umumiy tiklash yo‘li koordinatalar va vaznlarni saqlash uchun o‘lchami doimiy bo‘lgan yugurish massividan foydalanadi hamda tiklash koeffitsiyentlarini yetishmayotgan

Har bir stripta `L` bayt qayta ishlanadi, `d` ta ma'lumot stripi yetishmaydi, `r` ta fragment chiqariladi.

- Kodlash vaqti O(k + p + kpL).
- Tiklash vaqti O(k + p + kd + krL). Faqat bitta ma'lumot stripi yetishmasa va birinchi tekshiruvchi stripi mavjud bo'lsa, uni tiklash uchun faqat XOR kifoya.
- [fearless_simd](https://crates.io/crates/fearless_simd) vektorli amallarni ta'minlaydi. Quyi qatlamdagi `mul_slice`, `mul_add_slice` va `xor_slice` interfeyslari faqat kirish va chiqish ustma-ust tushadigan uzunlikdagi prefikslarni qayta ishlaydi.
