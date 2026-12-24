# anydb_pg_err

Informació diagnòstica de PostgreSQL 19, catàleg SQLSTATE i metadades dels tipus compartits i les funcions integrades a `db/pg/*`.

## Estructura del mòdul

- `pg_err`: `PgDiag` és la càrrega útil de diagnòstic de les connexions a PostgreSQL, amb l'alias compartit `anydb_base::SqlDiag`.
- `pg_err_gen`: constants SQLSTATE, noms de condició i plantilles de missatges generats; proporciona `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` i `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` manté els OID i els OID d'array procedents de `pg_type` com a font única dels números de tipus de PostgreSQL en tot l'entorn de treball.
- `pg_type`: `PgTypeMeta` proporciona de manera unificada l'`oid`, el `typname`, el `typlen`, el `typalign`, el `typbyval`, el `typarray` i el `typelem` de cada tipus, a més del mapeig dels noms de tipus d'extensió i la resolució de noms de tipus.
- `builtin`: registre complet dels noms de funcions integrades, compartit pel vinculador, el desparsejador i el diccionari `pg_proc`.

## Funcionalitats

Per defecte, no s'activa cap funcionalitat. `errmsg-lookup` només s'activa quan una eina o una prova necessita cercar enrere les plantilles de missatges de PostgreSQL mitjançant SQLSTATE; les imatges de producció no inclouen aquesta taula per defecte:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadades de tipus

`OidMap` i `PgTypeMeta` són compartits per `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` i `db/pg/sysview`. Els valors de `typlen` de les files i les descripcions de files del catàleg `pg_type`, així com les declaracions de tipus d'extensió de la replicació lògica, provenen tots d'aquí, per evitar que cada capa mantingui la seva pròpia taula de valors.

Els tipus d'extensió inclouen `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` i `clob`. Tant els OID dels tipus escalars com els dels arrays unidimensionals es troben dins del rang reservat posterior a `OidMap::EXT_BASE`.
