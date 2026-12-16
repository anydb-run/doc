# anydb_parser

Antara muka SQL PostgreSQL 19: lexer DFA lintasan tunggal, `AstArena` rata, dan pemasa turun naik semula jadi.

Mencangkumi pertanyaan, DML, DDL, keistimewaan, transaksi, penyataan diagnostik, pelambatan multi-org, dan arahan replikasi logik, dengan jenis integer terbentang dari `i8`..`u128` dan parameter `$n` / `:name`.

Pengecam dan nilai literal dipinjam terus dari sumber; kata kunci diklasifikasikan melalui jadual `phf` masa-susun. Nod pernyataan, ungkapan, dan klausa berada dalam kolam nod bersambung yang diakses oleh `StmtId`, `ExprAstId`, dan `NodeList`; tiada nod individu mengalokasikan `Box` atau `Vec` tersarang.

## Kegunaan

Tafsirkan satu pertanyaan dan periksa CTE serta operasi set:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Tafsirkan CTE rekursif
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

Tafsirkan DML dan periksa pengendalian konflik serta `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES berbaris pelbagai, ON CONFLICT, dan RETURNING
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

Gunakan `parse_expression` apabila mentafsirkan ungkapan sahaja:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Jenis lanjutan dan parameter berlabel
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Liputan Penyataan

Pertanyaan dan pengubahan suai data:

- `SELECT`: `WITH [RECURSIVE]`, operasi set, set pengelompokan, tetingkap, `ORDER BY`/`LIMIT`/`FETCH`, penguncian baris, fungsi `FROM`, `WITH ORDINALITY`, dan `ROWS FROM`.
- Operator vektor `<->`, `<=>`, `<#>`, `<+>` ditafsirkan dengan keutamaan operator am dan boleh muncul dalam lajur sasaran, `WHERE`, dan `ORDER BY`.
- `INSERT`: `VALUES` berbilang baris, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Kawalan sintaks `DO SELECT` PG 19: ketiadaan `RETURNING`, ketiadaan sasaran arbitrasi, atau percanggahan alias `RETURNING WITH` semuanya mengembalikan `42601` pada masa penafsiran; apabila hanya satu pihak ditulis semula, alias eksplisit yang bertembung dengan `old`/`new` lalai pada pihak lain juga mencetuskan ralat.
- `UPDATE`: penugasan `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, sumber penyambungan, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/laluan/`PROGRAM`, sumber pertanyaan, dan semua bentuk pilihan.

DDL dan keistimewaan:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, dan parameter sesi seperti `org` melalui `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kekangan lajur, kekangan jadual, kunci primer/asing, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` dengan `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, dan lajur identiti.
- `INDEX` dengan `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, indeks separa, dan kaedah akses, termasuk kelas pengendali `vector_l2_ops`, `vector_cosine_ops`, dan `vector_ip_ops` untuk `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (senarai lajur dan `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: rentetan sambungan, senarai penerbitan, `REFRESH`, `ENABLE`/`DISABLE`, dan pilihan.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Keamanan peringkat baris: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kawalan dan diagnosis:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` dengan pilihan `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, dan `FORMAT`, serta `DO $$ ... $$`.
- Pernyataan utiliti: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Pernyataan PostgreSQL yang tidak dimodelkan secara individu (cth., `REINDEX`) mengekalkan kata kunci dan skopnya sebagai `Stmt::Generic` selepas lulus pengesahan padanan kurungan; pernyataan tidak sah yang bermula dengan kata tidak dikenali atau nombor ditolak sebagai ralat.

Protokol replikasi teks walsender dianalisis melalui titik masuk khusus yang memintas lexer SQL, merangkumi `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, dan `START_REPLICATION`.

## Antaramuka

### Titik masuk

- `parse`: Menganalisis pelbagai pernyataan yang dipisahkan `;` dan memulangkan `Parsed` (i.e. `AstArena` dan senarai `StmtId` peringkat atas).
- `parse_with`: Menganalisis pelbagai pernyataan mengikut `ParseOpt`; had kedalaman resursi boleh diturunkan.
- `parse_expression`: Menganalisis satu ungkapan dan memulangkan arena serta `ExprAstId`.
- `parse_expression_with`: Menganalisis satu ungkapan mengikut `ParseOpt`.
- `parse_replication_cmd`: Menganalisis arahan replikasi walsender dan memulangkan `ReplicationCmd`.
- `Lexer`: Mengeluarkan `Token` satu demi satu.
- `lookup`: Mewakar talian kata kunci masa kompilasi.

### Kolam nod

- `AstArena`: Satu kolam nod dan kolam pautan sub-nod; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: Pemegang indeks `u32`; `Span` merekod julat bait.
- `NodeList`: Julat sub-nod yang bersambung; `list_slice` dan `list_iter` tidak memerlukan penjagaan memori.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, dan `Generic`.

### Ungkapan

- `Expr`: Rujukan lajur, literal, parameter, operasi unari/binari, predikat keluarga `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, penukaran jenis, subskrip, pemilihan medan, panggilan fungsi, `CASE`, susunan, konstruktor baris, subquery, `EXISTS`, `COLLATE`, `AT TIME ZONE`, dan `DEFAULT`.
- `TypeName`: Nama berkelayakan, pengubahsuai jenis, dimensi susunan, dan `SqlType` yang dianalisis.

### Diagnostik

- `Error`: Kategori, mesej, baris, lajur, dan offset bait; `sqlstate` memulangkan `42601`, `54001`, atau `22025`; `to_pg_diag` termasuk posisi dalam teks sumber.
- Jika kedalaman penyuntunan melebihi `ParseOpt::max_depth` (lalai 192; nilai sifar memulihkan nilai lalai), `stack depth limit exceeded` dipulangkan.

## Gerbang regresi

Ujian integrasi memuatkan semua suite Tahap-1 dari `tool/pg_manifest.json` dan menafsir setiap pernyataan dalam `pg/src/test/regress/sql` secara individu.

Hanya contoh negatif yang ditandakan sebagai ralat dalam `expected`, serta serpihan fixture yang tidak pernah dihantar ke pelayan—seperti perluasan pemboleh ubah psql (`:name`) dan perintah sandaran pertanyaan `\p`/`\r`—dilangkau; semua pernyataan Tahap-1 yang tinggal mesti ditafsir tanpa sebarang kegagalan.
