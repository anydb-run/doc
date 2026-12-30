# tier_codec

مكتبة لتشفير وفك تشفير الضغط متعددة الطبقات موجهة لمحرك تخزين أحادي النواة. تختار بين الحفظ كما هو أو ضغط LZ4 أو Zstd وفقًا لخصائص الإدخال وطبقة التخزين.

## الميزات الأساسية

- لا يمكن استخدام `LocalTierCodec` إلا في الخيط الذي أُنشئ فيه. عند الاستعارة لأول مرة عبر `with_local_tier_codec`، يُنشأ مُرمِّز/مُفكِّك ترميز محاذًى على الكومة، ثم يُعاد استخدامه لاحقًا في الخيط نفسه، ويُحرَّر عند خروج الخيط. تُرجع الاستعارات المتداخلة `CodecBusy`. لا يتطلب فك ترميز الإطارات الخام تهيئة المُرمِّز/المُفكِّك.
- العلامات السحرية والفحص السريع للانتروبيا العالية: يتعرف تلقائيًا على علامات مضغوطة مسبقًا مثل JPEG وPNG وWebP وMP4 وHEIC وGZIP وZSTD ويتجاوزها مباشرةً؛ وللمدخلات الكبيرة يعيّن عينات باستخدام التوزيع الإحصائي عبر FearlessSIMD، ويدعم تمرير inherited_high_entropy لتجنّب إعادة الكشف.
- العائد وضوابط الأمان: إذا كان معدل الضغط أقل من نحو 3.125% أو كان المدخل صغيرًا جدًا، يُرجع تلقائيًا إلى Raw؛ ويُتحقق بصرامة من حد فك الضغط العلوي ونافذة فك الترميز لمنع قنابل فك الضغط.

## عرض توضيحي للاستخدام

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
