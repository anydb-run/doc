# anydb_parser

PostgreSQL 19 SQL-antaŭfronto: unupasa DFA-leksigilo, plata `AstArena` kaj rekursia-desenda analizilo.

Kovras demandojn, DML, DDL, rajtojn, transakciojn, diagnozajn instrukciojn, plurorganizaciajn plilongigojn kaj logikajn reproduktajn komandojn; subtenas plilongigitajn entjerajn tipojn de `i8` ĝis `u128` kaj parametrojn `$n` / `:name`.

Identigiloj kaj literaloj estas rekte pruntitaj el la fontkodo; ŝlosilvortoj estas klasifikitaj per kompileca `phf`-tabulo. Nodoj de instrukcioj, esprimoj kaj subklauzoj loĝas en kontinua nodara areno kaj estas adresitaj per `StmtId`, `ExprAstId` kaj `NodeList`; nenia nodo ricevas `Box` aŭ nestitan `Vec`.

## Uzo

Analizu demandojn kaj kontrolu CTE-ojn kaj arooperaciojn:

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

Analizu DML kaj kontrolu konflikto-traktadon kaj `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Plurrektaj VALUES, ON CONFLICT kaj RETURNING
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

Uzu `parse_expression` nur por analizi esprimon:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Plilongigitaj tipoj kaj nomitaj parametroj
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

- `SELECT`: `WITH [RECURSIVE]`, arooperacioj, grupaj aroj, fenestroj, `ORDER BY`/`LIMIT`/`FETCH`, viciŝlosado, `FROM`-funkcioj, `WITH ORDINALITY` kaj `ROWS FROM`.
- Vektoraj operatoroj `<->`, `<=>`, `<#>` kaj `<+>` estas analizitaj laŭ prioritato de ĝeneralaj operatoroj kaj povas aperi en la cela kolumnoj, `WHERE` kaj `ORDER BY`.
- `INSERT`: pluraj linioj de `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` sintaksa pordo: mankanta `RETURNING`, mankanta arbitraciata celo aŭ alinoma konflikto en `RETURNING WITH` ĉiuj kaŭzas la eraron `42601` dum analizado; kiam nur unu flanko estas reskribita, eksplicita alinomo, kiu konflikas kun la defaŭlta `old`/`new` de la alia flanko, ankaŭ kaŭzas eraron.
- `UPDATE`: `SET`-atribuo, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, kunigo de fonto, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/vojo/`PROGRAM`, datumfonto por demando kaj ĉiuj formoj de opcioj.

DDL kaj privilegioj:

- `CREATE/ALTER/DROP ORG`, `USE ORG` kaj sesiaj parametroj agorditaj per `SET`/`SHOW`/`RESET` (ekz. `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kolumnaj limigoj, tabelaj limigoj, ĉefaj/eksteraj ŝlosiloj, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` kun `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` kaj IDENTITY-kolumnoj.
- `INDEX` kun `UNIQUE`, `CONCURRENTLY` kaj `INCLUDE`, partaj indeksoj kaj alirmetodoj (inkluzive de la operatoraj klasoj `vector_l2_ops`, `vector_cosine_ops` kaj `vector_ip_ops` por `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (kun listo de kolumnoj kaj `WHERE`) kaj `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: konektaĵo, listo de publikigoj, `REFRESH`, `ENABLE`/`DISABLE` kaj opcioj.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Sekureco je la lin-nivelo: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrolo kaj diagnostiko:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` kun la opcioj `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` kaj `FORMAT`, kaj `DO $$ ... $$`.
- Utilaj instrukcioj: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-instrukcioj, kiuj ne estas aparte modeligitaj (ekz. `REINDEX`), estas konservitaj kiel `Stmt::Generic` post kontrolo de parenca kongruo; nevalidaj instrukcioj, kiuj komenciĝas per nekonata vorto aŭ cifero, estas rifuzitaj kiel eraroj.

La teksta reprodukta protokolo de walsender estas analizata per speciala enirpunkto, kiu preterpasas la SQL-leksigilon kaj kovras `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` kaj `START_REPLICATION`.

## Interfacoj

### Enirpunktoj

- `parse`: Analizas plurajn instrukciojn apartigitajn per `;` kaj returnas `Parsed` (inkluzive de `AstArena` kaj listo de supranivelaj `StmtId`).
- `parse_with`: Analizas plurajn instrukciojn laŭ `ParseOpt`; povas malaltigi la limon de rekursia profundo.
- `parse_expression`: Analizas unu expresion kaj returnas arenon kaj `ExprAstId`.
- `parse_expression_with`: Analizas unu expresion laŭ `ParseOpt`.
- `parse_replication_cmd`: Analizas walsender-reproduktajn komandojn kaj returnas `ReplicationCmd`.
- `Lexer`: Elsendas `Token`-ojn unu post alia.
- `lookup`: Serĉas en la kompiltempa ŝlosvorta tabelo.

### Nodaroj

- `AstArena`: Unu sola nodara areno kaj subnoda ligara areno; provizas la metodojn `push`, `push_expr`, `push_stmt` kaj `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indeksaj teniloj; `Span` registras bajtan intervalon.
- `NodeList`: Kontinua intervalo de subnodoj; `list_slice` kaj `list_iter` ne postulas memor-alokigon.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` kaj `Generic`.

### Ekspresoj

- `Expr`: kolumnaj referencoj, literaloj, parametroj, unu- aŭ duargumentaj operacioj, predikatoj de la `IS`-familio, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tipaj konversioj, subskriboj, selektado de kampoj, funkcivokoj, `CASE`, vektoroj, liniaj konstruiloj, subdemandoj, `EXISTS`, `COLLATE`, `AT TIME ZONE` kaj `DEFAULT`.
- `TypeName`: kvalifikitaj nomoj, tipaj modifiloj, vektoraj dimensioj kaj la analizita `SqlType`.

### Diagnostiko

- `Error`: kategorio, mesaĝo, lininombro, kolumninombro kaj bajta deŝovo; `sqlstate` redonas `42601`, `54001` aŭ `22025`; `to_pg_diag` enhavas lokinformojn.
- Se la nestuma profundo superas `ParseOpt::max_depth` (defaŭlta valoro 192; nul valoro restarigas la defaŭltan), oni redonas `stack depth limit exceeded`.

## Regresia kontrola pordo

Integraj testoj ŝargas ĉiujn testarojn de la unua nivelo el `tool/pg_manifest.json` kaj unu post alia analizas ĉiun instrukcion en `pg/src/test/regress/sql`.

Nur preterlasas negativajn ekzemplojn markitajn kiel eraroj en `expected`, kaj fiksajn fragmentojn, kiuj neniam estos senditaj al la servilo (ekz. psql-variablo-vastigado (`:name`) kaj `\p`/`\r` demando-bufraj komandoj); ĉiuj aliaj instrukcioj de la unua nivelo devas sukcese trapasi la analizon, kun nulo malsukcesoj.
