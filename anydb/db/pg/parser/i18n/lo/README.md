# anydb_parser

ໜ້າສຳຜັດ SQL ຂອງ PostgreSQL 19: ເຄື່ອງແຍກໜ່ວຍຄຳ DFA ໜຶ່ງຜ່ານ, `AstArena` ແບບຜຶ້ນ ແລະ ເຄື່ອງແກ້ໄຂແບບເຊື່ອມໂຊກຫຼຸດລົງ.

ຄອບຄຸມການຄົ້ນຫາ, DML, DDL, ສິດ, ການດຳເນີນເລື່ອງດຽວ, ຄຳສັ່ງກວດສອບ, ການຂະຫຍາຍຫຼາຍອົງກອນ ແລະ ຄຳສັ່ງການຈຳລອງແບບເຫດຜົນ, ຮອງຮັບປະເພດຈຳນວນເຕັມຂະຫຍາຍຕັ້ງແຕ່ `i8` ຫາ `u128` ແລະ ພາຣາມິເຕີ `$n` / `:name`.

ຊື່ລະບຸ ແລະ ຄ່າຕົວຢ່າງຖືກຢືມໂດຍກົງຈາກໂຄງແຫຼ່ງ; ຄຳສັບສະເພາະຖືກຈັດປະເພດໂດຍໃຊ້ຕາຕະລາງ `phf` ໃນໂອນໂຄງແປ້ນ. ໂນດຂອງຄຳສັ່ງ, ສຳນວນ ແລະ ຂໍ້ຄວນຢູ່ໃນແຝັງໂນດທີ່ຕໍ່ເນື່ອງກັນ, ໂດຍໃຊ້ `StmtId`, `ExprAstId` ແລະ `NodeList` ໃນການກຳນົດທີ່; ໂນດດຽວໜຶ່ງບໍ່ມີການຈັດສັນ `Box` ຫຼື `Vec` ແບບຫ້ອຍ.

## ວິທີໃຊ້

ແກ້ໄຂການຄົ້ນຫາ ແລະ ກວດສອບ CTE ແລະ ການດຳເນີນການຊັ້ງ:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // ວິເຄາະ CTE ແບບເຊິ່ງກັນແລະກັນ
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

ແກ້ໄຂ DML ແລະ ກວດສອບການຈັດການຂັດແຍ່ງ ແລະ `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES ຫຼາຍແຖວ, ON CONFLICT ແລະ RETURNING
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

ໃຊ້ `parse_expression` ເມື່ອແກ້ໄຂພຽງສຳນວນ:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // ປະເພດຂະຫຍາຍ ແລະ ພາຣາມິເຕີມີຊື່
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## ການກວມເອົາຂອງຄຳສັ່ງ

ຄຳສັ່ງຄົ້ນຫາ ແລະ ການປະມວນຜົນຂໍ້ມູນ:

- `SELECT`: `WITH [RECURSIVE]`, ການດຳເນີນການຊັ້ງ, ກຸ່ມການຈັດກຸ່ມ, ຈອນ, `ORDER BY`/`LIMIT`/`FETCH`, ການລັອກແຖວ, ຟັງຊັນໃນ `FROM`, `WITH ORDINALITY` ແລະ `ROWS FROM`.
- ອົບເເຟຣຊັນເວັກເຕີ `<->`, `<=>`, `<#>`, `<+>` ຖືກແກ້ໄຂຕາມລຳດັບຄວາມສຳຄັນຂອງອົບເເຟຣຊັນທົ່ວໄປ, ສາມາດປາກົດໃນຄໍລູ່ມຸ້ງໝາຍ, `WHERE` ແລະ `ORDER BY`.
- `INSERT`: ຄຳສັບ `VALUES` ແຫຼະຊັ້ນ, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- ຂໍ້ກຳກັບໂຄງສ້າງ `DO SELECT` ຂອງ PG 19: ການຂາດ `RETURNING`, ການຂາດຈຸດໝາຍການຕັດສິນ, ຫຼື ການຂັດແຍ່ງຂອງຊື່ຫຍໍ້ `RETURNING WITH` ຈະສົ່ງຄືນ `42601` ໃນຂັ້ນຕອນແກ້ໄຂ; ເມື່ອຂຽນທົດແທນພຽງດ້ານດຽວ, ຊື່ຫຍໍ້ທີ່ກຳນົດເອງເຊິ່ງຂັດແຍ່ງກັບ `old`/`new` ແບບເດີມຂອງອີກດ້ານໜຶ່ງກໍຈະກໍ່ໃຫ້ເກີດຂໍ້ຜິດພາດເຊັ່ນກັນ.
- `UPDATE`: ການຄິກຄ່າ `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, ຕົວແຫຼ່ງ join, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/ເສັ້ນທາງ/`PROGRAM`, ແຫຼ່ງຂໍ້ມູນການຄົ້ນຫາ, ແລະ ຮູບແບບຕົວເລືອກທັງໝົດ.

DDL ແລະ ເອກະສານຮັບອຳນາດ:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, ແລະ ພາຣາມິເຕີຂອງຊ່ວງເວລາທີ່ຕັ້ງຄ່າໂດຍ `SET`/`SHOW`/`RESET` (ເຊັ່ນ `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- ຂໍ້ຈຳກັດຄໍລູ່ມ, ຂໍ້ຈຳກັດຕາຕະລາງ, ກີລີຫຼັກ/ກີລີນອກ, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` ທີ່ມີ `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, ແລະ ຄໍລູ່ມນຳໝາຍ.
- `INDEX` ທີ່ມີ `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, ດັດຊະນີສ່ວນໜຶ່ງ, ແລະ ວິທີການເຂົ້າເຖິງ (ລວມທັງແປະເພດຕົວດຳເນີນການ `vector_l2_ops`, `vector_cosine_ops` ແລະ `vector_ip_ops` ຂອງ `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (ລາຍຊື່ຄໍລູ່ມ ແລະ `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: ຂໍ້ຄວາມເຊື່ອມຕໍ່, ລາຍຊື່ການຈຳລອງ, `REFRESH`, `ENABLE`/`DISABLE`, ແລະ ຕົວເລືອກ.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- ການຄວບຄຸມຄວາມປອດໄພລະດັບຊ້ອນ: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

ການຄວບຄຸມ ແລະ ການກວດວິນິດໄສ:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` ທີ່ມີຕົວເລືອກ `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ແລະ `FORMAT`, ແລະ `DO $$ ... $$`.
- ຄຳສັ່ງປະໂຫຍດ: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

ຄຳສັ່ງ PostgreSQL ທີ່ບໍ່ໄດ້ຖືກສ້າງແບບຈຳລອງແຍກຕ່າງຫາກ (ເຊັ່ນ `REINDEX`) ຈະຖືກຮັກສາໄວ້ເປັນ `Stmt::Generic` ຫຼັງຈາກກວດສອບການຈັບຄູ່ເຄື່ອງໝາຍປີກ; ຄຳສັ່ງທີ່ບໍ່ຖືກຕ້ອງເຊິ່ງເລີ່ມຕົ້ນດ້ວຍຄຳສັບທີ່ບໍ່ຮູ້ຈັກ ຫຼື ຈຳນວນຈະຖືກປະຕິເສດເປັນຂໍ້ຜິດພາດ.

ໂປໂຕຄອນການຈຳລອງແບບຂໍ້ຄວາມ walsender ຖືກແກ້ໄຂໂດຍໃຊ້ຈຸດເຂົ້າສະເພາະ, ເຊິ່ງຂ້າມຜ່ານເຄື່ອງແຍກໜ່ວຍຄຳ SQL, ຄອບຄຸມ `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ແລະ `START_REPLICATION`.

## ລະຫັດສໍາພັນ

### ຈຸດເຂົ້າ

- `parse`: ແກ້ໄຂຫຼາຍຄຳສັ່ງທີ່ແຍກດ້ວຍ `;`, ສົ່ງຄືນ `Parsed` (ເຊິ່ງປະກອບມີ `AstArena` ແລະ ລາຍການ `StmtId` ຂັ້ນເທິງສຸດ).
- `parse_with`: ແກ້ໄຂຫຼາຍຄຳສັ່ງຕາມ `ParseOpt`; ສາມາດຫຼຸດຂີດຈຳກັດຄວາມເລິກຂອງການເຊື່ອມໂຊກໄດ້.
- `parse_expression`: ແກ້ໄຂສຳນວນດຽວ, ສົ່ງຄືນ arena ແລະ `ExprAstId`.
- `parse_expression_with`: ແກ້ໄຂສຳນວນດຽວຕາມ `ParseOpt`.
- `parse_replication_cmd`: ແກ້ໄຂຄຳສັ່ງການຈຳລອງຂອງ walsender, ສົ່ງຄືນ `ReplicationCmd`.
- `Lexer`: ສົ່ງອອກ `Token` ເທື່ອລະໜ່ວຍ.
- `lookup`: ຫາຄຳສັບສັບໃນຕາຕະລາງຄຳສັບສັບທີ່ກໍ່ສ້າງຕັ້ງແຕ່ຊ່ວງກໍ່ສ້າງ.

### ແຕ່ງບັນທຶກ

- `AstArena`: ແຝັງໂນດດຽວ ແລະ ແຝັງເຊື່ອມໂຍງໂນດລູກ; ມີວິທີການ `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: ມື້ຈັບລະຫັດ `u32`; `Span` ບັນທຶກຊ່ວງໄບຕ໌.
- `NodeList`: ຊ່ວງໂນດລູກທີ່ຕໍ່ເນື່ອງກັນ; `list_slice` ແລະ `list_iter` ບໍ່ຈຳເປັນຕ້ອງຈັດສັນໜ່ວຍຄວາມຈຳ.
- `Stmt`：`Select`、`Insert`、`Update`、`Delete`、`Merge`、`Copy`、`Create`、`Alter`、`Drop`、`Grant`、`Truncate`、`Comment`、`Transaction`、`Prepare`、`Execute`、`Deallocate`、`Set`、`Show`、`Reset`、`Explain`、`Do`、`UseOrg`、`Vacuum`、`Analyze`、`Call`、`RefreshMaterializedView`、`Unlisten`、`Discard`、`Listen`、`Notify` ແລະ `Generic`。

### ສະແດງອອກ

- `Expr`：ການອ້າງອີງຄໍລຳ、ຄ່າຕົວຕົງ、ຕົວປ່ຽນ、ການດຳເນີນການໜຶ່ງ/ສອງຕົວ、ແປດິເຄດກຸ່ມ `IS`、`BETWEEN`、`IN`、`LIKE`、`SIMILAR TO`、`OVERLAPS`、ການປ່ຽນປະເພດ、ດັດຊະນີ、ການເລືອກຟີລດ、ການເອີ້ນຟັງຊັນ、`CASE`、ແຖວ、ຕົວສ້າງແຖວ、ຄຳຖາມຍ່ອຍ、`EXISTS`、`COLLATE`、`AT TIME ZONE` ແລະ `DEFAULT`。
- `TypeName`：ຊື່ທີ່ມີຂໍ້ກຳນົດ、ໂຕແປ້ນປະເພດ、ມິຕິຂອງແຖວ ແລະ `SqlType` ທີ່ວິເຄາະແລ້ວ。

### ການກວດສອບ

- `Error`：ປະເພດ、ຂໍ້ຄວາມ、ໝາຍເລກແຖວ、ໝາຍເລກຄໍລຳ ແລະ ຄ່າເລື່ອນໄບ；`sqlstate` ສົ່ງຄືນ `42601`、`54001` ຫຼື `22025`；`to_pg_diag` ລວມຂໍ້ມູນສະຖານທີ່。
- ຖ້າຄວາມເລິກຂອງການເຊື່ອມຊ້ອນເກີນ `ParseOpt::max_depth` (ຄ່າເລີ່ມຕົ້ນ 192；ຄ່າສູນຈະກັບຄືນໃຊ້ຄ່າເລີ່ມຕົ້ນ)，ຈະສົ່ງຄືນ `stack depth limit exceeded`。

## ການຄວບຄຸມການກັບຄືນ

ການທົດສອບແບບລວມຈະໂຫຼດຊຸດການທົດສອບຊັ້ນທຳອິດທັງໝົດຈາກ `tool/pg_manifest.json` ແລະ ວິເຄາະແຕ່ລະຄຳສັ່ງໃນ `pg/src/test/regress/sql` ເທື່ອລະອັນ。

ຂ້າມພຽງແຕ່ຕົວຢ່າງເຊິງລົບທີ່ຖືກໝາຍໄວ້ວ່າເປັນຂໍ້ຜິດພາດໃນ `expected` ແລະ ສ່ວນຂອງ fixture ທີ່ບໍ່ເຄີຍຖືກສົ່ງໄປຍັງເຊີບເວີ (ເຊັ່ນ: ການຂະຫຍາຍຕົວປ່ຽນ psql (`:name`) ແລະ ຄຳສັ່ງບັບເຟີຄຳຖາມ `\p`/`\r`)；ຄຳສັ່ງຊັ້ນທຳອິດທີ່ເຫຼືອທັງໝົດຕ້ອງຜ່ານການວິເຄາະ、ບໍ່ມີການລົ້ມເຫຼວເລີຍ。
