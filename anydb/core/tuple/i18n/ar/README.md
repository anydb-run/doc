# anydb_tuple

طبقة الترميز/فك الترميز بين قيم PostgreSQL وتنسيق تخزين TiKV 9: تنسيق الصفوف الإصدار الثاني (Row Format v2)، وComparable Datum، و`VectorFloat32`، والمفاتيح المنطقية النسبية.

يتشارك كل من محرك التنفيذ المحلي، وتخزين الصفوف في TiKV، وCoprocessor DAG هذه الطبقة نفسها، مما يضمن تطابقًا بايتًا ببايت بين عمليات الكتابة والقراءة. تكون المفاتيح دائمًا مفاتيح منطقية نسبية؛ ولا يضيف أو يزيل البادئة `x{keyspace}` سوى `kv/tikv`.

## الاستخدام

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // تستخدم قيم الصفوف حمولات مدمجة من الإصدار الثاني؛ أما الأعمدة ذات القيمة NULL فتُسجَّل بمعرف العمود فقط.
  let id = 7_i64.to_le_bytes();
  let text = b"hello";
  let row = encode_row(&[
    RowColumn::new(1, Some(&id)),
    RowColumn::new(2, Some(text)),
    RowColumn::new(3, None),
  ])?;
  let parsed = RowV2::parse(&row)?;
  assert_eq!(parsed.get(2)?, Some(text.as_slice()));
  assert_eq!(parsed.get(3)?, None);
  assert!(parsed.is_null(3));
  assert!(!parsed.is_null(4));

  // تتراكم نوى المسافة باستخدام f32، كما في TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: تُقلَب بتة الإشارة؛ وتُوحَّد قيم NaN العائمة لتصنَّف بعد اللانهاية الموجبة.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## الواجهات

### تنسيق الصفوف الإصدار الثاني (Row Format v2)

- `RowColumn`: معرف العمود وحمولته المدمجة؛ وتشير `None` إلى القيمة NULL.
- `encode_row`: تستخدم الصفوف الصغيرة `u8`/`u16_le`؛ وعندما يتجاوز معرف العمود 255 أو تتجاوز الحمولة 65535 بايت، تنتقل تلقائيًا إلى تنسيق الصفوف الكبيرة `u32_le`.
- `encode_row_with_checksum_stream`: تكتب قيم الأعمدة الموحَّدة بترتيب تصاعدي لمعرفات الأعمدة في تدفق CRC32، وتُلحق ذيلًا بحجم 5 أو 9 بايتات، ولا تخصص أي مخزن مؤقت وسيط طوال العملية.
- `RowV2`: بعد التحليل، يجري بحثًا ثنائيًا حسب معرف العمود؛ ولا تقوم طريقتا `get` و`is_null` باستخلاص بيانات الأعمدة الأخرى. أما `verify_checksum_stream` فتعيد حساب المجموع التدقيقي بطريقة تدفقية وتقارنه بالذيل.

### Comparable Datum

- `KeyDatum`: `Null`، `Bytea`، `Int`، `Uint`، `Float`، `Decimal`، `Duration`، `Json`، `Vector`، `Min`، `Max`.
- `encode_key` / `encode_value`: تولّدان ترميز المفتاح القابل للمقارنة وترميز القيمة المدمجة على التوالي؛ وتقوم `encode_key_li` بترميز قيم متعددة بشكل متتالٍ.
- يبدأ ترميز المفاتيح القابلة للمقارنة بتطبيع `-0.0` إلى `+0.0`، ثم تطبيع جميع قيم `NaN` (بما فيها `NaN` السالبة) إلى القيمة الموجبة المعيارية `NaN`، وأخيرًا قلب بت الإشارة؛ بحيث تكون `NaN` أكبر من اللانهاية الموجبة ومتساويةً مع نفسها. أما ترميز القيم فيحافظ على إشارة `-0.0` وحمولة `NaN` الأصلية، مما يضمن اتساقًا تامًا بايتًا بايت مع TiKV.
- يستخدم الطول في `COMPACT_BYTES` ترميز المتغير الطول الموقّع المتعرج (zig-zag varint) الخاص بـ TiKV، وليس ترميز المتغير الطول غير الموقّع.

### المتجهات

- `VectorFloat32` / `VectorFloat32Ref`: بعد `u32_le` يتبعه قيم `f32_le` متتابعة؛ والمتجه الفارغ هو `[0, 0, 0, 0]`.
- ترفض الإنشاء وفك الترميز بشكل صارم قيم `NaN` واللانهاية الموجبة/السالبة.
- `l1_distance`، `l2_distance`، `inner_product`، `negative_inner_product`: تُجمع باستخدام `f32`، كما في TiKV.
- `l2_norm`: تُجمع باستخدام `f64`، كما في pgvector.
- `cosine_distance`: تُرجع `NaN` للمتجهات الصفرية.

### المفاتيح المنطقية

- `encode_i64` / `decode_i64`: أعداد صحيحة بنظام big-endian مع قلب بت الإشارة الأعلى أهمية.
- مفتاح الصف: `b't' || encode_i64(table_id) || b"_r" || handle`.
- مفتاح الفهرس: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`، مُرمّزة على النحو `tail_len | 125 | 1 | 127 | u16_be(length) | handle`؛ عندما يكون الطول 9 بايتات أو أقل، قد يقرأها TiKV خطأً على أنها الترميز القديم، لذا تُرفض المقابلات القصيرة مفرطًا.
- `encode_scope_datum`: في الوضع A، تُرمّز `_scope_id` على النحو `[0x04, u64_be(scope_id)]`؛ وتُنتج `scope_range` / `scope_index_range` الفترة نصف المفتوحة لذلك النطاق، مع تمثيل الحد الأعلى `u64::MAX` بالشكل `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: سلاسل TiKV القابلة للمقارنة في الذاكرة، مُجمّعة في كتل من 8 بايتات، مُكمّلة بالأصفار، يتبعها مؤشر `0xFF - pad_bytes`.
