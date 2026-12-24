# anydb_pg_err

PostgreSQL 19-diagnose-inligting, die SQLSTATE-katalogus, asook die gedeelde tipes en metadata van ingeboude funksies onder `db/pg/*`.

## Modulestruktuur

- `pg_err`: `PgDiag` is die diagnose-laaivrag vir 'n PostgreSQL-verbinding en word ook as die gedeelde `anydb_base::SqlDiag` aangedui.
- `pg_err_gen`: Genereer SQLSTATE-konstantes, voorwaardename en boodskapsjablone; verskaf `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` en `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` handhaaf OID's en array-OID's uit `pg_type` as die enigste bron vir PostgreSQL-tipekoderings deur die hele werkruimte.
- `pg_type`: `PgTypeMeta` verskaf eenvormig vir elke tipe die `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` en `typelem`, asook die oordrag van uitgebreide tipes se name en die ontleding van tipes se name.
- `builtin`: 'n Volledige register van ingeboude funksienames, gedeel deur die binder, ontparker en die `pg_proc`-woordeboek.

## Funksies

Geen funksie word standaard geaktiveer nie. `errmsg-lookup` word slegs geaktiveer wanneer 'n hulpmiddel of toets omgekeerd volgens SQLSTATE na 'n PostgreSQL-boodskapsjabloon moet soek; produksie-afbeeldings bevat hierdie tabel standaard nie:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tipedata

`OidMap` en `PgTypeMeta` word gedeel deur `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` en `db/pg/sysview`. Die `typlen`-waardes in die `pg_type`-katalogusreekse en reeksbeskrywings, asook die uitgebreide tipeverklarings vir logiese replikasie, word almal hieruit verkry om te voorkom dat elke laag 'n eie getalletafel moet handhaaf.

Uitgebreide tipes sluit `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` en `clob` in. Die OID's vir skalêre waardes en eendimensionele arrays val almal binne die voorbehoude reeks ná `OidMap::EXT_BASE`.
