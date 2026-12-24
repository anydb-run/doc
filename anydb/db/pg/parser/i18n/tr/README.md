# anydb_parser

PostgreSQL 19 SQL ön ucu: tek geçişli DFA sözcüksel ayrıştırıcı, düz `AstArena` ve özyinelemeli yukarıdan ayrıştırıcı.

Sorgular, DML, DDL, izinler, işlemler, tanısal ifadeler, çoklu organizasyon uzantıları ve mantıksal replikasyon komutlarını kapsar; `i8`'den `u128`'e kadar genişletilmiş tamsayı türleri ile `$n` / `:name` parametrelerini destekler.

Kimlik belirteçleri ve sözdeğiller doğrudan kaynak koddan ödünç alınır; anahtar kelimeler derleme zamanı `phf` tablosu aracılığıyla sınıflandırılır. İfadeler, deyimler ve yan tümce düğümleri bitişik bir düğüm havuzunda tutulur ve `StmtId`, `ExprAstId` ile `NodeList` üzerinden adreslenir; tekil düğümlere `Box` veya iç içe `Vec` atanmaz.

## Kullanım

Sorguyu ayrıştırma ve CTE ile küme işlemlerini denetleme:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Özyinelemeli bir CTE ayrıştır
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

DML'yi ayrıştırma ve çakışma yönetimi ile `RETURNING`'i denetleme:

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

Yalnızca ifade ayrıştırma için `parse_expression` kullanılır:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Genişletilmiş türler ve adlandırılmış parametreler
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Deyim Kapsamı

Sorgular ve veri işleme:

- `SELECT`: `WITH [RECURSIVE]`, küme işlemleri, gruplama kümeleri, pencereler, `ORDER BY`/`LIMIT`/`FETCH`, satır kilitleme, `FROM` fonksiyonları, `WITH ORDINALITY` ve `ROWS FROM`.
- Vektör operatörleri `<->`, `<=>`, `<#>`, `<+>` genel operatör önceliklerine göre ayrıştırılır ve hedef sütunlarda, `WHERE` ile `ORDER BY` içinde yer alabilir.
- `INSERT`: çok satırlı `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` sözdizimi geçidi: `RETURNING` eksikliği, arabuluculuk hedefi eksikliği veya `RETURNING WITH` takma ad çakışması durumlarında ayrıştırma aşamasında `42601` döndürülür; yalnızca bir taraf yeniden yazıldığında, diğer tarafın varsayılan `old`/`new` değerleriyle çakışan açık takma adlar da hata üretir.
- `UPDATE`: `SET` atama, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, birleştirme kaynağı, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/yol/`PROGRAM`, sorgu veri kaynakları ve tüm seçenek biçimleri.

DDL ve yetkiler:

- `CREATE/ALTER/DROP ORG`, `USE ORG` ile `SET`/`SHOW`/`RESET` aracılığıyla ayarlanan oturum parametreleri (örneğin `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Sütun kısıtlamaları, tablo kısıtlamaları, birincil/ikincil anahtarlar, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` içeren `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT` ve kimlik sütunları.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` içeren `INDEX`, kısmi indeksler ve erişim yöntemleri (`hnsw`/`ivfflat` için `vector_l2_ops`, `vector_cosine_ops` ve `vector_ip_ops` operatör sınıfları dahil).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (sütun listesi ve `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: bağlantı dizesi, yayın listesi, `REFRESH`, `ENABLE`/`DISABLE` ve seçenekler.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Satır düzeyinde güvenlik: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrol ve teşhis:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ve `FORMAT` seçenekleriyle `EXPLAIN` ile `DO $$ ... $$`.
- Yardımcı ifadeler: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Ayrı olarak modellenmemiş PostgreSQL ifadeleri (örneğin `REINDEX`), parantez eşleştirme denetiminden geçtikten sonra anahtar kelimeleri ve kapsamı korunarak `Stmt::Generic` olarak tutulur; bilinmeyen bir kelime veya rakamla başlayan geçersiz ifadeler hata olarak reddedilir.

walsender metin replikasyon protokolü, SQL sözcüksel ayrıştırıcısını atlayan özel bir giriş noktası aracılığıyla ayrıştırılır; bu giriş noktası `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ve `START_REPLICATION` komutlarını kapsar.

## Arayüzler

### Giriş noktaları

- `parse`: `;` ile ayrılmış birden çok ifadeyi ayrıştırır ve bir `AstArena` ile üst düzey `StmtId` listesi içeren bir `Parsed` döndürür.
- `parse_with`: `ParseOpt` uyarınca birden çok ifadeyi ayrıştırır; özyineleme derinliği sınırını düşürebilir.
- `parse_expression`: tek bir ifadeyi ayrıştırır ve bir arena ile bir `ExprAstId` döndürür.
- `parse_expression_with`: `ParseOpt` uyarınca tek bir ifadeyi ayrıştırır.
- `parse_replication_cmd`: walsender replikasyon komutlarını ayrıştırır ve bir `ReplicationCmd` döndürür.
- `Lexer`: `Token`'ları tek tek üretir.
- `lookup`: Derleme zamanı anahtar kelime tablosunu sorgular.

### Düğüm havuzları

- `AstArena`: tek bir düğüm havuzu ve alt düğüm bağlantı havuzu; `push`, `push_expr`, `push_stmt`, `push_list` yöntemlerini sağlar.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indeksli tutamaklar; `Span` bayt aralığını kaydeder.
- `NodeList`: bitişik alt düğüm aralığı; `list_slice` ve `list_iter` bellek tahsisi gerektirmez.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ve `Generic`.

### İfadeler

- `Expr`: sütun referansı, literal, parametre, tekli/ikili işlem, `IS` ailesi yüklemi, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tür dönüşümü, alt indeks, alan seçimi, fonksiyon çağrısı, `CASE`, dizi, satır oluşturucu, alt sorgu, `EXISTS`, `COLLATE`, `AT TIME ZONE` ve `DEFAULT`.
- `TypeName`: nitelikli ad, tür değiştiricisi, dizi boyutu ve ayrıştırılmış `SqlType`.

### Tanı

- `Error`: kategori, mesaj, satır numarası, sütun numarası ve bayt ofseti; `sqlstate` `42601`, `54001` veya `22025` döndürür; `to_pg_diag` konum bilgisini içerir.
- İç içe geçme derinliği `ParseOpt::max_depth` değerini aşarsa (varsayılan değer 192; sıfır değeri varsayılanı geri yükler), `stack depth limit exceeded` döndürülür.

## Regresyon Kapısı

Entegrasyon testleri, tüm birinci katman test paketlerini `tool/pg_manifest.json` dosyasından yükler ve `pg/src/test/regress/sql` içindeki her ifadeyi tek tek ayrıştırır.

Yalnızca `expected` içinde hata olarak işaretlenmiş olumsuz örnekler ile sunucuya asla gönderilmeyen fixture parçaları (psql değişken açılımı (`:name`) ve `\p`/`\r` sorgu tamponu komutları gibi) atlanır; geri kalan tüm birinci katman ifadeleri sıfır hatayla ayrıştırılmalıdır.
