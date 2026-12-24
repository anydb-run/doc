# anydb_pg_err

PostgreSQL 19 diagnostikas informācija, SQLSTATE katalogs un koplietotie tipi un iebūvēto funkciju metadati zem `db/pg/*`.

## Moduļa struktūra

- `pg_err`: `PgDiag` ir PostgreSQL savienojuma diagnostikas slodze, kuras aliases ir koplietotais `anydb_base::SqlDiag`.
- `pg_err_gen`: ģenerētas SQLSTATE konstantes, nosacījumu nosaukumi un ziņojumu veidnes; nodrošina `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` un `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` uztur no `pg_type` iegūtos OID un masīvu OID, kalpojot par vienīgo PostgreSQL tipu numuru avotu visā darba telpā.
- `pg_type`: `PgTypeMeta` vienotā veidā nodrošina katra tipa `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` un `typelem`, kā arī paplašināto tipu nosaukumu kartēšanu un tipu nosaukumu analīzi.
- `builtin`: pilnīgs iebūvēto funkciju nosaukumu reģistrs, ko koplieto bindētājs, pretanalizētājs un `pg_proc` vārdnīca.

## Funkcijas

Pēc noklusējuma nav iespējota neviena funkcija. `errmsg-lookup` tiek iespējota tikai tad, ja rīkam vai testam ir jāveic PostgreSQL ziņojumu veidņu pretmeklēšana pēc SQLSTATE; ražošanas attēlos šī tabula pēc noklusējuma nav iekļauta:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tipu metadati

`OidMap` un `PgTypeMeta` koplieto `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` un `db/pg/sysview`. `pg_type` kataloga rindu un rindu aprakstu `typlen` vērtības, kā arī loģiskās kopēšanas paplašināto tipu deklarācijas tiek iegūtas no šejienes, lai izvairītos no skaitlisko tabulu uzturēšanas katrā slānī atsevišķi.

Paplašinātie tipi ietver `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` un `clob`. Gan skalāro, gan viendimensionālo masīvu OID atrodas rezervētajā diapazonā aiz `OidMap::EXT_BASE`.
