# anydb_pg_err

Diagnòstics de PostgreSQL 19, el directori SQLSTATE i les metadades dels tipus compartits i de les funcions integrades a `db/pg/*`.

## Estructura del mòdul

- `pg_err`: `PgDiag` és la càrrega útil de diagnòstic per a les connexions a PostgreSQL, amb l'alias compartit `anydb_base::SqlDiag`.
- `pg_err_gen`: Constants SQLSTATE generades, noms de condicions i plantilles de missatge; ofereix `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` i `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` manté els OID i els OID dels arrays procedents de `pg_type`, i actua com a única font dels números de tipus de PostgreSQL en tot l'espai de treball.
- `pg_type`: `PgTypeMeta` proporciona de manera uniforme l'`oid`, el `typname`, el `typlen`, el `typalign`, el `typbyval`, el `typarray` i el `typelem` de cada tipus, alhora que ofereix mapatges de noms de tipus d'extensió i resolució de noms de tipus.
- `builtin`: Un registre complet dels noms de funcions integrades, compartit pel vinculador, el desformatgeador i el diccionari `pg_proc`.

## Funcionalitats

Per defecte, no s'activa cap funcionalitat. `errmsg-lookup` només s'activa quan una eina o una prova necessita cercar inversament les plantilles de missatge de PostgreSQL mitjançant SQLSTATE; les imatges de producció no inclouen aquesta taula per defecte:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadades de tipus

`OidMap` i `PgTypeMeta` són compartits per `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` i `db/pg/sysview`. Els valors `typlen` de les files del directori `pg_type` i de les descripcions de files, així com els anuncis de tipus d'extensió per a la replicació lògica, s'obtenen tots d'aquí per evitar que cada capa mantingui la seva pròpia taula numèrica.

Els tipus d'extensió inclouen `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` i `clob`. Els OID tant dels escalars com dels arrays unidimensionals es troben dins del rang reservat posterior a `OidMap::EXT_BASE`.
