# anydb_parser

Antarmuka SQL PostgreSQL 19: leksikon DFA satu-laluan, `AstArena` yang diratakan, serta parser penurunan rekursif.

Mencakup kueri, DML, DDL, izin, transaksi, pernyataan diagnostik, ekstensi multi-organisasi, serta perintah replikasi logis; mendukung tipe integer yang diperluas dari `i8` hingga `u128` serta parameter `$n` / `:name`.

Identifikator dan literal dipinjam langsung dari kode sumber; kata kunci diklasifikasikan melalui tabel `phf` saat kompilasi. Node pernyataan, ekspresi, dan klausa ditempatkan dalam satu pool node berkesinambungan, dialamatkan melalui `StmtId`, `ExprAstId`, dan `NodeList`; tidak ada node tunggal yang mengalokasikan `Box` atau `Vec` bersarang.

## Penggunaan

Parse kueri dan periksa CTE serta operasi himpunan:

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

Parse DML dan periksa penanganan konflik serta `RETURNING`:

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

Gunakan `parse_expression` hanya saat mem-parse ekspresi:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Tipe yang diperluas dan parameter bernama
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

- `SELECT`: `WITH [RECURSIVE]`, operasi himpunan, grouping sets, jendela, `ORDER BY`/`LIMIT`/`FETCH`, penguncian baris, fungsi `FROM`, `WITH ORDINALITY`, serta `ROWS FROM`.
- Operator vektor `<->`, `<=>`, `<#>`, dan `<+>` di-parse sesuai prioritas operator umum, dan dapat muncul di kolom target, `WHERE`, serta `ORDER BY`.
- `INSERT`: multi-baris `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Gerbang sintaksis `DO SELECT` PG 19: ketiadaan `RETURNING`, ketiadaan target arbitrase, atau konflik alias `RETURNING WITH` akan mengembalikan `42601` pada tahap parsing; ketika hanya satu sisi yang ditulis ulang, alias eksplisit yang bertentangan dengan `old`/`new` bawaan di sisi lain juga akan memicu kesalahan.
- `UPDATE`: penugasan `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, sumber join, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/jalur/`PROGRAM`, sumber data kueri, serta semua bentuk opsi.

DDL dan hak akses:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, serta parameter sesi yang diatur melalui `SET`/`SHOW`/`RESET` (misalnya `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Batasan kolom, batasan tabel, kunci primer/kunci asing, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` dengan `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, serta kolom identitas.
- `INDEX` dengan `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, indeks parsial, serta metode akses (termasuk kelas operator `vector_l2_ops`, `vector_cosine_ops`, dan `vector_ip_ops` untuk `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (daftar kolom dan `WHERE`), serta `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: string koneksi, daftar publikasi, `REFRESH`, `ENABLE`/`DISABLE`, serta opsi.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Keamanan tingkat baris: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrol dan diagnostik:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` dengan opsi `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, dan `FORMAT`, serta `DO $$ ... $$`.
- Pernyataan utilitas: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Pernyataan PostgreSQL yang tidak dimodelkan secara terpisah (misalnya `REINDEX`) akan dipertahankan sebagai `Stmt::Generic` setelah diverifikasi melalui pencocokan tanda kurung, menggunakan kata kunci dan ruang lingkupnya; pernyataan tidak valid yang dimulai dengan kata atau angka yang tidak dikenal akan ditolak sebagai kesalahan.

Protokol replikasi teks walsender di-parse melalui titik masuk khusus yang melewati leksikon SQL, mencakup `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, dan `START_REPLICATION`.

## Antarmuka

### Titik Masuk

- `parse`: mengurai beberapa pernyataan yang dipisahkan oleh `;`, lalu mengembalikan `Parsed` (yang berisi satu `AstArena` dan daftar `StmtId` tingkat atas).
- `parse_with`: mengurai beberapa pernyataan berdasarkan `ParseOpt`; dapat mengurangi batas kedalaman rekursi.
- `parse_expression`: mengurai satu ekspresi, lalu mengembalikan arena dan `ExprAstId`.
- `parse_expression_with`: mengurai satu ekspresi berdasarkan `ParseOpt`.
- `parse_replication_cmd`: mengurai perintah replikasi walsender, lalu mengembalikan `ReplicationCmd`.
- `Lexer`: mengeluarkan `Token` satu per satu.
- `lookup`: Menginterogasi tabel kata kunci saat kompilasi.

### Kolam simpul

- `AstArena`: satu pool node tunggal dan pool tautan node anak; menyediakan metode `push`, `push_expr`, `push_stmt`, dan `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: handle indeks `u32`; `Span` mencatat rentang byte.
- `NodeList`: rentang node anak berkesinambungan; `list_slice` dan `list_iter` tidak memerlukan alokasi memori.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, dan `Generic`.

### Ekspresi

- `Expr`: referensi kolom, literal, parameter, operasi uneri/biner, predikat keluarga `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, konversi tipe, indeks, pemilihan field, pemanggilan fungsi, `CASE`, array, konstruktor baris, subquery, `EXISTS`, `COLLATE`, `AT TIME ZONE`, dan `DEFAULT`.
- `TypeName`: nama terkualifikasi, modifikator tipe, dimensi array, dan `SqlType` yang telah di-parsing.

### Diagnostik

- `Error`: kategori, pesan, nomor baris, nomor kolom, dan offset byte; `sqlstate` mengembalikan `42601`, `54001`, atau `22025`; `to_pg_diag` berisi informasi posisi.
- Jika kedalaman nested melebihi `ParseOpt::max_depth` (nilai bawaan 192; nilai nol memulihkan nilai bawaan), maka `stack depth limit exceeded` dikembalikan.

## Gerbang Regresi

Uji integrasi memuat semua suite uji lapis pertama dari `tool/pg_manifest.json` dan mengurai setiap pernyataan di `pg/src/test/regress/sql` satu per satu.

Hanya lewati contoh negatif yang ditandai sebagai kesalahan di `expected` serta fragmen fixture yang tidak pernah dikirim ke server (seperti ekspansi variabel psql (`:name`) dan perintah buffer query `\p`/`\r`); semua pernyataan lapis pertama lainnya harus berhasil di-parsing, tanpa kegagalan.
