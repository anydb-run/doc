# anydb_pg_err

Metadatos de diagnóstico de PostgreSQL 19, el catálogo SQLSTATE, así como los tipos compartidos y los metadatos de las funciones integradas en `db/pg/*`.

## Estructura del módulo

- `pg_err`: `PgDiag` es la carga de diagnóstico de las conexiones a PostgreSQL, con el alias compartido `anydb_base::SqlDiag`.
- `pg_err_gen`: genera constantes SQLSTATE, nombres de condiciones y plantillas de mensajes; proporciona `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` y `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` mantiene los OID y los OID de arrays procedentes de `pg_type`, actuando como la única fuente de los números de tipo de PostgreSQL en todo el espacio de trabajo.
- `pg_type`: `PgTypeMeta` proporciona de forma unificada el `oid`, el `typname`, el `typlen`, el `typalign`, el `typbyval`, el `typarray` y el `typelem` de cada tipo, además de los mapeos de nombres de tipos extendidos y la resolución de nombres de tipos.
- `builtin`: registro completo de los nombres de las funciones integradas, compartido por el vinculador, el desanalizador y el diccionario `pg_proc`.

## Funcionalidades

Por defecto, no se activa ninguna funcionalidad. `errmsg-lookup` solo se activa cuando una herramienta o una prueba necesita buscar a la inversa las plantillas de mensajes de PostgreSQL a partir del SQLSTATE; las imágenes de producción no incluyen esta tabla por defecto:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadatos de tipos

`OidMap` y `PgTypeMeta` son compartidos por `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` y `db/pg/sysview`. Los valores de `typlen` de las filas del catálogo `pg_type` y de las descripciones de filas, así como las declaraciones de tipos extendidos de la replicación lógica, se obtienen de aquí para evitar que cada capa mantenga su propia tabla de valores.

Los tipos extendidos incluyen `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` y `clob`. Los OID de los escalares y de los arrays unidimensionales se encuentran en el rango reservado posterior a `OidMap::EXT_BASE`.
