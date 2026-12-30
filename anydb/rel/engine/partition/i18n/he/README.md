# anydb_partition

השכבה הדקלרטיבית להצבת חלוקות ב-anydb.

`RANGE`, `LIST`, `HASH` והתת-חלוקות הרב-שכבתיים שותפים בקטלוג חלוקות אחד. לכל חלוקה יש `phys_table_id` ייחודי; `DROP PARTITION` משמידה רק קטע פיזי יחיד, והזמן הנדרש אינו תלוי במספר השורות ההיסטורי.

פריסת חלוקות אינה תלויה ב-`TypePartitionTableScan` שעדיין לא הושגם ב-TiKV: המתכנן קודם כל פורס לפי הנבא, ואז פורט את החלוקות שנפגו ל-`Append` עם מקבילות מוגבלת. ניתוב טווח הוא חיפוש בינארי על גבולות רציפים, ניתוב רשימה הוא חיפוש מונה אחד, וניתוב האש הוא חיפוש מודולו אחד.

`UPDATE` בין-חלוקות אינו מאפשר התאמה חד-שלבית כשהטבלאות הפיזיות של המקור והיעד שונות; כל המקרים עוברים דרך עסקת Percolator אחת. רענון תצוגות מוחלטות ותחזוקה מדורגת של CDC – ראו ב-`anydb_ddl`.

## שימוש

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
  // כשמפגיש חלוקה אחת נשלחת סריקה אחת בלבד; גם כשמפגשים עשרות אלפי חלוקות החלון נשאר בתוך התקציב.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## ממשק

### קטלוג החלוקות

- `SchemeCfg`, `PartitionScheme::new`: מציין מפתח חלוקה, אסטרטגיה וזהות טבלת השורש; בהתקן בודקים רוחב גבולות, סוגים והחזקות.
- `PartitionMeta`: שם החלוקה, מספר הטבלה הלוגית, מספר הטבלה הפיזית, כיסוי `TierPolicy` אופציונלי ומצב אורך-החיים.
- `PartitionDirectory::route`: ניתוב לחלוקת עלה לפי מפתח החלוקה בכל שכבה, לשימוש ב-`INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: פריסה לפי `PartPred`; מוחזר רשימת עלים מסודרת לפי סדר טווח. חלוקות `Detached` נפסלות אוטומטית.
- `PartitionDirectory::attach`, `create_default`: לפני הוספת חלוקה חדשה סורקים את השורות הקיימות בחלוקת ה-`DEFAULT`; אם נפגש גבול חדש או חלוקה מפורשת – הפעולה נדחתה.
- `PartitionDirectory::set_tier_policy`: כיסוי אסטרטגיית רמת-טבלה לפי חלוקה; חלוקות `Hash` דוחות שכונן אוטומטי מבוסס-טווח.
- `begin_detach`, `poll_detach`, `drop_partition`: ניתוק בשני שלבים; קודם נדחים כתיבות חדשות וממתינים עד שעסקאות ישנות בכל טבלת עלה פיזית תחת החלוקה ובעץ התת שלה נפנקו, ואז מושמדות הטבלאות הפיזיות; בחישוב ניתן לחזור על ההזמנה.
- `PartitionDirectory::publication_identity`: כאשר `publish_via_partition_root` אמת, מספר הטבלה הלוגית לוקח את טבלת השורש, ומספר הטבלה הפיזית תמיד מצביע על חלוקת עלה.

### פיזור והפסקה מוקדמת מסודרת

- `FanoutBudget`: מאטום חלון הסתגלותי של `kv/flow`; `max_in_flight` קובע את גבול המקבילות בחלון יחיד.
- `AppendPlan::execute`: שולח סריקות בחלונות; המארח מבצע אותן במקביל בתוך החלון. מספר החלונות גדל באופן ליניארי עם מספר החלוקות, ואילו מספר הסריקות הנוסעות נשאר מוגבל.
- `AppendPlan::execute_stream`: ברגע ששלים עמוד, הוא מוסור לצד הקורא; לא נשמרים שורות חלוקות היסטוריות. כאשר הקריאה החוזרת מחזירה `ControlFlow::Break` נעצרים מיד, לא סורקים חלוקות נוספות, ובודקים את תקציב הפקודה בתחילת כל חלון.
- `OrderedAppendPlan`: כאשר `ORDER BY` מתחיל במפתח חלוקת טווח מלא וללא נבאי סינון יתרה – סורקים בסדר החלוקות ומסיימים מוקדם. חלוקת ברירת-המחדל, אסטרטגיה שאינה טווח, או מיון לא-מקביל – נחזרים אוטומטית ל-`Append` רגיל. עמוד קצר שלא נצלה עד תום נחשב הפרת חוזה מצד המארח.

### העברת שורות בין-חלוקות

- `MovePlan`: מסלול מקור/יעד, מפתחי חלוקה בשתי שכבות, השורה הישנה והחדה יחד עם פריטי האינדקס שלהן, וההגבלות הייחודיות הדורשות בדיקה חוזרת.
- `move_row`: נועלים את השורה הישנה ובודקים שהערצים תואמים לשורה הישנה בתוכנית; מחיקת השורה והאינדקס הישנים, בדיקת גבולות היעד וההגבלות הייחודיות, השתלבות השורה והאינדקס החדשים, הפעלת טריגרים בסדר PostgreSQL: `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` ו-`RETURNING`; אירוע `BEFORE UPDATE` נושא גם את OLD וגם את NEW. אם ערך הנעילה אינו תואם – מוחזר `40001`, כדי למנוע העברה של שורה ששונתה במקביל.
- כשהטבלאות הפיזיות של המקור והיעד שונות, `MoveTxnReq::forbid_one_pc` תמיד אמת; אם השרת עדיין מחזיר התאמה חד-שלבית – מופיעה שגיאה.
- `MoveHost`: תפקיד מארח `!Send` לנעילה בתוך עסקה, קריאה וכתיבה של שורות ואינדקסים, זיהוי ייחודיות והפעלת טריגרים.
