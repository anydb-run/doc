# anydb_index

الفهرس الثانوي وقيم التكتُّل وفهرس التّجهات والتعبئة عبر الإنترنت في anydb.

ترميز المفاتيح والقيم متّسق تمامًا مع `IndexScanExecutor` في TiKV 9: يُكتب الفهرس التكتُّلي الفريد في `IndexValueForClusteredIndexVersion1`، بينما يُضاف المُعرِّف إلى نهاية المفتاح في الفهارس العادية، ولكلٍّ من `NULLS DISTINCT` و`NULLS NOT DISTINCT` في PostgreSQL دلالة محددة. تُقيَّم الفهارس الجزئية والفهارس القائمة على التعبيرات محليًا قبل الكتابة، وتُخزَّن أعمدة التغطية في `INCLUDE` بقيم محلية ويفكّها `KvScan` دون دفعها إلى TiKV.

يوفر فهرس التّجهات جدولًا للجوار بصيغة KV وتخطيطًا ثنائيًا لـ`VectorFloat32`، مقسَّمًا وفق `[0x04, scope]` لنمط Mode A، ويدعم البحث باستخدام L2 وجيب التمام والجداء الداخلي. يستخدم إنشاء الفهرس عبر الإنترنت آلةَ حالات `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`، ولا يرى مُحسِّن الخوارزمية إلا حالة `Public`.

## الاستخدام

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // فكّ الترميز إلى أعمدة المفتاح وأعمدة INCLUDE والمُعرِّف، دون الحاجة إلى الرجوع إلى الجدول الأصلي.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## الواجهات

### المفاتيح والقيم

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` بطول ثابت ثمانية بايتات؛ `Common` (الذي يشمل جميع جداول Mode A) يستخدم رأسًا مُنمَطًا `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: يحدَّد ما إذا كان سيُضاف المُعرِّف وعلامة القيمة وفقًا لـ`UNIQUE NULLS [NOT] DISTINCT`؛ و`IndexSpec::key_of` يرمِّز المفتاح فقط ويُستخدَم في الحذف وإعادة استخدام الفهارس التغطية.
- `IndexSpec` يخزِّن بادئة المفتاح المُشترَكة عند أول استخدام، فتتوقف المدخلات اللاحقة وفكّ الترميز عن إعادة التحقق من التخطيط.
- `IndexSpec::decode`: يُعيد ترميم أعمدة المفتاح وأعمدة `INCLUDE` والمُعرِّف.
- `supports_tikv_index_pushdown`: يعيد `false` عند وجود أعمدة `INCLUDE`.

### الفهارس الجزئية والفهارس القائمة على التعبيرات

- `ExprPlan`: يُترجَم من بايتات في الدليل بواسطة `compile_expr`، ويعيد استخدام تقييم IR المسطَّح في `anydb_expr`.
- `Maintainer::on_update`: عندما يتغيَّر الوصف بين `false/NULL <-> true`، تتم إضافة أو إزالة المدخلات المقابلة فقط.

### الفهرس التّجهاتي

- `KvHnsw`: نطاقات المفاتيح لصفوف الجوار وصفوف التّجهات وصفوف العلامات الحاذبة والطابور المُنتظَر للدمج، مع عزل طبيعي لنطاقات Mode A.
- `KvHnswIndex::put_node`، `enqueue`، `flush_delta`، `mark_tombstone`، `search`: الكتابة والدمج والعلامات الحاذبة والبحث؛ البحث يستكمل الجوار المحدود على الرسم المتناثر دون أن يتدهور إلى مسح كامل للّجهات.
- `KvHnswIndex::with_logical_prefix`: يستبدل بادئة الجدول الفيزيائي في SQL بالبادئة المنطقية للمُستدعي، لتمكن محركات غير SQL مثل Valkey Search من مشاركة التنفيذ نفسه في تنظيم مستقل ونطاق استرداد مستقل.
- `KvHnswIndex::with_hnsw_params`: يحدد قيمتي `M` و`EF_CONSTRUCTION` المستخدمتين عند كتابة صف الإعدادات لأول مرة.
- `UpperLayerCache`: كاش للقراءة فقط لصفوف الجوار مبني على `BoundedLru`؛ عند الإصابة لا يُقرأ صف العلامات الحاذبة بشكل إضافي، والدمج يُبطل فقط المفاتيح المُعدَّلة.

### التعبئة عبر الإنترنت

- `IndexState`: `Absent`، `DeleteOnly`، `WriteOnly`، `WriteReorg`، `Public`.
- `Maintainer::on_insert`، `on_delete`، `backfill`: يقرر وفقًا للحالة ما إذا كان سيُصار إلى صيانة العمليات والحذف.
- `write_reorg_batch`: يُدخل عددًا محدودًا من المدخلات التاريخية في معاملة TiKV واحدة؛ عندما يُرجع التثبيت أحادي المراحل `one_pc_commit_ts` يُنهي مباشرة دون إرسال `Commit` إضافي. التثبيت ثنائي المراحل يأخذ القيمة الأكبر بين `min_commit_ts` و`tso`، وعند فشل التثبيت يُسحَب القفل بأقصى جهد. المدخلات المُخفَّضة بـ`NULLS DISTINCT` لا تعود تُرفق بـ`Assertion::NotExist`، فتكرار التعبئة لن يُسبِّب خطأً في اكتشاف تعارض الفريدة.
