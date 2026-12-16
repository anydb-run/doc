# anydb_pg_err

Diagnósticos de PostgreSQL 19, o directorio SQLSTATE e os metadados compartidos dos tipos e das funcións integradas baixo `db/pg/*`.

## Estrutura do módulo

- `pg_err`: `PgDiag` é a carga útil de diagnóstico para as conexións a PostgreSQL, aliada á `anydb_base::SqlDiag` compartida.
- `pg_err_gen`: Constantes SQLSTATE xeradas, nomes de condicións e modelos de mensaxe; expón `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` e `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` mantén os OID e os OID de arrays procedentes de `pg_type`, servindo como fonte única dos números de tipo de PostgreSQL en todo o espazo de traballo.
- `pg_type`: `PgTypeMeta` proporciona de maneira uniforme o `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` e `typelem` de cada tipo, ademais de ofrecer mapeos de nomes de tipos de extensión e resolución de nomes de tipo.
- `builtin`: Un rexistro completo dos nomes das funcións integradas, compartido polo vinculador, o desparser e o dicionario `pg_proc`.

## Funcionalidades

Ningunha funcionalidade está activada por defecto. `errmsg-lookup` só se activa cando unha ferramenta ou unha proba precisa buscar inversamente os modelos de mensaxe de PostgreSQL mediante SQLSTATE; as imaxes de produción non inclúen esta táboa por defecto:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadados de tipo

`OidMap` e `PgTypeMeta` son compartidos por `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` e `db/pg/sysview`. Os valores `typlen` das filas e descricións de filas do directorio `pg_type`, así como as declaracións de tipos de extensión para a replicación lóxica, obtense todos desde aquí para evitar que cada capa manteña a súa propia táboa numérica.

Os tipos de extensión abranguen `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` e `clob`. Os OID tanto dos escalares como dos arrays dunha soa dimensión sitúanse dentro do intervalo reservado posterior a `OidMap::EXT_BASE`.
