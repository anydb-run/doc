# anydb_parser

Antara muka SQL PostgreSQL 19: leksikon DFA untuk imbasan tunggal, `AstArena` yang rata dan penghurai penurunan rekursif.

Merangkumi pertanyaan, DML, DDL, kebenaran, transaksi, pernyataan diagnostik, sambungan multitenan dan arahan replikasi logik, serta menyediakan jenis integer lanjutan `i8`..`u128` dan parameter `$n` serta `:name`.

Pengecam dan literal dipinjam terus daripada kod sumber, manakala kata kunci dikelaskan melalui jadual `phf` pada masa kompilasi; nod pernyataan, ungkapan dan klausa disimpan dalam kolam nod yang berterusan dan dialamatkan menggunakan `StmtId`, `ExprAstId` serta `NodeList`, tanpa sebarang nod menghasilkan `Box` atau `Vec` bersarang.

## Penggunaan

Menghurai pertanyaan dan menyemak CTE serta operasi set:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Hurai CTE rekursif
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

Menghurai DML dan menyemak pengendalian konflik serta `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES berbilang baris, ON CONFLICT dan RETURNING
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

Gunakan `parse_expression` apabila hanya menghurai ungkapan:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Jenis lanjutan dan parameter bernama
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Liputan pernyataan

Pertanyaan dan manipulasi data:

- `SELECT`: `WITH [RECURSIVE]`, operasi set, set pengelompokan, tetingkap, `ORDER BY`/`LIMIT`/`FETCH`, kunci baris, fungsi `FROM`, `WITH ORDINALITY` dan `ROWS FROM`.
- Operator vektor `<->`, `<=>`, `<#>` dan `<+>` dihurai mengikut keutamaan operator umum, dan boleh digunakan untuk lajur sasaran, `WHERE` serta `ORDER BY`.
- `INSERT`: `VALUES` berbilang baris, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Semak pintu masuk sintaks `DO SELECT` PG 19: ketiadaan `RETURNING`, ketiadaan sasaran timbang tara atau konflik alias `RETURNING WITH` semuanya mengembalikan `42601` semasa penghuraian; apabila hanya satu sisi diubah, penggunaan semula nama alias eksplisit dengan `old`/`new` lalai di sisi yang satu lagi juga menghasilkan ralat.
- `UPDATE`: penetapan `SET`, `FROM`, `WHERE CURRENT OF` dan `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF` dan `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, sumber sambungan dan `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/laluan/`PROGRAM`, sumber pertanyaan dan semua bentuk pilihan.

DDL dan kebenaran:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, serta parameter sesi seperti `tenant` dalam `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kekangan lajur, kekangan jadual, kunci primer dan asing, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` dengan `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` dan lajur identiti.
- Kekangan `INDEX` seperti `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, indeks separa dan kaedah capaian, termasuk kelas operator `vector_l2_ops`, `vector_cosine_ops` dan `vector_ip_ops` untuk `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (senarai lajur dan `WHERE`), serta `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: rentetan sambungan, senarai penerbitan, `REFRESH`, `ENABLE`/`DISABLE` dan pilihan.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Keselamatan peringkat baris: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kawalan dan diagnostik:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Pilihan `EXPLAIN` termasuk `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` dan `FORMAT`, serta `DO $$ ... $$`.
- Pernyataan utiliti berstruktur: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Pernyataan PostgreSQL yang tidak dimodelkan satu persatu (seperti `REINDEX`) dikekalkan dengan kata kunci dan julatnya sebagai `Stmt::Generic` selepas lulus pengesahan padanan kurungan; pernyataan tidak sah yang bermula dengan perkataan atau nombor yang tidak dikenali akan terus melaporkan ralat.

Protokol replikasi teks walsender dihurai melalui titik masuk berasingan tanpa melalui pengimbas kata SQL, lalu mengatasi `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` dan `START_REPLICATION`.

## Antara muka

### Titik masuk

- `parse`: menghurai beberapa pernyataan yang dipisahkan oleh `;`, dan mengembalikan `Parsed` (`AstArena` serta senarai `StmtId` peringkat teratas).
- `parse_with`: menghurai beberapa pernyataan mengikut `ParseOpt`, dengan had maksimum kedalaman rekursif yang boleh dilaraskan.
- `parse_expression`: menghurai satu ungkapan, dan mengembalikan arena serta `ExprAstId`.
- `parse_expression_with`: menghurai satu ungkapan mengikut `ParseOpt`.
- `parse_replication_cmd`: menghurai satu arahan replikasi walsender, dan mengembalikan `ReplicationCmd`.
- `Lexer`: menghasilkan `Token` satu persatu.
- `lookup`: mencari dalam jadual kata kunci masa kompilasi.

### Kolam nod

- `AstArena`: satu kolam nod tunggal dan kolam pautan nod anak; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: pemegang indeks `u32`; `Span` merekodkan julat bait.
- `NodeList`: julat nod anak yang berterusan; `list_slice` dan `list_iter` tidak memerlukan peruntukan.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` dan `Generic`.

### Ungkapan

- `Expr`: rujukan lajur, literal, parameter, operasi unari/binari, predikat siri `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, penukaran paksa, indeks, pemilihan medan, panggilan fungsi, `CASE`, tatasusunan, pembinaan baris, pertanyaan bersarang, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: nama berkelayakan, pengubah suai jenis, dimensi tatasusunan dan `SqlType` yang telah dihurai.

### Diagnosis

- `Error`: kategori, mesej, baris, lajur dan ofset bait; `sqlstate` mengembalikan `42601`, `54001` atau `22025`, manakala `to_pg_diag` turut menyertakan kedudukan dalam talian.
- Jika kedalaman bersarang melebihi `ParseOpt::max_depth` (lalai 192, nilai sifar memulihkan tetapan lalai), ia mengembalikan `stack depth limit exceeded`.

## Kawalan akses regresi

Ujian bersepadu membaca semua suite Tier-1 daripada `tool/pg_manifest.json`, lalu menghurai setiap pernyataan dalam `pg/src/test/regress/sql` satu persatu.

Hanya kes negatif yang ditanda `expected` sebagai ralat, serta cebisan ujian seperti pengembangan pemboleh ubah psql (`:name`) dan penimbal pertanyaan `\p`/`\r` yang tidak dihantar ke pelayan, yang dilangkau; semua pernyataan Tier-1 yang lain tidak boleh gagal dalam penghuraian.
