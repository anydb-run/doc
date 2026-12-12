# anydb_parser

Antarmuka SQL PostgreSQL 19: leksikon DFA pemindaian tunggal, `AstArena` datar, dan parser rekursif-descent.

Mencakup kueri, DML, DDL, izin, transaksi, pernyataan diagnostik, ekstensi multitenan, dan perintah replikasi logis, serta menyediakan tipe integer ekstensi `i8`..`u128` dan parameter `$n` serta `:name`.

Identifikator dan literal langsung meminjam dari kode sumber, sedangkan kata kunci diklasifikasikan melalui tabel `phf` pada saat kompilasi; node pernyataan, ekspresi, dan klausa disimpan dalam pool node berurutan dan dialamatkan menggunakan `StmtId`, `ExprAstId`, serta `NodeList`, tanpa `Box` atau `Vec` bersarang dihasilkan per node.

## Penggunaan

Menganalisis kueri dan memeriksa CTE serta operasi himpunan:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Menganalisis CTE rekursif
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

Menganalisis DML dan memeriksa penanganan konflik serta `RETURNING`:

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

Gunakan `parse_expression` saat hanya menganalisis ekspresi:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Tipe ekstensi dan parameter bernama
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Cakupan pernyataan

Kueri dan manipulasi data:

- `SELECT`: `WITH [RECURSIVE]`, operasi himpunan, grup set, jendela, `ORDER BY`/`LIMIT`/`FETCH`, penguncian baris, fungsi `FROM`, `WITH ORDINALITY`, dan `ROWS FROM`.
- Operator vektor `<->`, `<=>`, `<#>`, dan `<+>` dianalisis sesuai prioritas operator umum serta dapat digunakan pada kolom target, `WHERE`, dan `ORDER BY`.
- `INSERT`: `VALUES` multi-baris, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Pengecekan sintaks `DO SELECT` PG 19: ketiadaan `RETURNING`, ketiadaan target arbitrase, atau bentrokan alias `RETURNING WITH` semuanya mengembalikan `42601` pada tahap analisis; saat hanya satu sisi yang ditulis ulang, bentrokan nama alias eksplisit dengan `old`/`new` default di sisi lain juga menghasilkan galat.
- `UPDATE`: penetapan `SET`, `FROM`, `WHERE CURRENT OF`, dan `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, dan `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, sumber penghubung, dan `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/path/`PROGRAM`, sumber kueri, serta semua bentuk opsi.

DDL dan izin:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, serta parameter sesi seperti `tenant` pada `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Batasan kolom, batasan tabel, kunci primer dan asing, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` pada `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, serta kolom identitas.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, indeks parsial, dan metode akses pada `INDEX`, termasuk kelas operator `vector_l2_ops`, `vector_cosine_ops`, dan `vector_ip_ops` untuk `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (daftar kolom dan `WHERE`), serta `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: string koneksi, daftar publikasi, `REFRESH`, `ENABLE`/`DISABLE`, dan opsi.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Keamanan tingkat baris: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrol dan diagnostik:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Opsi `EXPLAIN` meliputi `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, dan `FORMAT`, serta `DO $$ ... $$`.
- Pernyataan utilitas terstruktur: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, dan `DISCARD`.

Pernyataan PostgreSQL yang tidak dimodelkan satu per satu (seperti `REINDEX`) dipertahankan sebagai `Stmt::Generic` beserta kata kunci dan rentangnya setelah lolos pemeriksaan pasangan tanda kurung; pernyataan ilegal yang diawali kata tidak dikenal atau angka langsung menghasilkan galat.

Protokol replikasi teks walsender dianalisis oleh entri terpisah tanpa melalui leksikator SQL, mencakup `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, dan `START_REPLICATION`.

## Antarmuka

### Entri

- `parse`: menganalisis beberapa pernyataan yang dipisahkan `;`, lalu mengembalikan `Parsed` (`AstArena` dan daftar `StmtId` tingkat atas).
- `parse_with`: menganalisis beberapa pernyataan sesuai `ParseOpt`, dengan batas kedalaman rekursi yang dapat diperkecil.
- `parse_expression`: menganalisis satu ekspresi, lalu mengembalikan arena dan `ExprAstId`.
- `parse_expression_with`: menganalisis satu ekspresi sesuai `ParseOpt`.
- `parse_replication_cmd`: menganalisis satu perintah replikasi walsender, lalu mengembalikan `ReplicationCmd`.
- `Lexer`: menghasilkan `Token` satu per satu.
- `lookup`: mencari tabel kata kunci saat kompilasi.

### Kumpulan node

- `AstArena`: satu kumpulan node tunggal beserta kumpulan tautan node anak; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: penangan indeks `u32`; `Span` mencatat rentang byte.
- `NodeList`: rentang node anak yang berurutan; `list_slice` dan `list_iter` tidak memerlukan alokasi.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, dan `Generic`.

### Ekspresi

- `Expr`: referensi kolom, literal, parameter, operasi unary/biner, predikat rangkaian `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, konversi paksa, indeks, pemilihan bidang, pemanggilan fungsi, `CASE`, array, konstruktor baris, subkueri, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: nama berkualifikasi, modifikator tipe, dimensi array, serta `SqlType` hasil analisis.

### Diagnosis

- `Error`: kategori, pesan, baris, kolom, dan offset byte; `sqlstate` mengembalikan `42601`, `54001`, atau `22025`, sedangkan `to_pg_diag` menyertakan lokasi daring.
- Jika kedalaman bersarang melebihi `ParseOpt::max_depth` (default 192; nilai nol mengembalikan default), akan dikembalikan `stack depth limit exceeded`.

## Gerbang regresi

Uji integrasi membaca semua paket Tier-1 dari `tool/pg_manifest.json`, lalu menganalisis pernyataan di `pg/src/test/regress/sql` satu per satu.

Hanya kasus negatif yang ditandai `expected` sebagai galat serta fragmen fixture yang tidak dikirim ke sisi server—seperti ekspansi variabel psql (`:name`) dan buffer kueri `\p`/`\r`—yang dilewati; semua pernyataan Tier-1 lainnya tidak boleh gagal dianalisis.
