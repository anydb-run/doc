# anydb_expr

نواة تعبيرات سكالر الحاسوبية البحتة في anydb.

تُترجَم التعبيرات إلى شريحة مسطّحة من `ExprIr`؛ وتُشغِّل نفس الـ IR كلًّا من التقييم أحادي الصف بدون تخصيص ذاكرة والتقييم العمودي بالدفعات المصغَّرة المستند إلى `fearless_simd`. تغطي الدوال المدمجة سكالر PostgreSQL 19 الشائعة والأعداد الصحيحة الموسَّعة وJSONB.

لا تعتمد على أيّ محلّل لغويّ أو فهرس أو محرّك تخزين، ويمكن تشغيلها دون اتصال بقاعدة بيانات.

## الاستخدام

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// تعبير ثابت: 2 + 3، يُخزَّن مباشرةً في القسم للقراءة فقط.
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

// يتمّ إتمام طيّ الثوابت في وقت الترجمة.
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

// التقييم العمودي: تُصفّي نفس الـ IR دفعةً مصغَّرة وتحدّث متجه التحديد.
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

افتراضيًا، لا تُفعَّل أيّ ميزات خاصّة بلهجة قاعدة بيانات؛ بل تُترجَم النواة السكالر المستقلّة عن اللهجة ودلالات PostgreSQL فقط.

- `pg`: دلالات PostgreSQL وتحديد الدفع للأسفل.
- `mariadb`: العمليات الحسابية في MariaDB، و`ENUM`/`SET`، و`YEAR`، وتحويل النصوص المتجهية، وJSON، ووحدة `MATCH AGAINST`.
- `oracle`: دوال خاصّة بـ Oracle، بما في ذلك `NVL` و`DECODE` و`TO_CHAR`، وفروع التواريخ والتعبيرات النمطية.

كل حزمة تابعة للمصدر لا تفعّل سوى اللهجات التي تقيّمها فعليًا؛ ولذلك لا تُترجم تعبيرات لهجات SQL في عمليات بناء Valkey وcontrol-plane.

## الواجهات

- `ExprIr`، `ExprId`، `ExprNode`: شجرة تعبيرات مسطّحة تُخزَّن فيها العقد والحجج في شريحتين منفصلتين، وتدعم الثوابت من نوع `'static const` والطيّ في وقت التجميع.
- `EvalCtx`، `eval_row`: تقييم صف واحد يُنفَّذ تكراريًا ضمن إطار مكدس ثابت؛ ولا تُجري العمليات الحسابية والمقارنات أي تخصيصات للذاكرة.
- `eval_batch`، `eval_batch_project`: تقييم دفعي مصغّر قائم على الأعمدة؛ ويستخدم التصفية وإسقاطات حسابات `int4` تقنية SIMD، ويحدّث `SelVec`، ويُنتج نتائج متوافقة مع تقييم الصف الواحد.
- `can_cast`، `type_class`: مصفوفة تحويلات تُحدَّد في وقت التجميع، وتميّز بين التحويلات الضمنية والتحويلات بالتعيين والتحويلات الصريحة.
- `FuncId`، `FUNC_BY_NAME`: سجل مدمج للدوال يستخدم التجزئة المثالية `phf`.
- `is_tikv_pushable`، `TiKvPushdownPolicy`، `PushdownGuard`: تحديد دلالات الدفع إلى TiKV، مع تخزين النتائج مؤقتًا عبر التعبيرات الفرعية الشائعة في `ExprIr`، وبتعقيد قدره `O(V + E)`.
- `SchemaHint`، `ColumnHint`: نوع ثابت ودقة `numeric` وترتيب نصي للأعمدة والمعاملات.

## الدوال المدمجة

- النصوص: `lower`، `upper`، `casefold`، `length`، `substr`، `strpos`، `replace`، `split_part`، `like`، `ilike`، `format`؛ ويعتمد البحث عن السلاسل الفرعية على `memchr::memmem`.
- التعبيرات النمطية: لا تستخدم `regex` و`fancy-regex` سوى عوامل التعبيرات النمطية التي يحددها المستخدم ودوال `regexp_*`.
- الوقت وUUID: `now`، `date_trunc`، `extract`، `age`، `timezone`، بالإضافة إلى `uuidv4` و`uuidv7`.
- JSONB: دوال تقابل `->` و`->>` و`#>` و`#>>` و`@>` و`?`، وتعتمد على `sonic-rs`.
- الرياضيات والتجزئة: `abs`، `ceil`، `floor`، `round`، `sqrt`، `power`، `crc32`، وغيرها.
- المتجهات: `vec_l1_distance`، `vec_l2_distance`، `vec_cosine_distance`، `vec_negative_inner_product`، `vec_l2_norm`، `vec_dims`؛ ويتوافق النواة المصغّرة مع `VectorFloat32` في TiKV.
- يُحال التحقق من تجاوز السعة والقسمة على الصفر للأعداد الصحيحة الموسّعة (من `i8` إلى `u128`) إلى `anydb_int`.

## الدفع إلى TiKV

- `ExactPushable`: عوامل تتطابق دلالاتها تمامًا مع TiKV، بما يشمل المنطق ثلاثي القيم، و`IS NULL`، ومقارنات الأعداد الصحيحة والبيانات الثنائية ثابتة الطول، و`vec_l2_norm`، و`vec_dims`.
- `GuardPushable`: قابل للدفع فقط بعد أن تثبت طبقة التنفيذ الشروط المطلوبة. تتطلب معاملات الفاصلة العائمة أن تكون المعاملات والنتائج منتهية؛ ويتطلب قسمة الأعداد الصحيحة قاسمًا غير صفري وحاصل قسمة لا يتجاوز السعة؛ وتتطلب معاملات المسافة المتجهية ألا يتجاوز تراكم `f32` السعة؛ كما تتطلب مسافة جيب التمام بالضرورة متجهات غير صفرية؛ ويتطلب النوع `numeric` ألا تتجاوز الدقة 38 رقمًا.
- `LocalOnly`: المعاملات التي لا يمكن الحفاظ على اتساقها مع TiKV، مثل التحويل من فاصلة عائمة إلى عدد صحيح، وقيم `numeric` غير محدودة أو ذات أكثر من 38 رقمًا، والتعبيرات النمطية `~`/`~*`، والتصنيفات غير التابعة لـ C، و`JSONB`، و`INET`، بالإضافة إلى القيم الحرفية من أنواع `Int128`/`Uint128`/`Uuid` والمعاملات غير المستبدلة التي لا يستطيع مُجمِّع TiPB إصدارها.

## الدلالات

- المنطق ثلاثي القيم: يُنفَّذ `AND` و`OR` بقصر التقييم؛ وتتبع `NOT` و`IS [NOT] DISTINCT FROM` و`CASE` و`COALESCE` و`NULLIF` دلالات PostgreSQL.
- يُرجع تجاوز السعة الرمز `22003`؛ وتُرجع القسمة على صفر الرمز `22012`.
- تحتفظ التصفية الدفعية فقط بالصفوف التي تكون نتيجتها `TRUE`؛ ويُجرى تقاطع بتّي مع متجه التحديد الحالي إن وُجد.
