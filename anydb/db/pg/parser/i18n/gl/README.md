# anydb_parser

PostgreSQL 19 Frontend SQL: léxico DFA dunha soa pasada, `AstArena` plano e analizador recursivo descendente.

Abrange consultas, DML, DDL, permisos, transaccións, sentenzas de diagnóstico, extensións multiorganización e comandos de replicación lóxica; admite tipos enteiros estendidos desde `i8` ata `u128` e parámetros `$n` / `:name`.

Os identificadores e literais empréstanse directamente do código fonte; as palabras clave clasifícanse mediante táboas `phf` en tempo de compilación. Os nodos de sentenzas, expresións e cláusulas residen nunha reserva continua de nodos e accédese a eles mediante `StmtId`, `ExprAstId` e `NodeList`; ningún nodo individual asigna `Box` nin `Vec` anidados.

## Uso

Analizar consultas e comprobar CTE e operacións con conxuntos:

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

Analizar DML e comprobar a xestión de conflitos e `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES de varias liñas, ON CONFLICT e RETURNING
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

Usar `parse_expression` unicamente para analizar expresións:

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

- `SELECT`: `WITH [RECURSIVE]`, operacións con conxuntos, conxuntos de agrupación, xanelas, `ORDER BY`/`LIMIT`/`FETCH`, bloqueo de filas, funcións en `FROM`, `WITH ORDINALITY` e `ROWS FROM`.
- Os operadores vectoriais `<->`, `<=>`, `<#>` e `<+>` analízanse segundo a prioridade xeral dos operadores e poden aparecer nas columnas de resultado, en `WHERE` e en `ORDER BY`.
- `INSERT`: `VALUES` de varias filas, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Porta de control da sintaxe `DO SELECT` de PG 19: a ausencia de `RETURNING`, a ausencia dun obxectivo de arbitraje ou un conflito de alias en `RETURNING WITH` provocan o retorno de `42601` durante a análise; cando se reescribe só un lado, os alias explícitos que entren en conflito cos valores predeterminados `old`/`new` do outro lado tamén desencadean un erro.
- `UPDATE`: asignación con `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, fonte de unión, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`, rutas/`PROGRAM`, orixes de datos mediante consultas e todas as formas de opcións.

DDL e privilexios:

- `CREATE/ALTER/DROP ORG`, `USE ORG` e parámetros de sesión establecidos mediante `SET`/`SHOW`/`RESET` (como `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Restricións de columna, restricións de táboa, claves primarias/estranxeiras, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` con `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` e columnas de identidade.
- `INDEX` con `UNIQUE`, `CONCURRENTLY` e `INCLUDE`, índices parciais e métodos de acceso (incluídas as clases de operadores `vector_l2_ops`, `vector_cosine_ops` e `vector_ip_ops` de `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (lista de columnas e `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: cadea de conexión, lista de publicacións, `REFRESH`, `ENABLE`/`DISABLE` e opcións.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Seguridade a nivel de fila: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Control e diagnósticos:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` coas opcións `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` e `FORMAT`, así como `DO $$ ... $$`.
- Declaracións utilitarias: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

As declaracións de PostgreSQL non modeladas individualmente (por exemplo, `REINDEX`) consérvanse como `Stmt::Generic` coas súas palabras clave e ámbito, despois de pasar a validación de correspondencia de parénteses; as declaracións inválidas que comezan cunha palabra descoñecida ou un número rexeítanse como erro.

O protocolo de replicación de texto de walsender analízase a través dun punto de entrada dedicado que elude o analizador léxico SQL, cubrindo `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` e `START_REPLICATION`.

## Interfaces

### Puntos de entrada

- `parse`: analiza varias declaracións separadas por `;` e devolve un `Parsed` (que contén un `AstArena` e unha lista de `StmtId` de nivel superior).
- `parse_with`: analiza varias declaracións segundo `ParseOpt`; pódese reducir o límite de profundidade de recursión.
- `parse_expression`: analiza unha única expresión e devolve un arena e un `ExprAstId`.
- `parse_expression_with`: analiza unha única expresión segundo `ParseOpt`.
- `parse_replication_cmd`: analiza un comando de replicación de walsender e devolve un `ReplicationCmd`.
- `Lexer`: emite `Token` un a un.
- `lookup`: Consulta a táboa de palabras clave en tempo de compilación.

### Pools de nodos

- `AstArena`: pool único de nós e pool de enlaces de nós fillos; ofrece os métodos `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: manexas de índice `u32`; `Span` rexistra o rango de bytes.
- `NodeList`: rango contiguo de nós fillos; `list_slice` e `list_iter` non requiren asignación de memoria.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` e `Generic`.

### Expresións

- `Expr`: referencias a columnas, literais, parámetros, operacións unarias/binarias, predicados da familia `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, conversións de tipo, subíndices, selección de campos, chamadas a funcións, `CASE`, arrays, construtores de filas, subconsultas, `EXISTS`, `COLLATE`, `AT TIME ZONE` e `DEFAULT`.
- `TypeName`: nomes calificados, modificadores de tipo, dimensións de arrays e `SqlType` xa analizado.

### Diagnósticos

- `Error`: categoría, mensaxe, número de liña, número de columna e desprazamento en bytes; `sqlstate` devolve `42601`, `54001` ou `22025`; `to_pg_diag` inclúe información de localización.
- Se a profundidade de anidamento supera `ParseOpt::max_depth` (valor por defecto 192; un valor cero restablece o valor por defecto), devólvese `stack depth limit exceeded`.

## Portón de regresión

As probas de integración cargan todos os conxuntos de probas de primeiro nivel desde `tool/pg_manifest.json` e analizan individualmente cada instrución de `pg/src/test/regress/sql`.

Só se omiten os exemplos negativos marcados como erróneos en `expected`, así como os fragmentos de fixture que nunca se envían ao servidor (como a expansión de variables de psql (`:name`) e os comandos de búfer de consulta `\p`/`\r`); todas as demais instrucións de primeiro nivel deben pasar a análise sen ningún fallo.
