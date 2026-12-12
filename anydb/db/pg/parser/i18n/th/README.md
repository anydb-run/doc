# anydb_parser

ส่วนหน้า SQL ของ PostgreSQL 19: ตัวแยกส่วนคำ DFA แบบสแกนครั้งเดียว, `AstArena` แบบแบน และตัววิเคราะห์แบบลดทอนเรียกซ้ำ

ครอบคลุมการสืบค้น, DML, DDL, การกำหนดสิทธิ์, ธุรกรรม, คำสั่งวินิจฉัย, ส่วนขยายหลายผู้เช่า และคำสั่งการจำลองเชิงตรรกะ พร้อมให้ประเภทจำนวนเต็มส่วนขยาย `i8`..`u128` และพารามิเตอร์ `$n` กับ `:name`

ตัวระบุและลิเทอรัลยืมจากซอร์สโค้ดโดยตรง ส่วนคีย์เวิร์ดจำแนกผ่านตาราง `phf` ในขั้นตอนคอมไพล์; โหนดของคำสั่ง นิพจน์ และข้อความย่อยจัดเก็บในพูลโหนดแบบต่อเนื่อง ระบุตำแหน่งด้วย `StmtId` `ExprAstId` และ `NodeList` โหนดแต่ละโหนดไม่สร้าง `Box` หรือ `Vec` ซ้อนกัน

## การใช้งาน

วิเคราะห์การสืบค้นและตรวจสอบ CTE กับการดำเนินการแบบเซต:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // วิเคราะห์ CTE แบบเรียกซ้ำ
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

วิเคราะห์ DML และตรวจสอบการจัดการความขัดแย้งกับ `RETURNING`:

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

เมื่อต้องการวิเคราะห์เพียงนิพจน์ ให้ใช้ `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // ประเภทส่วนขยายและพารามิเตอร์ที่มีชื่อ
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## คำสั่งที่ครอบคลุม

การสืบค้นและการดำเนินการข้อมูล:

- `SELECT`: `WITH [RECURSIVE]` การดำเนินการแบบเซต กลุ่มย่อย หน้าต่าง `ORDER BY`/`LIMIT`/`FETCH` การล็อกแถว ฟังก์ชันใน `FROM` `WITH ORDINALITY` และ `ROWS FROM`.
- ตัวดำเนินการเวกเตอร์ `<->` `<=>` `<#>` `<+>` วิเคราะห์ตามลำดับความสำคัญของตัวดำเนินการทั่วไป และสามารถใช้ในคอลัมน์เป้าหมาย `WHERE` และ `ORDER BY` ได้.
- `INSERT`: `VALUES` หลายแถว, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- การตรวจสอบไวยากรณ์ `DO SELECT` ของ PG 19: หากขาด `RETURNING` ขาดเป้าหมายชี้ขาด หรือชื่อ alias ของ `RETURNING WITH` ขัดแย้ง จะคืนค่า `42601` ในขั้นตอนวิเคราะห์; หากแก้ไขเพียงฝั่งเดียว การที่ alias ที่ระบุซ้ำกับ `old`/`new` ค่าเริ่มต้นของอีกฝั่งก็จะขึ้นข้อผิดพลาดเช่นกัน.
- `UPDATE`: การกำหนดค่าด้วย `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, การเชื่อมโยงแหล่งข้อมูล, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/พาธ/`PROGRAM`, แหล่งข้อมูลแบบสืบค้น และรูปแบบตัวเลือกทั้งหมด.

DDL และการกำหนดสิทธิ์:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT` รวมถึงพารามิเตอร์เซสชันอย่าง `tenant` ของ `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- ข้อจำกัดของคอลัมน์ ข้อจำกัดของตาราง คีย์หลักและคีย์นอก `CHECK` `DEFAULT` `STORED`/`VIRTUAL` ของ `GENERATED ... AS (...)` `UNIQUE NULLS [NOT] DISTINCT` และคอลัมน์ระบุตัวตน.
- ตัวเลือกของ `INDEX` ได้แก่ `UNIQUE` `CONCURRENTLY` `INCLUDE` ดัชนีย่อย และวิธีการเข้าถึง รวมถึงคลาสตัวดำเนินการ `vector_l2_ops` `vector_cosine_ops` `vector_ip_ops` ของ `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (รายการคอลัมน์และ `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: สตริงการเชื่อมต่อ รายการ publication `REFRESH` `ENABLE`/`DISABLE` และตัวเลือกต่างๆ.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- ความปลอดภัยระดับแถว: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

การควบคุมและวินิจฉัย:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- ตัวเลือกของ `EXPLAIN` ได้แก่ `ANALYZE` `BUFFERS` `VERBOSE` `COSTS` `SETTINGS` `WAL` `TIMING` `SUMMARY` `MEMORY` `SERIALIZE [TEXT|BINARY]` `TIKV` และ `FORMAT` รวมถึง `DO $$ ... $$`.
- คำสั่งเครื่องมือเชิงโครงสร้าง: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

คำสั่ง PostgreSQL ที่ไม่ได้สร้างโมเดลทีละรายการ (เช่น `REINDEX`) จะถูกรักษาไว้เป็น `Stmt::Generic` พร้อมคีย์เวิร์ดและขอบเขตหลังจากผ่านการตรวจสอบการจับคู่วงเล็บแล้ว ส่วนคำสั่งที่ไม่ถูกต้องซึ่งขึ้นต้นด้วยคำที่ไม่รู้จักหรือตัวเลขจะรายงานข้อผิดพลาดทันที

โปรโตคอลการคัดลอกข้อความของ walsender จะถูกแยกส่วนโดยจุดเข้าที่แยกต่างหาก โดยไม่ผ่านตัวแยกส่วนคำ SQL และครอบคลุม `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` และ `START_REPLICATION`

## อินเทอร์เฟซ

### จุดเข้า

- `parse`: แยกส่วนคำสั่งหลายรายการที่คั่นด้วย `;` และคืนค่า `Parsed` (ซึ่งประกอบด้วย `AstArena` และรายการ `StmtId` ระดับบนสุด)
- `parse_with`: แยกส่วนคำสั่งหลายรายการตาม `ParseOpt` และสามารถปรับลดขีดจำกัดความลึกของการเรียกซ้ำได้
- `parse_expression`: แยกส่วนนิพจน์เดียวและคืนค่า arena กับ `ExprAstId`
- `parse_expression_with`: แยกส่วนนิพจน์เดียวตาม `ParseOpt`
- `parse_replication_cmd`: แยกส่วนคำสั่งการคัดลอกของ walsender หนึ่งรายการและคืนค่า `ReplicationCmd`
- `Lexer`: ส่งออก `Token` ทีละรายการ
- `lookup`: ค้นหาตารางคีย์เวิร์ดที่คอมไพล์ล่วงหน้า

### พูลโหนด

- `AstArena`: พูลโหนดเดียวและพูลลิงก์โหนดย่อย; `push`, `push_expr`, `push_stmt`, `push_list`
- `StmtId`, `ExprAstId`, `NodeId`: แฮนเดิลดัชนีชนิด `u32`; `Span` บันทึกช่วงไบต์
- `NodeList`: ช่วงของโหนดย่อยที่ต่อเนื่องกัน โดย `list_slice` และ `list_iter` ไม่ต้องจัดสรรหน่วยความจำ
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` และ `Generic`

### นิพจน์

- `Expr`: การอ้างอิงคอลัมน์, ลิเทอรัล, พารามิเตอร์, การดำเนินการแบบหนึ่งตัว/สองตัว, เพรดิเคตกลุ่ม `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, การแปลงชนิด, ดัชนี, การเลือกฟิลด์, การเรียกใช้ฟังก์ชัน, `CASE`, อาร์เรย์, การสร้างแถว, คิวรีย่อย, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`
- `TypeName`: ชื่อที่มีการระบุขอบเขต, ตัวปรับแต่งชนิด, มิติของอาร์เรย์ และ `SqlType` ที่แยกส่วนแล้ว

### การวินิจฉัย

- `Error`: หมวดหมู่, ข้อความ, แถว, คอลัมน์ และออฟเซ็ตไบต์; `sqlstate` คืนค่า `42601`, `54001` หรือ `22025`, ส่วน `to_pg_diag` จะแนบตำแหน่งบนบรรทัดมาด้วย
- หากความลึกของการเรียกซ้ำเกิน `ParseOpt::max_depth` (ค่าเริ่มต้น 192; หากเป็นศูนย์จะกลับไปใช้ค่าเริ่มต้น) จะคืนค่า `stack depth limit exceeded`

## เกณฑ์การทดสอบรีเกรสชัน

การทดสอบแบบรวมจะอ่านชุดทดสอบ Tier-1 ทั้งหมดจาก `tool/pg_manifest.json` และแยกส่วนคำสั่งใน `pg/src/test/regress/sql` ทีละรายการ

ข้ามเฉพาะกรณีทดสอบเชิงลบที่มีแท็ก `expected` เป็นข้อผิดพลาด รวมถึงส่วนของเฟิร์คเจอร์ที่ไม่ถูกส่งไปยังเซิร์ฟเวอร์ เช่น การขยายตัวแปร psql (`:name`) และบัฟเฟอร์คิวรี `\p`/`\r` ส่วนคำสั่ง Tier-1 ที่เหลือทั้งหมดต้องไม่มีการแยกส่วนล้มเหลวแม้แต่รายการเดียว
