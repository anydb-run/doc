# anydb_index

האינדקסים המשניים, ערכי הצבירה, האינדקסים הווקטוריים והמילוי מחדש המקוון של anydb.

קידוד מפתח-ערך מיושר בקפדנות ל-`IndexScanExecutor` של TiKV 9: אינדקס צבירה יחיד נכתב ל-`IndexValueForClusteredIndexVersion1`, ואינדקסים רגילים מוסיפים את הידית לסוף המפתח; גם `NULLS DISTINCT` וגם `NULLS NOT DISTINCT` של PostgreSQL להן משמעות מוגדרת. אינדקסים חלקיים ואינדקסים מבוססי ביטויים מוערכים מקומית לפני הכתיבה, עמודות `INCLUDE` נשמרות כערכים מקומיים ופוענחות על ידי `KvScan` ללא העברתן ל-TiKV.

האינדקס הווקטורי מספק טבלת שכנים ב-KV ופריסה בינארית של `VectorFloat32`, מחולקת לפי `[0x04, scope]` של Mode A, ותומכת בחיפוש L2, קוסינוס ומכפלה פנימית. בניית האינדקס המקוונת משתמשת במכונת מצבים של `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; רק `Public` נראה למיטב.

## שימוש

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

  // מפענך מחדש את עמודות המפתח, עמודות INCLUDE והידית, ללא צורך בחזרה לטבלה.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## ממשקים

### מפתח וערך

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` בגודל קבוע של שמונה בתים; `Common` (הכולל את כל טבלאות Mode A) משתמש בראש גרסאי `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: מחליט לפי `UNIQUE NULLS [NOT] DISTINCT` אם להוסיף ידית וסימן ערך; `IndexSpec::key_of` מקודד רק את המפתח, לשימוש חוזר במחיקה ובאינדקסים מכסים.
- `IndexSpec` ממפה את קידומת המפתח המשותפה בזיכרון קבוע בפעם הראשונה שבה הוא נעשה שימוש, כך שבפריטים ובפענוח הבאים לא נדרשת בדיקת מבנה חוזרת.
- `IndexSpec::decode`: משחזר את עמודות המפתח, עמודות `INCLUDE` והידית.
- `supports_tikv_index_pushdown`: מחזיר `false` כאשר קיימות עמודות `INCLUDE`.

### אינדקסים חלקיים ואינדקסים מבוססי ביטויים

- `ExprPlan`: מתקמפל מן הבתים בספרייה באמצעות `compile_expr`, ומשתמש מחדש בהערכת ה-IR המישורית של `anydb_expr`.
- `Maintainer::on_update`: כאשר התנאי משתנה בין `false/NULL <-> true`, מוסיפים או מוחקים רק את הפריטים המתאימים.

### אינדקסים וקטוריים

- `KvHnsw`: טווחי מפתחות של שורות שכנים, שורות וקטורים, שורות מצבות וטור המתנה למיזוג; תחום השימוש של Mode A מבודד אותם באופן טבעי.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: כתיבה, מיזוג, מצבות וחיפוש; החיפוש משלים שכנות מוגבלת על גבי גרף דליל, ולכן אינו מתדרדר לסריקת וקטורים מלאה.
- `KvHnswIndex::with_logical_prefix`: מחליף את קידומת הטבלה הפיזית של SQL בקידומת הלוגית של הקורא, כדי שהאינג'ינים שאינם SQL כגון Valkey Search יוכלו לשתף את אותו יישום בתחומי ארגון וגבייה נפרדים.
- `KvHnswIndex::with_hnsw_params`: מציין את `M` ואת `EF_CONSTRUCTION` המשמשות בעת כתיבת שורת התצורה הראשונה.
- `UpperLayerCache`: מטמון קריאה בלבד לשורות שכנים מבוסס `BoundedLru`; במקרה פגיעה אינו קורא שורות מצבות נוספות, והמיזוג פוסל רק את המפתחות ששונו.

### מילוי מחדש מקוון

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: מחליטים לפי המצב אם לתחזק כתיבות ומחיקות.
- `write_reorg_batch`: כותב בתוך עסקה אחת של TiKV מספר מוגבל של פריטים היסטוריים; כאשר שליחת השלב הראשון מחזירה `one_pc_commit_ts`, היא מסתיימת ישירות ללא שליחת `Commit` נוספת. בשליחת שני שלבים נבחר הערך הגדול יותר מתוך `min_commit_ts` ו-`tso`; במידה והשליחה נכשלת, נעשה מאמץ לשחרר נעילות. פריטים שדורגו מחדש מ-`NULLS DISTINCT` אינם מצורפים עוד ל-`Assertion::NotExist`, ומילוי מחדש כפול אינו יוצר זיהוי שגוי של סתירה ליחידות.
