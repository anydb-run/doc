# anydb_parser

Front end SQL de PostgreSQL 19: analitzador lèxic DFA d'una sola passada, `AstArena` aplanat i analitzador recursiu descendent.

Abasta consultes, DML, DDL, permisos, transaccions, instruccions de diagnòstic, extensions multinquilínia i comandes de replicació lògica, i ofereix els tipus enteros estesos `i8`..`u128` i els paràmetres `$n` i `:name`.

Els identificadors i els literals es presten directament del codi font, i les paraules clau es classifiquen mitjançant una taula `phf` en temps de compilació; els nodes d'instruccions, expressions i clàusules s'emmagatzemen en un pool de nodes contigu i s'adreçen amb `StmtId`, `ExprAstId` i `NodeList`, de manera que cap node individual no gener

## Ús

Analitzar la consulta i comprovar les CTE i les operacions sobre conjunts:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Analitzar CTE recursives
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

Analitzar el DML i comprovar el tractament de conflictes i `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES de diverses files, ON CONFLICT i RETURNING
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

Quan només s'analitzin expressions, utilitzar `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Tipus extesos i paràmetres amb nom
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Cobertura d'instruccions

Consultes i manipulació de dades:

- `SELECT`: `WITH [RECURSIVE]`, operacions sobre conjunts, conjunts d'agrupació, finestres, `ORDER BY`/`LIMIT`/`FETCH`, bloqueig de files, funcions de `FROM`, `WITH ORDINALITY` i `ROWS FROM`.
- Els operadors vectorials `<->`, `<=>`, `<#>` i `<+>` s'analitzen segons la prioritat dels operadors generals i es poden utilitzar a les columnes de resultat, a `WHERE` i a `ORDER BY`.
- `INSERT`: `VALUES` de diverses files, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]` i `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Control de sintaxi de `DO SELECT` a PG 19: la manca de `RETURNING`, la manca d'un objectiu d'arbitratge o els conflictes d'àlies de `RETURNING WITH` retornen `42601` durant l'anàlisi; quan només es reescriu un costat, el fet que un àlies explícit coincideixi amb els valors predeterminats `old`/`new` de l'altre costat també genera un error.
- `UPDATE`: assignacions `SET`, `FROM`, `WHERE CURRENT OF` i `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF` i `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, origen de connexió i `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/rutes/`PROGRAM`, orígens de consulta i totes les formes d'opcions.

DDL i permisos:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT` i paràmetres de sessió com ara `tenant` de `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE` i `USER`.
- Restriccions de columna, restriccions de taula, claus primàries i forànies, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` de `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT` i columnes identitat.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` i índexs parcials d'`INDEX`, així com mètodes d'accés, inclosos els subtipus d'operadors `vector_l2_ops`, `vector_cosine_ops` i `vector_ip_ops` de `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (amb llista de columnes i `WHERE`) i `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: cadenes de connexió, llistes de publicacions, `REFRESH`, `ENABLE`/`DISABLE` i opcions.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON` i `LISTEN`/`NOTIFY`.
- Seguretat a nivell de fila: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY` i `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER` i `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Control i diagnòstic:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE` i `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE` i `SET`/`SHOW`/`RESET`.
- Opcions d'`EXPLAIN` com ara `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]` i `TIKV`, així com `FORMAT`, i `DO $$ ... $$`.
- Instruccions d'eines estructurals: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN` i `DISCARD`.

Les instruccions de PostgreSQL no modelades una per una (com `REINDEX`) es conserven com a `Stmt::Generic` amb la paraula clau i l'abast intactes, un cop superada la comprovació d'emparellament de parèntesis; les instruccions no vàlides que comencen per una paraula desconeguda o per una xifra generen un error directe.

El protocol de text de replicació de walsender es processa per un punt d'entrada independent, sense passar pel lexer SQL, i cobreix `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` i `START_REPLICATION`.

## Interfícies

### Punts d'entrada

- `parse`: analitza diverses instruccions separades per `;` i retorna un `Parsed` (un `AstArena` i una llista de `StmtId` de nivell superior).
- `parse_with`: analitza diverses instruccions segons `ParseOpt` i permet reduir el límit de profunditat recursiva.
- `parse_expression`: analitza una única expressió i retorna l'arena i un `ExprAstId`.
- `parse_expression_with`: analitza una única expressió segons `ParseOpt`.
- `parse_replication_cmd`: analitza una ordre de replicació de walsender i retorna un `ReplicationCmd`.
- `Lexer`: emet `Token` un a un.
- `lookup`: consulta la taula de paraules clau de temps de compilació.

### Pools de nodes

- `AstArena`: un únic pool de nodes i un pool de vincles de nodes fills; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: identificadors d'índex `u32`; `Span` registra un interval de bytes.
- `NodeList`: interval contigu de nodes fills; `list_slice` i `list_iter` no requereixen assignació de memòria.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` i `Generic`.

### Expressions

- `Expr`: referències a columnes, literals, paràmetres, operacions unàries/binàries, predicats de la sèrie `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, conversions explícites, subíndexs, selecció de camps, crides a funcions, `CASE`, matrius, construccions de files, subconsultes, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: noms qualificats, modificadors de tipus, dimensions de matrius i `SqlType` després de l'anàlisi.

### Diagnòstics

- `Error`: categoria, missatge, línia, columna i desplaçament en bytes; `sqlstate` retorna `42601`, `54001` o `22025`, i `to_pg_diag` inclou la posició en línia.
- Si la profunditat d'imbricació supera `ParseOpt::max_depth` (192 per defecte; un valor zero restableix el predeterminat), es retorna `stack depth limit exceeded`.

## Controls de regressió

Les proves d'integració llegeixen tots els paquets Tier-1 de `tool/pg_manifest.json` i analitzen les instruccions de `pg/src/test/regress/sql` una per una.

Només s'ometen els casos negatius marcats com a error amb l'etiqueta `expected`, així com els fragments de prova que no s'envien al servidor, com l'expansió de variables de psql (`:name`) i els búfers de consulta `\p`/`\r`; la resta d'instruccions Tier-1 no generen cap fallada d'anàlisi.
