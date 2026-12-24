# anydb_pg_err

PostgreSQL 19 diagnostinė informacija, SQLSTATE katalogas ir bendrinami tipai bei įdiegtųjų funkcijų metaduomenys kataloge `db/pg/*`.

## Modulių struktūra

- `pg_err`: `PgDiag` – tai PostgreSQL ryšio diagnostikos našta, kuri yra bendrinamo `anydb_base::SqlDiag` aliasas.
- `pg_err_gen`: generuojamos SQLSTATE konstantos, sąlygų pavadinimai ir pranešimų šablonai; pateikiami `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` ir `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` prižiūri iš `pg_type` kilančius OID ir masyvų OID, būdamas vienintelis PostgreSQL tipų numeracijos šaltinis visoje darbo srityje.
- `pg_type`: `PgTypeMeta` vienodai pateikia kiekvieno tipo `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` ir `typelem`, taip pat išplėstinių tipų pavadinimų atitikmenis ir tipų pavadinimų analizę.
- `builtin`: įdiegtųjų funkcijų pavadinimų pilnas registras, bendrinamas surišiklio, atvirkštinio analizatoriaus ir `pg_proc` žodyno.

## Funkcijos

Numatytuoju būdu jokie funkcionalumai neįjungiami. `errmsg-lookup` įjungiamas tik tada, kai įrankiui arba testui reikia atvirkštiniu SQLSTATE būdu rasti PostgreSQL pranešimo šabloną; gamybos vaizde šis lentelės duomenų rinkinys numatytai neįtraukiamas:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tipų metaduomenys

`OidMap` ir `PgTypeMeta` bendrinami modulių `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` ir `db/pg/sysview`. `pg_type` katalogo eilučių ir eilučių aprašų `typlen` vertės, taip pat loginio kopijavimo išplėstinių tipų deklaracijos, kilsta iš čia, kad kiekvienas lygis neatliktų atskiros skaitinės lentelės priežiūros.

Išplėstiniai tipai apima `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ir `clob`. Tiek skaliarinių, tiek vienmačių masyvų OID yra rezervuotame intervale po `OidMap::EXT_BASE`.
