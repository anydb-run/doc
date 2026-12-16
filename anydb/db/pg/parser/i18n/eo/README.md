# anydb_parser

Frontendo por SQL de PostgreSQL 19: unupasa DFA-leksikilo, plata `AstArena`, kaj rekursive maldescenda analizilo.

Kovras demandojn, DML, DDL, privilegiojn, transaktojn, diagnozajn deklarojn, plurangorganizacionajn etendaĵojn, kaj logikajn replikajn komandojn, kun etenditaj entjeraj tipoj de `i8`..`u128` kaj `$n` / `:name` parametroj.

Identigiloj kaj literaloj empruntatas rekte el la fonto; ŝlosvortoj klasifikatas per kompiltempa `phf`-tablo. Deklaraj, esprimaj, kaj klaŭzaj nodoj loĝas en kontinua nodopulo adresita per `StmtId`, `ExprAstId`, kaj `NodeList`; neniu individua nodo allokas `Box`-on aŭ enmetitan `Vec`-on.

## Uzado

Analizu demandon kaj ekzamenadu CTE-ojn kaj aŭtajn operaciojn:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Analizu rekursivan CTE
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

Analizu DML kaj ekzamenadu traktadon de konfliktoj kaj `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Multa-linia VALUES, ON CONFLICT kaj RETURNING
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

Uzu `parse_expression` kiam vi analizu nur eksprimojn:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Etenditaj tipoj kaj nomitaj parametroj
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Koverado de deklaracioj

Demandoj kaj datummanipulado:

- `SELECT`: `WITH [RECURSIVE]`, aro-operacioj, grupigaj aroj, fenestroj, `ORDER BY`/`LIMIT`/`FETCH`, ŝlosado de vicoj, `FROM`-funkcioj, `WITH ORDINALITY` kaj `ROWS FROM`.
- Vektoraj operatoj `<->`, `<=>`, `<#>`, `<+>` estas analizitaj per ĝenerala operatora prioritato kaj povas aperi en celaj kolumnoj, `WHERE` kaj `ORDER BY`.
- `INSERT`: pluraj linioj de `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Sintaksa limigo de PG 19 `DO SELECT`: mankanta `RETURNING`, mankanta arbitracia celo, aŭ aliasa konflikto en `RETURNING WITH` ĉiuj donas `42601` dum sintaksa analizo; kiam nur unu flanko estas reformulita, eksplicita aliaso, kiu konfuzas kun la defalta `old`/`new` de la alia flanko, ankaŭ ekigas eraron.
- `UPDATE`: `SET`-atribuo, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, kunigo de fonto, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/vojo/`PROGRAM`, demonda fonto, kaj ĉiuj opciformoj.

DDL kaj privilegioj:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, kaj sesiaj parametroj kiel `org` pere de `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Koloniaj konstrajnoj, tabelaj konstrajnoj, ĉefaj/alilandaj ŝlosiloj, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` kun `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, kaj identecaj kolumnoj.
- `INDEX` kun `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, partaj indeksoj, kaj aliraj metodoj, inkluzive de la `vector_l2_ops`, `vector_cosine_ops`, kaj `vector_ip_ops` operaciaj klasoj por `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (kolona listo kaj `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: konekta ŝnuro, publikiga listo, `REFRESH`, `ENABLE`/`DISABLE`, kaj opcioj.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Sekureco je la lin-nivelo: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrolo kaj diagnostiko:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` kun `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, kaj `FORMAT` opcioj, kiel ankaŭ `DO $$ ... $$`.
- Utilaj frazoj: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-aj dekleroj ne individu modeligitaj (ekz., `REINDEX`) konservas siajn ŝlosvortojn kaj gamon kiel `Stmt::Generic` post pasigo de klampankonga validigo; malvalidaj dekleroj komencantaj per nekonata vorto aŭ nombro estas rifuzitaj kiel eraroj.

La walsendera tekst-replika protokolo estas analizata tra dedikita enirejo, kiu ĉirkaueiras la SQL-an leksikilon, kovrante `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, kaj `START_REPLICATION`.

## Interfacoj

### Enirejoj

- `parse`: Analizas plurajn per `;` apartigitajn deklerojn kaj rezultas en `Parsed` (unu `AstArena` plus listo de supranivelaj `StmtId`-oj).
- `parse_with`: Analizas plurajn deklerojn laŭ `ParseOpt`; la rekursia profundlimo povas esti malaltigita.
- `parse_expression`: Analizas unun ekspreson kaj rezultas en la arenon kaj unu `ExprAstId`.
- `parse_expression_with`: Analizas unun ekspreson laŭ `ParseOpt`.
- `parse_replication_cmd`: Analizas walsenderan replikan komandon kaj rezultas en `ReplicationCmd`.
- `Lexer`: Eldonas `Token`-ojn unuope.
- `lookup`: Serĉas en la kompiltempa ŝlosvorta tabelo.

### Nodaroj

- `AstArena`: Ununura nodaro kaj subsnoda ligaro; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-aj indikiloj; `Span` registras bytan intervalon.
- `NodeList`: Seninterrompa subsnoda intervalo; `list_slice` kaj `list_iter` postulas neniom da rezervado.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, kaj `Generic`.

### Ekspresoj

- `Expr`: Kolumnaj referencoj, literaloj, parametroj, unuopaj/dualopaj operacioj, `IS`-familiaj predikatoj, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, transfaroj, subskriboj, kampaj elektoj, funkciaj vokiĝoj, `CASE`, aranĝoj, liniaj konstruiloj, subdemandoj, `EXISTS`, `COLLATE`, `AT TIME ZONE`, kaj `DEFAULT`.
- `TypeName`: Kvalifikitaj nomoj, tipaj modifikiloj, aranĝaj dimensioj, kaj la analizita `SqlType`.

### Diagnostiko

- `Error`: Kategorio, mesaĝo, linio, kolumno, kaj byta ofseto; `sqlstate` rezultas en `42601`, `54001`, aŭ `22025`; `to_pg_diag` enhavas la tekstan pozicion.
- Se la enklastra profundo superas `ParseOpt::max_depth` (defaŭlte 192; nula valoro restarigas la defaŭltan), `stack depth limit exceeded` estas rezultigita.

## Regresia pordo

La integraj testoj ŝargas ĉiujn Tier-1 testfarojn el `tool/pg_manifest.json` kaj analizu ĉiun deklaron en `pg/src/test/regress/sql` individue.

Nur la negativaj ekzemploj markitaj kiel eraroj en `expected`, kaj fiksilo-fragmentoj, kiuj neniam sendatas al la servilo—kiel psql-variablaj ekspanioj (`:name`) kaj `\p`/`\r` demando-bufedaj komandoj—estas saltitaj; ĉiuj restantaj Tier-1 deklaroj devas esti analizitaj kun nul fiaskoj.
