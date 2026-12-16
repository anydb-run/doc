# anydb_pg_err

PostgreSQL 19 diagnostika, SQLSTATE direktorija un kopīgie tipu un iebūvēto funkciju metadati zem `db/pg/*`.

## Moduļa struktūra

- `pg_err`: `PgDiag` ir diagnostikas saturs PostgreSQL savienojumiem, sasaistīts ar kopīgo `anydb_base::SqlDiag`.
- `pg_err_gen`: Ģenerēti SQLSTATE konstantes, nosacījumu nosaukumi un ziņojumu veidnes; nodrošina `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` un `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` uztur OIDs un masīvu OIDs no `pg_type`, kalpo kā vienīgais PostgreSQL tipu numuru avots visā darba telpā.
- `pg_type`: `PgTypeMeta` vienmērīgi nodrošina katra tipa `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` un `typelem`, vienlaikus piedāvājot paplašinājuma tipu nosaukumu kartējumus un tipu nosaukumu atrisināšanu.
- `builtin`: Pilnīgs iebūvēto funkciju nosaukumu reģistrs, kopīgs ar binderi, deparseri un `pg_proc` vārdnīcu.

## Funkcijas

Nekādas funkcijas nav aktivizētas pēc noklusējuma. `errmsg-lookup` tiek aktivizēta tikai tad, ja rīkam vai testam nepieciešama atgrieztā meklēšana PostgreSQL ziņojumu veidnēm pēc SQLSTATE; produkcijas attēli pēc noklusējuma nesatur šo tabulu:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tipu metadati

`OidMap` un `PgTypeMeta` ir kopīgi ar `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` un `db/pg/sysview`. `typlen` vērtības `pg_type` direktorijas rindās un rindu aprakstos, kā arī paplašinājuma tipu paziņojumi loģiskajai replikācijai, visi ņemti no šejienes, lai izvairītos no katra slāņa sava skaitliskā tabula uzturēšanas.

Paplašinājuma tipi aptver `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` un `clob`. OIDs gan skalāriem, gan viendimensionāliem masīviem ietilpst rezervētajā diapazonā pēc `OidMap::EXT_BASE`.
