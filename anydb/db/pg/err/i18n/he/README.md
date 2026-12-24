# anydb_pg_err

מידע אבחון של PostgreSQL 19, קטלוג SQLSTATE, וכן סוגים משותפים ומטא־נתונים של פונקציות מובניות תחת `db/pg/*`.

## מבנה המודול

- `pg_err`: `PgDiag` היא טעינת האבחון של חיבור PostgreSQL, באליאס למשותף `anydb_base::SqlDiag`.
- `pg_err_gen`: קונסטנטות SQLSTATE שנוצרו אוטומטית, שמות תנאים ותרמילי הודעות; מספקת `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` ו־`lookup_errmsg_sqlstate`.
- `oid`: `OidMap` שומרת על OID ו־OID של סורסים מ־`pg_type`, כמקור היחיד למספרי סוגי PostgreSQL בכל סביבת העבודה.
- `pg_type`: `PgTypeMeta` מספקת באופן אחיד לכל סוג את `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` ו־`typelem`, לצד מפת שמות סוגים מורחבים ופירוש שמות סוגים.
- `builtin`: פנקס רישום מלא של שמות פונקציות מובניות, משותף לקושר, למפרק ולמילון `pg_proc`.

## תכונות

אין תכונות מופעלות כברירת מחדל. `errmsg-lookup` מופעלת רק כאשר כלי או בדיקה צריכים לבצע חיפוש הפוך של תרמילי הודעות PostgreSQL דרך SQLSTATE; דימויי ייצור אינם כוללים את הטבלה הזו כברירת מחדל:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## מטא-נתוני סוגים

`OidMap` ו־`PgTypeMeta` משותפות ל־`db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` ו־`db/pg/sysview`. ערכי `typlen` בשורות קטלוג `pg_type` ובתיאורי השורות, וכן הצהרות סוגים מורחבים ברפליקציה לוגית, מקורן כולם כאן, כדי למנוע מכל שכבה לנהל טבלאות מספריות בנפרד.

הסוגים המורחבים כוללים `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ו־`clob`. ערכי ה־OID של סקלארים ומספרים חד־ממדיים נופלים כולם בטווח השמור המבואר לאחר `OidMap::EXT_BASE`.
