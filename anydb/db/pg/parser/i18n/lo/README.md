# anydb_parser

PostgreSQL 19 SQL ໜ້າສຳຜັດ: ເຄື່ອງແຍກ token ແບບ DFA ສະແກນຄັ້ງດຽວ, `AstArena` ແບບບຳນ ແລະ ເຄື່ອງວິເຄາະແບບ recursive descent.

ປົກກຸ້ມ query, DML, DDL, ສິດ, transaction, ຄຳສັ່ງກວດສອບ, ການຂະຫຍາຍຫຼາຍ tenant ແລະ ຄຳສັ່ງ logical replication, ພ້ອມໃຫ້ປະເພດ integer ຂະຫຍາຍ `i8`..`u128`, ພາລາມິເຕີ `$n` ແລະ `:name`.

ຕົວລະບຸ ແລະ ຄ່າ literal ຢືມໂດຍກົງຈາກ source, ຄຳສັບສຳຄັນຖືກຈັດປະເພດຜ່ານ `phf` ແຜງໃນ stage compile; statement, expression ແລະ ເສັ້ນຍ່ອຍ clause ເກັບໃນ node pool ຕໍ່ເນື່ອງ, ໃຊ້ `StmtId`, `ExprAstId` ແລະ `NodeList` ໃນການ address, node ໜຶ່ງບໍ່ສ້າງ `Box` ຫຼື `Vec` ແບບ nested.

## ການໃຊ້

ວິເຄາະ query ແລະ ກວດ CTE ກັບ set operations:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // ວິເຄາະ recursive CTE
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

ວິເຄາະ DML ແລະ ກວດການຈັດການ conflict ກັບ `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES ຫຼາຍ row, ON CONFLICT ແລະ RETURNING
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

ເມື່ອວິເຄາະພຽງ expression ໃຫ້ໃຊ້ `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // ປະເພດຂະຫຍາຍ ແລະ ພາລາມິເຕີມີຊື່
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## ການຄອບຄຸມ statement

query ແລະ ການດຳເນີນການຂໍ້ມູນ:

- `SELECT`: `WITH [RECURSIVE]`, set operations, ກຸ່ມ group, window, `ORDER BY`/`LIMIT`/`FETCH`, row lock, ຟັງຊັນ `FROM`, `WITH ORDINALITY` ແລະ `ROWS FROM`.
- vector operator `<->`, `<=>`, `<#>`, `<+>` ວິເຄາະຕາມ precedence ຂອງ operator ທົ່ວໄປ, ໃຊ້ໄດ້ໃນ target column, `WHERE` ແລະ `ORDER BY`.
- `INSERT`: `VALUES` ຫຼາຍ row, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` ການກວດ syntax gate: ຂາດ `RETURNING`, ຂາດ arbitration target ຫຼື alias conflict ຂອງ `RETURNING WITH` ຈະສົ່ງຄືນ `42601` ໃນ stage ວິເຄາະ; ເມື່ອ rewrite ພຽງດ້ານດຽວ, alias ທີ່ກຳນົດຢ່າງ explicit ກັບ `old`/`new` default ຂອງອີກດ້ານທີ່ຊື່ຊ້ຳກັນກໍ error ເຊັ່ນກັນ.
- `UPDATE`: `SET` assignment, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, ແຫຼ່ງ join, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/ເສັ້ນທາງ/`PROGRAM`, query source ແລະ ໂຕ້ຕາມ option ທັງໝົດ.

DDL ແລະ ສິດ:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, ພ້ອມ session parameter ເຊັ່ນ `tenant` ຂອງ `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- column constraint, table constraint, ກຸນຈັກ primary/foreign key, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` ແບບ `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, ຄໍລູ່ມ identifier.
- ຂອງ `INDEX` ມີ `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, partial index ແລະ access method, ລວມ operator class `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` ຂອງ `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (ລາຍການ column ແລະ `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: connection string, ລາຍການ publication, `REFRESH`, `ENABLE`/`DISABLE` ແລະ option.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- ຄວາມປອດໄພລະດັບ row: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

ການຄວບຄຸມ ແລະ ກວດສອບ:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- ຂອງ `EXPLAIN` ມີ `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ແລະ `FORMAT` option, ພ້ອມ `DO $$ ... $$`.
- ຄຳສັ່ງ tool ແບບ structured: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

ຄຳສັ່ງ PostgreSQL ທີ່ຍັງບໍ່ໄດ້ສ້າງແບບຈຳລອງແບບຄຳລະຄຳ (ເຊັ່ນ `REINDEX`) ຈະຖືກຮັກສາຄຳສັບສະເພາະ ແລະ ໄລຍະໄວ້ໃນ `Stmt::Generic` ຫຼັງຈາກຜ່ານການກວດສອບຄວາມກົງກຽມຂອງຕຳລ່າງຄູ່; ຄຳສັ່ງທີ່ບໍ່ຖືກຕ້ອງເຊິ່ງເລີ່ມຕົ້ນດ້ວຍຄຳທີ່ບໍ່ຮູ້ຈັກ ຫຼື ຕົວເລກ ຈະລາຍງານຂໍ້ຜິດພາດໂດຍກົງ.

ໂປໂຕຄອລການກັບຄືນຂໍ້ຄວາມຂອງ walsender ຖືກວິເຄາະໂດຍຈຸດເຂົ້າແຍກຕ່າງຫາກ ໂດຍບໍ່ຜ່ານຕົວແຍກສ່ວນຄຳ SQL ແລະ ຈະທັບ `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ແລະ `START_REPLICATION`.

## ສ່ວນຕໍ່ໂຍງ

### ຈຸດເຂົ້າ

- `parse`: ວິເຄາະຫຼາຍຄຳສັ່ງທີ່ແຍກດ້ວຍ `;`, ແລ້ວສົ່ງຄືນ `Parsed` (ລາຍການ `AstArena` ແລະ ສື່ຫວ່າງ `StmtId` ຂັ້ນເທິງສຸດ).
- `parse_with`: ວິເຄາະຫຼາຍຄຳສັ່ງຕາມ `ParseOpt`, ສາມາດປັບຂອບເຂດສູງສຸດຂອງຄວາມເລິກການເອີ້ນຊ້ຳໄດ້.
- `parse_expression`: ວິເຄາະນິພົດດຽວ, ແລ້ວສົ່ງຄືນ arena ແລະ
- `parse_expression_with`：ແຍກສ່ວນນິພົດດຽວຕາມ `ParseOpt`。
- `parse_replication_cmd`：ແຍກສ່ວນຄຳສັ່ງກັບຄືນຂໍ້ມູນ walsender ໜຶ່ງຂໍ້ຄວາມ, ສົ່ງຄືນ `ReplicationCmd`。
- `Lexer`：ສ້າງ `Token` ອອກມາເທື່ອລະໂຕ້。
- `lookup`：ຊອກຫາໃນຕາຕະລາງຄຳສຳຄັນຕອນແກ້ໄຂໂຄດ。

### ຊຸດໂນດ

- `AstArena`：ຊຸດໂນດດຽວ ແລະ ຊຸດເຊື່ອມຕໍ່ໂນດຍ່ອຍ; `push`, `push_expr`, `push_stmt`, `push_list`。
- `StmtId`, `ExprAstId`, `NodeId`: ດັດຊະນີ `u32` ສຳລັບຈັບຄູ່; `Span` ບັນທຶກຊ່ວງໄບຕ໌。
- `NodeList`: ຊ່ວງໂນດຍ່ອຍທີ່ຕໍ່ເນື່ອງກັນ, `list_slice` ແລະ `list_iter` ບໍ່ຈຳເປັນຕ້ອງຈັດສັນໜ່ວຍຄວາມຈຳ。
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ແລະ `Generic`。

### ນິພົດ

- `Expr`: ການອ້າງອີງຄໍລຳ, ຄ່າຄົງທີ່, ຕົວປ່ຽນ, ການດຳເນີນການໜຶ່ງ/ສອງຕົວ, ຄຳສັ່ງກວດສອບກຸ່ມ `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, ການບັງຄັບປ່ຽນປະເພດ, ດັດຊະນີ, ການເລືອກຟີລດ໌, ການເອີ້ນຟັງຊັນ, `CASE`, ແຖວ, ການສ້າງໂຕ, ຄຳຖາມຍ່ອຍ, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`。
- `TypeName`: ຊື່ທີ່ມີການກຳນົດຂອບເຂດ, ຄຳແນະນຳປະເພດ, ມິຕິຂອງແຖວ ແລະ `SqlType` ຫຼັງຈາກການແຍກສ່ວນ。

### ການວິເຄາະຂໍ້ຜິດພາດ

- `Error`: ປະເພດ, ຂໍ້ຄວາມ, ເຊີງ, ຄໍລຳ ແລະ ຄ່າເລື່ອນໄບຕ໌; `sqlstate` ສົ່ງຄືນ `42601`, `54001` ຫຼື `22025`, `to_pg_diag` ລວມທີ່ຕັ້ງຕາມແຖວໄວ້ນຳ。
- ຖ້າຄວາມເລິກແຊກຊ້ອນເກີນ `ParseOpt::max_depth` (ຄ່າເລີ່ມຕົ້ນ 192, ຄ່າສູນຈະກັບຄືນໃຊ້ຄ່າເລີ່ມຕົ້ນ) ຈະສົ່ງຄືນ `stack depth limit exceeded`。

## ການກວດກາກ່ອນສົ່ງຄືນ

ການທົດສອບແບບລວມຈະອ່ານຊຸດ Tier-1 ທັງໝົດຈາກ `tool/pg_manifest.json` ແລະ ແຍກສ່ວນຄຳສັ່ງໃນ `pg/src/test/regress/sql` ເທື່ອລະຂໍ້ຄວາມ。

ຂ້າມພຽງຕົວຢ່າງລົບທີ່ `expected` ສັ່ງໝາຍວ່າຜິດ, ລວມທັງຊ່ວງ fixture ທີ່ບໍ່ໄດ້ສົ່ງໄປຫາເຊີບເວີ ເຊັ່ນ: ການຂະຫຍາຍໂຕປ່ຽນ psql (`:name`) ແລະ ບັບເຟີຄຳຖາມ `\p`/`\r`; ຄຳສັ່ງ Tier-1 ອື່ນໆທັງໝົດບໍ່ມີການວິເຄາະແລ້ວຜິດພາດ.
