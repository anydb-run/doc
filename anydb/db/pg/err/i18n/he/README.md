# anydb_pg_err

מידע מטא על הדיאגנוסטיקה של PostgreSQL 19, ספרית SQLSTATE, וסוגים ופונקציות מובנות משותפים ב־`db/pg/*`.

## מבנה המודולים

- `pg_err`: `PgDiag` הוא עומס הדיאגנוסטיקה של פרוטוקול המסלול (wire) של PostgreSQL, מוגדר כברירת מחדל ל־`anydb_base::SqlDiag` המשותף.
- `pg_err_gen`: קבועי SQLSTATE, שמות תנאים ותבניות הודעות שנוצרו אוטומטית; חושף כלפי חוץ את `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` ו־`lookup_errmsg_sqlstate`.
- `oid`: `OidMap` תוחזק את ה־OID של `pg_type` ואת ה־OID של מערכים, והוא המקור היחיד למספרי סוגי PostgreSQL בכל שטח העבודה.
- `pg_type`: `PgTypeMeta` מספק באופן אחיד עבור כל סוג את `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` ו־`typelem`, וכן מציע מיפוי של שמות סוגים מורחבים ויכולת ליישוב שמות סוגים.
- `builtin`: רשימה מלאה של שמות פונקציות מובנות, המשמשת את המַבְנֶה (binder), את מפרק הקוד (deparser) ואת מילון `pg_proc` לחיפוש משותף.

## תכונות

ברירת המחדל היא שאין תכונות פעילות. `errmsg-lookup` מופעלת רק כאשר הכלי או הבדיקה זקוקים לחיפוש הפוך של תבניות ההודעות של PostgreSQL לפי SQLSTATE; גרסת הייצור אינה כוללת את הטבלה הזאת כברירת מחדל:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## מידע מטא על סוגים

`OidMap` ו־`PgTypeMeta` משותפים בין `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` ו־`db/pg/sysview`. שורות ספרית ה־`pg_type`, ה־`typlen` המתואר בכל שורת תיאור, וההודעות על סוגים מורחבים בשיבוט לוגי — כולם שואבים את הערכים מכאן, כדי למנוע מכל שכבה לתחזק טבלת מספרים משלה.

הסוגים המורחבים כוללים את `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ו־`clob`. ה־OID של סקלרים ומערכים חד־ממדיים נמצאים כולם בטווח השמור שאחרי `OidMap::EXT_BASE`.
