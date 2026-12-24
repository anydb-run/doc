# anydb_expr

نواة تعبيرات سكالر الحاسوبية البحتة في anydb.

تُجمَّع التعبيرات في شريحة مسطَّحة من نوع `ExprIr`؛ ويُشغِّل التمثيل الوسيط نفسه التقييم أحادي الصفّ بدون تخصيص ذاكرة، وكذلك التقييم العمودي للدفعات المصغَّرة القائم على `fearless_simd`. تشمل الدوال المدمجة الدوال القياسية الشائعة في PostgreSQL 19 والأعداد الصحيحة الممتدة وJSONB.

لا يعتمد على مُحلِّلٍ أو دليلٍ أو محرك تخزين، ويمكن تشغيله دون اتصال بقاعدة بيانات.

## الاستخدام

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// تعبير ثابت: 2 + 3، يثبت مباشرةً في مقطع للقراءة فقط.
const SUM_NODE_LI: &[ExprNode] = &[
  ExprNode::Int4(2),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
const SUM: ExprIr<'static> = ExprIr::from_node_li(SUM_NODE_LI);

// يُنجز طي الثوابت أثناء التجميع.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// تقييم الصف الواحد: تُزَوَّد قيم الأعمدة من قِبل سياق التقييم.
const ROW_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let row = [Datum::Int4(7)];
let ctx = EvalCtx::new(&row, &[]);
let row_expr = ExprIr::from_node_li(ROW_NODE_LI);
assert_eq!(eval_row(&row_expr, ExprId(2), &ctx)?, Datum::Int4(10));

// تقييم عمودي: يستخدم التمثيل الوسيط نفسه لتصفية الدفعات المصغَّرة وتحديث متجه التحديد.
const FILTER_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(5),
  ExprNode::Binary {
    op: BinaryOp::Gt,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let mut batch = BatchChunk::new(&[SqlType::Int4])?;
batch.push_row(&[Datum::Int4(3)])?;
batch.push_row(&[Datum::Int4(9)])?;
batch.push_row(&[Datum::Null])?;

let filter = ExprIr::from_node_li(FILTER_NODE_LI);
eval_batch(&filter, ExprId(2), &mut batch, &[])?;
assert_eq!(batch.selected().collect::<Vec<_>>(), vec![1]);
# Ok::<(), anydb_expr::Error>(())
```

راجع `examples/expr.rs` لمثال كامل.

## الميزات

لا تُفعَّل أي ميزات لهجة افتراضيًا؛ يُجمَّع فقط النوى القياسية المستقلة عن لهجة SQL ودلالات PostgreSQL.

- `pg`: دلالات PostgreSQL وحكم الدفع للأسفل.
- `mariadb`: حسابات MariaDB و`ENUM`/`SET` و`YEAR` وتحويلات النصوص المتجهة وJSON ووحدة `MATCH AGAINST`.
- `oracle`: دوال خاصة بـ Oracle، من ضمنها `NVL` و`DECODE` و`TO_CHAR` وفروع التاريخ والتعبيرات النمطية.

يُفعِّل كل وحدة crate فرعية لهجة واحدة هي التي تُقيَّم فعليًا؛ لذا لا تُجمَّع Valkey وبنية مستوى التحكم تعبيرات لهجات SQL.

## الواجهات

- `ExprIr` و`ExprId` و`ExprNode`: شجرة تعبيرات مسطَّحة تُخزَّن فيها العقد والمعلمات في شريحتين مستقلّتين، وتدعم الثوابت من نوع `'static const` والطي أثناء التجميع.
- `EvalCtx` و`eval_row`: تقييم أحادي الصفّ يُنفَّذ تكراريًا ضمن إطار مكدّس ثابت؛ ولا تخصص عمليات الحساب والمقارنة ذاكرة.
- `eval_batch` و`eval_batch_project`: تقييم عمودي دفعي مصغَّر؛ يستخدم التصفية وإسقاط حسابات `int4` تقنية SIMD، ويُحدِّث `SelVec` ويُنتج نتائج متطابقة مع التقييم أحادي الصفّ.
- `can_cast` و`type_class`: مصفوفة تحويلات تُستخدَم وقت التجميع للتمييز بين التحويل الضمني وتحويل الإسناد والتحويل الصريح.
- `FuncId` و`FUNC_BY_NAME`: جدول تسجيل الدوال المدمجة المعتمد على التجزئة المثالية عبر `phf`.
- `is_tikv_pushable` و`TiKvPushdownPolicy` و`PushdownGuard`: معيّنات دلالات الدفع إلى TiKV، تُخزِّن التبعيرات الفرعية المشتركة في `ExprIr` مؤقتًا (تذكُّر) بتعقيد `O(V + E)`.
- `SchemaHint` و`ColumnHint`: الأنواع الثابتة للأعمدة والمعاملات، ودقة `numeric`، وقواعد فرز النصوص.

## الدوال المدمجة

- السلاسل النصية: `lower` و`upper` و`casefold` و`length` و`substr` و`strpos` و`replace` و`split_part` و`like` و`ilike` و`format`؛ والبحث عن السلاسل الفرعية مدعوم عبر `memchr::memmem`.
- التعبيرات النمطية: تُستخدَم مكتبتا `regex` و`fancy-regex` فقط لمعاملات regex التي يعرّفها المستخدم ولدوال `regexp_*`.
- الوقت وUUID: `now` و`date_trunc` و`extract` و`age` و`timezone`، فضلًا عن `uuidv4` و`uuidv7`.
- JSONB: الدوال المقابلة لـ `->` و`->>` و`#>` و`#>>` و`@>` و`?`، مدعومة عبر `sonic-rs`.
- الرياضيات والتجزئة: `abs` و`ceil` و`floor` و`round` و`sqrt` و`power` و`crc32` وغيرها.
- المتجهات: `vec_l1_distance` و`vec_l2_distance` و`vec_cosine_distance` و`vec_negative_inner_product` و`vec_l2_norm` و`vec_dims`؛ وتتوافق النواة الدقيقة مع `VectorFloat32` في TiKV.
- يُعهد بفحص تجاوز السعة والقسمة على الصفر للأعداد الصحيحة الموسَّعة (من `i8` إلى `u128`) إلى `anydb_int`.

## الدفع إلى TiKV

- `ExactPushable`: معامِلات ذات دلالة مكافئة تمامًا لتلك في TiKV، تشمل المنطق ثلاثي القيم و`IS NULL` ومقارنة الأعداد الصحيحة والقيم الثنائية بطول ثابت و`vec_l2_norm` و`vec_dims`.
- `GuardPushable`: لا يُدفع إلا بعد إثبات استيفاء الشروط المطلوبة في طبقة التنفيذ. تشترط معامِلات الفاصلة العائمة أن تكون المعاملات والناتج قيمًا محدودة؛ وتُشترط قسمة الأعداد الصحيحة أن يكون المقسوم عليه غير صفري وألا يتجاوز الناتج السعة؛ وتشترط معامِلات مسافة المتجهات ألا يتجاوز تجميع `f32` السعة؛ كما تشترط المسافة المتطابقة أن يكون المتجه غير صفري؛ وتشترط `numeric` ألا تتجاوز الدقة 38 بتًا.
- `LocalOnly`：المشغِّلات التي لا يمكنها الحفاظ على دلالات متسقة مع TiKV، مثل تحويل الفلوت إلى صحيح، وقيم `numeric` غير المحدودة أو التي تتجاوز 38 خانة، والتعبيرات النمطية `~`/`~*`، وقواعد الفرز غير C، و`JSONB` و`INET`، بالإضافة إلى القيم الحرفية `Int128`/`Uint128`/`Uuid` التي لا يستطيع مُترجم TiPB توليدها، والباراميترات غير المستبدلة.

## الدلالات

- المنطق ثلاثي القيمة: تدعم `AND` و`OR` التقييم بالطريق القصيرة؛ أما `NOT` و`IS [NOT] DISTINCT FROM` و`CASE` و`COALESCE` و`NULLIF` فتتبع دلالات PostgreSQL.
- يعيد التجاوز `22003`؛ ويعيد القسمة على صفر `22012`.
- يحتفظ الترشيح المجمَّع بالصفوف التي تكون نتيجتها `TRUE` فقط؛ وتُطبَّق عملية «وَ» البتية على متجهات التحديد الموجودة.
