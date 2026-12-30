# anydb_partition

طبقة التقسيم التصريحية في anydb.

تتشارك `RANGE` و`LIST` و`HASH` والتقسيمات الفرعية متعددة الطبقات دليل تقسيم واحد. لكل تقسيم `phys_table_id` مستقل، ولا يتطلب `DROP PARTITION` سوى تدمير نطاق مادي واحد، والزمن المستغرق لا يعتمد على عدد الصفوف التاريخية.

لا يعتمد اقتطاع التقسيمات على `TypePartitionTableScan` الذي لم يُنفَّذ بعد في TiKV؛ فالمخطط يبدأ بالاقتطاع وفقًا للشروط ثم يوسّع التقسيمات المستهدفة إلى عمليات `Append` بزوايا التزامن محدودة. التوجيه النطاقي بحث ثنائي على حدود متصلة، والتوجيه القائمي بحث واحد عن صفيف موحَّد، والتوجيه التجزيئي عملية باقي قسمة واحدة.

تُمنع الإرسال في مرحلة واحدة لعمليات `UPDATE` عبر التقسيمات عندما تختلف الجداول المادية المصدر والهدف، وتُنفَّذ جميعها عبر معاملة Percolator واحدة. للاطلاع على تحديث العروض المادية والصيانة التزايدة لـ CDC راجعوا `anydb_ddl`.

## الاستخدام

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // عند استهداف تقسيم واحد لا يُطلق سوى مسح واحد؛ وحتى عند استهداف عشرات الآلاف من التقسيمات لا تتجاوز النافذة الميزانية.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## الواجهات

### دليل التقسيم

- `SchemeCfg` و`PartitionScheme::new`: تُصرِّح بمفتاح التقسيم والاستراتيجية وهوية الجدول الجذر؛ تتحقق عند الإنشاء من عرض الحدود والنوع والتداخل.
- `PartitionMeta`: اسم التقسيم، رقم الجدول المنطقي، رقم الجدول المادي، تجاوز اختياري لـ `TierPolicy` وحالة دورة الحياة.
- `PartitionDirectory::route`: يوجّه إلى التقسيمات الورقية بناءً على مفتاح التقسيم في كل طبقة، ويُستخدم في `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: يُجري الاقتطاع وفقًا لـ `PartPred` ويعيد قائمة أوراق مرتبة حسب ترتيب النطاق؛ تُستبعد التقسيمات من نوع `Detached` تلقائيًا.
- `PartitionDirectory::attach` و`create_default`: قبل إضافة تقسيم جديد، يمسحان الصفوف الموجودة في تقسيم `DEFAULT` ويرفضان العملية عند التطابق مع حد جديد أو تقسيم صريح.
- `PartitionDirectory::set_tier_policy`: تُطبّق سياسة على مستوى الجدول لكل تقسيم؛ ترفض تقسيمات `Hash` التصنيف التلقائي القائم على النطاقات.
- `begin_detach` و`poll_detach` و`drop_partition`: إزالة على مرحلتين؛ تُرفض الكتابة الجديدة أولًا ثم يُنتظر إخلاء المعاملات القديمة لكل جدول مادي ورقي ضمن هذا التقسيم وشجرته الفرعية، ثم تُدمَّر هذه الجداول المادية. يمكن إعادة الاستدعاء بعد الفشل.
- `PartitionDirectory::publication_identity`: عند صحة `publish_via_partition_root` يُؤخذ رقم الجدول المنطقي من الجدول الجذر، بينما يشير رقم الجدول المادي دائمًا إلى التقسيم الورقي.

### التفرّع والتوقف المبكر المرتب

- `FanoutBudget`: يغلف النافذة التكيفية في `kv/flow`، ويحدد `max_in_flight` الحد الأقصى للتزامن داخل النافذة الواحدة.
- `AppendPlan::execute`: يُقدِّم عمليات المسح حسب النوافذ ويُنفِّذها المستضيف بالتزامن داخل كل نافذة. يزداد عدد النوافذ خطيًا مع عدد التقسيمات بينما يظل عدد عمليات المسح الجارية محدودًا.
- `AppendPlan::execute_stream`: عند اكتمال كل صفحة تُسلَّم إلى المستدعي للاستهلاك دون الاحتفاظ بصفوف التقسيمات السابقة؛ عند إرجاع `ControlFlow::Break` من الاستدعاء العكسي يتوقف التنفيذ فورًا دون مسح التقسيمات اللاحقة، كما يُتحقق من ميزانية الجملة في بداية كل نافذة.
- `OrderedAppendPlan`: عندما يبدأ `ORDER BY` بمفتاح تقسيم نطاق كامل ولا توجد شروط تصفية متبقية، يُجرى المسح حسب ترتيب التقسيمات مع التوقف المبكر؛ يعود التقسيم الافتراضي أو الاستراتيجيات غير النطاقية أو الفرز غير المتوافق تلقائيًا إلى `Append` عادي. يُعدّ عدم استنفاد الصفحة القصيرة خرقًا من جانب المستضيف.

### نقل الصفوف عبر التقسيمات

- `MovePlan`: مسارا المصدر والهدف، مفتاحا التقسيم للطبقتين، الصف القديم والجديد وعناصر الفهرس الخاصة بهما، وقيود التفرد التي تحتاج إلى إعادة تحقق.
- `move_row`: يقفل الصف القديم ويتحقق من تطابق قيمه مع الصف القديم في الخطة، يحذف الصف القديم والفهرس، يتحقق من حدود الهدف وقيود التفرد، يُدخل الصف الجديد والفهرس. يُشغَّل وفقًا لترتيب PostgreSQL أحداث `BEFORE UPDATE` و`BEFORE/AFTER DELETE` و`BEFORE/AFTER INSERT` و`RETURNING`؛ يحمل حدث `BEFORE UPDATE` قيم OLD وNEW معًا. عند عدم تطابق القيم المقفولة يُرجع `40001` لتجنّب نقل صفوف عدّلتها معاملات متزامنة.
- عند اختلاف الجداول المادية المصدر والهدف تكون قيمة `MoveTxnReq::forbid_one_pc` صحيحة دائمًا؛ ومع ذلك لا يزال الخلفية يُرجع خطأً عند محاولة الإرسال في مرحلة واحدة.
- `MoveHost`: دور المستضيف غير القابل للنقل (`!Send`) داخل المعاملة؛ يتولى القفل وقراءة وكتابة الصفوف والفهارس واستكشاف التفرد وإطلاق المحفزات.
