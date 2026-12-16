# anydb_parser

Antarmuka frontend SQL PostgreSQL 19: leksikon DFA satu-lalu, `AstArena` datar, dan parser penurunan rekursif.

Mencakup kueri, DML, DDL, hak istimewa, transaksi, pernyataan diagnostik, ekstensi multi-organisasi, dan perintah replikasi logis, dengan tipe integer diperluas dari `i8`..`u128` serta parameter `$n` / `:name`.

Identifikator dan literal dipinjam langsung dari sumber; kata kunci diklasifikasikan melalui tabel `phf` pada waktu kompilasi. Simpul pernyataan, ekspresi, dan klausa berada dalam kumpulan simpul berurutan yang dialamatkan oleh `StmtId`, `ExprAstId`, dan `NodeList`; tidak ada simpul individual yang mengalokasikan `Box` atau `Vec` bersarang.

## Penggunaan

Urai kueri dan periksa CTE serta operasi himpunan:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Urai CTE rekursif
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

Urai DML dan periksa penanganan konflik serta `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES multi-baris, ON CONFLICT, dan RETURNING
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

Gunakan `parse_expression` saat hanya mengurai ekspresi:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Tipe diperluas dan parameter bernama
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Cakupan Pernyataan

Kueri dan manipulasi data:

- `SELECT`: `WITH [RECURSIVE]`, operasi himpunan, himpunan pengelompokan, jendela, `ORDER BY`/`LIMIT`/`FETCH`, penguncian baris, fungsi `FROM`, `WITH ORDINALITY`, dan `ROWS FROM`.
- Operator vektor `<->`, `<=>`, `<#>`, `<+>` diurai dengan presedensi operator generik dan dapat muncul di kolom target, `WHERE`, serta `ORDER BY`.
- `INSERT`: multi-baris `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Pembatasan sintaks `DO SELECT` pada PG 19: ketiadaan `RETURNING`, ketiadaan target arbitrasi, atau konflik alias `RETURNING WITH` semuanya mengembalikan `42601` saat parsing; ketika hanya satu sisi yang ditulis ulang, alias eksplisit yang bertabrakan dengan `old`/`new` bawaan pada sisi lain juga menghasilkan kesalahan.
- `UPDATE`: penugasan `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, sumber join, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/path/`PROGRAM`, sumber kueri, dan semua bentuk opsi.

DDL dan hak akses:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, dan parameter sesi seperti `org` melalui `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Konstrain kolom, konstrain tabel, kunci primer/kunci asing, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` dengan `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, dan kolom identitas.
- `INDEX` dengan `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, indeks parsial, dan metode akses, termasuk kelas operator `vector_l2_ops`, `vector_cosine_ops`, dan `vector_ip_ops` untuk `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (daftar kolom dan `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: string koneksi, daftar publikasi, `REFRESH`, `ENABLE`/`DISABLE`, dan opsi.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Keamanan tingkat baris: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrol dan diagnostik:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` dengan opsi `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, dan `FORMAT`, serta `DO $$ ... $$`.
- Pernyataan utilitas: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Pernyataan PostgreSQL yang tidak dimodelkan secara individual (misalnya `REINDEX`) mempertahankan kata kunci dan ruang lingkupnya sebagai `Stmt::Generic` setelah lolos validasi pencocokan kurung; pernyataan tidak valid yang diawali kata tak dikenal atau angka ditolak sebagai kesalahan.

Protokol replikasi teks walsender diparse melalui titik masuk khusus yang melewati lexer SQL, mencakup `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, dan `START_REPLICATION`.

## Antarmuka

### Titik masuk

- `parse`: Mem-parse beberapa pernyataan yang dipisahkan `;` dan mengembalikan `Parsed` (sebuah `AstArena` plus daftar `StmtId` tingkat atas).
- `parse_with`: Mem-parse beberapa pernyataan sesuai `ParseOpt`; batas kedalaman rekursi dapat diturunkan.
- `parse_expression`: Mem-parse satu ekspresi dan mengembalikan arena serta `ExprAstId`.
- `parse_expression_with`: Mem-parse satu ekspresi sesuai `ParseOpt`.
- `parse_replication_cmd`: Mem-parse perintah replikasi walsender dan mengembalikan `ReplicationCmd`.
- `Lexer`: Menerbitkan `Token` satu per satu.
- `lookup`: Menginterogasi tabel kata kunci saat kompilasi.

### Kolam simpul

- `AstArena`: Kolam simpul tunggal dan kolam tautan sub-simpul; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: Handle indeks `u32`; `Span` mencatat rentang byte.
- `NodeList`: Rentang sub-simpul yang kontigu; `list_slice` dan `list_iter` tidak memerlukan alokasi.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, dan `Generic`.

### Ekspresi

- `Expr`: Referensi kolom, literal, parameter, operasi unaria/biner, predikat keluarga `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, cast, subskrip, seleksi field, pemanggilan fungsi, `CASE`, array, konstruktor baris, subquery, `EXISTS`, `COLLATE`, `AT TIME ZONE`, dan `DEFAULT`.
- `TypeName`: Nama berkualifikasi, modifikasi tipe, dimensi array, dan `SqlType` yang terparse.

### Diagnostik

- `Error`: Kategori, pesan, baris, kolom, dan offset byte; `sqlstate` mengembalikan `42601`, `54001`, atau `22025`; `to_pg_diag` mencakup posisi online.
- Jika kedalaman bersarang melebihi `ParseOpt::max_depth` (standar 192; nilai nol memulihkan standar), `stack depth limit exceeded` dikembalikan.

## Gerbang regresi

Uji integrasi memuat semua rangkaian Tier-1 dari `tool/pg_manifest.json` dan mengurai setiap pernyataan di `pg/src/test/regress/sql` secara individual.

Hanya contoh negatif yang ditandai sebagai kesalahan di `expected`, serta fragmen fixture yang tidak pernah dikirim ke server—seperti ekspansi variabel psql (`:name`) dan perintah buffer kueri `\p`/`\r`—yang dilewati; semua pernyataan Tier-1 lainnya harus berhasil diurai tanpa satu pun kegagalan.
