# anydb_plpgsql

הממסר, הפרשן ומנוע תת-העסקאות לחריגות של PL/pgSQL ב-PostgreSQL 19.

הוא ממיר `CREATE FUNCTION`, `CREATE PROCEDURE` וגושים אנונימיים של `DO` ל-IR עם אינדקס, ומבצע אותם במהדרון ה-`hio` השייך להם; מַקְבִּים של משתנים ממוספרים בזמן המיסור, ובזמן הפעלה נקראים ישירות באמצעות אינדקס של `Vec<OwnedDatum>`, ללא חיפוש שמות.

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

  // מטמון אחד לכל ליבה; לאחר פגיעה, שחזור ישיר של ה-IR שכבר נמסר.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// המבצע האמיתי מחבר את prepare/execute לעסקאות ולקטלוג של TiKV.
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

## יכולות

- פרמטרים והחזרה: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, סקלרי, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- זרימת שליטה: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, וכן `EXECUTE ... USING` דינמי.
- חריגות: בעת כניסה לגוש עם `EXCEPTION`, מודף נקודת שמירה מוסתרת; לאחר היתקלבות, מתבצע rollback רק של הכתיבות ושל הנעילות הפסימיות החדשות של הגוש, המשתנים המקומיים נשמרים, העסקה חוזרת למצב זמין (לא נכנסת ל-`25P02`), וכן מתמלא `GET STACKED DIAGNOSTICS`.
- שליטה בעסקאות: רק `CALL procedure()` לא-אטומי ברמה העליונה מאפשר `COMMIT`/`ROLLBACK`; בעסקאות מפורשות, בפונקציות רגילות, בטריגרים ובגושי `EXCEPTION` מוחזר `2D000`. קורסור `FOR rec IN SELECT` החוצה `COMMIT` כבר ממומש בעת כניסה ללולאה.
- ניתוח מקוון של `LANGUAGE sql`: `InlineEligibility` בודק וריאביליות, הערכה חוזרת, התאמת `STRICT`, `SECURITY DEFINER`, `SET` ברמת הפונקציה ולולאות קריאה רקורסיביות.

## סמנטיקה

- `DECLARE ... CONSTANT` חייב לשאת ערך התחלתי; הקצאה לקבוע נדחית בזמן המיסור; כתיבת `NULL` למשתנה `NOT NULL` מדווחת `22004`.
- `GET CURRENT DIAGNOSTICS` מקבל רק `ROW_COUNT`; `GET STACKED DIAGNOSTICS` מקבל שדות חריגה, ובעת היעדר מעבד פעיל מדווח `0Z002`.
- `AND` / `OR` מבצעים קיצור לפי הלוגיקה התלת־ערכית של SQL, ולכן `false AND expr` אינו מעריך את `expr`.
- בעת כניסה לגוש, מואפסים המקבים שהוגדרו בגוש; גוש `DECLARE` בתוך לולאה מתחיל בכל איטרציה ממשתנים ריקים.
- תגית `END` חייבת להתאים לתגית הגוש או הלולאה; גושים משובצים חייבים להסתיים בנקודה־פסיק.
- פונקציה מסוג `RETURNS SETOF record` עם פרמטרי `OUT` מחזירה שורות באמצעות `RETURN NEXT;`; פונקציה סקלרית עם פרמטרי `OUT` מחזירה את שורת הפלט בסיום הביצוע.

## תכנון

`PlSqlHost` הוא טרייט `!Send` ללא עלות; הצד הקורא מעביר אותו בהפצה סטטית בתוך ליבה יחידה. המפרש מעביר למוכח רק את טקסט ה-SQL ואת הפרמטרים; גם קריאות פונקציות והמרות טיפוס בתוך ביטויים עוברות דרך המוכח, ולכן אין כאן תלות בקטלוג או ב-I/O של טיפוסים.

`LoweredRoutine` היא נקודת כניסה קפואה בהורדת תוצר הקמפול ל-`anydb_sql_vm`: היא שומרת את שם הרוטין ואת בלוק הכניסה של המכונה הווירטואלית המשותפת, ו-`run` מבצעת את הרוטין בליבת הקריאה תוך שמירת סמנטיקת הביטויים של PostgreSQL. ייצוג הקמפול עשוי להמשיך להתפתח, והצד הקורא תלוי בחתימה זו בלבד.

עומק נקודות השמירה של `EXCEPTION` נחשף דרך `PlSqlHost::savepoint_depth`; `TableStore` דוחה את `kv_flush` האופטימי כאשר העומק גדול מאפס, כדי למנוע מצב שבו מפתחות שכבר נכתבו לדיסק אינם ניתנים לביטול מקומי.

מטמון הפונקציות מאונדקס לפי OID או לפי האש של טקסט המקור, משתמש ברשימה מקושרת חדירתית לתחזוקת LRU, וחיפוש, העלאה והדחה כולם בזמן `O(1)`.
