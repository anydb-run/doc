# anydb_parser

ส่วนหน้า PostgreSQL 19 SQL: ตัวแยกส่วน DFA แบบผ่านครั้งเดียว, `AstArena` แบบแบน และตัวแยกส่วนแบบ recursive descent

ครอบคลุมคำสั่งคิวรี, DML, DDL, สิทธิ์, ธุรกรรม, คำสั่งวินิจฉัย, ส่วนขยายหลายองค์กร และคำสั่งการทำซ้ำเชิงตรรกะ พร้อมชนิดข้อมูลจำนวนเต็มขั้นสูงตั้งแต่ `i8`..`u128` และพารามิเตอร์ `$n` / `:name`

ตัวระบุและค่าคงที่ถูกยืมมาจากซอร์สโดยตรง; คำสำคัญถูกจำแนกผ่านตาราง `phf` ที่สร้างตอนคอมไพล์ โหนดของคำสั่ง, นิพจน์ และข้อความอยู่ในพูลโหนดที่ต่อเนื่องกัน ซึ่งอ้างอิงโดย `StmtId`, `ExprAstId` และ `NodeList`; ไม่มีโหนดใดจัดสรร `Box` หรือ `Vec` ซ้อน

## การใช้งาน

แยกส่วนคิวรีและตรวจสอบ CTE รวมถึงการดำเนินการแบบเซต:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // แยกส่วน CTE แบบเรียกซ้ำ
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

แยกส่วน DML และตรวจสอบการจัดการความขัดแย้งและ `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES หลายแถว, ON CONFLICT และ RETURNING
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

ใช้ `parse_expression` เมื่อต้องการแยกส่วนเฉพาะนิพจน์:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // ชนิดข้อมูลขั้นสูงและพารามิเตอร์ที่มีชื่อ
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## ขอบเขตคำสั่งที่รองรับ

คิวรีและการจัดการข้อมูล:

- `SELECT`: `WITH [RECURSIVE]`, การดำเนินการแบบเซต, เซตการจัดกลุ่ม, วินโดว์, `ORDER BY`/`LIMIT`/`FETCH`, การล็อกแถว, ฟังก์ชันใน `FROM`, `WITH ORDINALITY` และ `ROWS FROM`
- ตัวดำเนินการเวกเตอร์ `<->`, `<=>`, `<#>`, `<+>` ถูกแยกส่วนด้วยลำดับความสำคัญของตัวดำเนินการแบบทั่วไป และอาจปรากฏในคอลัมน์เป้าหมาย, `WHERE` และ `ORDER BY`
- `INSERT`: `VALUES` หลายแถว, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- การควบคุมไวยากรณ์ `DO SELECT` ใน PG 19: การไม่มี `RETURNING`, การไม่มีเป้าหมายการปรับสิทธิ์, หรือการขัดแย้งของ Alias ใน `RETURNING WITH` ล้วนจะคืนค่า `42601` ในขั้นตอนการวิเคราะห์ไวยากรณ์; เมื่อมีการปรับเขียนใหม่เพียงฝั่งเดียว Alias ที่ระบุชัดเจนซึ่งชนกับค่าเริ่มต้น `old`/`new` ในอีกฝั่งก็จะทำให้เกิดข้อผิดพลาดเช่นกัน
- `UPDATE`: การกำหนดค่า `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, การเชื่อมต่อแหล่งข้อมูล (join source), `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/เส้นทาง/`PROGRAM`, แหล่งที่มาของ query และรูปแบบตัวเลือกทั้งหมด

DDL และสิทธิ์การเข้าถึง:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, และพารามิเตอร์เซสชัน เช่น `org` ผ่าน `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- ข้อจำกัดคอลัมน์, ข้อจำกัดตาราง, คีย์หลัก/คีย์อ้างอิง, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` ร่วมกับ `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, และคอลัมน์แบบ identity
- `INDEX` ร่วมกับ `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, อินเดกซ์บางส่วน (partial indexes), และวิธีการเข้าถึง (access methods) รวมถึงกลุ่มตัวดำเนินการ `vector_l2_ops`, `vector_cosine_ops`, และ `vector_ip_ops` สำหรับ `hnsw`/`ivfflat`
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (รายการคอลัมน์และ `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: Connection string, รายการ publication, `REFRESH`, `ENABLE`/`DISABLE`, และตัวเลือกต่าง ๆ
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- ความปลอดภัยระดับแถว (Row-level security): `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

การควบคุมและระบบวินิจฉัย:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` ร่วมกับ `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, และตัวเลือก `FORMAT` รวมถึง `DO $$ ... $$`.
- คำสั่ง Utility: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

คำสั่ง PostgreSQL ที่ไม่ได้ถูกสร้างโมเดลแยกเป็นรายคำสั่ง (เช่น `REINDEX`) จะคงคีย์เวิร์ดและขอบเขตไว้เป็น `Stmt::Generic` หลังผ่านการตรวจสอบการจับคู่วงเล็บ; คำสั่งที่ไม่ถูกต้องซึ่งขึ้นต้นด้วยคำที่ไม่รู้จักหรือตัวเลขจะถูกปฏิเสธเป็นข้อผิดพลาด

โปรโตคอล text replication ของ walsender จะถูกวิเคราะห์ผ่านจุดเข้าเฉพาะที่ข้าม lexer ของ SQL โดยครอบคลุม `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, และ `START_REPLICATION`

## อินเทอร์เฟซ

### จุดเข้า

- `parse`: วิเคราะห์คำสั่งหลายคำสั่งที่แยกด้วย `;` และคืนค่า `Parsed` (คือ `AstArena` พร้อมรายการ `StmtId` ระดับบนสุด)
- `parse_with`: วิเคราะห์คำสั่งหลายคำสั่งตาม `ParseOpt`; สามารถลดค่าขีดจำกัดความลึกของรีเคอร์ชันได้
- `parse_expression`: วิเคราะห์นิพจน์เดียวและคืนค่า arena และ `ExprAstId`
- `parse_expression_with`: วิเคราะห์นิพจน์เดียวตาม `ParseOpt`
- `parse_replication_cmd`: วิเคราะห์คำสั่ง replication ของ walsender และคืนค่า `ReplicationCmd`
- `Lexer`: ส่ง `Token` ออกทีละตัว
- `lookup`: ค้นหาในตารางคีย์เวิร์ดแบบ compile-time

### พูลโหนด

- `AstArena`: พูลโหนดและพูลลิงก์โหนดย่อยชุดเดียว; `push`, `push_expr`, `push_stmt`, `push_list`
- `StmtId`, `ExprAstId`, `NodeId`: แฮนเดลดัชนีแบบ `u32`; `Span` บันทึกช่วงไบต์
- `NodeList`: ช่วงโหนดย่อยที่ต่อเนื่องกัน; `list_slice` และ `list_iter` ไม่ต้อง allocoate
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, และ `Generic`

### นิพจน์

- `Expr`: การอ้างอิงคอลัมน์, ค่าคงที่, พารามิเตอร์, การดำเนินการแบบ unary/binary, ตัวตัดสินตระกูล `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, การ cast, subscript, การเลือกฟิลด์, การเรียกฟังก์ชัน, `CASE`, อาร์เรย์, row constructor, subquery, `EXISTS`, `COLLATE`, `AT TIME ZONE`, และ `DEFAULT`
- `TypeName`: ชื่อแบบมี qualifier, type modifier, มิติอาร์เรย์, และ `SqlType` ที่ถูกวิเคราะห์แล้ว

### การวินิจฉัย

- `Error`: หมวดหมู่, ข้อความ, บรรทัด, คอลัมน์, และไบต์ออฟเซต; `sqlstate` คืนค่า `42601`, `54001`, หรือ `22025`; `to_pg_diag` ระบุตำแหน่งออนไลน์
- หากความลึก nesting เกิน `ParseOpt::max_depth` (ค่าเริ่มต้น 192; ค่า 0 จะคืนสู่ค่าเริ่มต้น) จะคืนค่า `stack depth limit exceeded`

## เกต regression

การทดสอบแบบบูรณาการจะโหลดชุดทดสอบ Tier-1 ทั้งหมดจาก `tool/pg_manifest.json` และแยกวิเคราะห์คำสั่งทุกตัวใน `pg/src/test/regress/sql` ทีละคำสั่ง

เฉพาะตัวอย่างเชิงลบที่ระบุเป็นข้อผิดพลาดใน `expected` และส่วนข้อมูลทดสอบที่ไม่เคยส่งไปยังเซิร์ฟเวอร์—เช่น การขยายตัวแปร psql (`:name`) และคำสั่ง query-buffer ของ `\p`/`\r`—เท่านั้นที่จะถูกข้าม; คำสั่ง Tier-1 ที่เหลือทั้งหมดต้องผ่านการแยกวิเคราะห์โดยไม่มีข้อผิดพลาดใด
