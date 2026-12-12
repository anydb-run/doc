# anydb_pg_err

PostgreSQL 19-diagnostiek, die SQLSTATE-katalogus, asook die gedeelde tipe- en ingeboude-funksiemetadata onder `db/pg/*`.

## Modulestruktuur

- `pg_err`: `PgDiag` is die PostgreSQL-lyn-diagnose-uitsending en word na die gedeelde `anydb_base::SqlDiag` gealiasseer.
- `pg_err_gen`: Genereerde SQLSTATE-konstantes, voorwaardename en boodskapsjablone; stel `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` en `lookup_errmsg_sqlstate` buite beskikbaar.
- `oid`: `OidMap` handhaaf die OID's en array-OID's van `pg_type`, en is die enigste bron van PostgreSQL-tipekoderings vir die hele werkruimte.
- `pg_type`: `PgTypeMeta` verskaf eenvormig elke tipe se `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` en `typelem`, en bied addisionele tipe-naammappery en tipe-naamontleding.
- `builtin`: Die volledige lys van ingeboude funksienames, wat deur die binder, die ontparser en die `pg_proc`-woordeboek saam geraadpleeg word.

## Kenmerke

Die verstekkenmerke is leeg. `errmsg-lookup` word slegs geaktiveer wanneer 'n hulpmiddel of toets PostgreSQL-boodskapsjablone volgens SQLSTATE moet opsoek; produksie-afbeeldings bevat hierdie tabel verstek nie:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tipesmetadata

`OidMap` en `PgTypeMeta` word gedeel deur `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` en `db/pg/sysview`. Die `typlen`-waardes in `pg_type`-katalogusreëls, -beskrywings, asook die uitgebreide tipe-aankondigings vir logiese replikasie word almal hieruit verkry, sodat elke laag nie sy eie nommertabel hoef te handhaaf nie.

Uitgebreide tipe dek `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` en `clob`. Die OID's van skalêre waardes en eendimensionele arrays val almal binne die voorafbeslote gebied ná `OidMap::EXT_BASE`.
