# anydb_parser

Frontend SQL de PostgreSQL 19: lexicalitzador DFA d'una passada, `AstArena` pla i analitzador per descendiment recursiu.

Cobreix consultes, DML, DDL, privilegis, transaccions, sentències diagnòstiques, extensions multiorg i comandaments de replicació lògica, amb tipus enters ampliats des de `i8`..`u128` i paràmetres `$n` / `:name`.

Els identificadors i literals es presten directament de la font; les paraules clau es classifiquen mitjançant una taula `phf` en temps de compilació. Els nodes de sentència, expressió i clàusula resideixen en un parc de nodes contigu adreçat per `StmtId`, `ExprAstId` i `NodeList`; cap node individual assigna un `Box` ni un `Vec` imbricat.

## Ús

Analitzeu una consulta i inspeccioneu les CTE i les operacions de conjunts:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Analitza una CTE recursiva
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

Analitzeu DML i inspeccioneu la gestió de conflictes i `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES de múltiples files, ON CONFLICT i RETURNING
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

Utilitzeu `parse_expression` quan només analitzeu expressions:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Tipus ampliats i paràmetres amb nom
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Cobertura de sentències

Consultes i manipulació de dades:

- `SELECT`: `WITH [RECURSIVE]`, operacions de conjunts, conjunts d'agrupament, finestres, `ORDER BY`/`LIMIT`/`FETCH`, bloqueig de files, funcions `FROM`, `WITH ORDINALITY` i `ROWS FROM`.
- Els operadors vectorials `<->`, `<=>`, `<#>`, `<+>` s'analitzen amb precedència genèrica d'operadors i poden aparèixer a les columnes objectiu, `WHERE` i `ORDER BY`.
- `INSERT`: `VALUES` amb múltiples files, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Control sintàctic de `DO SELECT` a PG 19: l'absència de `RETURNING`, l'absència d'un objectiu d'arbitratge o un conflicte d'alias de `RETURNING WITH` generen tots el codi `42601` durant l'anàlisi; quan només es reescriu un costat, un alias explícit que col·lideix amb els valors predeterminats `old`/`new` de l'altre costat també genera un error.
- `UPDATE`: assignació amb `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, connexió amb l'origen, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/camí/`PROGRAM`, consulta d'origen i totes les formes d'opció.

DDL i privilegis:

- `CREATE/ALTER/DROP ORG`, `USE ORG` i paràmetres de sessió com ara `org` mitjançant `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Restriccions de columna, restriccions de taula, claus primàries/externes, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` amb `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` i columnes d'identitat.
- `INDEX` amb `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, índexs parcials i mètodes d'accés, incloses les classes d'operadors `vector_l2_ops`, `vector_cosine_ops` i `vector_ip_ops` per a `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (llista de columnes i `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: cadena de connexió, llista de publicacions, `REFRESH`, `ENABLE`/`DISABLE` i opcions.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Seguretat a nivell de fila: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Control i diagnòstic:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` amb les opcions `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` i `FORMAT`, així com `DO $$ ... $$`.
- Instruccions d'utilitat: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Les sentències de PostgreSQL no modelades de manera individual (p. ex., `REINDEX`) mantenen els seus paraules clau i abast com a `Stmt::Generic` després de superar la validació d'equilibri de parèntesis; les sentències no vàlides que comencen per una paraula desconeguda o un número es rebutgen com a errors.

El protocol de replicació textual de walsender es interpreta a través d'un punt d'entrada dedicat que eludeix el lexador SQL i cobreix `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` i `START_REPLICATION`.

## Interfícies

### Punts d'entrada

- `parse`: Interpreta diverses sentències separades per `;` i retorna un `Parsed` (una `AstArena` més una llista de `StmtId` de nivell superior).
- `parse_with`: Interpreta diverses sentències segons `ParseOpt`; el límit de profunditat de recursió es pot reduir.
- `parse_expression`: Interpreta una única expressió i retorna l'arena i un `ExprAstId`.
- `parse_expression_with`: Interpreta una única expressió segons `ParseOpt`.
- `parse_replication_cmd`: Interpreta una ordre de replicació de walsender i retorna un `ReplicationCmd`.
- `Lexer`: Emet `Token`s un per un.
- `lookup`: Consulta la taula de paraules clau en temps de compilació.

### Piscines de nusos

- `AstArena`: Una sola piscina de nusos i una piscina d'enllaços de subnusos; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: identificadors d'índex de `u32`; `Span` registra un interval de bytes.
- `NodeList`: Un interval continu de subnusos; `list_slice` i `list_iter` no requereixen cap assignació.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` i `Generic`.

### Expressions

- `Expr`: referències a columnes, literals, paràmetres, operacions unàries/binàries, predicats de la família `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, conversions de tipus, subíndexs, selecció de camps, crides a funcions, `CASE`, matrius, constructors de files, subconsultes, `EXISTS`, `COLLATE`, `AT TIME ZONE` i `DEFAULT`.
- `TypeName`: noms qualificats, modificadors de tipus, dimensions de matriu i el `SqlType` interpretat.

### Diagnòstics

- `Error`: categoria, missatge, línia, columna i desplaçament de bytes; `sqlstate` retorna `42601`, `54001` o `22025`; `to_pg_diag` inclou la posició en línia.
- Si la profunditat d'aniuament supera `ParseOpt::max_depth` (per defecte, 192; un valor zero restableix el valor per defecte), es retorna `stack depth limit exceeded`.

## Control de regressió

Els tests d'integració carreguen tots els conjunts Tier-1 des de `tool/pg_manifest.json` i analitzen individualment cada declaració de `pg/src/test/regress/sql`.

Només s'ometen els exemples negatius marcats com a errors a `expected` i els fragments de fixtures que mai s'envien al servidor—com ara les expansions de variables de psql (`:name`) i les comandes del bufó de consulta `\p`/`\r`—; totes les declaracions restants Tier-1 han d'analitzar-se sense cap fallada.
