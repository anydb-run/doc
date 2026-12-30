# ec_simd

Nesne odaklı depolama için sistemik Reed–Solomon silinebilir kodu. Yazma sırasında orijinal veri dilimleri korunur, parite dilimleri üretilir. Okuma isteği çevrimdışı bir diske rastladığında, yalnızca gereken bayt aralığı geri getirilebilir. Arka plan onarımı tüm eksik dilimleri tek seferde tamamlayabilir.

## Kullanım

Dilimler veri dilimleri önce, parite dilimleri sonra olacak şekilde geçirilir. Örnekte veri dilimi `b` ve parite dilimi `q` kullanılabilir değildir.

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

  // Zayıflamış okuma yalnızca istenen aralığı geri getirir, eksik parite dilimlerini atlar.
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

  // Arka plan onarımı iki dilimi tamamlar.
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

## Yazma ve Okuma

- `Codec::new(k, p)` veri dilimi sayısını ve parite dilimi sayısını belirtir; her ikisi de pozitif tamsayıdır ve toplamları 255'i geçemez. Örnek, şeritler arası yeniden kullanılabilir.
- `encode` tüm dilimlerin eşit uzunlukta olmasını gerektirir. Sonunda tam bir şerit dolmuyorsa, çağıran taraf doldurma yapar ve orijinal uzunluğu kaydeder.
- `reconstruct_data` zayıflamış okuma için kullanılır. Tüm kullanılabilir dilimler ve hedef tampon, dilim içi aynı aralığı kapsamalıdır. Okunamayan veya doğrulaması başarısız olan dilimler `false` olarak işaretlenir. Geri getirilmesi gerekmeyen eksik dilimler için boş dilim geçirilir; parite dilimleri değişmeden kalır.
- `reconstruct` onarım için kullanılır; tüm eksik dilimler için eşit uzunlukta yazılabilir tampon sağlanmalıdır. Eksik dilim sayısı `p`'yi aşıyorsa her iki geri getirme arayüzü de `TooManyMissing` döndürür.

Silinebilir kod, yanlışlıkla kullanılabilir olarak işaretlenmiş bozuk dilimleri ayırt edemez. Okuma sırasında önce dilim denetim toplamları doğrulanmalıdır; aralık okuma ilgili doğrulama birimlerini kapsamalıdır.

## Depolama Biçimi

GF(2⁸) kullanılır, asal polinom `0x11d`'tür. Veri sütunu `j` için koordinat `z = p + j`, parite satırı `i` için katsayı `z / (i XOR z)` şeklindedir; bölme sonlu cisimde yapılır, satır ve sütunlar sıfırdan başlar.

İlk parite dilimi, tüm veri dilimlerinin XOR sonucudur. Bu biçim, normalize edilmemiş eski parite dilimleriyle uyumsuzdur. Nesne üst verisi kodlama biçimini, dilim yerleşimini ve şerit boyutunu kaydetmelidir. Göç sırasında parite dilimleri tam veriyle yeniden oluşturulmalıdır.

## Hesaplama Maliyeti

Oluşturma, kodlama ve geri getirme işlemlerinde yığın (heap) paylaşımı yoktur. Genel geri getirme yolu, koordinatları ve ağırlıkları sabit boyutlu yığın (stack) dizilerinde tutar ve eksik dilim konumuna göre geri getirme katsayılarını doğrudan hesaplar.

Her dilim başına `L` bayt işlenir, `d` adet veri dilimi eksiktir, `r` adet dilim üretilir.

- Kodlama süresi O(k + p + kpL).
- Geri getirme süresi O(k + p + kd + krL). Yalnızca tek bir veri dilimi eksikse ve ilk parite dilimi kullanılabilirse, bu dilimi geri getirmek için tek bir XOR yeterlidir.
- [fearless_simd](https://crates.io/crates/fearless_simd) vektör işlemleri sağlar. Alt düzey `mul_slice`, `mul_add_slice` ve `xor_slice` arayüzleri yalnızca giriş ve çıkışın örtüşen uzunluğu içindeki önekleri işler.
