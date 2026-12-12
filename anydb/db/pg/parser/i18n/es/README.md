# anydb_parser

Front end SQL de PostgreSQL 19: léx DFA de un solo recorrido, `AstArena` plano y analizador recursivo descendente.

Cubre consultas, DML, DDL, permisos, transacciones, sentencias de diagnóstico, extensiones multitenant y comandos de replicación lógica, y proporciona tipos enteros extendidos `i8`..`u128` y parámetros `$n` y `:name`.

Los identificadores y literales se toman directamente del código fuente; las palabras clave se clasifican mediante una tabla `phf` en tiempo de compilación. Los nodos de sentencias, expresiones y cláusulas se almacenan en un contenedor de nodos contiguo y se direccionan mediante `StmtId`, `ExprAstId` y `NodeList`; ningún nodo individual genera `Box` ni `Vec` anidados.

## Uso

Analizar consultas y comprobar CTE y operaciones de conjuntos:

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

Analizar DML y comprobar la gestión de conflictos y `RETURNING`:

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

Para analizar únicamente expresiones, use `parse_expression`:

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
- Los operadores vectoriales `<->`, `<=>`, `<#>` y `<+>` se analizan según la prioridad de los operadores genéricos y pueden usarse en la lista de resultados, `WHERE` y `ORDER BY`.
- `INSERT`: `VALUES` de varias filas, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Control de sintaxis de `DO SELECT` en PG 19: la ausencia de `RETURNING`, la falta de un objetivo de arbitraje o un conflicto de alias en `RETURNING WITH` devuelven `42601` durante el análisis; si solo se reescribe un lado, que el alias explícito coincida con los valores predeterminados `old`/`new` del otro lado también genera un error.
- `UPDATE`: asignaciones mediante `SET`, `FROM`, `WHERE CURRENT OF` y `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF` y `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, origen de conexión y `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/rutas/`PROGRAM`, origen mediante consulta y todas las formas de

DDL y permisos:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, y parámetros de sesión como `tenant` en `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Restricciones de columna, restricciones de tabla, claves primarias y foráneas, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` en `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, columnas de identidad.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` en `INDEX`, índices parciales y métodos de acceso, incluidas las clases de operadores `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` de `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (lista de columnas y `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: cadena de conexión, lista de publicaciones, `REFRESH`, `ENABLE`/`DISABLE` y opciones.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Seguridad a nivel de fila: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Control y diagnóstico:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Opciones de `EXPLAIN`: `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` y `FORMAT`, así como `DO $$ ... $$`.
- Sentencias de utilidades estructuradas: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Las sentencias de PostgreSQL que no se modelan individualmente (como `REINDEX`) se conservan como palabra clave y rango mediante `Stmt::Generic` tras superar la validación de emparejamiento de paréntesis; las sentencias inválidas que comienzan con palabras desconocidas o números generan un error directamente.

El protocolo de replicación de texto de walsender se analiza mediante un punto de entrada independiente, sin pasar por el analizador léxico de SQL, y cubre `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` y `START_REPLICATION`.

## Interfaz

### Punto de entrada

- `parse`: analiza múltiples sentencias separadas por `;` y devuelve un `Parsed` (un `AstArena` y una lista de `StmtId` de nivel superior).
- `parse_with`: analiza múltiples sentencias según `ParseOpt` y permite reducir el límite máximo de profundidad recursiva.
- `parse_expression`: analiza una única expresión y devuelve un arena y un `ExprAstId`.
- `parse_expression_with`: analiza una única expresión según `ParseOpt`.
- `parse_replication_cmd`: analiza un comando de replicación de walsender y devuelve un `ReplicationCmd`.
- `Lexer`: genera `Token` uno a uno.
- `lookup`: consulta la tabla de palabras clave de tiempo de compilación.

### Pool de nodos

- `AstArena`: un único pool de nodos y un pool de enlaces de nodos secundarios; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId` y `NodeId`: manejadores de índice de tipo `u32`; `Span` registra el intervalo de bytes.
- `NodeList`: intervalo contiguo de nodos secundarios; `list_slice` y `list_iter` no requieren asignación.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` y `Generic`.

### Expresiones

- `Expr`: referencias a columnas, literales, parámetros, operaciones unarias/binarias, predicados de la serie `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, conversiones forzadas, subíndices, selección de campos, llamadas a funciones, `CASE`, arreglos, construcción de filas, subconsultas, `EXISTS`, `COLLATE`, `AT TIME ZONE` y `DEFAULT`.
- `TypeName`: nombre calificado, modificadores de tipo, dimensiones de arreglo y `SqlType` ya analizado.

### Diagnóstico

- `Error`: categoría, mensaje, línea, columna y desplazamiento de bytes; `sqlstate` devuelve `42601`, `54001` o `22025`, y `to_pg_diag` incluye la ubicación en línea.
- Si la profundidad de anidamiento supera `ParseOpt::max_depth` (192 por defecto; un valor nulo restablece el predeterminado), se devuelve `stack depth limit exceeded`.

## Control de regresión

Las pruebas de integración leen todos los conjuntos de pruebas Tier-1 incluidos en `tool/pg_manifest.json` y analizan una por una las sentencias de `pg/src/test/regress/sql`.

Solo se omiten los casos negativos marcados como error en `expected`, así como los fragmentos de prueba que no se envían al servidor, como la expansión de variables de psql (`:name`) y los búferes de consulta `\p`/`\r`; el resto de las sentencias Tier-1 no registran ningún fallo de análisis.
