# anydb_parser

Antara muka SQL PostgreSQL 19: penganalisis leksikal DFA satu laluan, `AstArena` rata, dan penganalisis turun rekursif.

Merangkumi pertanyaan, DML, DDL, kebenaran, transaksi, pernyataan diagnostik, sambungan berbilang organisasi, dan arahan replikasi logik; menyokong jenis integer lanjutan daripada `i8` hingga `u128` serta parameter `$n` / `:name`.

Pengecam dan literal dipinjam terus daripada kod sumber; kata kunci dikelaskan melalui jadual `phf` semasa kompilasi. Nod pernyataan, ungkapan, dan klausa ditempatkan dalam satu kumpulan nod yang berterusan, dialamatkan melalui `StmtId`, `ExprAstId`, dan `NodeList`; nod tunggal tidak memperuntukkan `Box` atau `Vec` bersarang.

## Penggunaan

Menganalisis pertanyaan dan memeriksa CTE serta operasi set:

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

Menganalisis DML dan memeriksa pengendalian konflik serta `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES berbilang baris, ON CONFLICT, dan RETURNING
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

Gunakan `parse_expression` apabila hanya menganalisis ungkapan:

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

## Liputan Penyataan

Pertanyaan dan pengubahan suai data:

- `SELECT`: `WITH [RECURSIVE]`, operasi set, set pengelompokan, tetingkap, `ORDER BY`/`LIMIT`/`FETCH`, kunci baris, fungsi `FROM`, `WITH ORDINALITY`, dan `ROWS FROM`.
- Operator vektor `<->`, `<=>`, `<#>`, dan `<+>` dianalisis mengikut keutamaan operator umum, dan boleh muncul dalam lajur sasaran, `WHERE`, serta `ORDER BY`.
- `INSERT`: `VALUES` berbilang baris, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Pintu gerbang sintaks `DO SELECT` PG 19: ketiadaan `RETURNING`, ketiadaan sasaran timbang tara, atau konflik alias `RETURNING WITH` akan mengembalikan `42601` semasa fasa analisis; apabila hanya satu sisi ditulis semula, alias eksplisit yang berkonflik dengan `old`/`new` lalai bagi sisi yang satu lagi juga akan mencetuskan ralat.
- `UPDATE`: penugasan `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, sumber penyambungan, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/laluan/`PROGRAM`, sumber data pertanyaan, serta semua bentuk pilihan.

DDL dan keistimewaan:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, serta parameter sesi yang ditetapkan melalui `SET`/`SHOW`/`RESET` (contohnya `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kekangan lajur, kekangan jadual, kunci primer/kunci asing, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` dengan `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, serta lajur pengecam.
- `INDEX` dengan `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, indeks separa, serta kaedah akses (termasuk kelas operator `vector_l2_ops`, `vector_cosine_ops`, dan `vector_ip_ops` untuk `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (senarai lajur dan `WHERE`), serta `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: rentetan sambungan, senarai penerbitan, `REFRESH`, `ENABLE`/`DISABLE`, serta pilihan.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Keamanan peringkat baris: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kawalan dan diagnosis:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` dengan pilihan `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, dan `FORMAT`, serta `DO $$ ... $$`.
- Pernyataan utiliti: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Pernyataan PostgreSQL yang tidak dimodelkan secara berasingan (contohnya `REINDEX`) dikekalkan sebagai `Stmt::Generic` selepas disemak melalui padanan kurungan; pernyataan tidak sah yang bermula dengan perkataan atau nombor yang tidak dikenali akan ditolak sebagai ralat.

Protokol replikasi teks walsender dianalisis melalui titik masuk khas yang memintas penganalisis leksikal SQL, merangkumi `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, dan `START_REPLICATION`.

## Antaramuka

### Titik masuk

- `parse`: menganalisis beberapa pernyataan yang dipisahkan oleh `;` dan mengembalikan `Parsed` (mengandungi `AstArena` serta senarai `StmtId` peringkat atasan).
- `parse_with`: menganalisis beberapa pernyataan mengikut `ParseOpt`; boleh mengurangkan had kedalaman rekursi.
- `parse_expression`: menganalisis satu ungkapan dan mengembalikan arena serta `ExprAstId`.
- `parse_expression_with`: menganalisis satu ungkapan mengikut `ParseOpt`.
- `parse_replication_cmd`: menganalisis arahan replikasi walsender dan mengembalikan `ReplicationCmd`.
- `Lexer`: mengeluarkan `Token` satu demi satu.
- `lookup`: Mewakar talian kata kunci masa kompilasi.

### Kolam nod

- `AstArena`: satu kumpulan nod tunggal dan kumpulan pautan nod anak; menyediakan kaedah `push`, `push_expr`, `push_stmt`, dan `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: pemegang indeks `u32`; `Span` merekodkan julat bait.
- `NodeList`: julat nod anak yang berterusan; `list_slice` dan `list_iter` tidak memerlukan peruntukan memori.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` dan `Generic`.

### Ungkapan

- `Expr`: rujukan lajur, literal, parameter, operasi unari/binari, predikat keluarga `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, penukaran jenis, subskrip, pemilihan medan, panggilan fungsi, `CASE`, tatasusunan, pembina baris, pertanyaan bersarang, `EXISTS`, `COLLATE`, `AT TIME ZONE` dan `DEFAULT`.
- `TypeName`: nama berkelayakan, pengubah suai jenis, dimensi tatasusunan serta `SqlType` yang telah dihurai.

### Diagnostik

- `Error`: kategori, mesej, nombor baris, nombor lajur dan ofset bait; `sqlstate` mengembalikan `42601`, `54001` atau `22025`; `to_pg_diag` mengandungi maklumat lokasi.
- Jika kedalaman bersarang melebihi `ParseOpt::max_depth` (nilai lalai 192; nilai sifar memulihkan nilai lalai), ia akan mengembalikan `stack depth limit exceeded`.

## Pintu gerbang regresi

Ujian bersepadu memuatkan semua kit ujian peringkat pertama daripada `tool/pg_manifest.json`, dan menghurai setiap pernyataan dalam `pg/src/test/regress/sql` satu persatu.

Hanya langkau contoh negatif yang ditandakan sebagai ralat dalam `expected`, serta petikan fixture yang tidak akan pernah dihantar ke pelayan (seperti pengembangan pemboleh ubah psql (`:name`) dan arahan penimbal pertanyaan `\p`/`\r`); semua pernyataan peringkat pertama yang lain mesti lulus penghuraian, tanpa sebarang kegagalan.
