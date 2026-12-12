# anydb_parser

PostgreSQL 19 SQL ön ucu: tek taramalı DFA sözcüksel ayrıştırıcı, düz `AstArena` ve indirgemeli ayrıştırıcı.

Sorgu, DML, DDL, izin, işlem, tanı deyimleri, çok kiracılı uzantılar ve mantıksal replikasyon komutlarını kapsar; `i8`..`u128` uzantı tamsayı türleri ile `$n` ve `:name` parametreleri sağlanır.

Kimlik belirteçler ve sabitler doğrudan kaynak koddan ödünç alınır, anahtar kelimeler derleme zamanı `phf` tablosu ile sınıflandırılır; deyim, ifade ve yan tümce düğümleri ardışık bir düğüm havuzunda saklanır, `StmtId`, `ExprAstId` ve `NodeList` ile adreslenir; tek bir düğüm `Box` veya iç içe `Vec` oluşturmaz.

## Kullanım

Sorguyu ayrıştırma ve CTE ile küme işlemlerini denetleme:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Yinelemeli CTE ayrıştırma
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

DML ayrıştırma ve çakışma yönetimi ile `RETURNING` denetleme:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Çok satırlı VALUES, ON CONFLICT ve RETURNING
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

Sadece ifadeler ayrıştırılırken `parse_expression` kullanılır:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Uzantı türleri ve adlandırılmış parametreler
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Deyim kapsamı

Sorgu ve veri işleme:

- `SELECT`: `WITH [RECURSIVE]`, küme işlemleri, gruplama kümeleri, pencereler, `ORDER BY`/`LIMIT`/`FETCH`, satır kilitleri, `FROM` fonksiyonları, `WITH ORDINALITY` ve `ROWS FROM`.
- Vektör operatörleri `<->`, `<=>`, `<#>`, `<+>` genel operatör önceliklerine göre ayrıştırılır; hedef sütunlarda, `WHERE` ile `ORDER BY` içinde kullanılabilir.
- `INSERT`: çok satırlı `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` sözdizimi denetimi: `RETURNING` eksikliği, arabuluculuk hedefi eksikliği veya `RETURNING WITH` takma ad çakışması durumunda ayrıştırma aşamasında `42601` döndürülür; yalnızca bir taraf yeniden yazıldığında, açık takma adın diğer tarafın varsayılan `old`/`new` adıyla çakışması da hata verir.
- `UPDATE`: `SET` atamaları, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, kaynak birleşimi, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/yol/`PROGRAM`, sorgu kaynağı ve tüm seçenek biçimleri.

DDL ve yetkiler:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT` ve `SET`/`SHOW`/`RESET` komutlarının `tenant` gibi oturum parametreleri.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Sütun kısıtlamaları, tablo kısıtlamaları, birincil ve yabancı anahtarlar, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` içindeki `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, kimlik sütunları.
- `INDEX` komutunun `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, kısmi indeksler ve erişim yöntemleri; `hnsw`/`ivfflat` için `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` operatör sınıfları.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (sütun listesi ve `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: bağlantı dizesi, yayın listesi, `REFRESH`, `ENABLE`/`DISABLE` ve seçenekler.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Satır düzeyi güvenliği: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrol ve teşhis:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` komutunun `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ve `FORMAT` seçenekleri, ayrıca `DO $$ ... $$`.
- Altyapı araç komutları: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Tek tek modellenmemiş PostgreSQL ifadeleri (örneğin `REINDEX`), parantez eşleşmesi doğrulamasını geçtikten sonra anahtar kelimeleri ve kapsamı `Stmt::Generic` olarak korur; bilinmeyen kelimelerle veya rakamlarla başlayan geçersiz ifadeler doğrudan hata verir.

walsender kopyalama metin protokolü, SQL sözcük ayrıştırıcısından geçmeden bağımsız bir giriş noktası tarafından ayrıştırılır; `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ve `START_REPLICATION` komutlarını kapsar.

## Arayüz

### Giriş noktaları

- `parse`: `;` ile ayrılmış çoklu ifadeleri ayrıştırır ve `Parsed` (`AstArena` ile üst düzey `StmtId` listesi) döndürür.
- `parse_with`: Çoklu ifadeleri `ParseOpt` uyarınca ayrıştırır; özyinelemeli derinlik üst sınırı daraltılabilir.
- `parse_expression`: Tek bir ifadeyi ayrıştırır; arena ve `ExprAstId` döndürür.
- `parse_expression_with`: Tek bir ifadeyi `ParseOpt` uyarınca ayrıştırır.
- `parse_replication_cmd`: Bir walsender kopyalama komutunu ayrıştırır ve `ReplicationCmd` döndürür.
- `Lexer`: Tek tek `Token` üretir.
- `lookup`: Derleme zamanı anahtar kelime tablosunda arama yapar.

### Düğüm havuzları

- `AstArena`: Tek düğüm havuzu ve alt düğüm bağlantı havuzu; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indeks tutamacı; `Span` bayt aralığını kaydeder.
- `NodeList`: Bitişik alt düğüm aralığı; `list_slice` ve `list_iter` bellek tahsisi gerektirmez.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ve `Generic`.

### İfadeler

- `Expr`: Sütun referansı, literal, parametre, tekli/ikili işlem, `IS` serisi yargı, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, zorla dönüştürme, alt indis, alan seçimi, fonksiyon çağrısı, `CASE`, dizi, satır oluşturma, alt sorgu, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: Nitelikli ad, tür değiştirici, dizi boyutu ve ayrıştırılmış `SqlType`.

### Tanılama

- `Error`: Kategori, mesaj, satır, sütun ve bayt ofseti; `sqlstate` `42601`, `54001` veya `22025` döndürür, `to_pg_diag` çevrimiçi konumu da ekler.
- İçe içe derinlik `ParseOpt::max_depth` (varsayılan 192, sıfır değeri varsayılanı geri yükler) değerini aşarsa `stack depth limit exceeded` döndürülür.

## Geriye dönük uyumluluk denetimi

Entegrasyon testi, `tool/pg_manifest.json` içindeki tüm Tier-1 test paketlerini okur ve `pg/src/test/regress/sql` içindeki ifadeleri tek tek ayrıştırır.

Yalnızca `expected` etiketi hata olarak belirtilen olumsuz örnekler ile psql değişken genişletmesi (`:name`), `\p`/`\r` sorgu tamponu gibi sunucuya gönderilmeyen yardımcı kod parçacıkları atlanır; geri kalan tüm Tier-1 ifadeleri sıfır ayrıştırma hatasıyla işlenir.
