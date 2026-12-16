# anydb_parser

Frontend SQL de PostgreSQL 19: léxer DFA dunha soa pasada, `AstArena` plano e analizador recursivo descendente.

Aborda consultas, DML, DDL, privilexios, transaccións, sentenzas de diagnóstico, extensións multiorg e comandos de replicación lóxica, con tipos enteiros estendidos de `i8`..`u128` e parámetros `$n` / `:name`.

Os identificadores e literais empréstanse directamente da fonte; as palabras clave clasifícanse mediante unha táboa `phf` en tempo de compilación. Os nodos de sentenzas, expresións e cláusulas residen nun conxunto contiguo de nodos, direccionados mediante `StmtId`, `ExprAstId` e `NodeList`; ningún nodo individual aloca un `Box` nin unha `Vec` anidada.

## Uso

Analizar unha consulta e inspeccionar os CTE e as operacións conxunto:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Analizar un CTE recursivo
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

Analizar DML e inspeccionar a xestión de conflitos e `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES con varias filas, ON CONFLICT e RETURNING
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

Empregar `parse_expression` cando só se analicen expresións:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Tipos estendidos e parámetros nomeados
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Cobertura de sentenzas

Consultas e manipulación de datos:

- `SELECT`: `WITH [RECURSIVE]`, operacións conxunto, conxuntos de agrupación, xanelas, `ORDER BY`/`LIMIT`/`FETCH`, bloqueo de filas, funcións en `FROM`, `WITH ORDINALITY` e `ROWS FROM`.
- Os operadores vectoriais `<->`, `<=>`, `<#>`, `<+>` analízanse segundo a precedencia xenérica dos operadores e poden aparecer nas columnas de destino, en `WHERE` e en `ORDER BY`.
- `INSERT`: `VALUES` de varias filas, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 control da sintaxe `DO SELECT`: a ausencia de `RETURNING`, a ausencia dun obxectivo de arbitraxe ou un conflito de alias en `RETURNING WITH` devolve `42601` no momento da análise; cando só se reescribe un lado, un alias explícito que colida cos valores predeterminados `old`/`new` do outro lado tamén xera un erro.
- `UPDATE`: asignación con `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, fonte de unión, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/ruta/`PROGRAM`, fonte de consulta e todas as formas de opcións.

DDL e privilexios:

- `CREATE/ALTER/DROP ORG`, `USE ORG` e parámetros de sesión como `org` mediante `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Restriccións de columna, restricións de táboa, claves primarias/estranxeiras, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` con `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` e columnas de identidade.
- `INDEX` con `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, índices parciais e métodos de acceso, incluídas as clases de operador `vector_l2_ops`, `vector_cosine_ops` e `vector_ip_ops` para `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (lista de columnas e `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: cadea de conexión, lista de publicacións, `REFRESH`, `ENABLE`/`DISABLE` e opcións.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Seguridade a nivel de fila: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Control e diagnósticos:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` coas opcións `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` e `FORMAT`, así como `DO $$ ... $$`.
- Instrucións utilitarias: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

As sentenzas de PostgreSQL non modeladas individualmente (p. ex., `REINDEX`) conservan as súas palabras clave e ámbito como `Stmt::Generic` despois de pasar a validación de correspondencia de corchetes; as sentenzas non válidas que comezan cunha palabra descoñecida ou un número rexeítanse como erros.

O protocolo de replicación en texto de walsender analízase a través dun punto de entrada dedicado que contorna o lexicador SQL, cubrindo `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` e `START_REPLICATION`.

## Interfaces

### Puntos de entrada

- `parse`: Analiza varias sentenzas separadas por `;` e devolve un `Parsed` (un `AstArena` máis unha lista de `StmtId` de nivel superior).
- `parse_with`: Analiza varias sentenzas segundo `ParseOpt`; o límite de profundidade de recursión pódese reducir.
- `parse_expression`: Analiza unha expresión única e devolve a arena e un `ExprAstId`.
- `parse_expression_with`: Analiza unha expresión única segundo `ParseOpt`.
- `parse_replication_cmd`: Analiza un comando de replicación de walsender e devolve un `ReplicationCmd`.
- `Lexer`: Emite `Token` un a un.
- `lookup`: Consulta a táboa de palabras clave en tempo de compilación.

### Pools de nodos

- `AstArena`: Un único pool de nodos e un pool de ligazóns de subnodos; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: xestionadores de índice `u32`; `Span` rexistra un rango de bytes.
- `NodeList`: Un rango contíuo de subnodos; `list_slice` e `list_iter` non requiren aloación.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` e `Generic`.

### Expresións

- `Expr`: referencias de columnas, literais, parámetros, operacións unarias/binarias, predicatos da familia `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, conversións de tipo, subíndices, selección de campos, chamadas a funcións, `CASE`, matrices, construtores de filas, subconsultas, `EXISTS`, `COLLATE`, `AT TIME ZONE` e `DEFAULT`.
- `TypeName`: nomes cualificados, modificadores de tipo, dimensións de matrices e o `SqlType` analisado.

### Diagnósticos

- `Error`: categoría, mensaxe, liña, columna e desplazamento en bytes; `sqlstate` devolve `42601`, `54001` ou `22025`; `to_pg_diag` inclúe a posición en liña.
- Se a profundidade de aninhalo supera `ParseOpt::max_depth` (predefinito 192; un valor cero restaura o predefinito), devólvese `stack depth limit exceeded`.

## Porta de regresión

As probas de integración cargan todos os conxuntos Tier-1 desde `tool/pg_manifest.json` e analizan individualmente cada instrución en `pg/src/test/regress/sql`.

Só se omiten os exemplos negativos marcados como erros en `expected`, e os fragmentos de fixture que nunca se envían ao servidor—como as expansións de variables de psql (`:name`) e os comandos de búfer de consulta `\p`/`\r`—; todas as instrucións Tier-1 restantes deben analizarse sen ningún fallo.
