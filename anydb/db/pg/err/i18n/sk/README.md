# anydb_pg_err

Diagnostika PostgreSQL 19, adresár SQLSTATE a metadáta zdieľaných typov a vstavaných funkcií v priečinku `db/pg/*`.

## Štruktúra modulu

- `pg_err`: `PgDiag` predstavuje diagnostické údaje pre pripojenia PostgreSQL a je aliasom pre zdieľaný typ `anydb_base::SqlDiag`.
- `pg_err_gen`: Generované konštanty SQLSTATE, názvy podmienok a šablóny správ; poskytuje `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` a `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` udržiava OIDs a OIDs polí z `pg_type` a slúži ako jediný zdroj čísel typov PostgreSQL v celom pracovnom priestore.
- `pg_type`: `PgTypeMeta` jednotne poskytuje pre každý typ `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` a `typelem`, pričom ponúka aj mapovanie názvov rozšírených typov a riešenie názvov typov.
- `builtin`: Úplný register názvov vstavaných funkcií, ktorý zdieľajú väzba, deparsovač a slovník `pg_proc`.

## Funkcie

Žiadne funkcie nie sú predvolene povolené. `errmsg-lookup` sa aktivuje iba vtedy, keď nástroj alebo test potrebuje spätne vyhľadať šablóny správ PostgreSQL podľa SQLSTATE; produkčné verzie tento tabuľkový údaj predvolene neobsahujú:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadáta typov

`OidMap` a `PgTypeMeta` zdieľajú `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` a `db/pg/sysview`. Hodnoty `typlen` v riadkoch priečinka `pg_type` a popisoch riadkov, ako aj oznámenia rozšírených typov pre logickú replikáciu, pochádzajú všetky odtiaľto, aby každá vrstva nemusela udržiavať vlastnú tabuľku čísel.

Rozšírené typy zahŕňajú `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` a `clob`. OIDs skalárnych hodnôt aj jednorozmerných polí spadajú do rezervovaného rozsahu nasledujúceho po `OidMap::EXT_BASE`.
