# anydb_expr

ליבת ביטויים סקלריים לחישוב בלבד של anydb.

הביטויים ממופים לפרוסה שטוחה של `ExprIr`; אותו IR מניע הן הערכה חד־שורתית ללא הקצאות והן הערכה מיקרו־גרעינית עמודתית המבוססת על `fearless_simd`. הפונקציות המובנות כוללות פונקציות סקלריות נפוצות מ־PostgreSQL 19, מספרים שלמים מורחבים ו־JSONB.

אין תלות במפרש, בספרייה או במנוע אחסון; ניתן להריצה לא־מחוברת למסד הנתונים.

## שימוש

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// ביטוי קבוע: 2 + 3, המוצב ישירות בקטע קריאה־לבד.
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

// קיפול קבועים מבוצע בשלב התרגום.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// הערכה חד־שורתית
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

// הערכה עמודתית: אותו IR מסנן מיקרו־חבילות ומעדכן את וקטור הבחירה.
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

לדוגמה מלאה, ראו `examples/expr.rs`.

## תכונות

כברירת מחדל אינן מופעלות תכונות ניב; מתקמלים רק ליבות סקלריות בלתי תלויות בניב ופירוש PostgreSQL.

- `pg`: פירוש PostgreSQL והחלטת דחיפה למטה.
- `mariadb`: חשבון MariaDB, `ENUM`/`SET`, `YEAR`, המרת ווקטורים לטקסט, JSON ומודול `MATCH AGAINST`.
- `oracle`: פונקציות ייעודיות ל־Oracle, לרבות `NVL`, `DECODE`, `TO_CHAR`, תאריכים וענפים רגולריים.

כל crate עליון פותח רק את הניבים שהוא אכן מעריך; לכן בניית Valkey ומשטח השליטה אינה מקמלת ביטויי ניב SQL.

## ממשקים

- `ExprIr`, `ExprId`, `ExprNode`: עץ ביטויים שטוח; צמתים ופרמטרים מאוחסנים בשני חיתוכים בנפרד; תומך בקבועים `'static const` וקליטה בזמן קומפילציה.
- `EvalCtx`, `eval_row`: הערכת שורה יחידה; הרצה איטרטיבית במסגרת ערימה קבועה; חשבון והשוואות ללא הקצאה.
- `eval_batch`, `eval_batch_project`: הערכת מיקרו־חבילה עמודתית; סינון והטלה חשבונית של `int4` דרך SIMD; עדכון `SelVec`; התוצאה זהה להערכת שורה יחידה.
- `can_cast`, `type_class`: מטריצת המרות בזמן קומפילציה; מבחין בין המרה סמויה, המרת שפיכה והמרה מפורשת.
- `FuncId`, `FUNC_BY_NAME`: רישום פונקציות מובנות באמצעות ההש hashing המושלם של `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: החלטת פירוש הדחיפה למטה של TiKV; מומש לפי ביטויים משותפים של `ExprIr`; מורכבות `O(V + E)`.
- `SchemaHint`, `ColumnHint`: תיפי סטטיים של עמודות ופרמטרים, דיוק `numeric` וכללי סידור טקסט.

## פונקציות מובנות

- מחרוזות: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; חיפוש תת־מחרוזת מבוסס `memchr::memmem`.
- ביטויים רגולריים: רק אופרטורי רגולר של המשתמש והפונקציות `regexp_*` משתמשים ב־`regex` וב־`fancy-regex`.
- זמן ו־UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, וכן `uuidv4`, `uuidv7`.
- JSONB: פונקציות התואמות ל־`->`, `->>`, `#>`, `#>>`, `@>`, `?`, מבוססות `sonic-rs`.
- מתמטיקה ו־האשים: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ועוד.
- ווקטורים: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; ליבות המיקרו תואמות ל־`VectorFloat32` של TiKV.
- בדיקות חריגה וחלוקה באפס עבור סוגים שלמים מורחבים מ־`i8` ועד `u128` מועברות ל־`anydb_int`.

## דחיפה למטה של TiKV

- `ExactPushable`: אופרטורים בעלי פירוש שקול לחלוטין: לוגיקה תלת־ערכית, `IS NULL`, השוואות של מספרים שלמים ובינאריים באורך קבוע, `vec_l2_norm` ו־`vec_dims`.
- `GuardPushable`: ניתן לדחוף למטה רק לאחר שהשכבה המבצעת מוכיחה את התנאים. אופרטורי נקודה צפה דורשים שהאופרנדים והתוצאה יהיו סופיים; חילוק שלמים דורש מחלק שאינו אפס ושארית שאינה חורגת; מרחק ווקטורי דורש שאסמון `f32` לא יחריג; מרחק קוסינוס דורש גם ווקטור שאינו אפס; `numeric` דורש דיוק שלא יעלה על 38.
- `LocalOnly`: אופרטורים שאינם יכולים לשמור על עקביות עם TiKV: המרת נקודה צפה לשלם, `numeric` ללא גבול או מעל 38 ספרות, רגולריים `~`/`~*`, כללי סידור שאינם C, `JSONB` ו־`INET`; וכן ליטרלים של `Int128`/`Uint128`/`Uuid` ופרמטרים שלא הוחלפו, שאינם ניתנים למימוש בידי קומפילר TiPB.

## פירושים

- לוגיקה תלת־ערכית: `AND`, `OR` קיצור; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` תואמים ל־PostgreSQL.
- חריגה מחזירה `22003`; חלוקה באפס מחזירה `22012`.
- סינון באצווה שומר רק שורות שהתוצאה שלהן `TRUE`; וקטור הבחירה הקיים עובר חיתוך סיביתי.
