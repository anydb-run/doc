# anydb_expr

النواة الخاصة بالتعبيرات العددية الحسابية البحتة في anydb.

تُترجم التعبيرات إلى شرائح مسطحة من نوع `ExprIr`، وتستخدم نفس الـIR لتشغيل التقييم أحادي الصف بدون تخصيص ذاكرة، وكذلك التقييم الدفري المصغر القائم على الأعمدة باستخدام `fearless_simd`. تغطي الدوال المدمجة الدوال العددية الشائعة في PostgreSQL 19، بالإضافة إلى الأعداد الصحيحة الممتدة وJSONB.

لا تعتمد على المُحلِّل أو الدليل أو محرك التخزين، ويمكن تشغيلها دون اتصال بقاعدة البيانات.

## الاستخدام

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// تعبير ثابت: 2 + 3، يُحتفظ به مباشرةً في مقطع للقراءة فقط.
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

// يُكتمل طي الثوابت في مرحلة الترجمة.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// التقييم أحادي الصف: تُقدَّم قيم الأعمدة من سياق التقييم.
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

// التقييم القائم على الأعمدة: تُستخدم نفس الـIR لتصفية الدُفعات المصغرة وتحديث متجه التحديد.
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

للاطلاع على مثال كامل، راجع `examples/expr.rs`.

## الميزات

لا تُفعَّل أي ميزات خاصة بلهجات SQL افتراضيًا؛ تُترجم فقط النواة العددية المستقلة عن اللهجة ودلالات PostgreSQL.

- `pg`: دلالات PostgreSQL وحكم إمكانية الدفع للأسفل.
- `mariadb`: حسابات MariaDB، و`ENUM`/`SET`، و`YEAR`، وتحويل النصوص المتجهية، وJSON، ووحدة `MATCH AGAINST`.
- `oracle`: دوال Oracle الخاصة، بما في ذلك `NVL` و`DECODE` و`TO_CHAR`، بالإضافة إلى تواريخ وفروع التعبيرات النمطية.

تُفعِّل كل وحدة crate عليا فقط اللهجة التي تحتاجها فعليًا للتقييم؛ ولذلك لا تُترجم تعبيرات لهجات SQL عند بناء Valkey وواجهة التحكم.

## الواجهات

- `ExprIr` و`ExprId` و`ExprNode`: شجرة تعبيرات مسطحة تُخزَّن فيها العقد والمعلمات في شريحتين منفصلتين، وتدعم الثوابت من نوع `'static const` والطي في مرحلة الترجمة.
- `EvalCtx` و`eval_row`: التقييم أحادي الصف، الذي يُنفَّذ بالتكرار باستخدام إطار مكدس ثابت، من دون تخصيص ذاكرة للعمليات الحسابية والمقارنات.
- `eval_batch` و`eval_batch_project`: التقييم الدفري المصغر القائم على الأعمدة، حيث تُنفَّذ عمليات التصفية وإسقاط حسابات `int4` باستخدام SIMD، مع تحديث `SelVec`، وتكون النتائج متسقة مع التقييم أحادي الصف.
- `can_cast` و`type_class`: مصفوفة تحويلات تُحدَّد في مرحلة الترجمة، مع التمييز بين التحويلات الضمنية والتعيينية والصريحة.
- `FuncId` و`FUNC_BY_NAME`: سجل للدوال المدمجة يستخدم تجزئة `phf` المثالية.
- `is_tikv_pushable` و`TiKvPushdownPolicy` و`PushdownGuard`: أحكام دلالات الدفع للأسفل في TiKV، مع حفظ النتائج المؤقتة للتعبيرات الفرعية المشتركة في `ExprIr`، بتعقيد قدره `O(V + E)`.
- `SchemaHint` و`ColumnHint`: الأنواع الثابتة للأعمدة والمعلمات، ودقة `numeric`، وقواعد ترتيب النصوص.

## الدوال المدمجة

- النصوص: `lower` و`upper` و`casefold` و`length` و`substr` و`strpos` و`replace` و`split_part` و`like` و`ilike` و`format`، مع اعتماد البحث عن السلاسل الفرعية على `memchr::memmem`.
- التعبيرات النمطية: لا يُستخدم `regex` و`fancy-regex` إلا لمعاملات المستخدم والتعبيرات النمطية ودوال `regexp_*`.
- الوقت وUUID: `now` و`date_trunc` و`extract` و`age` و`timezone`، بالإضافة إلى `uuidv4` و`uuidv7`.
- JSONB: الدوال المقابلة لـ`->` و`->>` و`#>` و`#>>` و`@>` و`?`، والمبنية على `sonic-rs`.
- الرياضيات والتجزئة: `abs` و`ceil` و`floor` و`round` و`sqrt` و`power` و`crc32` وغيرها.
- المتجهات: `vec_l1_distance` و`vec_l2_distance` و`vec_cosine_distance` و`vec_negative_inner_product` و`vec_l2_norm` و`vec_dims`، وهي متوافقة مع `VectorFloat32` في TiKV.
- تُفوَّض عمليات التحقق من التجاوز والقسمة على صفر للأعداد الصحيحة الممتدة من `i8` إلى `u128` إلى `anydb_int`.

## الدفع للأسفل في TiKV

- `ExactPushable`: معاملات متكافئة تمامًا من حيث الدلالة، مثل المنطق ثلاثي القيم و`IS NULL`، ومقارنات الأعداد الصحيحة والبيانات الثنائية ثابتة الطول، و`vec_l2_norm` و`vec_dims`.
- `GuardPushable`: لا يمكن دفعها للأسفل إلا بعد إثبات الشروط في طبقة التنفيذ. تتطلب معاملات الفاصلة العائمة أن تكون المعاملات والنتائج محدودة؛ وتتطلب قسمة الأعداد الصحيحة ألا يكون المقسوم عليه صفرًا وألا يتجاوز خارج القسمة الحد الأقصى؛ وتتطلب مسافات المتجهات ألا يتجاوز تجميع `f32` الحد الأقصى؛ كما تتطلب مسافة جيب التمام أن تكون المتجهات غير صفرية؛ وتتطلب `numeric` ألا تتجاوز الدقة 38.
- `LocalOnly`: المعاملات التي لا يمكن الحفاظ على اتساقها مع TiKV، مثل تحويل الفاصلة العائمة إلى عدد صحيح، و`numeric` غير المحدودة أو التي تتجاوز 38 بتًا، و`~`/`~*` للتعبيرات النمطية، وقواعد ترتيب غير C، و`JSONB` و`INET`، بالإضافة إلى القيم الحرفية من نوع `Int128`/`Uint128`/`Uuid` والمعلمات غير المستبدلة التي لا يستطيع مترجم TiPB معالجتها.

## الدلالات

- المنطق ثلاثي القيم: يُنفَّذ الاختصار في `AND` و`OR`؛ وتتوافق `NOT` و`IS [NOT] DISTINCT FROM` و`CASE` و`COALESCE` و`NULLIF` مع PostgreSQL.
- يُرجَّع الخطأ `22003` عند التجاوز، والخطأ `22012` عند القسمة على صفر.
- يحتفظ تصفية الدُفعات بالصفوف التي تكون نتيجتها `TRUE` فقط، مع إجراء تقاطع بتّي على متجه التحديد الموجود مسبقًا.
