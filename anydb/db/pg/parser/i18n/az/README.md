# anydb_parser

PostgreSQL 19 SQL frontendi: tək keçidlə DFA leksik analizatoru, yastı `AstArena` və rekursiv enişli parser.

Sorğuları, DML, DDL, icazələri, əməliyyatları, diaqnostika ifadələrini, çoxtenant genişləndirmələrini və məntiqi replikasiya əmrlərini əhatə edir; həmçinin `i8`..`u128` genişləndirilmiş tam ədəd tiplərini, `$n` və `:name` parametrlərini təqdim edir.

İdentifikatorlar və literallar birbaşa mənbə kodundan ödünç götürülür, açar sözlər isə kompilyasiya zamanı `phf` cədvəli vasitəsilə təsnif edilir; ifadə, ekspressiya və bənd düyünləri ardıcıl düyün havuzunda saxlanılır və `StmtId`, `ExprAstId` və `NodeList` vasitəsilə ünvanlanır; ayrıca düyün `Box` və ya iç-içə `Vec` yaratmır.

## İstifadə

Sorğunu parçalamaq və CTE ilə çoxluq əməliyyatlarını yoxlamaq:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Rekursiv CTE-ni parçalamaq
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

DML-ni parçalamaq və ziddiyyət idarəetməsini və `RETURNING`-i yoxlamaq:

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

Yalnız ekspressiyaları parçalayarkən `parse_expression` istifadə olunur:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Genişləndirilmiş tiplər və adlandırılmış parametrlər
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## İfadələrin əhatəsi

Sorğular və məlumat əməliyyatları:

- `SELECT`: `WITH [RECURSIVE]`, çoxluq əməliyyatları, qruplaşdırma çoxluqları, pəncərələr, `ORDER BY`/`LIMIT`/`FETCH`, sətir kilidləri, `FROM` funksiyaları, `WITH ORDINALITY` və `ROWS FROM`.
- Vektor operatorları `<->`, `<=>`, `<#>`, `<+>` ümumi operator prioriteti ilə şərh edilir və hədəf sütunlarında, `WHERE` və `ORDER BY` bloklarında istifadə oluna bilər.
- `INSERT`: çoxsətirli `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19-da `DO SELECT` sintaksisinə dair məhdudiyyətlər: `RETURNING` çatışmazlığı, arbitraj hədəfinin çatışmazlığı və ya `RETURNING WITH` təxəllüs münaqişəsi sintaksis analiz mərhələsində `42601` xətasını qaytarır; yalnız bir tərəf dəyişdirildikdə, açıq təxəllüsün digər tərəfin standart `old`/`new` adı ilə üst-üstə düşməsi də eyni xətanı verir.
- `UPDATE`: `SET` qiymət təyin etmə, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, mənbənin birləşdirilməsi, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/yol/`PROGRAM`, sorğu mənbəyi və bütün seçim formaları.

DDL və icazələr:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT` və `SET`/`SHOW`/`RESET` əməliyyatlarındakı `tenant` kimi sessiya parametrləri.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Sütun məhdudiyyətləri, cədvəl məhdudiyyətləri, birincil və xarici açarlar, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` üçün `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, identifikasiya sütunları.
- `INDEX` üçün `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, qismən indekslər və giriş metodları, o cümlədən `hnsw`/`ivfflat` üçün `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` operator sinifləri.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (sütun siyahısı və `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: əlaqə sətri, nəşr siyahısı, `REFRESH`, `ENABLE`/`DISABLE` və seçimlər.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Sətir səviyyəli təhlükəsizlik: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

İdarəetmə və diaqnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` üçün `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` və `FORMAT` seçimləri, həmçinin `DO $$ ... $$`.
- Struktur alət ifadələri: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Ayrı-ayrılıqda modelləşdirilməmiş PostgreSQL ifadələri (məs. `REINDEX`) mötərizə cütlərinin yoxlanışından keçdikdən sonra `Stmt::Generic` vasitəsilə açar sözlərini və diapazonunu qoruyub saxlayır; naməlum sözlərdən və ya rəqəmlərdən başlayan qeyri-qanuni ifadələr isə dərhal xəta qaytarır.

walsender replikasiya mətn protokolunu ayrıca giriş nöqtəsi pars edir, SQL leksikatorundan keçmir; `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` və `START_REPLICATION` əməliyyatlarını əhatə edir.

## Arayüz

### Giriş nöqtəsi

- `parse`: `;` ilə ayrılmış bir neçə ifadəni pars edir və `Parsed` (`AstArena` və yuxarı səviyyəli `StmtId` siyahısı) qaytarır.
- `parse_with`: `ParseOpt` əsasından bir neçə ifadəni pars edir və rekursiya dərinliyinin yuxarı həddini azaltmağa imkan verir.
- `parse_expression`: tək bir ifadəni pars edir və arena ilə `ExprAstId` qaytarır.
- `parse_expression_with`: `ParseOpt` əsasından tək bir ifadəni pars edir.
- `parse_replication_cmd`: bir walsender replikasiya əmrini pars edir və `ReplicationCmd` qaytarır.
- `Lexer`: `Token`-ləri bir-bir hasil edir.
- `lookup`: kompilyasiya zamanı açar sözləri cədvəlində axtarış aparır.

### Düyün ehtiyatı

- `AstArena`: vahid düyün ehtiyatı və alt düyün əlaqə ehtiyatı; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indeksli tutacaqlar; `Span` bayt diapazonunu qeyd edir.
- `NodeList`: ardıcıl alt düyün diapazonu; `list_slice` və `list_iter` əlavə ayırma tələb etmir.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` və `Generic`.

### İfadələr

- `Expr`: sütun istinadları, literallar, parametrlər, bir/iki operandlı əməliyyatlar, `IS` seriyalı predikatlar, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tip çevirmələri, indekslər, sahə seçimi, funksiya çağırışları, `CASE`, massivlər, sətir konstruksiyaları, alt sorğular, `EXISTS`, `COLLATE`, `AT TIME ZONE` və `DEFAULT`.
- `TypeName`: kvalifikasiya olunmuş ad, tip modifikatorları, massiv ölçüləri və pars edilmiş `SqlType`.

### Diaqnostika

- `Error`: kateqoriya, mesaj, sətir, sütun və bayt ofseti; `sqlstate` `42601`, `54001` və ya `22025` qaytarır, `to_pg_diag` isə onlayn mövqe məlumatını əlavə edir.
- Qoşalaşma dərinliyi `ParseOpt::max_depth`-i (varsayılan 192, sıfır qiymət varsayılanı bərpa edir) aşdıqda `stack depth limit exceeded` qaytarılır.

## Reqressiya yoxlaması

İnteqrasiya testləri `tool/pg_manifest.json` faylındakı bütün Tier-1 paketlərini oxuyur və `pg/src/test/regress/sql`-dəki ifadələri bir-bir pars edir.

Yalnız `expected` işarəsi xəta kimi göstərilən mənfi nümunələr, eləcə də psql dəyişənlərinin genişləndirilməsi (`:name`), `\p`/`\r` sorğu buferi kimi serverə göndərilməyən sınaq fraqmentləri keçirilir; qalan bütün Tier-1 ifadələrinin pars edilməsi uğursuz olmur.
