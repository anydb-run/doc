# serde_nt

[NestedText](https://nestedtext.org) موجه لملفات التكوين والنصوص التي تُحرر يدويًا.

عند التكامل مع منظومة [serde](https://serde.rs)، فإن بناء شجرة وسيطة أولاً ثم التحويل يضيف كلفة تخصيص على الكومة ونسخ.

توفر `serde_nt` التسلسل والتسلسل العكسي بشكل تدفقي بناءً على [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax).

يدعم إلغاء التسلسل الاقتراض دون نسخ لكل من `&str` و`Cow<str>`؛ وتُعيَّن قيم الأوراق النصية إلى أعداد وقيم منطقية ومحارف وتعدادات.

## الاستخدام

انظر الكود التوضيحي في [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

أمر التشغيل:`cargo run -p serde_nt --example conf`

```rust
//! إلغاء تسلسل NestedText إلى بنية، ثم تسلسله مرة أخرى إلى نص

use serde::{Deserialize, Serialize};

#[derive(Debug, PartialEq, Serialize, Deserialize)]
struct Conf {
  host: String,
  port: u16,
  debug: bool,
  tag_li: Vec<String>,
}

fn main() -> serde_nt::Result<()> {
  let text = "host: example.com\nport: 8080\ndebug: no\ntag_li:\n  - alpha\n  - beta\n";
  let conf: Conf = serde_nt::from_str(text)?;
  assert_eq!(conf.port, 8080);

  let out = serde_nt::to_string(&conf)?;
  assert_eq!(serde_nt::from_str::<Conf>(&out)?, conf);
  Ok(())
}
```

## الواجهة

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

إلغاء تسلسل نص NestedText إلى `T` على نحو متدفق بمرور واحد، دون بناء شجرة وسيطة، مع إمكانية الاقتراض المباشر لـ `&str` أو `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

إلغاء تسلسل من شجرة القيم `nt_syntax::Value` التي سبق تحليلها إلى `T`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

التسلسل إلى نص NestedText على نحو متدفق بمرور واحد، دون تخصيص شجرة `Value` وسيطة، مع سطر جديد في نهاية المخرجات.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

تسلسل `T` إلى `nt_syntax::Value<'static>` مملوك.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

كتابة شجرة القيم `nt_syntax::Value` مرة أخرى إلى نص، بقواعد تنسيق مطابقة لـ `to_string`.

### Error و Result

يحتوي `Error` على `Syntax(nt_syntax::SyntaxError)` و`Msg(String)`، ويوفر `Error::msg` لإنشاء خطأ دلالي.

`Result<T>` هو اسم مستعار لـ `Result<T, Error>`.

## تعيين الأنواع

- تُعيَّن السلاسل كما هي؛ وتُحلَّل الأعداد والقيم المنطقية (`true`/`yes` و`false`/`no`، دون تمييز لحالة الأحرف) و`char` وأنواع `FromStr` انطلاقًا من السلاسل
- `Option<T>`:القيمة الفارغة تقابل `None`، والقيمة غير الفارغة تقابل `Some`
- القوائم والصفوف والخرائط والبنى تقابل قوائم NestedText وقواميسه
- التعدادات تقابل سلاسل أو قواميس ذات مفتاح واحد، وتدعم المتغيرات الوحدية والمتغيرات الحاملة لبيانات
- يدعم `#[serde(untagged)]` و`#[serde(borrow)]`؛ وإلغاء التسلسل بالاقتراض دون نسخ

## قواعد الكتابة العكسية

- المسافة البادئة ثابتة بمقدار مسافتين؛ وتُكتب السلاسل التي تحتوي على فواصل أسطر أو فراغات في البداية أو النهاية ككتلة متعددة الأسطر مسبوقة بـ `>`
- المفاتيح التي يتعذر كتابتها في سطر واحد (إذا كانت تحتوي على `: `، أو فراغات في البداية أو النهاية، أو فواصل أسطر، أو تبدأ بمحرف توجيه نحوي) تُعاد كتابتها كمفاتيح متعددة الأسطر بصيغة `: `
- تُكتب القائمة الفارغة كـ`[]`، والقاموس الفارغ كـ`{}`، والسلسلة الفارغة كـ`key:`
- يُوحَّد `\r\n` و`\r` المجرد إلى `\n`

## الأخطاء

لا يفرض NestedText قيود مخطط، وتُبلَّغ أخطاء الصياغة حسب السطر.

الرسائل مطابقة حرفيًا للتنفيذ الرسمي، مثل `invalid indentation.` و`duplicate key: name.` و`expected ‘:’, found ‘}’.`.

عدم تطابق الأنواع في `from_str` و`from_value` يُصنَّف ضمن `Error::Msg`، دون رقم سطر.

## الأداء

قياسات فعلية لـ[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): 200 قاموس متداخل، `aarch64`، `--profile bench`، الوقت المستغرق وعدد تخصيصات الكدية لكل عملية.

| العملية                 | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | عدد مرات التخصيص |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| التحقق من الصياغة       | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849      |
| التحليل إلى شجرة قيم    | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849    |
| إلغاء التسلسل（مملوك）  | 130 µs                   | 379 µs                                       | 2,438 vs 17,682  |
| إلغاء التسلسل（مستعار） | 101 µs                   | 379 µs                                       | 638 vs 17,682    |
| التسلسل                 | 40 µs                    | 289 µs                                       | 2 vs 10,415      |

## القيود

- لا تُدعم مصفوفات البايتات، فليس لدى NestedText نوع ثنائي
- يجب تسلسل مفاتيح القواميس إلى سلاسل، واستخدام قائمة أو قاموس كمفتاح سيؤدي إلى خطأ

تغطي اختبارات الاتساق 148 حالة من مجموعة الاختبارات الرسمية، وعند إعادة تحليل الوثائق الصالحة بعد كتابتها مرة أخرى تبقى شجرة القيم دون تغيير.

تجد المقارنة الحرفية لرسائل الأخطاء وأرقام الأسطر في اختبارات `nt_syntax`.
