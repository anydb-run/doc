# anydb_tuple

طبقة الترميز/فك الترميز بين قيم PostgreSQL وتنسيق تخزين TiKV 9 (تنسيق الصفوف v2، وComparable Datum، و`VectorFloat32`، والمفاتيح المنطقية النسبية).

يتشارك كل من محرك التنفيذ المحلي، وتخزين الصفوف في TiKV، وCoprocessor DAG هذه الطبقة، مما يضمن الاتساق على مستوى البايت بين عمليات الكتابة والقراءة. تكون المفاتيح دائمًا مفاتيح منطقية نسبية؛ ولا يضيف البادئة `x{keyspace}` أو يزيلها سوى `kv/tikv`.

## الاستخدام

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // تستخدم قيم الصفوف حمولة v2 مدمجة؛ ولا تسجل الأعمدة ذات القيمة NULL سوى معرف العمود.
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

  // تُجمع نوى المسافة باستخدام f32، بما يتوافق مع TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: يُنعكس بت الإشارة؛ وتُوحَّد قيم NaN العائمة بحيث تُرتَّب بعد اللانهاية الموجبة.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## الواجهات

### تنسيق الصفوف الإصدار الثاني (Row Format v2)

- `RowColumn`: معرف العمود والحمولة المدمجة؛ وتشير `None` إلى القيمة NULL.
- `encode_row`: تستخدم الصفوف الصغيرة `u8`/`u16_le`؛ وعندما يتجاوز معرف العمود 255 أو تتجاوز الحمولة 65535 بايت، يتم التبديل تلقائيًا إلى تنسيق الصفوف الكبيرة `u32_le`.
- `encode_row_with_checksum_stream`: تكتب قيم الأعمدة الموحَّدة حسب ترتيب معرفات الأعمدة التصاعدي في CRC32 متدفقة، ثم تضيف ذيلًا بحجم 5 أو 9 بايتات، دون تخصيص أي مخزن مؤقت وسيط طوال العملية.
- `RowV2`: بعد التحليل تُجرى عملية بحث ثنائي حسب معرف العمود؛ ولا تقوم `get` و`is_null` بفك تسلسل الأعمدة الأخرى. وتعيد `verify_checksum_stream` حساب المجموع التدقيقي بطريقة متدفقة، ثم تقارنه بمجموع الذيل التدقيقي.

### Comparable Datum

- `KeyDatum`: `Null`، `Bytea`، `Int`، `Uint`، `Float`، `Decimal`، `Duration`، `Json`، `Vector`، `Min`، `Max`.
- `encode_key` / `encode_value`: تُنشئان على التوالي ترميزًا للمفتاح قابلًا للمقارنة وترميزًا مدمجًا للقيمة؛ بينما تتيح `encode_key_li` ترميز قيم متعددة بشكل متتالٍ.
- يُوحِّد ترميز المفتاح القابل للمقارنة أولًا `-0.0` إلى `+0.0`، ثم يوحِّد جميع قيم `NaN` (بما في ذلك NaN السالبة) إلى NaN موجبة موحَّدة، وأخيرًا ينعكس بت الإشارة؛ ولذلك تكون `NaN` أكبر من اللانهاية الموجبة وتساوي نفسها. أما ترميز القيمة فيحتفظ بإشارة `-0.0` وحمولة NaN الأصلية، لضمان الاتساق بايتًا ببايت مع TiKV.
- يستخدم الطول في `COMPACT_BYTES` أعداد TiKV الصحيحة متغيرة الطول ذات الإشارة بتشفير zig-zag، وليس الأعداد الصحيحة متغيرة الطول غير الموقّعة.

### المتجهات

- `VectorFloat32` / `VectorFloat32Ref`: تتكون من بُعد `u32_le` تتبعه قيم `f32_le` متتالية؛ ويمثّل المتجه الفارغ `[0, 0, 0, 0]`.
- يُرفَض تمامًا استخدام `NaN` أو اللانهاية الموجبة/السالبة عند الإنشاء وفك الترميز.
- `l1_distance`، `l2_distance`، `inner_product`، `negative_inner_product`: تتوافق مع TiKV وتستخدم `f32` للجمع التراكمي.
- `l2_norm`: تتوافق مع pgvector وتستخدم `f64` للجمع التراكمي.
- `cosine_distance`: تُرجِع `NaN` للمتجه الصفري.

### المفاتيح المنطقية

- `encode_i64` / `decode_i64`: أعداد صحيحة big-endian، مع عكس بت الإشارة الأكثر أهمية.
- مفتاح الصف: `b't' || encode_i64(table_id) || b"_r" || handle`.
- مفتاح الفهرس: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`، ويُرمَّز على النحو: `tail_len | 125 | 1 | 127 | u16_be(length) | handle`؛ وعندما يكون الطول 9 بايتات أو أقل، قد يقرأه TiKV خطأً على أنه ترميز من الإصدار القديم، ولذلك تُرفض المقابلات القصيرة جدًا.
- `encode_memcmp` / `decode_memcmp`: سلاسل TiKV القابلة للمقارنة في الذاكرة، مقسَّمة إلى كتل بحجم 8 بايتات، مع حشو الأجزاء الناقصة بالأصفار، متبوعة بالعلامة `0xFF - pad_bytes`.
