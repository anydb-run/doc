# ultra_loglog

مكتبة UltraLogLog لتقدير الأساس تدعم `no_std` و`alloc`، وتنفيذ ترميز السجلات ذي 8 بت ومقدِّر FGRA بصيغة مغلقة الذي اقترحه Otmar Ertl في VLDB 2024.

تستخدم [fearless_simd](https://crates.io/crates/fearless_simd) لتسريع دمج السجلات عبر المعالجة المتجهة، وتستخدم [libm](https://crates.io/crates/libm) لتوفير عمليات رياضية من دون مكتبة قياسية، وتستخدم [ihash](https://crates.io/crates/ihash) لتوفير تجزئة البايتات الافتراضية.

## تقييم الأداء

النتائج الفعلية لاختبارات المعايير على إصدارات (Release) مبنية لـ Apple Silicon هي التالية.

إنتاجية الدمج (مقارنة بين التنفيذ المتجه والتنفيذ المرجعي القياسي):

- `p=10` (سجلات بحجم 1024 بايت): التنفيذ المتجه `91.5 ns` (`11.19 GB/s`)، والتنفيذ القياسي `941.9 ns`، بمعدَّل تسريع `10.30x`
- `p=12` (سجلات بحجم 4096 بايت): التنفيذ المتجه `370.9 ns` (`11.04 GB/s`)، والتنفيذ القياسي `4150.9 ns`، بمعدَّل تسريع `11.19x`
- `p=14` (سجلات بحجم 16384 بايت): التنفيذ المتجه `1488.4 ns` (`11.01 GB/s`)، والتنفيذ القياسي `26190.1 ns`، بمعدَّل تسريع `17.60x`

إنتاجية الإدخال فرديًّا ودفعةً بأربعة مسارات متوازية (مليون تجزئة عشوائية بحجم 64 بت):

- `p=10`: العملية الواحدة `1.75 ns/op` (`570.5 M/s`)، والدفعة `1.59 ns/op` (`630.5 M/s`)
- `p=12`: منفردة `2.32 ns/op` (`431.2 M/s`)، دفعات `2.16 ns/op` (`463.4 M/s`)
- `p=14`: منفردة `3.79 ns/op` (`263.6 M/s`)، دفعات `3.44 ns/op` (`290.7 M/s`)

تقييم الدقة (الأساس `100000`، 256 مجموعة تجارب مستقلة):

- `p=10` (ذاكرة 1024 بايت): متوسط الانحراف `-0.034%`، الخطأ المعياري النسبي المقاس `2.304%`، القيمة النظرية `2.444%`، القيمة النظرية لـ HyperLogLog بنفس حجم الذاكرة `3.250%`
- `p=12` (ذاكرة 4096 بايت): متوسط الانحراف `-0.162%`، الخطأ المعياري النسبي المقاس `1.200%`، القيمة النظرية `1.222%`، القيمة النظرية لـ HyperLogLog بنفس حجم الذاكرة `1.625%`

## الميزات

- نطاق معامل الدقة محدد بـ `4..=20`، ويُرجع خطأً صريحًا عند تجاوز النطاق أو عدم تطابق الدقة
- تُشفَّر السجلات أحادية البايت وفقًا لـ `(k << 2) | h`، حيث تشير `0` إلى خانة فارغة، وتُسجِّل البتات العليا الستُّ رتبةً رئيسيةً، والبتات السفليتان مسِّتا تاريخًا ثانويًّا
- تُشارك عمليات الإدماج والدمج في قواعد انتقال السجلّ ذاتها، وتفي بقانون التبادل وقانون الجمعية والقابلية للتكرار
- نواة الدمج مُنفَّذة بتعليمات متجهية خالية من التفرّع، ومكافئة بايتًا لبايت للتطبيق المرجعي القياسي
- تنسيق تسلسل مدمج يتضمن رقمًا سحريًا وإصدارًا وحقولًا محجوزة وتحقّقًا من سلامة السجلات، مع دعم التقدير المباشر عبر عرض استعارة بدون نسخ
- تنفيذ Rust آمن بالكامل، بدون أي استخدام لـ `unsafe`

## عرض الاستخدام

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // كتابة مجموعة مفاتيح متقاطعة إلى رسمين تخطيطيين مستقلين.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // دمج السجلات المتجهة.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // التسلسل والتحقق والقراءة عبر عرض استعارة بدون نسخ.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## وصف الواجهات

- `MIN_PRECISION`، `MAX_PRECISION`، `HEADER_LEN`: ثوابت حدود الدقة وطول رأس التسلسل
- `UltraLogLog`: رسم تخطيطي لتقدير أساس متغيّر، يوفر `new`، `add_hash`، `add_key`، `add_hash_batch`، `merge`، `estimate`، `precision`، `len`، `is_empty`، `clear`، `as_bytes`، `to_bytes`، `from_bytes`، `as_ref`
- `UltraLogLogRef`: عرض للقراءة فقط بدون نسخ مبنٍ على بايتات التسلسل، يوفر `from_bytes`، `precision`، `estimate`، `as_bytes`، `is_empty`
- `merge_bytes`: دالة دمج بايتات السجلات في الموقع باستخدام تعليمات متجهية
- `merge_bytes_scalar`، `merge_reg_scalar`: دوال دمج مرجعية قياسية، تُستخدم للتحقق من التكافؤ والتقييم المقارن
- `Error`: تعداد أخطاء يُرجَع عند فشل التحقق من المعلمات أو الدمج أو إلغاء التسلسل، وينفّذ `Display` و`core::error::Error`
