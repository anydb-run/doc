# anydb_parser

PostgreSQL 19 SQL frontend: analitzador lèxic DFA d'una sola passada, `AstArena` aplanat i analitzador recursiu descendent.

Consulta coberta: DML, DDL, permisos, transaccions, instruccions de diagnòstic, extensions multiorganització i comandes de replicació lògica; admet tipus d'enters estesos des de `i8` fins a `u128` i paràmetres `$n` / `:name`.

Els identificadors i els literals es prenen directament del codi font; les paraules clau es classifiquen mitjançant una taula `phf` en temps de compilació. Els nodes d'instruccions, expressions i clàusules resideixen en un grup contigu de nodes i s'adrecen mitjançant `StmtId`, `ExprAstId` i `NodeList`; cap node individual no rep un `Box` ni conté `Vec` niuats.

## Ús

Analitzar una consulta i comprovar els CTE i les operacions de conjunts:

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

Analitzar DML i comprovar la gestió de conflictes i `RETURNING`:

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

Quan només s'analitzi una expressió, utilitzeu `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Tipus estesos i paràmetres anomenats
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

- `SELECT`: `WITH [RECURSIVE]`, operacions de conjunts, conjunts de grups, finestres, `ORDER BY`/`LIMIT`/`FETCH`, bloqueig de files, funcions a `FROM`, `WITH ORDINALITY` i `ROWS FROM`.
- Els operadors vectorials `<->`, `<=>`, `<#>` i `<+>` s'analitzen segons la prioritat dels operadors generals i poden aparèixer a les columnes de resultat, a `WHERE` i a `ORDER BY`.
- `INSERT`: `VALUES` amb múltiples files, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Porta sintàctica de `DO SELECT` de PG 19: l'absència de `RETURNING`, l'absència d'un objectiu d'arbitratge o un conflicte d'àlies en `RETURNING WITH` retornen `42601` durant l'anàlisi; quan només es reescriu un costat, un àlies explícit que entri en conflicte amb els valors predeterminats `old`/`new` de l'altre costat també provoca un error.
- `UPDATE`: assignació amb `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, connexió amb l'origen, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/rutes/`PROGRAM`, fonts de dades per a consultes i totes les formes d'opcions.

DDL i privilegis:

- `CREATE/ALTER/DROP ORG`, `USE ORG` i paràmetres de sessió configurats mitjançant `SET`/`SHOW`/`RESET` (com ara `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Restriccions de columna, restriccions de taula, claus primàries/estrangeres, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` amb `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` i columnes identificadores.
- `INDEX` amb `UNIQUE`, `CONCURRENTLY` i `INCLUDE`, índexs parcials i mètodes d'accés (incloses les classes d'operadors `vector_l2_ops`, `vector_cosine_ops` i `vector_ip_ops` per a `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (amb llista de columnes i `WHERE`) i `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: cadenes de connexió, llistes de publicacions, `REFRESH`, `ENABLE`/`DISABLE` i opcions.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Seguretat a nivell de fila: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Control i diagnòstic:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` amb les opcions `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` i `FORMAT`, així com `DO $$ ... $$`.
- Instruccions utilitàries: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN` i `DISCARD`.

Les instruccions de PostgreSQL que no es modelen per separat (com ara `REINDEX`) es conserven com a `Stmt::Generic` després de verificar-les mitjançant la coincidència de claudàtors; les instruccions que comencin per una paraula o un nombre desconegut es rebutjaran com a errors.

El protocol de replicació textual de walsender s'analitza mitjançant un punt d'entrada específic que eludeix l'analitzador lèxic SQL i cobreix `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` i `START_REPLICATION`.

## Interfícies

### Punts d'entrada

- `parse`: analitza diverses instruccions separades per `;` i retorna un `Parsed` (que conté un `AstArena` i una llista de `StmtId` de nivell superior).
- `parse_with`: analitza diverses instruccions segons `ParseOpt`; permet reduir el límit de profunditat recursiva.
- `parse_expression`: analitza una única expressió i retorna un arena i un `ExprAstId`.
- `parse_expression_with`: analitza una única expressió segons `ParseOpt`.
- `parse_replication_cmd`: analitza una comanda de replicació de walsender i retorna un `ReplicationCmd`.
- `Lexer`: emet `Token` un per un.
- `lookup`: Consulta la taula de paraules clau en temps de compilació.

### Piscines de nusos

- `AstArena`: un únic grup de nodes i un grup de vincles entre subnodes; ofereix els mètodes `push`, `push_expr`, `push_stmt` i `push_list`.
- `StmtId`, `ExprAstId` i `NodeId`: identificadors d'índex de tipus `u32`; `Span` registra els rangs de bytes.
- `NodeList`: un rang contigu de subnodes; `list_slice` i `list_iter` no requereixen assignació de memòria.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`,

### Expressions

- `Expr`: referències a columnes, literals, paràmetres, operacions unàries/binàries, predcats de la família `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, conversions de tipus, subíndex, selecció de camp, crides de funció, `CASE`, matrius, constructors de fila, subconsultes, `EXISTS`, `COLLATE`, `AT TIME ZONE` i `DEFAULT`.
- `TypeName`: nom qualificat, modificadors de tipus, dimensions de matriu i el `SqlType` analitzat.

### Diagnòstics

- `Error`: categoria, missatge, número de línia, número de columna i desplaçament en bytes; `sqlstate` retorna `42601`, `54001` o `22025`; `to_pg_diag` inclou informació de posició.
- Si la profunditat d'encavallament supera `ParseOpt::max_depth` (valor per defecte 192; un valor zero restaura el valor per defecte), es retorna `stack depth limit exceeded`.

## Control de regressió

Les proves d'integració carreguen tots els conjunts de proves de primer nivell des de `tool/pg_manifest.json` i analitzen individualment cada declaració de `pg/src/test/regress/sql`.

Només s'ometen els casos negatius marcats com a error a `expected` i els fragments de fixture que mai no s'envien al servidor (com l'expansió de variables de psql (`:name`) i les comandes del búfer de consulta `\p`/`\r`); totes les declaracions de primer nivell restants han de superar l'anàlisi amb zero falles.
