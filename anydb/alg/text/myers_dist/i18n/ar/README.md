# myers_dist

مكتبة لمسافة التعديل المتوازية بتقنية البتات لـ Myers ومسافة ليفنشتاين الموزونة الشريطية لـ Ukkonen تدعم `no_std`، مع تضمين مدمج لاختزال البادئات واللاحقات المشتركة مبني على [fearless_simd](https://crates.io/crates/fearless_simd).

في سيناريوهات التكلفة الموحدة يُستخدم مسار Myers المتوازي بتقنية البتات، وفي سيناريوهات الأوزان المخصصة غير السالبة والقطع بالعتبة يُستخدم التخطيط الديناميكي الشريطي غير المتماثل لـ Ukkonen، مع الحفاظ على توافق الدلالة مع دالتي `levenshtein` و`levenshtein_less_equal` في PostgreSQL.

## تقييم الأداء

أُجري التقييم على جهاز Apple M2 Max باستخدام ملف تكوين `bench` (مع التحسين عند تمكين الربط الكامل)، وتحقّق من تطابق بصمات جميع المسارات.

- طول ASCII يساوي 16: Myers يستغرق 63.12 ns، والتخطيط الديناميكي العددي يستغرق 250.68 ns (تسريع بمقدار 3.97 أضعاف)
- طول ASCII يساوي 64: Myers يستغرق 277.41 ns، والتخطيط الديناميكي العددي يستغرق 3581.13 ns (تسريع بمقدار 12.91 أضعاف)
- طول ASCII يساوي 128: Myers يستغرق 857.79 ns، والتخطيط الديناميكي العددي يستغرق 18604.90 ns (تسريع بمقدار 21.69 أضعاف)
- طول ASCII 255: مايرز 2176.60 نانوثانية، البرمجة الديناميكية القياسية 69448.55 نانوثانية (تسريع 31.91 مرة)
- طول Unicode 16: شريحة محارف 80.02 نانوثانية، سلاسل 122.71 نانوثانية، البرمجة الديناميكية القياسية 337.07 نانوثانية (تسريع 4.21 مرة)
- طول Unicode 64: شريحة محارف 369.12 نانوثانية، سلاسل 650.58 نانوثانية، البرمجة الديناميكية القياسية 4393.22 نانوثانية (تسريع 11.90 مرة)
- طول Unicode 128: شريحة محارف 1620.96 نانوثانية، سلاسل 1163.87 نانوثانية، البرمجة الديناميكية القياسية 18795.30 نانوثانية (تسريع 11.60 مرة)
- طول Unicode 255: شريحة محارف 3309.11 نانوثانية، سلاسل 4949.59 نانوثانية، البرمجة الديناميكية القياسية 72872.69 نانوثانية (تسريع 22.02 مرة)
- بادئ مشترك 256 بايت (عدم تطابق عند الموضع 240): المسار المتجهي 6.69 نانوثانية، المسار القياسي 95.93 نانوثانية (تسريع 14.33 مرة)

## الميزات

- يُستأصل البادئ واللاحق المشتركان أولًا عبر SIMD، وتُقارب سلاسل UTF-8 على حدود المحارف، مما يقلّص طول الحساب الأساسي
- تستخدم التكلفة الواحدة خوارزمية مايرز الموازية على المستوى البتي: المدخلات القصيرة تسلك مسار الكلمة الواحدة، والمتوسطة تسلك كتل متعددة الكلمات على المكدس، وفائقة الطول تعود إلى تخصيص كومة عند تفعيل `alloc`
- يدعم أوزان إدراج وحذف واستبدال غير سالبة مع حد تقاطع، ويقيّد عرض النطاق بالإزاحة القطرية الفعلية، ويعالج التكلفة الصفرية والأوزان غير المتماثلة بشكل صحيح
- تنفيذ Rust آمن بالكامل بدون أي `unsafe`، وعند تعطيل `alloc` يمكن التشغيل بدون تخصيص ضمن سعة المكدس

## عرض الاستخدام

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // مسافة تحرير البايتات بتكلفة وحدة (مايرز الموازي على المستوى البتي).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // طول البادئ واللاحق المشتركين عبر SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // مسافة تحرير يونيكود لسلاسل UTF-8.
  let d_uni = try_edit_str("بادئة_اختبار_أبجد_لاحقة", "بادئة_اختبار_أدهج_لاحقة").expect("صالح");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // مسافة ليفنشتاين الموزونة المتوافقة مع دلالات PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // يرفض الأوزان السالبة.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## وصف الواجهة

- `Cost`: بنية أوزان عمليات غير سالبة، تتضمن حقول `ins` و`del` و`sub` بالإضافة إلى `UNIT` و`new` و`try_new` و`is_unit`
- `Error`: تعداد أخطاء، يشمل `NegativeCost` و`InputTooLong` و`Overflow`، وينفّذ `Display` و`core::error::Error`
- `edit_bytes`: مسافة تحرير شرائح بايت بتكلفة وحدة (يتطلب تفعيل ميزة `alloc`)
- `try_edit_bytes` و`try_edit_chars` و`try_edit_str`: مسافات تحرير بتكلفة وحدة قد تُرجع أخطاءً، تدعم استدعاءات `no_std` بدون تخصيص ذاكرة
- `try_distance_bytes` و`try_distance_chars` و`try_distance_str`: مسافة تحرير موزونة دقيقة بأي أوزان غير سالبة
- `try_distance_bytes_less_equal` و`try_distance_chars_less_equal` و`try_distance_str_less_equal`: مسافة تحرير موزونة مع اقتصاص عند عتبة، تُرجع `min(distance, max_d + 1)`
- `common_prefix_len` و`common_suffix_len`: حساب أطول بادئة ولاحقة بايت مشتركتين باستخدام تعليمات متجهية
