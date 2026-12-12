# anydb_parser

ממשק SQL לפוסטגרייס 19: מזהה מילים DFA לסריקה יחידה, `AstArena` שטוח ומפרק יורד־רקורסיבי.

תמיכה בפקודות שאילתה, DML, DDL, הרשאות, עסקאות, פקודות אבחון, הרחבות רב־טננטיות ושכפול לוגי, וכן סוגי מספרים שלמים מורחבים מ־`i8` עד `u128` ופרמטרים מסוג `$n` ו־`:name`.

מזהים וליטרלים נשאבים ישירות מקוד המקור; מילות מפתח מסווגות באמצעות טבלת `phf` בזמן ה־compile; צומות של פקודות, ביטויים וסעיפים מאוחסנים במאגר צומות רציף ונגישים באמצעות `StmtId`, `ExprAstId` ו־`NodeList`; ללא יצירת `Box` או `Vec` משובצים בכל צומת.

## שימוש

ניתוח שאילתה ובדיקת CTE ופעולות קבוצה:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // ניתוח CTE רקורסיבי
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

ניתוח DML ובדיקת טיפול בסתירות ו־`RETURNING`:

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

כאשר מנתחים ביטויים בלבד, משתמשים ב־`parse_expression`:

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

שאילתות ופעולות נתונים:

- `SELECT`: `WITH [RECURSIVE]`, פעולות קבוצה, קבוצות צימוד, חלונות, `ORDER BY`/`LIMIT`/`FETCH`, נעילת שורות, פונקציות ב־`FROM`, `WITH ORDINALITY` ו־`ROWS FROM`.
- אופרטורי הוקטורים `<->`, `<=>`, `<#>` ו־`<+>` מנותחים לפי סדר העדיפויות של אופרטורים כלליים, וניתן להשתמש בהם בעמודות היעד, ב־`WHERE` וב־`ORDER BY`.
- `INSERT`: `VALUES` רב־שורותי, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- שערי תחביר `DO SELECT` ב־PG 19: היעדר `RETURNING`, היעדר יעד בוררות או סתירה בין כינויים של `RETURNING WITH` יחזירו כולם `42601` בשלב הניתוח; כאשר משנים רק צד אחד, כינוי מפורש שזהה לשם המובנה `old`/`new` של הצד האחר יחזיר שגיאה גם כן.
- `UPDATE`: הקצאות ב־`SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, מקור חיבור, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/נתיב/`PROGRAM`, מקור השאילתה וכל צורות האפשרויות.

DDL והרשאות:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, וכן פרמטרי מושב כגון `tenant` עבור `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- אילוצי עמודה, אילוצי טבלה, מפתח ראשי/זר, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` של `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, עמודה מזהה.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` של `INDEX`, אינדקסים חלקיים ושיטות גישה, כולל מחלקות אופרטורים `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` של `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (רשימת עמודות ו-`WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: מחרוזת חיבור, רשימת פרסומים, `REFRESH`, `ENABLE`/`DISABLE` ואפשרויות.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- אבטחה ברמת שורה: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

שליטה ואבחון:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- אפשרויות `EXPLAIN`: `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ו-`FORMAT`, וכן `DO $$ ... $$`.
- פקודות כלי עזר: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

פקודות PostgreSQL שלא מודלו יחיד-אחרי-יחיד (כגון `REINDEX`) נשמרות כ-`Stmt::Generic` עם המילת המפתח והטווח שלהן, לאחר מעבר בהצלחה בבדיקת התאמת הסוגרים; פקודות לא-חוקיות הפותחות במילה לא-ידועה או בספרה יגרמו לשגיאה מידית.

פרוטוקול העתקה טקסטואלי של walsender ננתח דרך נקודת כניסה עצמאית, בלי לעבור דרך המנתח המורפולוגי של SQL, ומכסה את `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ו-`START_REPLICATION`.

## ממשקים

### נקודות כניסה

- `parse`: מנתח מספר פקודות המופרדות בסמל `;` ומחזיר `Parsed` (כולל `AstArena` ורשימת `StmtId` ברמה העליונה).
- `parse_with`: מנתח מספר פקודות לפי `ParseOpt`, ומאפשר להפחית את הגביל העליון של עומק הקריאה החוזרת.
- `parse_expression`: מנתח ביטוי יחיד ומחזיר את ה-arena ואת `ExprAstId`.
- `parse_expression_with`: מנתח ביטוי יחיד לפי `ParseOpt`.
- `parse_replication_cmd`: מנתח פקודת העתקה יחידה של walsender ומחזיר `ReplicationCmd`.
- `Lexer`: מפיק `Token` אחד-אחרי-שני.
- `lookup`: מחפש בטבלת מילות המפתח של שלב הקימות.

### מאגרי צמתים

- `AstArena`: מאגר צמתים יחיד וקישורי צמתים-משנה; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: ידיות אינדקס מסוג `u32`; `Span` רושם טווח בתים.
- `NodeList`: טווח צמתים-משנה רציף; `list_slice` ו-`list_iter` אינם דורשים הקצאת זיכרון.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ו-`Generic`.

### ביטויים

- `Expr`: הפניה לעמודה, ליטרל, פרמטר, פעולות חד-אופרנטיות/דו-אופרנטיות, פסאודו-תנאים מסדרת `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, הסבה כפויה, אינדקס, בחירת שדה, קריאת פונקציה, `CASE`, מערך, בניית שורה, שאילתה משנית, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: שם מוסדר, מודפי סוג, ממדי מערך ו-`SqlType` לאחר הניתוח.

### אבחון

- `Error`: קטגוריה, הודעה, שורה, עמודה והזזה בתים; `sqlstate` מחזיר `42601`, `54001` או `22025`, ו-`to_pg_diag` כולל גם מיקום בשורה.
- עומד סיעוף החורג מ-`ParseOpt::max_depth` (ברירת מחדל 192; ערך אפס מחזיר לברירת המחדל) מחזיר `stack depth limit exceeded`.

## שער רגרסיה

בדיקות האינטגרציה קוראות את כל חבילות Tier-1 המופיעות ב-`tool/pg_manifest.json` ומנתחות פריט-פריט את הפקודות שב-`pg/src/test/regress/sql`.

רק מקרים שליליים המסומנים ב-`expected` כשגיאות, וכן פיסות fixture שאינן נשלחות לשרת — כגון הרחבת משתני psql (`:name`) ובאפרי השאילתה `\p`/`\r` — מודלגים; כל שאר פקודות Tier-1 עוברות ניתוח ללא כשלים.
