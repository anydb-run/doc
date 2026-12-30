# phonetic_code

مكتبة خوارزميات قديمة لترميز الأصوات تعمل بدون أي تبعيات خارجية (`no_std`)، وتتوافق بالكامل في القواعد وترتيب المخرجات مع `contrib/fuzzystrmatch` في PostgreSQL، وتشمل Soundex وMetaphone أحادية الرمز وDouble Metaphone والرموز الصوتية الستة من Daitch-Mokotoff.

- [الميزات](#الميزات)
- [أمثلة على الاستخدام](#أمثلة-على-الاستخدام)
- [توثيق الواجهة](#توثيق-الواجهة)

## الميزات

- صفر تبعيات خارجية وصفر كود `unsafe`، ولا تحتاج سوى إلى `core` و`alloc`
- تُرجع `soundex` ترميزًا من أربعة بايتات؛ وعند غياب أحرف ASCII تُرجع أربعة بايتات صفرية، وهو سلوك متطابق مع PostgreSQL
- تحسب `soundex_difference` عدد المواضع المتطابقة بتًا بين ترميزي Soundex (`0..=4`)
- تتأكد `metaphone` بصرامة من أن طول المدخلات والمخرجات لا يتجاوز 255 بايت، وتُرجع الخطأ عبر `PhoneticErr`
- تفكّك `double_metaphone` الرموز `Ç`/`ç` و`Ñ`/`ñ` وفقًا لـ UTF-8 وتزيل تصادمات البايتات الأولى غير اللاتينية، ثم تُرجع رمزًا رئيسيًا من أربعة بايتات مع رمز بديل اختياري مختلف
- تقسّم `daitch_mokotoff` المدخلات إلى شرائح وفق قواعد التصنيف حسب البايت الأول، ثم تُخرج جميع الرموز الصوتية الستة بترتيب اجتياز الشجرة المعتمد في PostgreSQL

## أمثلة على الاستخدام

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // حساب ترميز Soundex المكوّن من أربعة بايتات ودرجة التشابه بتًا بتًا.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // حساب Metaphone أحادية الرمز والتحقق من حدّ 255 بايت وشرط عدم صفرية المخرجات.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // حساب الرمز الرئيسي لـ Double Metaphone والرمز البديل الاختياري وتأثير توحيد UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("مرحبًا"), (String::new(), None));

  // إخراج الرموز الصوتية الستة لـ Daitch-Mokotoff بترتيب PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## توثيق الواجهة

- `soundex(input: &str) -> [u8; 4]`: تولّد ترميز Soundex من أربعة بايتات (تُرجع `[0; 4]` عند غياب أحرف ASCII)
- `soundex_difference(left: &str, right: &str) -> u8`: تحسب عدد المواضع المتطابقة بين ترميزي Soundex (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: تولّد Metaphone أحادية الرمز مع قصر المدخلات والمخرجات على 255 بايت كحدٍّ أقصى
- `double_metaphone(input: &str) -> (String, Option<String>)`: تولّد رمزًا رئيسيًا من أربعة بايتات مع رمز بديل اختياري مختلف
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: تولّد جميع الرموز الصوتية الستة لـ Daitch-Mokotoff بترتيب PostgreSQL
- `PhoneticErr`: تعداد للخطأ يشمل `InputTooLong` و`OutputTooLong` و`ZeroOutputLen`، ويُنفّذ `Display` و`core::error::Error`
