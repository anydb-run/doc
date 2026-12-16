# anydb_pg_err

Diagnósticos de PostgreSQL 19, el directorio SQLSTATE y los metadatos de tipos compartidos y funciones integradas bajo `db/pg/*`.

## Estructura del módulo

- `pg_err`: `PgDiag` es la carga útil de diagnóstico para las conexiones a PostgreSQL, con alias al tipo compartido `anydb_base::SqlDiag`.
- `pg_err_gen`: Constantes SQLSTATE generadas, nombres de condiciones y plantillas de mensajes; expone `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` y `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` mantiene los OIDs y los OIDs de arrays de `pg_type`, sirviendo como la única fuente de números de tipos de PostgreSQL en todo el espacio de trabajo.
- `pg_type`: `PgTypeMeta` proporciona de forma unificada el `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` y `typelem` de cada tipo, además de ofrecer mapeos de nombres de tipos de extensión y resolución de nombres de tipos.
- `builtin`: Un registro completo de nombres de funciones integradas, compartido por el vinculador, el deparser y el diccionario `pg_proc`.

## Características

Ninguna característica está habilitada por defecto. `errmsg-lookup` solo se habilita cuando una herramienta o prueba necesita buscar inversamente plantillas de mensajes de PostgreSQL mediante SQLSTATE; las imágenes de producción no incluyen esta tabla por defecto:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadatos de tipos

`OidMap` y `PgTypeMeta` son compartidos por `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` y `db/pg/sysview`. Los valores de `typlen` en las filas del directorio `pg_type` y en las descripciones de filas, así como los anuncios de tipos de extensión para la replicación lógica, se obtienen todos de aquí para evitar que cada capa mantenga su propia tabla numérica.

Los tipos de extensión incluyen `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` y `clob`. Los OIDs tanto de los escalares como de los arrays unidimensionales se encuentran dentro del rango reservado posterior a `OidMap::EXT_BASE`.
