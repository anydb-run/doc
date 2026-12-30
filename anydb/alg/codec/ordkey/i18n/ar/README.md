# ordkey

مكتبة لترميز مفاتيح صفوف قابلة للعكس والحافظ للترتيب، موجهة إلى محرك التخزين وطبقة الفهارس والبيانات الوصفية للكائنات، تدعم `no_std` و Rust الآمن بالكامل، وتسريع مسح بايتات الصفر وعكس البتات عبر [fearless_simd](https://crates.io/crates/fearless_simd).

تحقق التباين وعدم وجود بادئة والتماثل الحافظ للترتيب الصارم؛ يمكن فك ترميز أي تجميع صفوف بشكل فريد وقابل للعكس، من دون فواصل استدلالية أو تخمين اقتطاع.

## الميزات

- تعيين ترتيب كلي للأعداد ذات العرض الثابت: يشمل الأعداد الصحيحة غير الموقعة، والأعداد الصحيحة الموقعة مع قلب بت الإشارة، وأعداد الفاصلة العائمة وفق IEEE-754 بتسلسل كامل والقيم المنطقية، مع دعم متغيرات الترتيب التنازلي الصارم عبر عكس البتات
- ترميز بايتات متغيرة الطول من دون هروب لصفر: في الترتيب التصاعدي يُحوَّل `0x00` إلى `0x00 0xFF` وتُختتم السلسلة بـ `0x00 0x00`، وأدخال بايتات عادية خالية من الصفر يزيد العبء ببايتين فقط، والترتيب التنازلي هو المتمم الثنائي الدقيق
- حد أقصى دقيق للبادئة: تحسب `prefix_end` و`bytes_prefix_bounds` أصغر حد أقصى متنافٍ، وتُرجع المدخلات المكونة بالكامل من `0xFF` القيمة `None` صراحةً لتجنب الالتفاف الصامت
- فك ترميز محكم المواصفات: يرفض `KeyCursor` ومحلل البايتات الاقتطاع وهروب البايتات غير الصالحة والقيم المنطقية غير الصالحة والبايتات الزائدة في الذيل
- تطبيق خالٍ من `unsafe`، يعمل في بيئة `no_std` مع `alloc`

## مثال على الاستخدام

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // ترميز صف إصدار كائن مركب: (وسم النطاق، رقم الدلو، مفتاح الكائن، طابع زمني تنازلي).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // حساب نطاق بادئة دقيق نصف مفتوح، لدعم المسح القافز مع طي الفواصل.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## وصف الواجهات

- `KeyEncoder`: مرمِّز صفوف متسلسل، يدعم متغيرات الترتيب التصاعدي والتنازلي للأنواع الأساسية وكتابة سلاسل بايتات مختتمة وبادئات غير مختتمة
- `KeySink`: تجريد لمخرجات المرمِّز، والتنفيذ الافتراضي هو `Vec<u8>`
- `KeyCursor`: محلل تسلسلي من دون نسخ، ويتحقق `finish` بدقة من عدم وجود بايتات متبقية في الذيل
- `encode_bytes`، `encode_bytes_prefix`، `encode_bytes_desc`، `encode_bytes_desc_prefix`، `decode_bytes`، `decode_bytes_desc`: دوال مستقلة لترميز وفك ترميز حقول البايتات
- `prefix_end`، `prefix_end_into`، `prefix_end_in_place`، `next_key`، `bytes_prefix_bounds`: دوال لحساب حد أقصى دقيق نصف مفتوح للبادئة، والزيادة في المكان، والعنصر التالي مباشرةً، وحساب النطاقات
- `encode_*_arr`، `encode_*_desc_arr`، `decode_*_arr`، `decode_*_desc_arr`: دوال لترميز وفك ترميز مصفوفات مكدس ثابتة الطول من دون تخصيص ذاكرة
- `first_byte`، `first_zero`، `last_non_byte`، `invert_copy`: دوال مساعدة للمسح المتجهي للبايتات وعكس البتات
- `Error`: تعداد لأخطاء الترميز وفك الترميز، يطبّق `Display` و`core::error::Error`
