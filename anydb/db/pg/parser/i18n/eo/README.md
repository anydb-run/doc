# anydb_parser

PostgreSQL 19 SQL-antaŭfaco: DFA-vortanalizilo por unuopa skanado, plata `AstArena` kaj rekursie malsuprenira analizilo.

Kovras demandojn, DML, DDL, rajtojn, transakciojn, diagnozajn instrukciojn, plulokecajn plivastigojn kaj komandojn por logica kopiado; provizas plivastigitajn entjerajn tipojn `i8`..`u128` kaj la parametrojn `$n` kaj `:name`.

Identigiloj kaj literaloj estas rekte pruntitaj el la fontkodo; ŝlosilvortoj estas klasifikitaj per kompiltempa `phf`-tabulo. Nodoj de instrukcioj, esprimoj kaj frazoj estas konservitaj en seninterrompa nodoaro kaj adresitaj per `StmtId`, `ExprAstId` kaj `NodeList`; unuopa nodo ne produktas `Box` nek nestitan `Vec`.

## Uzo

Analizi demandon kaj kontroli CTE-ojn kaj arooperaciojn:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Analizi rekursian CTE-on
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

Analizi DML-on kaj kontroli konflikto-traktadon kaj `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Plurrekta VALUES, ON CONFLICT kaj RETURNING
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

Kiam oni analizas nur esprimojn, uzu `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Plivastigitaj tipoj kaj nomitaj parametroj
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Kovro de instrukcioj

Demandoj kaj datummanipulado:

- `SELECT`: `WITH [RECURSIVE]`, arooperacioj, grupaj aroj, fenestroj, `ORDER BY`/`LIMIT`/`FETCH`, vicaŝlosado, funkcioj en `FROM`, `WITH ORDINALITY` kaj `ROWS FROM`.
- Vektoraj operatoroj `<->`, `<=>`, `<#>` kaj `<+>` estas analizataj laŭ la prioritato de ĝeneralaj operatoroj kaj povas esti uzataj en la cellokoj, `WHERE` kaj `ORDER BY`.
- `INSERT`: plurrekta `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 sintaksa kontrolado de `DO SELECT`: manko de `RETURNING`, manko de arbitracia celo aŭ konflikto de aliasoj en `RETURNING WITH` ĉiuj kaŭzas eraron `42601` dum analizado; kiam oni transformas nur unu flankon, koincido de eksplicita aliaso kun la defaŭlta `old`/`new` de la alia flanko ankaŭ estas eraro.
- `UPDATE`: asignoj per `SET`, `FROM`, `WHERE CURRENT OF` kaj `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF` kaj `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, ligita fonto kaj `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/vojo/`PROGRAM`, demanda fonto kaj ĉiuj formoj de opcioj.

DDL kaj rajtoj:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, kaj seancaj parametroj kiel `tenant` per `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kolumnaj kaj tabelaj limigoj, ĉefaj kaj eksteraj ŝlosiloj, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` de `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT` kaj identigaj kolumnoj.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, partaj indeksoj kaj alirmetodoj por `INDEX`, inkluzive de la operatoraj klasoj `vector_l2_ops`, `vector_cosine_ops` kaj `vector_ip_ops` por `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (kun listo de kolumnoj kaj `WHERE`) kaj `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: konektaĵo, listo de publikigoj, `REFRESH`, `ENABLE`/`DISABLE` kaj opcioj.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Rovnivela sekureco: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Regado kaj diagnozado:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Opcioj de `EXPLAIN`: `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` kaj `FORMAT`, kaj `DO $$ ... $$`.
- Strukturaj utilaj instrukcioj: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-instrukcioj, kiuj ne estas modelitaj unu post alia (ekz. `REINDEX`), post sukcesa kontrolado de parencaj paroj restas kiel `Stmt::Generic`, konservante ŝlosilvorton kaj gamon; kontraŭleĝaj instrukcioj komenciĝantaj per nekonata vorto aŭ cifero tuj raportas eraron.

La teksta kopiprotokolo de walsender estas parsata per aparta enirejo, sen trapasi la SQL-vortigilon, kaj kovras `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` kaj `START_REPLICATION`.

## Interfacoj

### Enirejoj

- `parse`: parsas plurajn instrukciojn apartigitajn per `;` kaj returnas `Parsed` (`AstArena` kaj supran liston da `StmtId`).
- `parse_with`: parsas plurajn instrukciojn laŭ `ParseOpt`, kun agordebla supra limo de rekureca profundo.
- `parse_expression`: parsas unu esprimon kaj returnas arenon kaj `ExprAstId`.
- `parse_expression_with`: parsas unu esprimon laŭ `ParseOpt`.
- `parse_replication_cmd`: parsas unu walsender-kopikomon kaj returnas `ReplicationCmd`.
- `Lexer`: unu post alia produktas `Token`.
- `lookup`: serĉas en la kompilempoka ŝlosilvorta tabelo.

### Nodoaj poŝoj

- `AstArena`: unuopa nodoa poŝo kaj subnoda ligpoŝo; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indeksaj teniloj; `Span` registras bajtan intervalon.
- `NodeList`: kontinua subnoda intervalo; `list_slice` kaj `list_iter` ne bezonas asignadon.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` kaj `Generic`.

### Esprimoj

- `Expr`: kolonreferenco, literalo, parametro, unuopa/duba operacio, predikatserio de `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, forta konvertado, subskribo, kamposelektado, funkcivoko, `CASE`, masivo, vikonstruado, subdemando, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: kvalifikita nomo, tipmodifilo, masivodimensio kaj parsita `SqlType`.

### Diagnozoj

- `Error`: kategorio, mesaĝo, linio, kolumno kaj bajta ofseto; `sqlstate` returnas `42601`, `54001` aŭ `22025`, kaj `to_pg_diag` aldonas fontpozicion.
- Se la nestuma profundo superas `ParseOpt::max_depth` (defaŭlte 192; nula valoro restarigas la defaŭlton), ĝi returnas `stack depth limit exceeded`.

## Regresaj pordoj

Integraj testoj legas ĉiujn Tier-1-testajn kolektajn el `tool/pg_manifest.json` kaj parsas unu post alia la instrukciojn en `pg/src/test/regress/sql`.

Oni preterlasas nur la negativajn ekzemplojn, kiujn `expected` markas kiel erarojn, kaj la fiksaĵfragmentojn, kiuj ne estas sendataj al la servilo (psql-variabeloj (`:name`), `\p`/`\r`-demandobufroj, ktp.); ĉiuj restaj Tier-1-instrukcioj havas nulan parsan malsukceson.
