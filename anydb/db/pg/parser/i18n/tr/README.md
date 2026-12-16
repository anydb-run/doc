# anydb_parser

PostgreSQL 19 SQL ön yüzü: tek geçişli DFA tarayıcı, düz `AstArena` ve yinelerek inen ayrıştırıcı.

Sorguları, DML, DDL, yetkileri, işlemleri, tanılama önermelerini, çoklu örgüt eklentilerini ve mantıksal yinelenme komutlarını kapsar; `i8`..`u128` aralığında genişletilmiş tamsayı türleri ile `$n` / `:name` parametrelerini içerir.

Tanımlayıcılar ve sabitler doğrudan kaynaktan ödünç alınır; anahtar sözcükler derleme zamanı `phf` tablosu ile sınıflandırılır. Önerme, ifade ve madde düğümleri, `StmtId`, `ExprAstId` ve `NodeList` ile adrestelenen kesintisiz bir düğüm havuzunda konaklar; hiçbir tekil düğüm `Box` veya iç içe `Vec` ayırmaz.

## Kullanım

Bir sorgu ayrıştırın ve CTE'leri ile küme işlemlerini inceleyin:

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

DML'i ayrıştırın; çakışma işlemesini ve `RETURNING` kullanımını inceleyin:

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

Yalnızca ifadeleri ayrıştırırken `parse_expression` kullanın:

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

- `SELECT`: `WITH [RECURSIVE]`, küme işlemleri, gruplama kümeleri, pencere işlevleri, `ORDER BY`/`LIMIT`/`FETCH`, satır kilitleme, `FROM` işlevleri, `WITH ORDINALITY` ve `ROWS FROM`.
- Vektör operatörleri `<->`, `<=>`, `<#>`, `<+>` genel operatör önceliğiyle ayrıştırılır ve hedef sütunlarda, `WHERE` ve `ORDER BY` içinde yer alabilir.
- `INSERT`: çok satırlı `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` sözdizimi denetimi: eksik `RETURNING`, eksik hakem hedefi veya `RETURNING WITH` takma ad çakışması, ayrıştırma zamanında `42601` hatası döndürür; yalnızca bir taraf yeniden yazıldığında, diğer taraftaki varsayılan `old`/`new` ile çakışan açık bir takma ad da hata oluşturur.
- `UPDATE`: `SET` atama, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, birleştirme kaynağı, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/yol/`PROGRAM`, sorgu kaynağı ve tüm seçenek biçimleri.

DDL ve yetkiler:

- `CREATE/ALTER/DROP ORG`, `USE ORG` ve `SET`/`SHOW`/`RESET` yoluyla `org` gibi oturum parametreleri.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Sütun kısıtları, tablo kısıtları, birincil/yabancı anahtarlar, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` içeren `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT` ve kimlik sütunları.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` ile `INDEX`, kısmi indeksler ve erişim yöntemleri; `hnsw`/`ivfflat` için `vector_l2_ops`, `vector_cosine_ops` ve `vector_ip_ops` operatör sınıfları dahil.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (sütun listesi ve `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: bağlantı dizesi, yayımlar listesi, `REFRESH`, `ENABLE`/`DISABLE` ve seçenekler.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Satır düzeyinde güvenlik: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrol ve teşhis:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ve `FORMAT` seçenekleriyle `EXPLAIN`, ayrıca `DO $$ ... $$`.
- Yardımcı deyimler: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL ifadelerinden birebir modellenmemiş olanlar (ör. `REINDEX`), köşeli parantez eşleştirme doğrulamasından geçtikten sonra anahtar kelimelerini ve kapsamlarını `Stmt::Generic` olarak korur; bilinmeyen bir kelime veya sayıyla başlayan geçersiz ifadeler hatalar olarak reddedilir.

walsender metin replikasyon protokolü, SQL sözdizim çözümleyicisini atlayan bir özel giriş noktası aracılığıyla ayrıştırılır; `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ve `START_REPLICATION`'i kapsar.

## Arayüzler

### Giriş noktaları

- `parse`: Birden çok `;` ile ayrılmış ifadeyi ayrıştırır ve bir `Parsed` (bir `AstArena` ile üst düzey `StmtId` listesi) döndürür.
- `parse_with`: Birden çok ifadeyi `ParseOpt`'a göre ayrıştırır; özyineleme derinlik sınırı düşürülebilir.
- `parse_expression`: Tek bir ifadeyi ayrıştırır ve arena'yı ile bir `ExprAstId` döndürür.
- `parse_expression_with`: Tek bir ifadeyi `ParseOpt`'a göre ayrıştırır.
- `parse_replication_cmd`: Bir walsender replikasyon komutunu ayrıştırır ve bir `ReplicationCmd` döndürür.
- `Lexer`: `Token`leri tek tek üretir.
- `lookup`: Derleme zamanı anahtar kelime tablosunu sorgular.

### Düğüm havuzları

- `AstArena`: Tek bir düğüm havuzu ve alt-düğüm bağlantı havuzu; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` dizin tutamaçları; `Span` bir bayt aralığı kaydeder.
- `NodeList`: Sürekli bir alt-düğüm aralığı; `list_slice` ve `list_iter` için ayrıma (allocation) gerek yoktur.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ve `Generic`.

### İfadeler

- `Expr`: Sütun referansları, sabitler, parametreler, tek/çift işlemli operasyonlar, `IS` ailesi yargılayıcıları, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tür dökümleri, alt indisler, alan seçimi, fonksiyon çağrıları, `CASE`, diziler, satır yapılandırıcıları, alt sorgular, `EXISTS`, `COLLATE`, `AT TIME ZONE` ve `DEFAULT`.
- `TypeName`: Nitelendirilmiş adlar, tür değiştiricileri, dizi boyutları ve ayrıştırılan `SqlType`.

### Tanı

- `Error`: Kategori, mesaj, satır, sütun ve bayt ofseti; `sqlstate` `42601`, `54001` veya `22025` döndürür; `to_pg_diag` satır içi konumu içerir.
- İç içe geçme derinliği `ParseOpt::max_depth`'ü aşarsa (varsayılan 192; sıfır değeri varsaylanı geri yükler), `stack depth limit exceeded` döndürülür.

## Geriye dönüşleme sınırı

Entegrasyon testleri, `tool/pg_manifest.json` dosyasından tüm Tier-1 test setlerini yükler ve `pg/src/test/regress/sql` içindeki her ifadeyi tek tek ayrıştırır.

Sadece `expected` içinde hata olarak işaretlenmiş negatif örnekler ile sunucuya asla gönderilmeyen fixture parçaları—örneğin psql değişken genişletmeleri (`:name`) ve `\p`/`\r` sorgu-önbellek komutları—atlanır; kalan tüm Tier-1 ifadeler sıfır hata ile ayrıştırılmalıdır.
