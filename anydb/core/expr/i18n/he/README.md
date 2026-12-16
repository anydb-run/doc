# anydb_expr

גרעין הביטויים הסקלריים של anydb, המבצע חישובים טהורים.

ביטויים מועברים לרצועה שטוחה של `ExprIr`; אותו IR מניע הן הערכה של שורה יחידה ללא הקצאה והן הערכה עמודתית של מקטעים זעירים המבוססת על `fearless_simd`. הפונקציות המובנות כוללות סקלרים נפוצים של PostgreSQL 19, מספרים מורחבים ו-JSONB.

אין לו תלות במפרש, בקטלוג או במנוע אחסון, וניתן להפעילו לא מקוון ללא חיבור למסד נתונים.

## שימוש

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// ביטוי קבוע: 2 + 3, נמצא ישירות בסיגמנט הקריאה-בלבד.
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

// הצמצום של קבועים מושלם בזמן התרגום.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// הערכה של שורה יחידה: ערכי העמודות מסופקים על ידי הקשר ההערכה.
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
assert_eq!(eval_row(&row_expr, ExprId(2), &ctx)?, Datum

// הערכה עמודתית: אותו ייצוג ביניים מסנן מיקרו-חבילה ומעדכן את וקטור הבחירה.
קבוע FILTER_NODE_LI: &[ExprNode] = &[
  ExprNode::עמודה(0),
  ExprNode::Int4(5),
  ExprNode::בינארי {
    פעולה: פעולה בינארית::גדול מ,
    שמאל: מזהה ביטוי(0),
    ימין: מזהה ביטוי(1),
  },
];
הגדרה משתנה חבילה = יצירת חבילה(&[סוג SQL::Int4])?;
חבילה.הוסף שורה(&[נתון::Int4(3)])?;
חבילה.הוסף שורה(&[נתון::Int4(9)])?;
חבילה.הוסף שורה(&[נתון::null])?;

הגדרה מסנן = יצירת מסנן מ-node_li(FILTER_NODE_LI);
הערכת חבילה(&מסנן, מזהה ביטוי(2), &mut חבילה, &[])?;
בדיקת שוויון!(הבחירה של החבילה.איסוף למערך(), מערך [1]);
# סדר::<(), שגיאת anydb_expr>(())
```

ראו `דוגמאות/expr.rs` עבור דוגמה מלאה.

## תכונות

ברירת מחדל, אין תכונות דיאלקט מופעלות; רק ליבת סקלר בלתי תלויה בדיאלקט והגדרות PostgreSQL מותקנות.

- `pg`: הגדרות PostgreSQL וקביעת דחף למטה.
- `mariadb`: חשבון MariaDB, `ENUM`/`SET`, `YEAR`, המרת טקסט וקטורי, JSON, והמודול `MATCH AGAINST`.
- `oracle`: פונקציות ייחודיות ל-Oracle, כולל `NVL`, `DECODE`, `TO_CHAR`, ענפי תאריך וביטויים רגולריים.

כל גרינה (crate) מקורית מאפשרת רק את הדיאלקטים שהיא אכן מעריכה; לכן בניית Valkey ובניית מישור השליטה אינן מקמפלות ביטויי דיאלקט SQL.

## ממשקים

- `ExprIr`, `ExprId`, `ExprNode`: עץ ביטויים שטוח שבו צמתים וארגומנטים מאוחסנים בשני פלחים נפרדים, התומך בקבועי `'static const` ובקיפול בזמן הקומפילציה.
- `EvalCtx`, `eval_row`: הערכה של שורה יחידה המתבצעת באופן איטרטיבי על מסגרת ערימה קבועה; פעולות חשבון והשוואות אינן מבצעות הקצאות.
- `eval_batch`, `eval_batch_project`: הערכה בטורים במיקרו־מקבצים; סינון והצגות חשבון של `int4` משתמשים ב־SIMD, מעדכנים את `SelVec`, ומפיקים תוצאות תואמות להערכת שורה יחידה.
- `can_cast`, `type_class`: מטריצת type-cast בזמן קומפילציה המבחין בין הוספות סתמיות, הוספות השמה והוספות מפורשות.
- `FuncId`, `FUNC_BY_NAME`: רישום פונקציות מובנות המבוסס על השתמשה בהאשינג מושלם של `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: קביעת סמנטיקת דחפה ל־TiKV, הממוראת (memoized) על תת־ביטויים משותפים ב־`ExprIr` במורכבות של `O(V + E)`.
- `SchemaHint`, `ColumnHint`: סוג סטטי, דיוק `numeric` וקוליישן טקסט עבור עמודות ופרמטרים.

## פונקציות מובנות

- מחרוזות: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; חיפוש תת־מחרוזות נתמך על ידי `memchr::memmem`.
- ביטויים רגולריים: רק אופרטורי regex המוגדרים על ידי המשתמש והפונקציות `regexp_*` משתמשים ב־`regex` וב־`fancy-regex`.
- זמן ו־UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, וכן `uuidv4` ו־`uuidv7`.
- JSONB: פונקציות התואמות ל־`->`, `->>`, `#>`, `#>>`, `@>` ו־`?`, הנתמכות על ידי `sonic-rs`.
- מתמטיקה והאשינג: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ועוד.
- ווקטורים: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; המיקרו־ליבה תואמת ל־`VectorFloat32` של TiKV.
- בדיקות על־גבול ובדיקות חלוקה באפס עבור מספרים שלמים מורחבים (`i8` עד `u128`) מועברות ל־`anydb_int`.

## דחפה ל־TiKV

- `ExactPushable`: אופרטורים שסמנטיקתם שוואה לחלוטין לזו של TiKV, כולל לוגיקה תלת־ערכית, `IS NULL`, השוואות של מספרים שלמים ושל נתונים בינאריים באורך קבוע, `vec_l2_norm` ו־`vec_dims`.
- `GuardPushable`: ניתן לדחוף רק לאחר ששכבת הביצוע מוכיחה את התנאים הנדרשים. אופרטורי נקודה צפה דורשים שהאופרנדים ושתוצאותיהם יהיו סופיים; חילוק שלמים דורש מחלק שאינו אפס ומנת שאינה גוררת שפעולת יתר; אופרטורי מרחק בין וקטורים דורשים שהצטברות `f32` לא תגרום לשפעולת יתר; מרחק קוסינוס דורש בנוסף וקטורים שאינם אפס; `numeric` דורש דיוק שלא יעלה על 38 ספרות.
- `LocalOnly`: אופרטורים שלא ניתן לשמור על עקביותם עם TiKV, כגון המרה מנקודה צפה לשלם, ערכי `numeric` בלתי מוגבלים או בעלי יותר מ-38 ספרות, ביטויים רגולריים `~`/`~*`, סידורי קולות שאינם C, `JSONB` ו-`INET`, וכן ליטרלים מסוג `Int128`/`Uint128`/`Uuid` ופרמטרים שלא הוחלפו שמתרגם TiPB אינו יכול להפיק.

## משמעות

- היגיון תלת-ערכי: `AND` ו-`OR` מבצעים קיצור דרך; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` ו-`NULLIF` פועלים בהתאם למשמעות של PostgreSQL.
- שפעולת יתר מחזירה `22003`; חילוק באפס מחזיר `22012`.
- סינון גושתי שומר רק על שורות שהתוצאה שלהן היא `TRUE`; וקטור בחירה קיים נחתך לפי סיביות.
