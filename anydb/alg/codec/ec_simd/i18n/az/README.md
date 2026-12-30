# ec_simd

Obyekt-yönlü yaddaş üçün sistem tipli Reed–Solomon silinmə korreksiya kodu. Yazma zamanı ilkin məlumat fragmentləri saxlanılır və yoxlama fragmentləri yaradılır. Oxu sorğusu zamanı disk oflayn olarsa, yalnız tələb olunan bayt diapazonu bərpa edilə bilər. Arxa plan bərpası bütün çatışmayan fragmentləri bir dəfədə tamamlaya bilər.

## İstifadə

Fragmentləri məlumat fragmentləri əvvəldə, yoxlama fragmentləri isə ardınca gələcək şəkildə ötürün. Nümunədə `b` məlumat fragmenti və `q` yoxlama fragmenti əlçatmazdır.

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

  // Azaldılmış oxu yalnız soruşulan diapazonu bərpa edir və çatışmayan yoxlama fragmentlərini keçir.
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

  // Arxa plan bərpası iki fragmenti tamamlayır.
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

## Yazma və oxu

- `Codec::new(k, p)` məlumat fragmentlərinin və yoxlama fragmentlərinin sayını müəyyənləşdirir; hər ikisi müsbət olmalı və cəmi 255-dən çox olmamalıdır. İnstanslar strip boyunca yenidən istifadə oluna bilər.
- `encode` bütün fragmentlərin eyni uzunluqda olmasını tələb edir. Son hissə tam bir stripə çatmırsa, çağırışçı tərəfindən doldurulur və ilkin uzunluq qeyd olunur.
- `reconstruct_data` azaldılmış oxu üçün istifadə olunur. Bütün əlçatan fragmentlər və hədəf buferi fragment daxilində eyni diapazonu əhatə etməlidir. Oxunmamış və ya yoxlamadan keçməmiş fragmentlər `false` kimi işarələnir. Bərpa edilməsi tələb olunmayan çatışmayan fragmentlər üçün boş slice ötürülür; yoxlama fragmentləri dəyişməz qalır.
- `reconstruct` bərpa üçün istifadə olunur; bütün çatışmayan fragmentlər üçün eyni uzunluqda yazıla bilən buferlər təmin edilməlidir. Çatışmayan fragmentlərin ümumi sayı `p`-dən çox olarsa, hər iki bərpa interfeysi `TooManyMissing` qaytarır.

Silinmə korreksiya kodu səhvən əlçatan kimi işarələnmiş nasaz fragmentləri müəyyən edə bilmir. Oxu zamanı əvvəlcə fragmentin yoxlama cəmi təsdiqlənir; diapazon oxusu müvafiq yoxlama vahidlərini də əhatə etməlidir.

## Yaddaş formatı

GF(2⁸) istifadə olunur, ilkin çoxhədli `0x11d`-dir. `j` məlumat sütununun koordinatı `z = p + j`, `i` yoxlama sətirinin əmsalı isə `z / (i XOR z)`-dir; bölmə sonlu sahədə aparılır, sətrlər və sütunlar sıfırdan sayılır.

İlk yoxlama fragmenti bütün məlumat fragmentlərinin XOR-u ilə hesablanır. Bu format normalaşdırılmamış köhnə yoxlama fragmentləri ilə uyğun deyil. Obyekt metaməlumatları kodlaşdırma formatını, fragment yerləşməsini və strip ölçüsünü qeyd etməlidir. Köçürmə zamanı yoxlama fragmentləri tam məlumatlar əsasında yenidən yaradılmalıdır.

## Hesablama xərcləri

Quruluşlandırma, kodlaşdırma və bərpa zamanı heç bir yığın ayırması baş vermir. Ümumi bərpa yolu koordinatları və çəkiləri saxlamaq üçün sabit ölçülü yığın massivindən istifadə edir və bərpa əmsallarını çatışmayan fragmentlərin mövqeyinə görə birbaşa hesablayır.

Hər fragment `L` bayt emal edir, `d` məlumat fragmenti çatışmır və `r` fragment çıxış kimi verilir.

- Kodlaşdırma müddəti O(k + p + kpL).
- Bərpa müddəti O(k + p + kd + krL). Yalnız bir məlumat fragmenti çatışmırsa və ilk yoxlama fragmenti əlçatandırsa, həmin fragmenti bərpa etmək üçün yalnız XOR əməliyyatı kifayətdir.
- [fearless_simd](https://crates.io/crates/fearless_simd) vektor əməliyyatları təmin edir. Aşağı səviyyəli `mul_slice`, `mul_add_slice` və `xor_slice` interfeysləri yalnız giriş və çıxışın üst-üstə düşən uzunluğu daxilindəki prefiksləri emal edir.
