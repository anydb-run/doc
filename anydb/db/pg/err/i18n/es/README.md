# anydb_pg_err

Metadatos de diagnóstico de PostgreSQL 19, catálogo SQLSTATE y tipos y funciones integradas compartidos en `db/pg/*`.

## Estructura de módulos

- `pg_err`: `PgDiag` es la carga de diagnóstico en línea de PostgreSQL, alias de `anydb_base::SqlDiag` compartido.
- `pg_err_gen`: constantes SQLSTATE generadas, nombres de condiciones y plantillas de mensajes; expone `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` y `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` mantiene los OID de `pg_type` y los OID de matrices; es la única fuente de identificación de tipos de PostgreSQL en todo el espacio de trabajo.
- `pg_type`: `PgTypeMeta` proporciona de forma unificada el `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` y `typelem` de cada tipo, y ofrece además el mapeo de nombres de tipos de extensión y la resolución de nombres de tipos.
- `builtin`: tabla completa de nombres de funciones integradas, consultada conjuntamente por el enlazador, el desanalizador y el diccionario `pg_proc`.

## Características

Por defecto no hay características activas. `errmsg-lookup` solo se habilita cuando una herramienta o prueba necesita buscar plantillas de mensajes de PostgreSQL a partir de un SQLSTATE; las imágenes de producción no incluyen esa tabla por defecto:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadatos de tipos

`OidMap` y `PgTypeMeta` son compartidos por `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` y `db/pg/sysview`. Las filas del catálogo `pg_type`, el `typlen` de las descripciones de fila y los anuncios de tipos de extensión en la réplica lógica toman sus valores de aquí, para evitar que cada capa mantenga su propia tabla numérica.

Los tipos de extensión abarcan `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` y `clob`; los OID de escalares y de matrices unidimensionales caen en el rango reservado posterior a `OidMap::EXT_BASE`.
