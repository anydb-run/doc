# anydb_parser

Frontend de PostgreSQL 19 SQL: léxer DFA de pasada única, `AstArena` plano y analizador descendente recursivo.

Cubre consultas, DML, DDL, privilegios, transacciones, sentencias de diagnóstico, extensiones multiorg y comandos de replicación lógica, con tipos de enteros extendidos desde `i8`..`u128` y parámetros `$n` / `:name`.

Los identificadores y literales se toman directamente del código fuente; las palabras clave se clasifican mediante una tabla `phf` en tiempo de compilación. Los nodos de sentencias, expresiones y cláusulas residen en un contiguo conjunto de nodos direccionados por `StmtId`, `ExprAstId` y `NodeList`; ningún nodo individual asigna un `Box` ni una `Vec` anidada.

## Uso

Analizar una consulta e inspeccionar CTE y operaciones de conjuntos:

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

Analizar DML e inspeccionar el manejo de conflictos y `RETURNING`:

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

Utilizar `parse_expression` cuando solo se analicen expresiones:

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

- `SELECT`: `WITH [RECURSIVE]`, operaciones de conjuntos, conjuntos de agrupación, ventanas, `ORDER BY`/`LIMIT`/`FETCH`, bloqueo de filas, funciones `FROM`, `WITH ORDINALITY` y `ROWS FROM`.
- Los operadores vectoriales `<->`, `<=>`, `<#>`, `<+>` se analizan con precedencia de operadores genérica y pueden aparecer en columnas de destino, `WHERE` y `ORDER BY`.
- `INSERT`: múltiples filas en `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Control de sintaxis de `DO SELECT` en PG 19: una ausencia de `RETURNING`, un destino de arbitraje ausente o un conflicto de alias en `RETURNING WITH` devuelven `42601` en tiempo de análisis; cuando solo se reescribe un lado, un alias explícito que colisione con el valor predeterminado `old`/`new` del otro lado también genera un error.
- `UPDATE`: asignación con `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, origen de join, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/ruta/`PROGRAM`, origen de consulta y todas las formas de opciones.

DDL y privilegios:

- `CREATE/ALTER/DROP ORG`, `USE ORG` y parámetros de sesión como `org` mediante `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Restricciones de columna, restricciones de tabla, claves primarias/foráneas, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` con `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` y columnas de identidad.
- `INDEX` con `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, índices parciales y métodos de acceso, incluidas las clases de operadores `vector_l2_ops`, `vector_cosine_ops` y `vector_ip_ops` para `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (lista de columnas y `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: cadena de conexión, lista de publicaciones, `REFRESH`, `ENABLE`/`DISABLE` y opciones.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Seguridad a nivel de fila: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Control y diagnósticos:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` con opciones `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` y `FORMAT`, así como `DO $$ ... $$`.
- Sentencias de utilidades: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Las sentencias de PostgreSQL que no se modelan individualmente (p. ej., `REINDEX`) conservan sus palabras clave y su ámbito como `Stmt::Generic` tras superar la validación de coincidencia de corchetes; las sentencias no válidas que comienzan con una palabra desconocida o un número se rechazan como errores.

El protocolo de replicación de texto walsender se analiza mediante un punto de entrada dedicado que omite el analizador léxico de SQL, cubriendo `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` y `START_REPLICATION`.

## Interfaces

### Puntos de entrada

- `parse`: Analiza varias sentencias separadas por `;` y devuelve un `Parsed` (una `AstArena` más una lista de `StmtId` de nivel superior).
- `parse_with`: Analiza varias sentencias según `ParseOpt`; el límite de profundidad de recursión puede reducirse.
- `parse_expression`: Analiza una única expresión y devuelve la arena y un `ExprAstId`.
- `parse_expression_with`: Analiza una única expresión según `ParseOpt`.
- `parse_replication_cmd`: Analiza un comando de replicación de walsender y devuelve un `ReplicationCmd`.
- `Lexer`: Emite `Token`s de uno en uno.
- `lookup`: Consulta la tabla de palabras clave de tiempo de compilación.

### Pools de nodos

- `AstArena`: Un único pool de nodos y un pool de enlaces de subnodos; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: manejadores de índice `u32`; `Span` registra un rango de bytes.
- `NodeList`: un rango contiguo de subnodos; `list_slice` y `list_iter` no requieren asignación.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` y `Generic`.

### Expresiones

- `Expr`: referencias a columnas, literales, parámetros, operaciones unarias/binarias, predicados de la familia `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, conversiones, subíndices, selección de campos, llamadas a funciones, `CASE`, arreglos, constructores de filas, subconsultas, `EXISTS`, `COLLATE`, `AT TIME ZONE` y `DEFAULT`.
- `TypeName`: nombres cualificados, modificadores de tipo, dimensiones de arreglos y el `SqlType` analizado.

### Diagnósticos

- `Error`: categoría, mensaje, línea, columna y desplazamiento en bytes; `sqlstate` devuelve `42601`, `54001` o `22025`; `to_pg_diag` incluye la posición en línea.
- Si la profundidad de anidamiento supera `ParseOpt::max_depth` (192 por defecto; un valor cero restaura el predeterminado), se devuelve `stack depth limit exceeded`.

## Puerta de regresión

Las pruebas de integración cargan todas las suites de Nivel 1 desde `tool/pg_manifest.json` y analizan individualmente cada instrucción en `pg/src/test/regress/sql`.

Solo se omiten los ejemplos negativos marcados como errores en `expected` y los fragmentos de fixture que nunca se envían al servidor —como las expansiones de variables de psql (`:name`) y los comandos de búfer de consulta `\p`/`\r`—; todas las instrucciones restantes de Nivel 1 deben analizarse con cero fallas.
