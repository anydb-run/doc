# anydb_parser

ໜ້າສຳຮອງ PostgreSQL 19 SQL: ເລັກເຊີ DFA ແບບຜ່ານດຽວ, `AstArena` ແບບຮາບພຽງ, ແລະ ເພາະເຊີແບບຫຼຸດລົງເຊິ່ງກັນແລະກັນ.

ກວມເອົາຄຳສັ່ງຄົ້ນຫາ, DML, DDL, ສິດທິ, ເລື່ອງທຳນຽມ, ຄຳສັ່ງກວດສອບ, ສ່ວນຂະຫຍາຍຫຼາຍອົງການ, ແລະ ຄຳສັ່ງການເຊື່ອມໂຍງແບບເຫດຜົນ, ພ້ອມດ້ວຍປະເພດຈຳນວນເຕັມຂະຫຍາຍຈາກ `i8`..`u128` ແລະ ພາລາມິເຕີ `$n` / `:name`.

ຊື່ລະບຸ ແລະ ຄ່າຕົວຢ່າງຖືກຢືມໂດຍກົງຈາກແຫຼ່ງຂໍ້ມູນ; ຄຳສັບສະເພາະຖືກຈັດປະເພດໂດຍໃຊ້ຕາຕະລາງ `phf` ໃນຂະນະກຳກັບ. ໂນດຂອງຄຳສັ່ງ, ສຳນວນ, ແລະ ຂໍ້ກຳນົດຢູ່ໃນຊຸດໂນດທີ່ຕໍ່ເນື່ອງກັນ ເຊິ່ງຖືກອ້າງອີງໂດຍ `StmtId`, `ExprAstId`, ແລະ `NodeList`; ບໍ່ມີໂນດໃດໆຈັດສັນ `Box` ຫຼື `Vec` ແບບເຊິ່ງກັນແລະກັນ.

## ການນຳໃຊ້

ວິເຄາະຄຳສັ່ງຄົ້ນຫາ ແລະ ກວດສອບ CTE ແລະ ການດຳເນີນການແບບຊຸດ:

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

ວິເຄາະ DML ແລະ ກວດສອບການຈັດການຂໍ້ຂັດແຍ່ງ ແລະ `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES ຫຼາຍແຖວ, ON CONFLICT, ແລະ RETURNING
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

ໃຊ້ `parse_expression` ເມື່ອວິເຄາະແຕ່ສຳນວນ:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // ປະເພດຂະຫຍາຍ ແລະ ພາລາມິເຕີທີ່ມີຊື່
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

- `SELECT`: `WITH [RECURSIVE]`, ການດຳເນີນການແບບຊຸດ, ຊຸດການຈັດກຸ່ມ, ເວນໄຕເວີ, `ORDER BY`/`LIMIT`/`FETCH`, ການລັອກແຖວ, ຟັງຊັນໃນ `FROM`, `WITH ORDINALITY`, ແລະ `ROWS FROM`.
- ຕົວດຳເນີນການແບບເວັກເຕີ `<->`, `<=>`, `<#>`, `<+>` ຖືກວິເຄາະດ້ວຍລຳດັບຄວາມສຳຄັນຂອງຕົວດຳເນີນການທົ່ວໄປ ແລະ ອາດປາກົດຢູ່ໃນຄໍລຳ, `WHERE`, ແລະ `ORDER BY`.
- `INSERT`: ຄຳສັບ `VALUES` ແຫຼະຊັ້ນ, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 ການກວດສອບສາບຄ້າຍ `DO SELECT`: ການຂາດ `RETURNING`, ການຂາດປາຍປະສານງານ, ຫຼື ການຂັດແຍ່ງ alias ຂອງ `RETURNING WITH` ທັງໝົດຈະກັບຄືນ `42601` ໃນຕອນ parse; ເມື່ອມີພຽງຟັງທາງດຽວທີ່ຖືກຂຽນໃໝ່, alias ທີ່ລະບຸຢ່າງແຈ້ງທີ່ຂັດແຍ່ງກັບຄ່າເປັດເພດ `old`/`new` ຂອງຟັງທາງອື່ນກໍ່ຈະເກີດຄວາມຜິດພາດອີກດ້ວຍ.
- `UPDATE`: ການຄິກຄ່າ `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, ຕົວແຫຼ່ງ join, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/path/`PROGRAM`, ຕົວແຫຼ່ງ query, ແລະ ຟອມຂອງ options ທັງໝົດ.

DDL ແລະ ເອກະສານຮັບອຳນາດ:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, ແລະ ຕົວແປກ session ເຊັ່ນ `org` ຜ່ານ `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- ຂໍ້ຈຳກັດຂອງເກນ, ຂໍ້ຈຳກັດຂອງຕາຕະລາງ, primary/foreign keys, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` ດ້ວຍ `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, ແລະ ເກນ identity.
- `INDEX` ດ້ວຍ `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, partial indexes, ແລະ ວິທີການເຂົ້າເຖິງ, ລວມທັງ operator classes `vector_l2_ops`, `vector_cosine_ops`, ແລະ `vector_ip_ops` ສຳລັບ `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (ລາຍການເກນ ແລະ `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: connection string, ລາຍການ publication, `REFRESH`, `ENABLE`/`DISABLE`, ແລະ options.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- ການຄວບຄຸມຄວາມປອດໄພລະດັບຊ້ອນ: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

ການຄວບຄຸມ ແລະ ການກວດວິນິດໄສ:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` ດ້ວຍ options `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, ແລະ `FORMAT`, ລວມທັງ `DO $$ ... $$`.
- ຄຳສັບຄວາມເປັນປະໂຫຍດ: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

ສະເໜີການ PostgreSQL ທີ່ບໍ່ໄດ້ຖືກອອກແບບແຍກຕ່າງຫາກ (ເຊັ່ນ `REINDEX`) ຈະຮັກສາຄຳສັບສັບ ແລະ ວົງເຂດການໃຊ້ງານເປັນ `Stmt::Generic` ຫຼັງຈາກຜ່ານການກວດສອບຄວາມສົມດຸນຂອງນິຍາມ; ສະເໜີການທີ່ບໍ່ສົມບູນທີ່ເລີ່ມດ້ວຍຄຳທີ່ບໍ່ຮູ້ ຫຼື ຕົວເລກ ຈະຖືກປະຕິເສດເປັນຂໍ້ຜິດພາດ.

ໂປຣໂຕຄໍອນການສຳເຜົາລາຍການແບບຂໍ້ຄວາມຂອງ walsender ຖືກວິເຄາະຜ່ານຈຸດເຂົ້າສະເພາະສ່ວນທີ່ລ່ວງຕົວຜ່ານ SQL lexer, ກວມມຸມ `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, ແລະ `START_REPLICATION`.

## ລະຫັດສໍາພັນ

### ຈຸດເຂົ້າ

- `parse`: ວິເຄາະສະເໜີການຫຼາຍປະເພດທີ່ແຍກກັນດ້ວຍ `;` ແລະ ກັບຄືນ `Parsed` (ເນື້ອ `AstArena` ພ້ອມລາຍການ `StmtId` ຕົ້ນໂຕ).
- `parse_with`: ວິເຄາະສະເໜີການຫຼາຍປະເພດຕາມ `ParseOpt`; ແນວທາງຂັ້ນເທິງສາມາດຫຼຸດຜ່ອນໄດ້.
- `parse_expression`: ວິເຄາະສະແດງອອກໜຶ່ງ ແລະ ກັບຄືນ arena ແລະ `ExprAstId`.
- `parse_expression_with`: ວິເຄາະສະແດງອອກໜຶ່ງຕາມ `ParseOpt`.
- `parse_replication_cmd`: ວິເຄາະຄໍາສັບການສຳເຜົາລາຍການຂອງ walsender ແລະ ກັບຄືນ `ReplicationCmd`.
- `Lexer`: ກໍ່ສ້າງ `Token`s ຕໍາລະຫຼັກກັນ.
- `lookup`: ຫາຄຳສັບສັບໃນຕາຕະລາງຄຳສັບສັບທີ່ກໍ່ສ້າງຕັ້ງແຕ່ຊ່ວງກໍ່ສ້າງ.

### ແຕ່ງບັນທຶກ

- `AstArena`: ແຕ່ງບັນທຶກຫົວໜຶ່ງ ແລະ ແຕ່ງບັນທຶກຄູ່ສໍາພັນຂອງຫົວລຶ່ງ; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: ຕົວຄວບຄຸມ index ແບບ `u32`; `Span` ບັນທຶກລະດັບໄບ.
- `NodeList`: ວ່າງຂອງຫົວລຶ່ງຕໍ່ເນື່ອງກັນ; `list_slice` ແລະ `list_iter` ບໍ່ຕ້ອງການການຈັດບັນທຶກ.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, ແລະ `Generic`.

### ສະແດງອອກ

- `Expr`: ການອ້າງອີງແຄມມອນ, ຂໍ້ມູນຄ່າຄົງທີ່, ຕົວປ່ຽນ, ການປະຕິບັດຕົວດຽວ/ສອງຕົວ, ບົດຮຽນຄ່າຄົງທີ່ຂອງ `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, ການປ່ຽນຊະນິດ, ສ່ວນຄັດເລືອກ, ການເລືອກຄຳ, ການເອີຣອະຕູນສິນ, `CASE`, ຕົວເລກ, ການສ້າງແຖບ, ການຖາມເພິ່ງ, `EXISTS`, `COLLATE`, `AT TIME ZONE`, ແລະ `DEFAULT`.
- `TypeName`: ຊື່ທີ່ໄດ້ຮັບການກ່າວເຖິງແບບຄົບຖ້ວນ, ຄຳແກ້ໄຂຊະນິດ, ຄວາມສຳປະສິງຂອງຕົວເລກ, ແລະ `SqlType` ທີ່ຖືກວິເຄາະ.

### ການກວດສອບ

- `Error`: ແຜນ, ຂໍ້ຄວາມ, ລາຍການ, ຕົວເລກ, ແລະ ຕຳແໜ່ງໄບ; `sqlstate` ກັບຄືນ `42601`, `54001`, ຫຼື `22025`; `to_pg_diag` ລວມຕຳແໜ່ງ online.
- ຖ້າລະດັບການກູມເກີນ `ParseOpt::max_depth` (ຄ່າເດີມ 192; ຄ່າສູນຍາເຮັດໃຫ້ກັບຄືນຄ່າເດີມ), ຈະກັບຄືນ `stack depth limit exceeded`.

## ແກ້ວກຳກັບ

ການທົດສອບການເຊື່ອມຕໍ່ຈະໂຫຼດຊຸດທຸກຂັ້ນ Tier-1 ຈາກ `tool/pg_manifest.json` ແລະ ສວນທຸກຄຳສັງເກດໃນ `pg/src/test/regress/sql` ແຍກກັນ.

ມີພຽງຕົວຢ່າງລົບທີ່ກຳໝັ້ງເປັນຄວາມຜິດພາດໃນ `expected` ແລະ ສ່ວນຂອງ fixture ທີ່ບໍ່ເຄີຍສົ່ງໄປຫາເຊີບເວີ—ເຊັ່ນການຂະຫຍາຍຕົວປ່ຽນຂອງ psql (`:name`) ແລະ ຄຳສັງເກດ query-buffer ໂດຍ `\p`/`\r`—ເທົ່ານັ້ນທີ່ຖືກຕັ້ງເປັນເລກ; ທຸກຄຳສັງເກດ Tier-1 ທີ່ເຫຼືອຕ້ອງສວນໄດ້ໂດຍບໍ່ມີການລົ້ມເຫຼວເລີຍ.
