# anydb_parser

ממשק SQL לפוסטגריסוול 19: מזהה טוקנים חד־מעברי DFA, `AstArena` שטוח, ומפרק יורד־רקורסיבי.

כולל שאילתות, DML, DDL, הרשאות, עסקאות, פקודות אבחון, הרחבות רב־ארגוניות ופקודות שכפול לוגי; תומך בסוגי מספרים שלמים מורחבים מ־`i8` עד `u128` ובפרמטרים `$n` / `:name`.

מזהים וליטרלים נשאבים ישירות מקוד המקור; מילות מפתח מסווגות באמצעות טבלת `phf` בזמן קומפילציה. צומתי פקודות, ביטויים וסעיפים שוכנים במאגר צומתיים רציף ומוכתבים באמצעות `StmtId`, `ExprAstId` ו־`NodeList`; לצומת יחיד לא מוקצים `Box` או `Vec` משובץ.

## שימוש

מפרק שאילתה ובודק CTE ופעולות קבוצתיות:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // פירוש CTE רקורסיבי
  let parsed = parse(
    "WITH RECURSIVE t(n) AS \
     (SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 5) \
     SELECT * FROM t",
  )?;
  let stmt = parsed.stmt(parsed.stmt_li[0]).as_select().unwrap();
  assert!(stmt.with.as_ref().unwrap().recursive);

  let Node::SetExpr(SetExpr::SetOp { all, .. }) = parsed.arena.node(stmt.body) else {
    unreachable!();
  };
  assert!(all);
  Ok(())
}
```

מפרק DML ובודק טיפול בסתירות ו־`RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES רב־שורותי, ON CONFLICT ו־RETURNING
  let parsed = parse(
    "INSERT INTO t (a, b) VALUES (1, 2), (3, 4) \
     ON CONFLICT (a) DO UPDATE SET b = excluded.b RETURNING *",
  )?;
  let Stmt::Insert(insert) = parsed.stmt(parsed.stmt_li[0]) else {
    unreachable!();
  };
  assert!(insert.on_conflict.is_some());
  assert!(!parsed.arena.list_slice(insert.returning_li).is_empty());
  Ok(())
}
```

להשתמש ב־`parse_expression` כאשר מפרקים ביטויים בלבד:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // סוגים מורחבים ופרמטרים בשם
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## כיסוי פקודות

שאילתות ו־DML:

- `SELECT`: `WITH [RECURSIVE]`, פעולות קבוצתיות, קבוצות מצטברות, חלונות, `ORDER BY`/`LIMIT`/`FETCH`, נעילת שורות, פונקציות ב־`FROM`, `WITH ORDINALITY` ו־`ROWS FROM`.
- אופרטורי וקטורים `<->`, `<=>`, `<#>` ו־`<+>` נפרסים לפי סדר העדיפויות הכללי של אופרטורים ויכולים להופיע בעמודות יעד, `WHERE` ו־`ORDER BY`.
- `INSERT`: `VALUES` מרובה שורות, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- שער תחבירי `DO SELECT` של PG 19: היעדר `RETURNING`, היעדר יעד בוררות, או סתירה בכינוי של `RETURNING WITH` — כולם מחזירים בשלב הפרוק `42601`; כאשר רק צד אחד מוחלף, כינוי מפורש המסתתר עם הערך המוגדר כברירת מחדל של הצד השני, `old`/`new`, יפעיל אף הוא שגיאה.
- `UPDATE`: הקצאת `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, מקור החיבור, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/נתיב/`PROGRAM`, מקור נתונים לשאילתה, וכל צורות האפשרויות.

DDL וההרשאות:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, וכן פרמטרי המושב המוגדרים באמצעות `SET`/`SHOW`/`RESET` (כגון `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- אילוצי עמודה, אילוצי טבלה, מפתחות ראשיים/זרים, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` עם `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, וכן עמודות מזהה.
- `INDEX` עם `UNIQUE`, `CONCURRENTLY` ו־`INCLUDE`, אינדקסים חלקיים, וכן שיטות גישה (כולל מחלקות האופרטורים `vector_l2_ops`, `vector_cosine_ops` ו־`vector_ip_ops` של `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (עם רשימת עמודות ו־`WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: מחרוזת חיבור, רשימת פרסומים, `REFRESH`, `ENABLE`/`DISABLE` ואפשרויות.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- אבטחה ברמת שורה: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

שליטה ואבחון:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` עם אפשרויות `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ו־`FORMAT`, וכן `DO $$ ... $$`.
- פקודות שימושיות: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

פקודות PostgreSQL שאינן מודלות בנפרד (כגון `REINDEX`) נשמרות כ־`Stmt::Generic` יחד עם מילת המפתח והטווח שלהן, לאחר אימות התאמת הסוגרים; פקודות פסולות המתחילות במילה או במספר לא מזוהים יידחו כשגיאה.

פרוטוקול השכפול הטקסטואלי של walsender נפרק דרך נקודת כניסה ייעודית העוקפת את מזהה הטוקנים של SQL; כוללת `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ו־`START_REPLICATION`.

## ממשקים

### נקודות כניסה

- `parse`: מפרק פקודות מרובות המופרדות ב־`;` ומחזיר `Parsed` (הכולל `AstArena` ורשימת `StmtId` ברמה העליונה).
- `parse_with`: מפרק פקודות מרובות לפי `ParseOpt`; ניתן להפחית באמצעותו את מגבלת עומק הרקורסיה.
- `parse_expression`: מפרק ביטוי יחיד ומחזיר arena ו־`ExprAstId`.
- `parse_expression_with`: מפרק ביטוי יחיד לפי `ParseOpt`.
- `parse_replication_cmd`: מפרק פקודת שכפול של walsender ומחזיר `ReplicationCmd`.
- `Lexer`: מפיק `Token` אחד־לאחד.
- `lookup`: פותח בטבלת מילות המפתח בזמן התרגום.

### מאגרי צמתים

- `AstArena`: מאגר צומתיים יחיד ומאגר קישורי צומתי־משנה; מספק את השיטות `push`, `push_expr`, `push_stmt` ו־`push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: מפתחי אינדקס מסוג `u32`; `Span` רושם טווח בתים.
- `NodeList`: טווח רציף של צומתי־משנה; `list_slice` ו־`list_iter` אינם דורשים הקצאת זיכרון.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ו-`Generic`.

### ביטויים

- `Expr`: הפניות לעמודות, ליטרלים, פרמטרים, פעולות חד-אופרנדיות/דו-אופרנדיות, פסוקיות מסדרת `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, המרות סוג, אינדקסים, בחירת שדות, קריאות פונקציה, `CASE`, מערכים, בוני שורה, שאילתות משנה, `EXISTS`, `COLLATE`, `AT TIME ZONE` ו-`DEFAULT`.
- `TypeName`: שם מוגבל, מודפי סוג, ממדי מערך ו-`SqlType` לאחר פירוק.

### אבחון

- `Error`: קטגוריה, הודעה, מספר שורה, מספר עמודה והיסט בתים; `sqlstate` מחזיר `42601`, `54001` או `22025`; `to_pg_diag` כולל מידע מיקום.
- אם עומק ההקשרות חורג מ-`ParseOpt::max_depth` (ערך ברירת המחדל 192; ערך אפס מחזיר לברירת המחדל), מוחזר `stack depth limit exceeded`.

## שערי רגרסיה

בדיקות האינטגרציה טוענות את כל ערכות הבדיקה מרמה ראשונה מ-`tool/pg_manifest.json` ומפרקות לכל פקודה בנפרד ב-`pg/src/test/regress/sql`.

דולגים רק בדוגמאות שליליות המסומנות כשגיאה ב-`expected` וברקיעי fixture שלא יישלחו מעולם לשרת (כגון הרחבת משתני psql (`:name`) ופקודות מתאם השאילתה `\p`/`\r`); כל שאר הפקודות מרמה ראשונה חייבות לעבור פירוק ללא כישלון.
