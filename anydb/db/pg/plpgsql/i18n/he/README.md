# anydb_plpgsql

הממחשמ, המפרש ומנוע תת-העסקה לחריגות של PL/pgSQL בגרסת PostgreSQL 19.

מתרגם פסקאות `CREATE FUNCTION`, `CREATE PROCEDURE` ופסקאות `DO` אנונימיות ל-IR מדורג, הריץ על ה-reactor של `hio` המייחס; סלילי משתנים מסוננים במועד התרגום ונקראים ישירות על-ידי אינדקס באמצעות `Vec<OwnedDatum>` במועד הרץ, ללא איתור שם.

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

  // מטמון אחד לכל ליבה; בהיט, ה-IR המתורגם מופעל שוב ישירות.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// נושא הרץ האמיתי מחבר את prepare/execute לעסקאות TiKV ולקטלוג.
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

- פרמטרים ותשואות: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, סקאלרים, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- זרימת בקרה: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` דינמי.
- חריגות: כניסה לבלוק עם `EXCEPTION` דוחקת נקודת שמירה לא-מפורשת; לאחר תפיסה, רק כתיבות ונעילות פסימיסטיות חדשות שבוצעו בבלוק זה מתבטלות, משתנים מקומיים נשמרים, העסקה נשארת זמינה לשימוש (ללא כניסה ל-`25P02`), ו-`GET STACKED DIAGNOSTICS` מומלא.
- שליטת עסקאות: רק `CALL procedure()` ברמת העליונה ולא-אטומית מאפשרת `COMMIT`/`ROLLBACK`; עסקאות מפורשות, פונקציות רגילות, מטערים ובלוקי `EXCEPTION` מחזירים `2D000`. קורסור `FOR rec IN SELECT` החוצה `COMMIT` מוגש עם תחילת הלולאה.
- ניתוח פנימי של `LANGUAGE sql`: `InlineEligibility` בודק נדיבות, הערכה חוזרת, מיזוג `STRICT`, `SECURITY DEFINER`, `SET` ברמת הפונקציה וסבבי קריאה רקורסיבית.

## סמנטיקה

- `DECLARE ... CONSTANT` חייב להכיל ערך התחלתי; שילוח למשתנה קבוע נדחה בשלב התקמפולת; כתיבת `NULL` למשתנה `NOT NULL` מעלה שגיאת `22004`.
- `GET CURRENT DIAGNOSTICS` מקבלת רק `ROW_COUNT`; `GET STACKED DIAGNOSTICS` מקבלת שדות יוצאי דופן ומעלה שגיאת `0Z002` כאשר אין מטפל פעיל.
- `AND` / `OR` בוצעים קיצור לפי לוגיקת ערכים משולשת של SQL, ולכן `false AND expr` אינו מעריך את `expr`.
- כניסה לבלוק מאפסת את התאים שהצהיר; בלוק `DECLARE` בתוך לולאה מתחיל במשתנים ריקים בכל איטרציה.
- תגית `END` חייבת להתאים לתגית הבלוק או הלולאה שלה; בלוקים מקורכים חייבים להסתיים בסמכות.
- פונקציה `RETURNS SETOF record` עם פרמטרי `OUT` מחזירה שורות באמצעות `RETURN NEXT;`; פונקציה סקלרית עם פרמטרי `OUT` מחזירה את שורת הפלט כאשר ההרצה מגיעה לסוף.

## עיצוב

`PlSqlHost` הוא טרייט `!Send` ללא עלות נלווית; הקוראים מעבירים אותו דרך פניה סטטית בתוך ליבה אחת. המפרש מוסר ל-host רק טקסט SQL ופרמטרים, וקריאות פונקציות והמרות סוגים בביטויים עוברות גם דרך ה-host, ולכן שכבה זו אינה תלויה בקטלוגים או ב-I/O של סוגים.

`LoweredRoutine` הוא נקודת הכניסה המקובעת לאחר הורדת הפלט המוקמפל ל-`anydb_sql_vm`: הוא שומר את שם ה-routine ובלוק הכניסה של המכונה הווירטואלית השותפת, ו-`run` מריץ על הליבה הקוראת עם סמנטיקת הביטויים של PostgreSQL. ייצוג ההקמפולת יכול להמשיך להתפתח, בעוד שהקוראים תלויים רק בחתימה זו.

עומק נקודת השמירה עבור `EXCEPTION` חשוף דרך `PlSqlHost::savepoint_depth`; כאשר העומק גדול מאפס, `TableStore` מאחר `kv_flush` אופטימסטי כדי לא להפוך מקלידים שכבר נשמרו לבלתי ניתנים להוצאה מקומית.

מזכך הפונקציות ממויין לפי OID או האש של טקסט המקור ומחזיק רשימת LRU באמצעות רשימה מקוונת חודרת; חיפושים, העלאות וגירושים הם כולם `O(1)`.
