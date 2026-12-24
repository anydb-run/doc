# anydb_pg_err

Diagnostické informácie PostgreSQL 19, adresár SQLSTATE a metadáta zdieľaných typov a zabudovaných funkcií v priečinku `db/pg/*`.

## Štruktúra modulu

- `pg_err`: `PgDiag` predstavuje diagnostickú záťaž pripojenia PostgreSQL a je aliasom zdieľaného `anydb_base::SqlDiag`.
- `pg_err_gen`: Generuje konštanty SQLSTATE, názvy podmienok a šablóny správ; poskytuje `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` a `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` udržiava OID aj pole OID z `pg_type` ako jediný zdroj čísel typov PostgreSQL v celom pracovnom priestore.
- `pg_type`: `PgTypeMeta` jednotne poskytuje pre každý typ hodnoty `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` a `typelem`, ako aj mapovanie názvov rozšírených typov a ich rozlišovanie.
- `builtin`: Úplný register názvov zabudovaných funkcií, ktorý zdieľajú väzba, reverzný analyzátor a slovník `pg_proc`.

## Funkcionality

Predvolene nie je aktivovaná žiadna funkcionalita. `errmsg-lookup` sa aktivuje iba vtedy, keď nástroj alebo test potrebuje pomocou SQLSTATE spätne vyhľadať šablónu správy PostgreSQL; produkčné obrazy ju predvolene neobsahujú:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadáta typov

`OidMap` a `PgTypeMeta` zdieľajú `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` a `db/pg/sysview`. Hodnoty `typlen` v priečinkových riadkoch `pg_type` a v popisoch riadkov, ako aj vyhlásenia rozšírených typov pri logickej replikácii, pochádzajú práve odtiaľto, aby každá vrstva nemusela samostatne udržiavať vlastnú tabuľku číselných hodnôt.

Medzi rozšírené typy patria `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` a `clob`. OID skalárov aj jednorozmerných polí sa nachádzajú v rezervovanom rozsahu za `OidMap::EXT_BASE`.
