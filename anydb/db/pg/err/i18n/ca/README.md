# anydb_pg_err

Metadades de diagnòstic de PostgreSQL 19, catàleg SQLSTATE i tipus compartits i funcions integrades de `db/pg/*`.

## Estructura dels mòduls

- `pg_err`: `PgDiag` és la càrrega útil de diagnòstic de la línia de PostgreSQL, amb un alias cap al `anydb_base::SqlDiag` compartit.
- `pg_err_gen`: constants SQLSTATE generades, noms de condicions i plantilles de missatges; exposa externament `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` i `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` manté els OID de `pg_type` i els OID d'arrays, i és l'única font de numeració de tipus de PostgreSQL de tot l'entorn de treball.
- `pg_type`: `PgTypeMeta` proporciona de manera unificada l'`oid`, el `typname`, el `typlen`, el `typalign`, el `typbyval`, el `typarray` i el `typelem` de cada tipus, i també ofereix el mapament de noms de tipus d'extensió i la resolució de noms de tipus.
- `builtin`: llista completa de noms de funcions integrades, accessible conjuntament pel vinculador, el desparsejador i el diccionari `pg_proc`.

## Característiques

Per defecte, no hi ha cap característica activada. `errmsg-lookup` només s'activa quan una eina o les proves necessiten cercar inversament les plantilles de missatges de PostgreSQL a partir de SQLSTATE; les imatges de producció no porten aquesta taula per defecte:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadades de tipus

`OidMap` i `PgTypeMeta` són compartits per `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` i `db/pg/sysview`. Les línies del catàleg `pg_type`, el `typlen` de la descripció de línia i les declaracions de tipus d'extensió de la replicació lògica prenen els valors d'aquí, per evitar que cada capa mantingui la seva pròpia taula numèrica.

Les extensions de tipus cobreixen `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` i `clob`; els OID tant dels escalars com dels arrays unidimensionals es troben dins del rang reservat posterior a `OidMap::EXT_BASE`.
