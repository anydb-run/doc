# tier_codec

Bir yadroli saqlash mexanizmi uchun qatlamli siqish-dekodlash kutubxonasi. Kirish xususiyatlari va saqlash qatlamiga qarab, o‘zgartirmasdan saqlash, LZ4 yoki Zstd siqishni tanlaydi.

## Asosiy xususiyatlar

- `LocalTierCodec` faqat uni yaratgan tredda ishlatilishi mumkin. `with_local_tier_codec` birinchi marta qarzga olinganda uyumda tekislangan kodek yaratadi, ayni tredda keyinchalik qayta ishlatiladi va tred chiqqanda bo‘shatiladi. Ichma-ich qarz olish `CodecBusy` qaytaradi. Xom kadrni dekodlash kodekni ishga tushirishni talab qilmaydi.
- Identifikatorlar va yuqori entropiyani tezkor saralash: JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD kabi siqilgan formatlarning identifikatorlarini avtomatik aniqlab bevosita chetlab o‘tadi; katta hajmdagi kirishlar uchun FearlessSIMD yordamida statistika taqsimotini namuna asosida hisoblaydi va takrorli tekshiruvlarning oldini olish uchun inherited_high_entropy holatini uzatishni qo‘llab-quvvatlaydi.
- Natija va xavfsizlik chegaralari: siqish darajasi taxminan 3.125% dan kam yoki kirish hajmi haddan tashqari kichik bo‘lsa, avtomatik ravishda Raw rejimiga qaytadi; dekompressiya bombalarining oldini olish uchun dekompressiya chegarasi va dekodi oynasi qat‘iy tekshiriladi.

## Foydalanish namoyishi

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
