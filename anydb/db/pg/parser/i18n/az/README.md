# anydb_parser

PostgreSQL 19 SQL frontend: birkeçidli DFA leksik analizatoru, yastı `AstArena` və rekursiv eniş parserı.

Sorğuları, DML, DDL, icazələri, əməliyyatları, diaqnostika ifadələrini, çoxtəşkilatlı genişləndirmələri və məntiqi replikasiya əmrlərini əhatə edir; `i8`-dən `u128`-dək genişləndirilmiş tam ədəd növlərini və `$n` / `:name` parametrlərini dəstəkləyir.

İdentifikatorlar və literallar birbaşa mənbə kodundan götürülür; açar sözlər kompilyasiya zamanı `phf` cədvəli vasitəsilə təsnif edilir. İfadələr, ekspressiyalar və bəndlərin düyünləri fasiləsiz düyün ehtiyatında yerləşir və `StmtId`, `ExprAstId` və `NodeList` vasitəsilə ünvanlanır; tək düyün üçün `Box` və ya iç-içə `Vec` ayrılmır.

## İstifadə

Sorğunu parçalayın və CTE-ləri, eləcə də çoxluq əməliyyatlarını yoxlayın:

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

DML-i parçalayın və ziddiyyətlərin həllini, həmçinin `RETURNING`-i yoxlayın:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Çoxsətirli VALUES, ON CONFLICT və RETURNING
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

Yalnız ekspressiyanı parçalayarkən `parse_expression` istifadə edin:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Genişləndirilmiş növlər və adlandırılmış parametrlər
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

- `SELECT`: `WITH [RECURSIVE]`, çoxluq əməliyyatları, qruplaşdırma çoxluqları, pəncərələr, `ORDER BY`/`LIMIT`/`FETCH`, sətir kilidlənməsi, `FROM` funksiyaları, `WITH ORDINALITY` və `ROWS FROM`.
- Vektor operatorları `<->`, `<=>`, `<#>`, `<+>` ümumi operator prioritetinə uyğun parçalanır və nəticə sütunlarında, `WHERE` və `ORDER BY` hissələrində istifadə oluna bilər.
- `INSERT`: çoxsətirli `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` sintaksisinin keçid qaydaları: `RETURNING`-in olmaması, arbitraj hədəfinin olmaması və ya `RETURNING WITH` təxəllüsünün ziddiyyəti hallarında parçalama mərhələsində `42601` qaytarılır; yalnız bir tərəf yenidən yazıldıqda, digər tərəfin standart `old`/`new` ilə ziddiyyətə gələn aşkar təxəllüsü də xəta yaradır.
- `UPDATE`: `SET` təyinatı, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, birləşmə mənbəyi, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/yol/`PROGRAM`, sorğu məlumat mənbəyi və bütün seçim formaları.

DDL və icazələr:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, eləcə də `SET`/`SHOW`/`RESET` vasitəsilə təyin olunan sessiya parametrləri (məsələn, `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Sütun məhdudiyyətləri, cədvəl məhdudiyyətləri, əsas və xarici açarlar, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` ilə `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT` və identifikasiya sütunları.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` ilə `INDEX`, qismən indekslər və giriş üsulları (o cümlədən `hnsw`/`ivfflat` üçün `vector_l2_ops`, `vector_cosine_ops` və `vector_ip_ops` operator sinifləri).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (sütun siyahısı və `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: əlaqə sətri, nəşr siyahısı, `REFRESH`, `ENABLE`/`DISABLE` və seçimlər.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Sətir səviyyəsində təhlükəsizlik: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

İdarəetmə və diaqnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` və `FORMAT` seçimləri ilə `EXPLAIN`, eləcə də `DO $$ ... $$`.
- Köməkçi ifadələr: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Ayrı modelləşdirilməmiş PostgreSQL ifadələri (məsələn, `REINDEX`) mötərizələrin uyğunluğu yoxlandıqdan sonra açar sözləri və əhatə dairəsi qorunaraq `Stmt::Generic` kimi saxlanılır; naməlum söz və ya rəqəmlə başlayan etibarsız ifadələr xəta kimi rədd edilir.

walsender mətn replikasiya protokolu SQL leksik analizatorunu keçməyən xüsusi giriş nöqtəsi vasitəsilə parçalanır; bu, `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` və `START_REPLICATION` əmrlərini əhatə edir.

## İnterfeyslər

### Giriş nöqtələri

- `parse`: `;` ilə ayrılmış bir neçə ifadəni parçalayır və `AstArena` ilə birlikdə yuxarı səviyyəli `StmtId` siyahısını ehtiva edən `Parsed` qaytarır.
- `parse_with`: `ParseOpt` əsasında bir neçə ifadəni parçalayır; rekursiya dərinliyi limitini azalda bilər.
- `parse_expression`: tək bir ekspressiyanı parçalayır və arena ilə birlikdə `ExprAstId` qaytarır.
- `parse_expression_with`: `ParseOpt` əsasında tək bir ekspressiyanı parçalayır.
- `parse_replication_cmd`: walsender replikasiya əmrini parçalayır və `ReplicationCmd` qaytarır.
- `Lexer`: `Token`-ları bir-bir çıxarır.
- `lookup`: Tələmə zamanı sözlər cədvəlindən sorğu aparır.

### Düyün topluları

- `AstArena`: vahid düyün ehtiyatı və alt düyün keçid ehtiyatı; `push`, `push_expr`, `push_stmt`, `push_list` metodlarını təmin edir.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indeksli tutacaqlar; `Span` bayt diapazonunu qeyd edir.
- `NodeList`: fasiləsiz alt düyün diapazonu; `list_slice` və `list_iter` yaddaş ayırmır.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` və `Generic`.

### İfadələr

- `Expr`: sütun istinadları, literallar, parametrlər, unar/binar əməliyyatlar, `IS` qrupu predikatları, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tip çevirmələri, indekslər, sahə seçimi, funksiya çağırışları, `CASE`, massivlər, sətir konstruktoru, alt sorğular, `EXISTS`, `COLLATE`, `AT TIME ZONE` və `DEFAULT`.
- `TypeName`: kvalifikasiya olunmuş adlar, tip modifikatorları, massiv ölçüləri və emal edilmiş `SqlType`.

### Diaqnostika

- `Error`: kateqoriya, mesaj, sətir nömrəsi, sütun nömrəsi və bayt ofseti; `sqlstate` `42601`, `54001` və ya `22025` qaytarır; `to_pg_diag` mövqe məlumatlarını ehtiva edir.
- Nestlənmə dərinliyi `ParseOpt::max_depth` (varsayılan dəyər 192; sıfır dəyər varsayılanı bərpa edir) həddini aşdıqda, `stack depth limit exceeded` qaytarılır.

## Regressiya qapısı

Inteqrasiya testləri bütün birinci səviyyə test dəstlərini `tool/pg_manifest.json` faylıdan yükləyir və `pg/src/test/regress/sql` daxilindəki hər bir ifadəni ayrı-ayrılıqda emal edir.

Yalnız `expected` faylında xəta kimi işarələnmiş mənfi nümunələr, eləcə də heç vaxt serverə göndərilməyən fixture hissələri (məsələn, psql dəyişənlərinin genişləndirilməsi (`:name`) və `\p`/`\r` sorğu buferi əmrləri) keçirilir; qalan bütün birinci səviyyə ifadələr mütləq uğurla emal edilməlidir, sıfır uğursuzluq.
