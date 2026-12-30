# tier_codec

Yeganə nüvəli yaddaş mühərrikləri üçün təbəqəli sıxılma və açma kitabxanası. Giriş xüsusiyyətlərinə və yaddaş təbəqəsinə əsasən olduğu kimi saxlamağı, LZ4 və ya Zstd sıxılmasını seçir.

## Əsas xüsusiyyətlər

- `LocalTierCodec` yalnız onu yaradan ipdə istifadə edilə bilər. `with_local_tier_codec` ilk borclanma zamanı heap-də düzgün hizalanmış kodlayıcı-dekodlayıcı yaradır, həmin ipdə sonradan təkrar istifadə olunur, ip sona çatdıqda isə sərbəst buraxılır. İç-içə borclanma `CodecBusy` qaytarır. Xam çərçivənin dekodlanması kodlayıcı-dekodlayıcının ilkin qurulmasını tələb etmir.
- Siqnaturlar və yüksək entropiya sürətli yoxlaması: JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD və digər sıxılmış media siqnaturlarını avtomatik müəyyən edib birbaşa keçir; böyük miqdarda giriş məlumatları üçün FearlessSIMD vasitəsilə statistik paylanma nümunələməsi aparır və təkrar axtarışdan yayınmaq üçün inherited_high_entropy parametrinin birbaşa ötürülməsinə dəstək verir.
- Fayda və təhlükəsizlik qoruyucuları: sıxılma dərəcəsi təxminən 3.125% səviyyəsindən aşağı olduqda və ya giriş çox kiçik olduqda avtomatik olaraq Raw-a qayıdır; dekompressiya bombasının qarşısını almaq üçün dekompressiya limiti və dekodlaşdırma pəncərəsi ciddi şəkildə yoxlanılır.

## İstifadə nümunəsi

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
