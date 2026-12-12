# anydb_pg_err

PostgreSQL 19 diagnostika, SQLSTATE katalogas ir bendrinami tipų bei įdiegtųjų funkcijų metaduomenys iš `db/pg/*`.

## Modulių struktūra

- `pg_err`: `PgDiag` yra PostgreSQL linijos diagnostikos naudingoji apkrova, aliasas į bendrinamą `anydb_base::SqlDiag`.
- `pg_err_gen`: generuojamos SQLSTATE konstantos, sąlygų pavadinimai ir pranešimų šablonai; viešai pateikiamos `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` ir `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` prižiūri `pg_type` OID ir masyvų OID – visa darbo srityje vienintelis PostgreSQL tipų numeravimo šaltinis.
- `pg_type`: `PgTypeMeta` vienodai pateikia kiekvieno tipo `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` ir `typelem`, taip pat užtikrina papildomų tipų pavadinimų atitikmenis ir tipų pavadinimų analizę.
- `builtin`: išsamus įdiegtųjų funkcijų pavadinimų sąrašas, kurį bendrai naudoja surišėjas, atvirkštinis parseris ir `pg_proc` žodynas.

## Savybės

Numatytosios savybės tuščios. `errmsg-lookup` įjungiamas tik tada, kai įrankiui arba testui reikia pagal SQLSTATE atvirkščiai ieškoti PostgreSQL pranešimo šablono; gamybos instancijoje šis žodynas pagal nutylėjimą neįtraukiamas:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tipų metaduomenys

`OidMap` ir `PgTypeMeta` bendrai naudojami moduliuose `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` ir `db/pg/sysview`. `pg_type` katalogo eilutės, eilučių aprašų `typlen` ir logiškojo kopijavimo papildomų tipų deklaracijos – viskas semama iš čia, kad kiekvienas lygis neprivalėtų atskirai prižiūrėti savo skaičių lentelės.

Papildomi tipai apima `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ir `clob`; skaliarinių tipų ir vienmačių masyvų OID patenka į rezervuotą intervalą po `OidMap::EXT_BASE`.
