# anydb_parser

מייצד SQL של PostgreSQL 19: לוקסר DFA במעבר יחיד, ארנה שטוחה `AstArena`, ומפרס ירידה רקורסיבי.

מכסה שאילתות, DML, DDL, הרשאות, עסקאות, פקודות אבחון, הרחבות רב־ארגון, ופקודות שכפול לוגי, עם סוגי מספרים שלמים מורחבים מ־`i8` עד `u128` ופרמטרים `$n` / `:name`.

מזהים וליטרלים מושאלים ישירות מהמקור; מילים־מפתח מסווגות באמצעות טבלת `phf` בזמן תרגול. צמתני פקודה, ביטוי וסעיף נמצאים בבריכת צמתנים רצופה הממוקמת דרך `StmtId`, `ExprAstId`, ו־`NodeList`; אף צמית אינו מאזר `Box` או `Vec` מקונן.

## שימוש

פירוש שאילתה ובדיקת CTEs ופעולות־קבוצה:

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

פירוש DML ובדיקת טיפול בסתירה ו־`RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES רב־שורות, ON CONFLICT, ו־RETURNING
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

יש ל־`parse_expression` כשמפרסים ביטויים בלבד:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // סוגים מורחבים ופרמטרים נושאיים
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

- `SELECT`: `WITH [RECURSIVE]`, פעולות־קבוצה, מערכות־קיבוץ, חלונות, `ORDER BY`/`LIMIT`/`FETCH`, נעילת שורות, פונקציות `FROM`, `WITH ORDINALITY`, ו־`ROWS FROM`.
- אופרטורי וקטור `<->`, `<=>`, `<#>`, `<+>` נפרסים עם עדיפות אופרטורית גנרית ועשויים להופיע בעמודות יעד, `WHERE`, ו־`ORDER BY`.
- `INSERT`: `VALUES` מרובה שורות, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- שלילת תחביר `DO SELECT` ב־PG 19: `RETURNING` חסר, יעד בירור חסר, או סתירה בצירוף `RETURNING WITH` — כולם מחזירים `42601` בשלב הפירוש; כאשר צד אחד בלבד נכתב מחדש, צירוף מפורש המתנגש עם הצירוף המובנה `old`/`new` בצד השני מעלה שגיאה גם כן.
- `UPDATE`: הקצאת `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, מקור החיבור, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/נתיב/`PROGRAM`, מקור שאילתה, וכל צורות האפשרויות.

DDL וההרשאות:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, ופרמטרי סשן כגון `org` באמצעות `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- אילוצי עמודה, אילוצי טבלה, מפתח ראשי/זר, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` עם `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, ועמודות זהות.
- `INDEX` עם `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, אינדקסים חלקיים, ושיטות גישה, כולל כיתות המפעילים `vector_l2_ops`, `vector_cosine_ops`, ו־`vector_ip_ops` ל־`hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (רשימת עמודות ו־`WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: מחרוזת חיבור, רשימת פרסומים, `REFRESH`, `ENABLE`/`DISABLE`, ואפשרויות.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- אבטחה ברמת שורה: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

שליטה ואבחון:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` עם אפשרויות `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, ו־`FORMAT`, וכן `DO $$ ... $$`.
- פקודות שירות: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

פקודות PostgreSQL שאינן מוגדרות במפורש (למשל, `REINDEX`) שומרות על מילות המפתח והטווח שלהן כ-`Stmt::Generic` לאחר העברת בדיקת התאמת סוגריים; פקודות חסרות תקף המתחילות במילה לא מוכרת או במספר נדחות כשגיאות.

פרוטוקול הרפליקציה בטקסט של walsender נפרס דרך נקודת כניסה ייעודית המתעלפת את הלכסר של SQL, ומכסה את `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, ו-`START_REPLICATION`.

## ממשקים

### נקודות כניסה

- `parse`: מפרס פקודות מרובות המופרדות ב-`;` ומחזיר ערך `Parsed` (כולל `AstArena` ורשימת `StmtId` ברמת השורש).
- `parse_with`: מפרס פקודות מרובות בהתאם ל-`ParseOpt`; ניתן להוריד את מגבלת עומק הרקורסיה.
- `parse_expression`: מפרס ביטוי יחיד ומחזיר את ה-arena ואת `ExprAstId`.
- `parse_expression_with`: מפרס ביטוי יחיד בהתאם ל-`ParseOpt`.
- `parse_replication_cmd`: מפרס פקודת רפליקציה של walsender ומחזיר `ReplicationCmd`.
- `Lexer`: מוציא `Token`s אחד אחרי השני.
- `lookup`: פותח בטבלת מילות המפתח בזמן התרגום.

### מאגרי צמתים

- `AstArena`: מאגר צמתים יחיד ומאגר קישורי תת-צמתים; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: ידיות אינדקס של `u32`; `Span` רושם טווח בתים.
- `NodeList`: טווח תת-צמתים רציף; `list_slice` ו-`list_iter` אינם דורשים אלוקציה.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, ו-`Generic`.

### ביטויים

- `Expr`: הפניות לעמודות, ערכים סטטיים, פרמטרים, פעולות חד-אופרטוריות/דו-אופרטוריות, תנאי משפחת `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, המרות סוג, אינדקסים, בחירת שדות, קריאות פונקציות, `CASE`, ערכים, מציגו שורות, שאילתות תת, `EXISTS`, `COLLATE`, `AT TIME ZONE`, ו-`DEFAULT`.
- `TypeName`: שמות מוקפדים, מודיפיקטורי סוג, ממדי ערכים, וה-`SqlType` שהתפרס.

### אבחון

- `Error`: קטגוריה, הודעה, שורה, עמודה, והסחת בתים; `sqlstate` מחזיר `42601`, `54001`, או `22025`; `to_pg_diag` כולל את המיקום בזרם הקלט.
- אם עומק השכיבות עולה על `ParseOpt::max_depth` (ברירת המחדל 192; ערך אפס מוחזיר את ברירת המחדל), מוחזר `stack depth limit exceeded`.

## שער רגרסיה

בדיקות אינטגרציה טוענות את כל ערכות מדרגה-1 מ-`tool/pg_manifest.json` ומפרסות כל משפט ב-`pg/src/test/regress/sql` באופן נפרד.

רק דוגמאות שליליות המסומנות כשגיאות ב-`expected`, וקטעי תשתית שאינם נשלחים לעולם אל השרת—כגון פריסות משתני psql (`:name`) ופקודות זיכרון-שאילתה `\p`/`\r`—מועברים; כל משפטי מדרגה-1 הנותרים חייבים לעבור ניתוח ללא כשלים.
