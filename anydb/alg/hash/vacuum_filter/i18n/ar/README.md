# vacuum_filter

مرشح فراغ ديناميكي (Vacuum Filter) يدعم عمليات الكتابة والاستعلام والحذف تحت أحمال عالية، مخصص لسيناريوهات `no_std` والتعامل مع البيانات المتجهة القابلة للنقل.

يعتمد على تعيين العناوين بنطاق بديل (Alternate Range) والربط المتماثل المقترح في عمل Wang & Zhou (VLDB)، مما يتيح معدل استخدام مرتفع للخانات مع الحفاظ على المحلية. وعند تجاوز الحد الأقصى لسلسلة الإزاحة، يُتراجع عن جميع عمليات الاستبدال بالترتيب العكسي ويُرجع `Error::Full`، لضمان عدم فقدان المفاتيح المكتوبة.

يوفر عرضي بصمة هما `Vf8` و`Vf16`، وكلاهما يتضمن نواة مدمجة لمطابقة دلاء البيانات المتجهة دون أي `unsafe`؛ وفي بيئة `no_std`، يُستخدم تلقائيًا الواجهة الخلفية الأساسية للمنصة المستهدفة.

${ ./bench.md }

## الاستخدام

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // يحذف مفتاحًا واحدًا مع الحفاظ على إمكانية الوصول إلى بقية المفاتيح المكتوبة.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // يعيد الاستعلامات المجمّعة استخدام قيم التجزئة المحسوبة مسبقًا، مع تبنّي مطابقة متداخلة للبيانات المتجهة.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // يقلّص Vf16 معدل الإيجابيات الكاذبة، مع الحفاظ على واجهة متماثلة مع Vf8.
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## الواجهة

يوفر كل من `Vf8` و`Vf16` مجموعة متماثلة من الطرق:

- `with_capacity(item_n)`: يخصص مصفوفة الدلاء حسب السعة المستهدفة، ويتعامل تلقائيًا مع حالة السعة الفارغة والحدود الصغيرة جدًا.
- `insert_hash(hash)` / `insert_key(key)`: يكتب قيمة تجزئة محسوبة مسبقًا أو مفتاحًا أصليًا؛ وعند تجاوز حد الإزاحة، يُتراجع بالكامل ويُرجع `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: يطابق بالتوازي خانات البصمة في الدلاء الرئيسية والاحتياطية.
- `contains_batch(hash_li, out)`: يجري استعلامًا مجمّعًا وفق البادئة المشتركة بين شريحتي الإدخال والإخراج.
- `delete_hash(hash)` / `delete_key(key)`: يزيل نسخة واحدة مطابقة من البصمة، ويرجع ما إذا كانت عملية الحذف ناجحة.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: تقرأ الحالة الحالية وتكلفة تخزين البصمات.
- `clear()`: يفرغ جميع الخانات مع الاحتفاظ بالذاكرة المخصصة.

## أنواع الأخطاء

- `Error::Full`: الوصول إلى الحد الأقصى للإزاحة واستحالة مواصلة الإدخال، مع إتمام التراجع بالكامل.
- `Error::CapacityOverflow`: تجاوز حساب السعة لنطاق الذاكرة القابل للعنونة.

## الميزات والتبعيات

تُفعَّل ميزة `std` افتراضيًا لتوجيه تعليمات البيانات المتجهة في وقت التشغيل؛ وعند تعطيل الميزات الافتراضية لا تعتمد إلا على `alloc`.

- [ihash](https://crates.io/crates/ihash): لحساب تجزئة المفاتيح الأصلية.
- [fearless_simd](https://crates.io/crates/fearless_simd): لمطابقة البيانات المتجهة بأمان وقابلية للنقل.
