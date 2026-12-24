# anydb_plpgsql

מתכנת PL/pgSQL, מפרש ומנוע תת-עסקת יוצא דופן עבור PostgreSQL 19.

הוא מרכיב את `CREATE FUNCTION`, `CREATE PROCEDURE` ואת חלקי `DO` האנונימיים לייצוג ביניים ממופה אינדקסים (IR) הפועל על מגיב ה-`hio` השייך לו; תאי המשתנים ממוספרים בזמן תכנות ומקריאים ישירות לפי אינדקס בזמן הרצה באמצעות `Vec<OwnedDatum>`, ללא חיפוש שם.

## שימוש

```rust
use std::rc::Rc;

use anydb_base::OwnedDatum;
use anydb_plpgsql::{
  CallCfg, FnCache, PlSqlHost, Result, RetKind, SqlOutcome, compile_create, invoke, key_for_oid,
};

fn main() -> Result<()> {
  let src = r#"
    CREATE FUNCTION add(a int, b int) RETURNS int LANGUAGE plpgsql AS $$
    BEGIN
      RETURN a + b;
    END;
    $$;
  "#;
  let func = compile_create(src)?;
  assert_eq!(func.ret, RetKind::Scalar);

  // קוש אחד לכל ליבה; בהפגה, משימוש חוזר ישיר ב-IR שנמחר.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// המנפֵז בפועל מחבר את prepare/execute לעסקאות ולקטלוג של TiKV.
struct MyHost;

impl PlSqlHost for MyHost {
  type Plan = u32;

  fn prepare(&mut self, _sql: &str) -> Result<u32> { Ok(0) }
  fn execute(&mut self, _plan: u32, _param_li: &[OwnedDatum]) -> Result<SqlOutcome> {
    Ok(SqlOutcome::tagged("OK"))
  }
  fn eval_expr(&mut self, _sql: &str, _param_li: &[OwnedDatum]) -> Result<OwnedDatum> {
    Ok(OwnedDatum::Null)
  }
  fn push_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn release_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn rollback_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn savepoint_depth(&self) -> u32 { 0 }
  fn commit(&mut self) -> Result<()> { Ok(()) }
  fn rollback_txn(&mut self) -> Result<()> { Ok(()) }
}
```

## תכונות

- פרמטרים וערכי החזרה: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, סקלארי, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- זרימת בקרה: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` דינמי.
- טיפול ביוצאי דופן: כניסה לחלק עם `EXCEPTION` מפעילה נקודת שמירה מובנית; לאחר קליטה, מבוטלים רק פעולות כתיבה שנבצו בתוך החלק ונעילי פסימיות חדשים, משתנים מקומיים נשמרים, העסקה נשארת זמינה (לא נכנסת למצב `25P02`), וממולא `GET STACKED DIAGNOSTICS`.
- שליטה בעסקאות: רק `CALL procedure()` לא-אטומי ברמת העילית מאפשר `COMMIT`/`ROLLBACK`; עסקאות מפורשות, פונקציות רגילות, טריגרים וחלקי `EXCEPTION` מחזירים כולם `2D000`. מנוע חיצון של `FOR rec IN SELECT` החוצה `COMMIT` מומחש בתחילת הלולאה.
- ניתוח שורה של `LANGUAGE sql`: `InlineEligibility` בודק נדיחות, הערכה חוזרת, יישור `STRICT`, `SECURITY DEFINER`, `SET` ברמת הפונקציה ומחזורי קריאה אריטיים.

## סמנטיקה

- ל-`DECLARE ... CONSTANT` חייב להיות ערך התחלתי; הקצאה לקבוע נדחית בזמן התכנות; כתיבת `NULL` למשתנה `NOT NULL` מפעילה `22004`.
- `GET CURRENT DIAGNOSTICS` מקבל רק `ROW_COUNT`; `GET STACKED DIAGNOSTICS` מקבל שדות יוצא דופן, ומפעיל `0Z002` כאשר אין מטפל פעיל.
- `AND` / `OR` מבצעים הערכה מקוצרת לפי לוגיקה תלת-ערעית של SQL, ולכן `false AND expr` אינו מעריך את `expr`.
- כניסה לחלק מאפסת את תאי המשתנים שמוגדרים בו; תאי `DECLARE` בתוך לולאה ריקים בתחילת כל איטרציה.
- תוויות `END` חייבות להתאים לתווית של החלק או הלולאה שבהן; חלקים מקוננים חייבים להסתיים בסמן פיסוק.
- פונקציות `RETURNS SETOF record` עם פרמטרי `OUT` מחזירות שורות באמצעות `RETURN NEXT;`; פונקציות סקלאריות עם פרמטרי `OUT` מחזירות את שורת הפלט כאשר הביצוע מגיע לסוף.

## עיצוב

`PlSqlHost` הוא `!Send` trait בעלות אפס; הקורא מעביר אותו באמצעות שידור סטטי בתוך ליבה אחת. המפרש מעביר לנשא רק טקסט SQL ופרמטרים, קריאות פונקציות והמרות סוגים בביטויים גם הן מתבצעות דרך הנשא, ולכן השכבה אינה תלויה בקטלוג או ב-I/O של סוגים.

`LoweredRoutine` הוא נקודת כניסה מקופסת לאחר הפחתת פלט התכנות ל-`anydb_sql_vm`: הוא מאחסן את שם הרוטין ובלוק הכניסה של מכונת הערך המשותפת, ו-`run` מוערך על הליבה הקוראת במשמעות ביטויים של PostgreSQL. ייצוג התכנות יכול להמשיך להתפתח, בעוד שהקורא תלוי רק בחתימה האחת הזו.

עומק נקודת השמירה של `EXCEPTION` חשוף דרך `PlSqlHost::savepoint_depth`; כאשר העומק גדול מאפס, `TableStore` מאחר את `kv_flush` האופטימית, כדי למנוע שהמפתחות שהונצחו יהיו בלתי ניתנים להוצאה מקומית.

קוש הפונקציות ממופה אינדקס לפי OID או hash של טקסט המקור, ומנהל רשימת LRU באמצעות רשימה קשורה פולשנית; חיפוש, העלאה וגידוש הם כולם `O(1)`.
