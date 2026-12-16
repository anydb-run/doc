# anydb_pg_err

PostgreSQL 19-diagnostiek, die SQLSTATE-katalogus en die gedeelde tipe- en ingeboude funksiemeta-data onder `db/pg/*`.

## Modulestruktuur

- `pg_err`: `PgDiag` is die diagnostiese data vir PostgreSQL-verbindinge, gealiasseer na die gedeelde `anydb_base::SqlDiag`.
- `pg_err_gen`: Gegenereerde SQLSTATE-konstantes, voorwaardename en boodskapsjablone; maak `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` en `lookup_errmsg_sqlstate` beskikbaar.
- `oid`: `OidMap` handhaaf die OIDs en reeks-OIDs uit `pg_type` en dien as die enkele bron van PostgreSQL-tipegetalle oor die hele werkruimte.
- `pg_type`: `PgTypeMeta` verskaf eenvormig elke tipe se `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` en `typelem`, en bied ook uitbreidingstipe-naamtoewysings en tipe-naamoplossing.
- `builtin`: 'n Volledige register van ingeboude funksienaame, wat deur die binders, deparser en `pg_proc`-woordeboek gedeel word.

## Kenmerke

Geen kenmerke word verstek ingeskakel nie. `errmsg-lookup` word slegs ingeskakel wanneer 'n hulpmiddel of toets PostgreSQL-boodskapsjablone volgens SQLSTATE moet terugsoek; produksie-afbeeldings bevat hierdie tabel nie verstek nie:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tipedata

`OidMap` en `PgTypeMeta` word gedeel deur `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` en `db/pg/sysview`. Die `typlen`-waardes in die `pg_type`-katalogusreeë en reeksbeskrywings, asook uitbreidingstipe-aankondigings vir logiese replikasie, word almal hieruit verkry om te voorkom dat elke laag sy eie getalletafel handhaaf.

Uitbreidingstipes dek `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` en `clob`. Die OIDs vir beide skalêre en eendimensionele reekse val binne die voorafbeslote reeks ná `OidMap::EXT_BASE`.
