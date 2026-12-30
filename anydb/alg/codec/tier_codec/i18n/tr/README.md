# tier_codec

Tek çekirdekli depolama motorlarına yönelik katmanlı sıkıştırma kodlama/kod çözme kütüphanesi. Girdi özelliklerine ve depolama katmanına göre olduğu gibi saklama, LZ4 veya Zstd sıkıştırmasını seçer.

## Temel Özellikler

- `LocalTierCodec` yalnızca oluşturulduğu iş parçacığında kullanılabilir. `with_local_tier_codec` ilk ödünç almada heap üzerinde hizalanmış bir kodlayıcı/kod çözücü oluşturur, aynı iş parçacığındaki sonraki kullanımlarda yeniden kullanılır ve iş parçacığı sonlandığında serbest bırakılır. İç içe ödünç alma `CodecBusy` döndürür. Ham çerçeve kod çözme, kodlayıcı/kod çözücü başlatmayı gerektirmez.
- İmza ve yüksek entropi hızlı taraması: JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD gibi önceden sıkıştırılmış imzaları otomatik tanıyarak doğrudan bypass eder; büyük girdilerde FearlessSIMD ile istatistiksel dağılım örneklemesi yapar, inherited_high_entropy'nin şeffaf aktarımını destekleyerek tekrarlı tespiti önler.
- Fayda ve güvenlik önlemleri: Sıkıştırma oranı yaklaşık %3,125'in altında kaldığında veya girdi çok küçük olduğunda otomatik olarak Raw moduna geri döner; deşifre bombalarını önlemek için deşifre üst limitlerini ve kod çözme penceresini sıkı şekilde doğrular.

## Kullanım Örneği

```rust
use tier_codec::{LocalTierCodec, TierProfile};

fn main() {
  let mut codec = LocalTierCodec::new().unwrap();
  let input = b"example-structured-object-payload-for-tier-codec-".repeat(16);
  let enc = codec.encode(&input, TierProfile::Hot, false).unwrap();
  let dec = codec
    .decode_ref(enc.codec, &enc.payload, enc.raw_len, None)
    .unwrap();
  assert_eq!(dec, input);
}
```
