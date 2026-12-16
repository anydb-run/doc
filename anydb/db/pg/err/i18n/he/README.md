# anydb_pg_err

דיאגנוסטיקות של PostgreSQL 19, ספריית SQLSTATE, והמטא-נתונים של הסוגים המשותפים והפונקציות המובנות תחת `db/pg/*`.

## מבנה המודול

- `pg_err`: `PgDiag` הוא עומס הדיאגנוסטיקה עבור חיבורי PostgreSQL, המוגדר כברירת מחדל ל-`anydb_base::SqlDiag` המשותף.
- `pg_err_gen`: קבועי SQLSTATE, שמות תנאים ותבניות הודעות שנוצרו אוטומטית; חושף את `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` ו-`lookup_errmsg_sqlstate`.
- `oid`: `OidMap` מתחזק את ה-OIDs ואת OIDs המערכים מתוך `pg_type`, ומשמש כמקור היחיד למספרי הסוגים של PostgreSQL בכל שטח העבודה.
- `pg_type`: `PgTypeMeta` מספק באופן אחיד את ה-`oid`, ה-`typname`, ה-`typlen`, ה-`typalign`, ה-`typbyval`, ה-`typarray` וה-`typelem` של כל סוג, וכן מציע התאמות שמות לסוגי הרחבה ויכולת פתרון שמות סוגים.
- `builtin`: רישום מלא של שמות הפונקציות המובנות, המשותף למתווך, למפרק ולמילון `pg_proc`.

## תכונות

אין תכונות מופעלות כברירת מחדל. `errmsg-lookup` מופעלת רק כאשר כלי או בדיקה זקוקים לחיפוש הפוך של תבניות הודעות PostgreSQL לפי SQLSTATE; גרסאות ייצור אינן כוללות את הטבלה הזו כברירת מחדל:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## מטא-נתוני סוגים

`OidMap` ו-`PgTypeMeta` משותפים ל-`db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` ו-`db/pg/sysview`. ערכי ה-`typlen` בשורות ובתיאורי השורות של ספריית `pg_type`, וכן הודעות על סוגי הרחבה עבור שכפול לוגי, נלקחים כולם ממקור זה כדי למנוע מכל שכבה לנהל טבלה מספרית משלה.

סוגי ההרחבה כוללים `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ו-`clob`. ה-OIDs הן עבור סקלרים והן עבור מערכים חד-ממדיים נמצאות בטווח השמור שלאחר `OidMap::EXT_BASE`.
