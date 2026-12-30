# nt_syntax

عند تحليل [NestedText](https://nestedtext.org)، فإن فصل التقسيم المعجمي والتحقق من الإزاحة وبناء شجرة القيم إلى عدة مسحات يؤدي إلى تخصيصات ونسخ متعددة على الكومة.

`nt_syntax` يكمل التحقق النحوي، وتحليل شجرة القيم دون نسخ، والمسح التدفقي على مستوى السطر، واستخراج المجموعة الفرعية للتدويل ضمن مسحة واحدة.

تُستعار المفاتيح والقيم أحادية السطر مباشرةً من شريحة الإدخال.

الطبقات العليا [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt) و[`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) و[`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) جميعها مبنية على طبقة الصياغة هذه.

## الاستخدام

يمكن الاطلاع على الكود التوضيحي في [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

أمر التشغيل: `cargo run -p nt_syntax --example parse`

```rust
//! التحقق من NestedText وتحليله، واستخراج شجرة المجموعة الفرعية للتدويل مع أرقام الأسطر

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("مستند غير فارغ");
  assert!(matches!(value, Value::Dict(_)));
  let dict = value.as_dict().unwrap();
  assert_eq!(dict[0].1.as_str(), Some("example.com"));
  assert_eq!(dict[2].1.as_list().unwrap().len(), 2);

  let entry_li = parse_tree(src)?;
  assert_eq!(entry_li[0].key, "host");
  assert_eq!(entry_li[2].key, "tag_li");
  Ok(())
}
```

## الواجهة

### check

`pub fn check(src: &str) -> Result<()>`

يتحقق من الصياغة في مسحة واحدة، ويرفض إضافةً أحرف CR العارية داخل السطر لمنع اختلال الإزاحة عند إعادة الكتابة على مستوى السطر.

تسبق أخطاء الصياغة أخطاء قيود المجموعة الفرعية، فلا يُبلَّغ عن قيد CR العاري خطأً عندما يكون الإدخال غير مطابق.

### validate

`pub fn validate(src: &str) -> Result<()>`

يتحقق فقط من صياغة المستند، دون بناء حاويات، ودون دمج السلاسل متعددة الأسطر.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

يحلل المستند إلى `Value`؛ ويعيد `None` للمستند الفارغ أو للإدخال الذي لا يحتوي إلا على تعليقات وأسطر فارغة.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

يحلل شجرة المجموعة الفرعية للتدويل، ويعيد قائمة `Entry` بأرقام أسطر تبدأ من 1.

يدعم القاموس الجذري، والقواميس المتداخلة، والسلاسل أحادية أو متعددة الأسطر، وقوائم السلاسل النقية.

الكتابات الخارجة عن المجموعة الفرعية (مستوى أعلى ليس قاموسًا، مجموعات داخل السطر، مفاتيح متعددة الأسطر، قوائم متداخلة، CR عارٍ داخل السطر) تُكمل أولًا التحقق النحوي.

ثم يُبلَّغ بعد ذلك عن `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

ينفذ `check` أولًا، ثم يمسح مقاطع القيم القابلة للترجمة، ويعيد نطاقات البايتات والإزاحة وبنية السطر والنص؛ والقيم الفارغة لا تنتج عناصر.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

يحلل دون نسخ مجموعة داخل السطر `[...]` أو `{...}` إلى `Value`.

### line_iter و Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

ينتج تدفقيًا `Line` غير فارغ وغير تعليقي:

- `line_no`:رقم السطر
- `start` / `end` / `after`: إزاحات بداية ونهاية السطر الحالي وإزاحة بايت بداية السطر التالي
- `depth` / `rest`: عدد مسافات الإزاحة والنص بعد إزالة الإزاحة

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

يوفر الطرق `empty_str` و`as_str` و`as_list` و`as_dict` و`into_owned`.

### Entry و Node

يسجل `Entry<'a>` مفتاح القاموس `key`، ورقم السطر `line_no`، وعقدة القيمة `node`.

يميز `Node<'a>` بين `Str(Cow<'a, str>)` و`List(Vec<(u32, Cow<'a, str>)>)` و`Dict(Vec<Entry<'a>>)`.

### Item و Kind

يحفظ `Item<'a>` نطاق البايتات `span`، وعدد مسافات الإزاحة `indent`، وبنية السطر `kind`، والنص `text`.

يميز `Kind<'a>` بين `Block` (كتلة `>` متعددة الأسطر)، و`List` (عنصر قائمة `-`)، و`Dict(&'a str)` (وسم قاموس بنقطتين).

### render_inline، render_block و push_indent

عناصر الكتابة العكسية الأولية:

- `render_inline(out, indent, tag, text)`: يكتب وسمًا وقيمة في سطر واحد؛ وعندما يحتوي `text` على سطر جديد أو يكون عنصر قائمة بالشكل `key: val` يحوَّل إلى كتلة `>`
- `render_block(out, indent, text)`: يكتب ككتلة `>` متعددة الأسطر، ويوحّد `\r\n` و`\r` إلى `\n`
- `push_indent(out, indent)`: يكتب مسافات الإزاحة البادئة على دفعات

### SyntaxError و Result

ينقسم `SyntaxError` إلى خطأ صياغة `Line { line_no, msg }` وقيود المجموعة الفرعية `Unsupported { line_no, msg }`.

يوفر الطرق `line` و`unsupported` و`is_unsupported` و`dup_key`.

`Result<T>` هو اسم بديل لـ `Result<T, SyntaxError>`.

## الدلالات

- تُنجز آلة الحالة في مرور واحد تصنيف الأسطر، والتحقق من الإزاحة، وفحص المفاتيح المكررة، وبناء الشجرة؛ ويمر `validate` عبر آلة الحالة نفسها لكنه لا يخصص حاويات
- تُستعار المفاتيح أحادية السطر والقيم أحادية السطر من شريحة الإدخال، ولا تُخصص سلاسل إلا عند دمج كتل `>` متعددة الأسطر
- تنجح جميع حالات الاختبار البالغ عددها 148 في مجموعة اختبار NestedText الرسمية؛ وتُقارَن 66 حالة UTF-8 عنصرًا بعنصر من حيث النص ورقم السطر، بينما تُرفض حالتان غير UTF-8 في طبقة فك التشفير
- الحد الأقصى لعمق التداخل هو 256، وعند تجاوزه يُعاد خطأ، دون أن يفيض مكدس خيط الاستدعاء
- بعد إزالة الأسطر الفارغة والتعليقات، تُدمج أسطر `>` المتجاورة ذات الإزاحة نفسها في قيمة واحدة؛ ويغطي `span` في `scan` كتلة الأسطر المتعددة بأكملها
- يدعم توسعةً للتعيين المضمّن داخل القائمة بالشكل `- <key>: <value>` (تقتصر المفاتيح على حروف ASCII والأرقام و`_`/`-`/`.`)؛ ويرفض `parse_tree` و`scan` هذه الكتابة
