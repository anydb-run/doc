# anydb_pg_err

Diagnósticos de PostgreSQL 19, catálogo SQLSTATE, e metadados dos tipos e funcións integradas compartidos en `db/pg/*`.

## Estrutura dos módulos

- `pg_err`: `PgDiag` é a carga de diagnóstico da liña de PostgreSQL, con alias ao tipo compartido `anydb_base::SqlDiag`.
- `pg_err_gen`: xera constantes SQLSTATE, nomes de condición e modelos de mensaxe; expón `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` e `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` mantén os OID de `pg_type` e os OID de arrays, e é a única fonte de numeración de tipos de PostgreSQL en todo o espazo de traballo.
- `pg_type`: `PgTypeMeta` fornece de maneira unificada o `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` e `typelem` de cada tipo, e tamén ofrece un mapeo de nomes de tipos de extensión e resolución de nomes de tipos.
- `builtin`: lista completa de nomes de funcións integradas, consultada conxuntamente polo vinculador, o desanalizador e o dicionario `pg_proc`.

## Funcionalidades

As funcionalidades predeterminadas son baleiras. `errmsg-lookup` só se activa cando unha ferramenta ou unha proba precise buscar inversamente os modelos de mensaxe de PostgreSQL segundo o SQLSTATE; as imaxes de produción non inclúen esta táboa por defecto:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadados dos tipos

`OidMap` e `PgTypeMeta` son compartidos por `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` e `db/pg/sysview`. As liñas do catálogo `pg_type`, o `typlen` descrito nas liñas e as declaracións de tipos de extensión da réplica lóxica obtñen os seus valores de aquí, evitando que cada capa manteña a súa propia táboa numérica.

Os tipos de extensión abranguen `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` e `clob`; tanto os OID dos escalares como os dos arrays dunha dimensión sitúanse no intervalo reservado posterior a `OidMap::EXT_BASE`.
