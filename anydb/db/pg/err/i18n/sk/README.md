# anydb_pg_err

Diagnostika PostgreSQL 19, adresár SQLSTATE a metadáta typov a zabudovaných funkcií zdieľaných v `db/pg/*`.

## Štruktúra modulov

- `pg_err`: `PgDiag` je diagnostická záťaž linky PostgreSQL; aliasom na zdieľaný `anydb_base::SqlDiag`.
- `pg_err_gen`: generované konštanty SQLSTATE, názvy podmienok a šablóny správ; sprístupňuje `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` a `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` udržiava OID typov a polí z `pg_type`; jediný zdroj číselných identifikátorov typov PostgreSQL pre celé pracovné prostredie.
- `pg_type`: `PgTypeMeta` jednotne poskytuje pre každý typ hodnoty `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` a `typelem`, pričom zároveň zabezpečuje mapovanie rozšírených názvov typov a ich rezolúciu.
- `builtin`: úplný zoznam názvov zabudovaných funkcií, ktorý spoločne využívajú väzba, deparsovač a slovník `pg_proc`.

## Funkcionality

Predvolene nie je aktivovaná žiadna funkcionálnosť. `errmsg-lookup` sa zapne iba vtedy, keď nástroj alebo test potrebuje podľa SQLSTATE vyhľadať šablónu správy PostgreSQL; produkčné verzie ju predvolene neobsahujú:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadáta typov

`OidMap` a `PgTypeMeta` zdieľajú `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` a `db/pg/sysview`. Riadky adresára `pg_type`, hodnoty `typlen` v popisoch riadkov aj oznámenia rozšírených typov pri logickom kopírovaní čerpajú údaje odtiaľto, aby každá vrstva nemusela udržiavať vlastnú tabuľku číselných hodnôt.

Rozšírené typy zahŕňajú `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` a `clob`; OID skalárov aj jednorozmerných polí patria do rezervovaného rozsahu za `OidMap::EXT_BASE`.
