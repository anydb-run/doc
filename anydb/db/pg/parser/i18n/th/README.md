# anydb_parser

PostgreSQL 19 SQL Frontend: ตัวแยกคำ DFA single-pass, `AstArena` flat และตัววิเคราะห์ recursive descent

ครอบคลุมคำสั่งสอบถาม, DML, DDL, สิทธิ์, ธุรกรรม, คำสั่งวินิจฉัย, การขยายตัวหลายองค์กร และคำสั่ง logical replication สนับสนุนประเภท integer ขยายจาก `i8` ถึง `u128` และพารามิเตอร์ `$n` / `:name`

ตัวระบุค่าและตัวอักษรแบบคงที่ borrow โดยตรงจากซอร์สโค้ด คำفتاحจัดประเภทผ่านตาราง `phf` ขณะ compile node ของคำสั่ง expression และ clause อาศัยอยู่ใน node pool ที่ต่อเนื่องกัน อ้างอิงผ่าน `StmtId`, `ExprAstId` และ `NodeList`; node เดี่ยวไม่จัดสรร `Box` หรือ `Vec` ทับซ้อน

## การใช้

parse คำสั่งสอบถามแล้วตรวจสอบ CTE และ set operations:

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

parse DML แล้วตรวจสอบการแก้ไขความขัดแย้งและ `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Multi-row VALUES, ON CONFLICT, and RETURNING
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

ใช้ `parse_expression` เมื่อต้องการ parse เฉพาะ expression:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // ประเภทขยายและพารามิเตอร์แบบตั้งชื่อ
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

- `SELECT`: `WITH [RECURSIVE]`, set operations, grouping sets, windows, `ORDER BY`/`LIMIT`/`FETCH`, row locking, `FROM` functions, `WITH ORDINALITY` และ `ROWS FROM`
- ตัวดำเนินการเวกเตอร์ `<->`, `<=>`, `<#>`, `<+>` parse ตามลำดับความสำคัญของตัวดำเนินการแบบทั่วไป ใช้ได้กับ target list, `WHERE` และ `ORDER BY`
- `INSERT`: `VALUES` หลายแถว, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` syntax gating: การขาด `RETURNING`, การขาด arbitration target หรือความขัดแย้งของ alias ใน `RETURNING WITH` จะคืนค่า `42601` ในขั้นตอน parse; เมื่อ rewrite เพียงด้านเดียว alias ที่ระบุชัดเจนซึ่งขัดแย้งกับค่าเริ่มต้น `old`/`new` ของอีกด้านก็จะทำให้เกิด error เช่นกัน
- `UPDATE`: การกำหนดค่า `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, การเชื่อมต่อแหล่งข้อมูล (join source), `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/path/`PROGRAM`, แหล่งข้อมูลแบบ query และรูปแบบ options ทั้งหมด

DDL และสิทธิ์การเข้าถึง:

- `CREATE/ALTER/DROP ORG`, `USE ORG` และพารามิเตอร์ session ที่ตั้งค่าผ่าน `SET`/`SHOW`/`RESET` (เช่น `org`)
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- column constraints, table constraints, primary/foreign keys, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` พร้อม `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` และ identity columns
- `INDEX` พร้อม `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, partial indexes และ access methods (รวม operator classes `vector_l2_ops`, `vector_cosine_ops` และ `vector_ip_ops` สำหรับ `hnsw`/`ivfflat`)
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (รายการคอลัมน์และ `WHERE`), `FOR TABLES IN SCHEMA`
- `CREATE/ALTER/DROP SUBSCRIPTION`: connection string, รายการ publication, `REFRESH`, `ENABLE`/`DISABLE` และ options
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- ความปลอดภัยระดับแถว (Row-level security): `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

การควบคุมและระบบวินิจฉัย:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` พร้อม options `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` และ `FORMAT` รวมถึง `DO $$ ... $$`
- คำสั่งเครื่องมือ: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`

คำสั่ง PostgreSQL ที่ไม่ได้ model เป็นรายตัว (เช่น `REINDEX`) จะถูกเก็บเป็น `Stmt::Generic` พร้อม keyword และ scope หลังผ่าน validation การจับคู่วงเล็บ; คำสั่งที่ไม่ถูกต้องซึ่งขึ้นต้นด้วยคำที่ไม่รู้จักหรือตัวเลขจะถูกปฏิเสธเป็น error

โปรโตคอล text replication ของ walsender ถูก parse ผ่าน entry point เฉพาะที่ข้าม SQL lexer ครอบคลุม `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` และ `START_REPLICATION`

## อินเทอร์เฟซ

### Entry Points

- `parse`: parse คำสั่งหลายคำสั่งที่แยกด้วย `;` คืนค่า `Parsed` (ประกอบด้วย `AstArena` และรายการ `StmtId` ระดับ top)
- `parse_with`: parse คำสั่งหลายคำสั่งตาม `ParseOpt`; สามารถลดขีดจำกัดความลึกของการเรียกซ้ำได้
- `parse_expression`: parse expression เดียว คืนค่า arena และ `ExprAstId`
- `parse_expression_with`: parse expression เดียวตาม `ParseOpt`
- `parse_replication_cmd`: parse คำสั่ง replication ของ walsender คืนค่า `ReplicationCmd`
- `Lexer`: ปล่อย `Token` ทีละตัว
- `lookup`: ค้นหาในตารางคีย์เวิร์ดแบบ compile-time

### พูลโหนด

- `AstArena`: node pool เดียวและ child-node link pool; มี methods `push`, `push_expr`, `push_stmt`, `push_list`
- `StmtId`, `ExprAstId`, `NodeId`: handles แบบ `u32` index; `Span` บันทึกช่วงไบต์
- `NodeList`: ช่วง child-node ที่ต่อเนื่องกัน; `list_slice` และ `list_iter` ไม่ต้องจัดสรรหน่วยความจำ
- `Stmt`：`Select`、`Insert`、`Update`、`Delete`、`Merge`、`Copy`、`Create`、`Alter`、`Drop`、`Grant`、`Truncate`、`Comment`、`Transaction`、`Prepare`、`Execute`、`Deallocate`、`Set`、`Show`、`Reset`、`Explain`、`Do`、`UseOrg`、`Vacuum`、`Analyze`、`Call`、`RefreshMaterializedView`、`Unlisten`、`Discard`、`Listen`、`Notify` และ `Generic`。

### นิพจน์

- `Expr`：การอ้างอิงคอลัมน์、ลิเทอแรล、พารามิเตอร์、ตัวดำเนินการแบบหนึ่งตัว/สองตัว、เพรดิเคตระดับ `IS`、`BETWEEN`、`IN`、`LIKE`、`SIMILAR TO`、`OVERLAPS`、การแปลงชนิดข้อมูล、ดัชนี、การเลือกฟิลด์、การเรียกใช้ฟังก์ชัน、`CASE`、อาร์เรย์、ตัวสร้างแถว、คิวรีย่อย、`EXISTS`、`COLLATE`、`AT TIME ZONE` และ `DEFAULT`。
- `TypeName`：ชื่อที่มีการระบุขอบเขต、ตัวปรับแต่งชนิดข้อมูล、มิติของอาร์เรย์ และ `SqlType` ที่ผ่านการวิเคราะห์แล้ว。

### การวินิจฉัย

- `Error`：หมวดหมู่、ข้อความ、หมายเลขบรรทัด、หมายเลขคอลัมน์ และออฟเซ็ตไบต์；`sqlstate` จะคืนค่า `42601`、`54001` หรือ `22025`；`to_pg_diag` ประกอบด้วยข้อมูลตำแหน่ง。
- หากความลึกของการซ้อนเกิน `ParseOpt::max_depth`（ค่าเริ่มต้นคือ 192；หากเป็นศูนย์จะกลับไปใช้ค่าเริ่มต้น） จะคืนค่า `stack depth limit exceeded`。

## การควบคุมการถดถอย

การทดสอบแบบครบวงจรจะโหลดชุดทดสอบระดับแรกทั้งหมดจาก `tool/pg_manifest.json` และวิเคราะห์แต่ละคำสั่งใน `pg/src/test/regress/sql` ทีละรายการ。

ข้ามเฉพาะตัวอย่างเชิงลบที่ระบุว่าเป็นข้อผิดพลาดใน `expected` และส่วนของ fixture ที่ไม่เคยถูกส่งไปยังเซิร์ฟเวอร์（เช่น การขยายตัวแปรของ psql（`:name`）และคำสั่งบัฟเฟอร์คิวรี `\p`/`\r`）；คำสั่งระดับแรกที่เหลือทั้งหมดต้องผ่านการวิเคราะห์โดยไม่มีข้อผิดพลาดแม้แต่รายการเดียว。
