# anydb_parser

Frontal SQL de PostgreSQL 19: lexicador DFA de pasada única, `AstArena` plano e analizador recursivo descendente.

Cobre consultas, DML, DDL, permisos, transaccións, sentenzas de diagnóstico, extensión multinquilino e comandos de replicación lóxica; ofrece tipos enteiros estendidos `i8`..`u128` e parámetros `$n` e `:name`.

Os identificadores e literais empréstanse directamente do código fonte; as palabras clave clasifícanse mediante unha táboa `phf` en tempo de compilación; os nodos de sentenzas, expresións e cláusulas almacénanse nunha reserva continua de nodos e accédese a eles mediante `StmtId`, `ExprAstId` e `NodeList`, sen que ningún nodo individual xere `Box` nin `Vec` anidados.

## Uso

Analizar consultas e comprobar CTE e operacións de conxunto:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Analizar CTE recursivo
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

Analizar DML e comprobar a xestión de conflitos e `RETURNING`:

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

Cando só se analicen expresións, usar `parse_expression`:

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

- `SELECT`: `WITH [RECURSIVE]`, operacións de conxunto, conxuntos de agrupación, xanelas, `ORDER BY`/`LIMIT`/`FETCH`, bloqueo de filas, funcións en `FROM`, `WITH ORDINALITY` e `ROWS FROM`.
- Os operadores vectoriais `<->`, `<=>`, `<#>` e `<+>` analízanse segundo a prioridade dos operadores xerais e poden empregarse nas columnas de destino, en `WHERE` e en `ORDER BY`.
- `INSERT`: `VALUES` con varias filas, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]` e `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Control de acceso á sintaxe `DO SELECT` de PG 19: a ausencia de `RETURNING`, a ausencia dun obxectivo de arbitaxe ou un conflito de alias en `RETURNING WITH` devolven `42601` durante a análise; cando só se reescribe un lado, que un alias explícito coincida co `old`/`new` predeterminado do outro lado tamén provoca un erro.
- `UPDATE`: asignacións con `SET`, `FROM`, `WHERE CURRENT OF` e `RETURNING`.
- `DELETE`：`USING`、`WHERE CURRENT OF`、`RETURNING`.
- `MERGE`：`WHEN MATCHED`、`WHEN NOT MATCHED [BY SOURCE]`, conexión da fonte, `RETURNING`.
- `COPY`：`FROM`/`TO`、`STDIN`/`STDOUT`/ruta/`PROGRAM`, orixe da consulta e todas as formas de opcións.

DDL e permisos:

- `CREATE/ALTER/DROP TENANT`、`USE TENANT`, así como parámetros de sesión como `tenant` en `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`、`SCHEMA`、`TABLE`、`INDEX`、`VIEW`、`MATERIALIZED VIEW`、`SEQUENCE`、`TYPE`、`DOMAIN`、`ROLE`、`USER`.
- restricións de columna, restricións de táboa, claves primarias e estranxeiras, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` en `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, columnas de identidade.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` en `INDEX`, índices parciais e métodos de acceso, incluídas as subclases de operadores `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` de `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (lista de columnas e `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: cadea de conexión, lista de publicacións, `REFRESH`, `ENABLE`/`DISABLE` e opcións.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- seguridade a nivel de fila: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

control e diagnóstico:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- opcións de `EXPLAIN`: `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` e `FORMAT`, así como `DO $$ ... $$`.
- instrucións estruturais de ferramentas: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

As instrucións de PostgreSQL que non se modelan unha a unha (como `REINDEX`) conservan a palabra clave e o intervalo como `Stmt::Generic` tras superar a verificación de emparellamento de parénteses; as instrucións inválidas con palabras descoñecidas ou que comecen por un número xeran directamente un erro.

O protocolo de replicación de texto de walsender analízase mediante un punto de entrada independente, sen pasar polo lexador SQL, e cubre `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` e `START_REPLICATION`.

## Interfaz

### Puntos de entrada

- `parse`: analiza varias instrucións separadas por `;` e devolve `Parsed` (un `AstArena` e unha lista de `StmtId` de nivel superior).
- `parse_with`: analiza varias instrucións segundo `ParseOpt` e permite reducir o límite máximo de profundidade recursiva.
- `parse_expression`: analiza unha única expresión e devolve o arena e un `ExprAstId`.
- `parse_expression_with`: analiza unha única expresión segundo `ParseOpt`.
- `parse_replication_cmd`: analiza unha orde de replicación de walsender e devolve un `ReplicationCmd`.
- `Lexer`: xera `Token` un por un.
- `lookup`: consulta a táboa de palabras clave de compilación.

### Conxunto de nodos

- `AstArena`: un único conxunto de nodos e un conxunto de ligazóns entre nodos fillos; `push`, `push_expr`, `push_stmt` e `push_list`.
- `StmtId`, `ExprAstId` e `NodeId`: identificadores de índice de tipo `u32`; `Span` rexistra un intervalo de bytes.
- `NodeList`: intervalo continuo de nodos fillos; `list_slice` e `list_iter` non requiren asignación.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` e `Generic`.

### Expresións

- `Expr`: referencias a columnas, literais, parámetros, operacións unarias/binarias, predicados da serie `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, conversións forzadas, subíndices, selección de campos, chamadas a funcións, `CASE`, arrays, construcións de filas, subconsultas, `EXISTS`, `COLLATE`, `AT TIME ZONE` e `DEFAULT`.
- `TypeName`: nomes calificados, modificadores de tipo, dimensións de arrays e `SqlType` tras a análise.

### Diagnósticos

- `Error`: categoría, mensaxe, liña, columna e desprazamento en bytes; `sqlstate` devolve `42601`, `54001` ou `22025`, e `to_pg_diag` inclúe a posición en liña.
- Se a profundidade de anidamento supera `ParseOpt::max_depth` (192 por defecto; un valor cero restablece o valor predeterminado), devólvese `stack depth limit exceeded`.

## Controis de regresión

As probas de integración leen todos os conxuntos Tier-1 incluídos en `tool/pg_manifest.json` e analizan unha a unha as instrucións de `pg/src/test/regress/sql`.

Só se omiten os casos negativos marcados con `expected` como erro, así como os fragmentos de proba que non se envían ao servidor, como a expansión de variables de psql (`:name`) e os búferes de consulta con `\p`/`\r`; o resto das instrucións Tier-1 non debe fallar en ningunha análise.
