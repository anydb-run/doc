# anydb_parser

Frontend SQL de PostgreSQL 19: analizador léxico DFA de una sola pasada, `AstArena` plano y analizador descendente recursivo.

Cubre consultas, DML, DDL, permisos, transacciones, sentencias de diagnóstico, extensiones multiorganización y comandos de replicación lógica; admite tipos de enteros extendidos desde `i8` hasta `u128`, así como parámetros `$n` / `:name`.

Los identificadores y literales se toman directamente del código fuente; las palabras clave se clasifican mediante una tabla `phf` en tiempo de compilación. Los nodos de sentencias, expresiones y cláusulas residen en un único contiguo de nodos, direccionados mediante `StmtId`, `ExprAstId` y `NodeList`; ningún nodo individual asigna `Box` ni `Vec` anidados.

## Uso

Analizar consultas y verificar CTE y operaciones de conjuntos:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Analizar una CTE recursiva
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

Analizar DML y verificar el manejo de conflictos y `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES de varias filas, ON CONFLICT y RETURNING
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

Utilizar `parse_expression` solo para analizar expresiones:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Tipos extendidos y parámetros con nombre
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Cobertura de sentencias

Consultas y manipulación de datos:

- `SELECT`: `WITH [RECURSIVE]`, operaciones de conjuntos, conjuntos agrupados, ventanas, `ORDER BY`/`LIMIT`/`FETCH`, bloqueo de filas, funciones en `FROM`, `WITH ORDINALITY` y `ROWS FROM`.
- Los operadores vectoriales `<->`, `<=>`, `<#>` y `<+>` se analizan según la precedencia de operadores genéricos y pueden aparecer en la lista de resultados, `WHERE` y `ORDER BY`.
- `INSERT`: múltiples filas en `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Control de sintaxis `DO SELECT` de PG 19: la ausencia de `RETURNING`, la ausencia de un objetivo de arbitraje o un conflicto de alias en `RETURNING WITH` devolverán `42601` durante el análisis; cuando solo se reescribe un lado, un alias explícito que entre en conflicto con los valores predeterminados `old`/`new` del otro lado también provocará un error.
- `UPDATE`: asignación con `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, origen de join, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`, rutas/`PROGRAM`, fuentes de datos para consultas y todas las formas de opciones.

DDL y privilegios:

- `CREATE/ALTER/DROP ORG`, `USE ORG` y parámetros de sesión configurados mediante `SET`/`SHOW`/`RESET` (como `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Restricciones de columna, restricciones de tabla, claves primarias/foráneas, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` con `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` y columnas identificadas.
- `INDEX` con `UNIQUE`, `CONCURRENTLY` e `INCLUDE`, índices parciales y métodos de acceso (incluidas las clases de operadores `vector_l2_ops`, `vector_cosine_ops` y `vector_ip_ops` de `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (con lista de columnas y `WHERE`) y `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: cadenas de conexión, listas de publicaciones, `REFRESH`, `ENABLE`/`DISABLE` y opciones.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Seguridad a nivel de fila: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Control y diagnósticos:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` con las opciones `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` y `FORMAT`, así como `DO $$ ... $$`.
- Sentencias utilitarias: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN` y `DISCARD`.

Las sentencias de PostgreSQL que no se modelan por separado (como `REINDEX`) se conservan como `Stmt::Generic` tras verificar la correspondencia mediante paréntesis; las sentencias no válidas que comiencen con una palabra desconocida o un número se rechazarán como error.

El protocolo de replicación textual de walsender se analiza mediante un punto de entrada dedicado que omite el analizador léxico SQL e incluye `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` y `START_REPLICATION`.

## Interfaces

### Puntos de entrada

- `parse`: analiza varias sentencias separadas por `;` y devuelve un `Parsed` (que contiene un `AstArena` y una lista de `StmtId` de nivel superior).
- `parse_with`: analiza varias sentencias según `ParseOpt`; puede reducir el límite de profundidad recursiva.
- `parse_expression`: analiza una única expresión y devuelve un arena y un `ExprAstId`.
- `parse_expression_with`: analiza una única expresión según `ParseOpt`.
- `parse_replication_cmd`: analiza comandos de replicación de walsender y devuelve un `ReplicationCmd`.
- `Lexer`: emite `Token` uno por uno.
- `lookup`: Consulta la tabla de palabras clave de tiempo de compilación.

### Pools de nodos

- `AstArena`: un único contiguo de nodos y un contiguo de enlaces de subnodos; proporciona los métodos `push`, `push_expr`, `push_stmt` y `push_list`.
- `StmtId`, `ExprAstId` y `NodeId`: identificadores de índice de tipo `u32`; `Span` registra el rango de bytes.
- `NodeList`: un rango contiguo de subnodos; `list_slice` y `list_iter` no requieren asignación de memoria.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` y `Generic`.

### Expresiones

- `Expr`: referencias a columnas, literales, parámetros, operaciones unarias/binarias, predicados de la familia `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, conversiones de tipo, subíndices, selección de campos, llamadas a funciones, `CASE`, arreglos, constructores de filas, subconsultas, `EXISTS`, `COLLATE`, `AT TIME ZONE` y `DEFAULT`.
- `TypeName`: nombres calificados, modificadores de tipo, dimensiones de arreglos y `SqlType` ya analizado.

### Diagnósticos

- `Error`: categoría, mensaje, número de línea, número de columna y desplazamiento en bytes; `sqlstate` devuelve `42601`, `54001` o `22025`; `to_pg_diag` incluye información de ubicación.
- Si la profundidad de anidamiento supera `ParseOpt::max_depth` (valor predeterminado: 192; un valor nulo restablece el valor predeterminado), se devuelve `stack depth limit exceeded`.

## Puerta de control de regresión

Las pruebas de integración cargan todos los conjuntos de pruebas de primer nivel desde `tool/pg_manifest.json` y analizan, una por una, cada sentencia de `pg/src/test/regress/sql`.

Solo se omiten los ejemplos negativos marcados como errores en `expected`, así como los fragmentos de fixture que nunca se envían al servidor (como la expansión de variables de psql (`:name`) y los comandos de búfer de consulta `\p`/`\r`); todas las demás sentencias de primer nivel deben pasar el análisis sin ningún fallo.
