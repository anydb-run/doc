# anydb_parser

PostgreSQL 19 SQL ön cəbhəsi: tək keçidli DFA leksi analizçisi, düz `AstArena` və rekursiv enmə sintaksis analizçisi.

Sorğuları, DML, DDL, icra hüquqlarını, tranzaksionları, diaqnostik sözləmələri, çoxtəşkilatlı genişləmələri və loqik replikasiya əmrlərini əhatə edir; `i8`..`u128` genişləndirilmiş tam ədəd tipləri və `$n` / `:name` parametrləri daxildir.

Identifierlər və literalbaş mənbədən birbaşa ödənir; açar sözlər tərtibat vaxtında `phf` cədvəli vasitəsilə təsnif edilir. Sözləmə, ifadə və maddə düyünləri ardıcıl düyün havuzunda yerləşir və `StmtId`, `ExprAstId` və `NodeList` üzürlə ünvanlanır; heç bir fərdi düyün `Box` və ya qövs `Vec` ayrımır.

## İstifadə

Sorğunu analiz edin və CTE-ləri və çoxlu əməliyyatlarını yoxlayın:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Rekursiv CTE-yi analiz edin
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

DML-i analiz edin və ziddiyyət idarəetməsini və `RETURNING`-i yoxlayın:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Çoxsətli VALUES, ON CONFLICT və RETURNING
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

Yalnız ifadələri analiz edərkən `parse_expression` istifadə edin:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Genişləndirilmiş tiplər və adlı parametrlər
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Sözləmə örtüyü

Sorğular və məlumat idarəetməsi:

- `SELECT`: `WITH [RECURSIVE]`, çoxluq əməliyyatları, qruplaşdırma çoxluqları, pəncərələr, `ORDER BY`/`LIMIT`/`FETCH`, sətir qıfıllaması, `FROM` funksiyaları, `WITH ORDINALITY` və `ROWS FROM`.
- Vektor operatorları `<->`, `<=>`, `<#>`, `<+>` ümumi operator öncəlliyi ilə təhlil olunur və məqsəd sütunlarında, `WHERE` və `ORDER BY`-da görünə bilər.
- `INSERT`: çoxsətirli `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` sintaksis tənzimləmə qaydaları: `RETURNING`-in olmaması, ziddiyyət həlli obyektinin olmaması, və ya `RETURNING WITH` alias ziddiyyəti hamısı parse zamanı `42601` qaytarır; yalnız bir tərəf yenidən yazıldıqda, digər tərəfdəki standart `old`/`new`-lə toqquşan açıq alias da xəta törədir.
- `UPDATE`: `SET` təyinatı, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, birləşmə mənbəyi, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/yol/`PROGRAM`, sorğalı mənbə, və bütün seçim formaları.

DDL və icazələr:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, və `SET`/`SHOW`/`RESET` vasitəsilə `org` kimi sessiya parametrləri.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Sütun məhdudiyyətləri, cədvəl məhdudiyyətləri, əsas/xarici açarlar, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` ilə `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, və kimlik sütunları.
- `INDEX` `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, qismən indekslər, və giriş metodları ilə, o cümlədən `hnsw`/`ivfflat` üçün `vector_l2_ops`, `vector_cosine_ops`, və `vector_ip_ops` operator sinifləri.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (sütun siyahısı və `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: bağlantı zənciri, publikasiya siyahısı, `REFRESH`, `ENABLE`/`DISABLE`, və seçkilər.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Sətir səviyyəsində təhlükəsizlik: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

İdarəetmə və diaqnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, və `FORMAT` seçkiləri ilə, eləcə də `DO $$ ... $$`.
- Əməliyyat sözləri: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Ərazi modelləşdirilməyibsə (məsələn, `REINDEX`) PostgreSQL əmrləri mötərizə uyğunluq yoxlamasından keçdikdə sözlərini və əhatəsini `Stmt::Generic` kimi qoruyurlar; naməlum söz və ya rəqəmlə başlayan qeyri-düzgün əmrlər xəta kimi rədd edilir.

walsender mətn təkrarlama protokolu SQL leksiyonlaşdırıcısını atlayaraq ixtisaslaşdırılmış giriş nöqtəsi vasitəsilə ayrışdırılır; bu `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` və `START_REPLICATION` əmrlərini əhatə edir.

## İnterfeyslər

### Giriş nöqtələri

- `parse`: `;` ilə ayrılmış bir neçə əmri ayrışdırır və `Parsed` qaytarır (`AstArena` və üst səviyyəli `StmtId` siyahısı).
- `parse_with`: `ParseOpt` əsasən çoxsaylı əmrləri ayrışdırır; rekursiya dərinlik limitini aşağı salmaq olar.
- `parse_expression`: Tək bir ifadəni ayrışdırır və arenanı və `ExprAstId`-ni qaytarır.
- `parse_expression_with`: `ParseOpt` əsasən tək bir ifadəni ayrışdırır.
- `parse_replication_cmd`: walsender təkrarlama əmrini ayrışdırır və `ReplicationCmd` qaytarır.
- `Lexer`: `Token`-ları bə-birə verir.
- `lookup`: Tələmə zamanı sözlər cədvəlindən sorğu aparır.

### Düyün topluları

- `AstArena`: Yeganə düyün toplusu və alt-düyün əlaqə toplusu; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indeks idarəetmələri; `Span` bayt aralığını qeydə alır.
- `NodeList`: Dəvamli alt-düyün aralığı; `list_slice` və `list_iter` heç bir xatırlama tələb etmir.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` və `Generic`.

### İfadələr

- `Expr`: Sütun istinadları, literal dəyərlər, parametrlər, unary/binary əməliyyatlar, `IS` ailəsi predikatları, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tip çevirmələri, alt-indekslər, sahə seçimi, funksiya çağırışları, `CASE`, massivlər, sətir konstriktoreləri, alt-sorğular, `EXISTS`, `COLLATE`, `AT TIME ZONE` və `DEFAULT`.
- `TypeName`: Təkmil adlar, tip modifikatorları, massiv ölçüləri və ayrışdırılmış `SqlType`.

### Diaqnostika

- `Error`: Kateqoriya, mesaj, sətir, sütun və bayt ofseti; `sqlstate` `42601`, `54001` və ya `22025` qaytarır; `to_pg_diag` onlayn mövqeni daxildir.
- Yığılma dərinliyi `ParseOpt::max_depth` (default 192; sıfır dəyəri defaultu bərpa edir) limitindən çoxdursa, `stack depth limit exceeded` xətası qaytarılır.

## Regressiya baryeri

İnteqrasiya testləri `tool/pg_manifest.json` faylindən bütün Tier-1 suitalarını yükləyir və `pg/src/test/regress/sql` qovuzundakı hər bir ifadəni ayrıca pars edir.

Yalnız `expected` faylında xəta kimi işarələnmiş mənfi nümunələr və heç vaxt serverə göndərilməyən fixtur fraqmentləri—məsələn, psql dəyişən genişləndirmələri (`:name`) və `\p`/`\r` sorğu buferi əmrləri—atlanır; qalan bütün Tier-1 ifadələri heç bir uğursuzluq olmadan pars edilməlidir.
