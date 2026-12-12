# anydb_tuple

طبقة الترميز وفك الترميز بين قيم PostgreSQL وتنسيق تخزين TiKV 9: تنسيق الصف v2، وDatum القابل للمقارنة، و`VectorFloat32`، والمفاتيح المنطقية النسبية.

يتشارك محرك التنفيذ المحلي وتخزين صفوف TiKV وCoprocessor DAG هذه الطبقة، لضمان تطابق الكتابة والقراءة بايتًا بايت. تكون جميع المفاتيح مفاتيح منطقية نسبية، ولا يُدخَل البادئة `x{keyspace}` ولا يُزال إلّا عبر `kv/tikv`.

## الاستخدام

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // تستخدم قيم الصفوف حمولة v2 مدمجة، ولا تسجّل الأعمدة ذات القيمة NULL سوى معرف العمود.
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

  // تُجمَع نوى المسافة باستخدام f32 وفقًا لـ TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum القابل للمقارنة: يُقلَب بت الإشارة، وترتّب قيم NaN العائمة بعد تسويتها فوق موجب اللانهاية.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## الواجهات

### تنسيق الصف v2

- `RowColumn`: معرف عمود مع حمولته المدمجة، وتُشير `None` إلى NULL.
- `encode_row`: تستخدم الصفوف الصغيرة `u8`/`u16_le`، وتتحول تلقائيًا إلى الصفوف الكبيرة `u32_le` عندما يتجاوز معرف العمود 255 أو تتجاوز الحمولة 65535 بايت.
- `encode_row_with_checksum_stream`: تكتب قيم الأعمدة الموحدة حسب ترتيب معرفات الأعمدة التصاعدي في CRC32 متدفقة، ثم تُضيف ذيلًا بحجم 5 أو 9 بايتات، دون تخصيص أي مخزن مؤقت وسيط طوال العملية.
- `RowV2`: بعد التحليل، تبحث باستخدام البحث الثنائي وفقًا لمعرفات الأعمدة، ولا تقوم `get` و`is_null` بإلغاء تسلسل الأعمدة الأخرى؛ وتعيد `verify_checksum_stream` حساب المجموع التدفقي ومقارنته بالذيل.

### Datum القابل للمقارنة

- `KeyDatum`: `Null`، `Bytea`، `Int`، `Uint`، `Float`، `Decimal`، `Duration`، `Json`، `Vector`، `Min`، `Max`.
- `encode_key` / `encode_value`: تولدان ترميز المفتاح القابل للمقارنة وترميز القيمة المدمج على التوالي؛ وتقوم `encode_key_li` بترميز قيم متعددة بشكل متسلسل.
- يُوحد ترميز المفتاح القابل للمقارنة `-0.0` إلى `+0.0` أولًا، ثم يُوحد جميع قيم `NaN` (بما فيها NaN السالبة) إلى NaN القياسية الموجبة، وأخيرًا يقلب بت الإشارة؛ لذلك تكون `NaN` أكبر من موجب اللانهاية وتساوي نفسها. ويحتفظ ترميز القيمة بإشارة `-0.0` وحمولة NaN الأصلية، بما يضمن التطابق بايتًا بايتًا مع TiKV.
- يستخدم طول `COMPACT_BYTES` ترميز varint المتعرج الموقّع الخاص بـ TiKV، وليس varint غير الموقّع.

### المتجهات

- `VectorFloat32` / `VectorFloat32Ref`: بُعد `u32_le` متبوعًا بقيم `f32_le` متتالية، ويمثل المتجه الفارغ `[0, 0, 0, 0]`.
- ترفض عمليات الإنشاء وفك الترميز قيم `NaN` وموجب وسالب اللانهاية رفضًا قاطعًا.
- `l1_distance`، `l2_distance`، `inner_product`، `negative_inner_product`: تُجمَع باستخدام `f32` وفقًا لـ TiKV.
- `l2_norm`: تُجمَع باستخدام `f64` وفقًا لـ pgvector.
- `cosine_distance`: تُرجع NaN عند التعامل مع متجه صفري.

### المفاتيح المنطقية

- `encode_i64` / `decode_i64`: أعداد صحيحة بنظام big-endian مع قلب أعلى بت إشارة.
- مفتاح الصف: `b't' || encode_i64(table_id) || b"_r" || handle`.
- مفتاح الفهرس: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || قيم الأعمدة || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`، بصيغة `tail_len | 125 | 1 | 127 | u16_be(الطول) | handle`؛ وعندما لا يتجاوز الطول 9 بايتات، قد يقرأها TiKV خطأً على أنها ترميز قديم، ولذلك تُرفض مقابض handle القصيرة جدًا.
- `encode_scope_datum`: يُرمّز `_scope_id` في Mode A إلى `[0x04, u64_be(scope_id)]`؛ ويحدد `scope_range` / `scope_index_range` الفاصل شبه المفتوح لهذا النطاق، بينما يمثل الحد الأعلى `u64::MAX` بصيغة `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: سلاسل نصية قابلة للمقارنة في ذاكرة TiKV، تُقسَّم إلى مجموعات من 8 بايتات، مع إضافة أصفار وكتابة علامة `0xFF - عدد البايتات المكملة`.
