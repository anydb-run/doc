# anydb_pg_err

PostgreSQL 19 diagnostika, SQLSTATE katalogas ir bendrinamos tipų bei įdiegtųjų funkcijų metaduomenys kataloge `db/pg/*`.

## Modulių struktūra

- `pg_err`: `PgDiag` – PostgreSQL ryšių diagnostikos duomenų paketas, prilygintas bendrojo naudojimo `anydb_base::SqlDiag`.
- `pg_err_gen`: Generuojamos SQLSTATE konstantos, sąlygų pavadinimai ir pranešimų šablonai; pateikia `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` ir `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` saugo OID ir masyvų OID iš `pg_type`, būdamas vienintelis PostgreSQL tipų numerių šaltinis visoje darbo srityje.
- `pg_type`: `PgTypeMeta` vienodai pateikia kiekvieno tipo `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` ir `typelem`, taip pat siūlo papildomų tipų pavadinimų atitikmenis ir tipų pavadinimų nustatymą.
- `builtin`: Pilnas įdiegtųjų funkcijų pavadinimų registras, bendrinamas surišejo, deparse ir `pg_proc` žodyno.

## Funkcijos

Pagal numatytuosius nustatymus jokia funkcija nėra įjungta. `errmsg-lookup` įjungiamas tik tada, kai įrankiui ar testui reikia atvirkštinės PostgreSQL pranešimų šablonų paieškos pagal SQLSTATE; gamybiniai vaizdai pagal numatytuosius nustatymus šios lentelės neturi:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tipų metaduomenys

`OidMap` ir `PgTypeMeta` bendrina `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` ir `db/pg/sysview`. `pg_type` katalogo eilučių ir eilučių aprašų `typlen` vertės, taip pat loginio replikavimo papildomų tipų pranešimai, gaunami iš čia, kad kiekvienas sluoksnis neprivalėtų išlaikyti savo skaitinės lentelės.

Papildomi tipai apima `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ir `clob`. Tiek skaliarinių, tiek vienmačių masyvų OID patenka į rezervuotą intervalą po `OidMap::EXT_BASE`.
