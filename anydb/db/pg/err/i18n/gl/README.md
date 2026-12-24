# anydb_pg_err

Información de diagnóstico de PostgreSQL 19, o catálogo SQLSTATE e os metadados dos tipos compartidos e das funcións integradas situados en `db/pg/*`.

## Estrutura do módulo

- `pg_err`: `PgDiag` é a carga útil de diagnóstico dunha conexión a PostgreSQL, coñecida tamén como `anydb_base::SqlDiag` compartida.
- `pg_err_gen`: constantes SQLSTATE, nomes de condicións e modelos de mensaxe xerados; proporciona `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` e `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` mantén os OID e os OID de arrays procedentes de `pg_type` como fonte única dos identificadores de tipos de PostgreSQL en todo o espazo de traballo.
- `pg_type`: `PgTypeMeta` proporciona de maneira unificada o `oid`, o `typname`, o `typlen`, o `typalign`, o `typbyval`, o `typarray` e o `typelem` de cada tipo, ademais de mapeos de nomes de tipos estendidos e resolución de nomes de tipos.
- `builtin`: rexistro completo dos nomes das funcións integradas, compartido polo vinculador, o desanalizador e o dicionario `pg_proc`.

## Funcionalidades

Por defecto, non se activa ningunha funcionalidade. `errmsg-lookup` só se activa cando unha ferramenta ou unha proba precisa buscar inversamente os modelos de mensaxe de PostgreSQL mediante SQLSTATE; as imaxes de produción non inclúen esta táboa por defecto:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadados de tipo

`OidMap` e `PgTypeMeta` son compartidos por `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` e `db/pg/sysview`. Os valores de `typlen` das liñas e descricións de filas do catálogo `pg_type`, así como as declaracións de tipos estendidos da réplica lóxica, proceden todos de aquí, para evitar que cada capa manteña a súa propia táboa de valores.

Os tipos estendidos inclúen `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` e `clob`. Tanto os OID dos escalares como os dos arrays unidimensionais sitúanse no intervalo reservado posterior a `OidMap::EXT_BASE`.
