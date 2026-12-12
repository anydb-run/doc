# anydb_pg_err

PostgreSQL 19 diagnostika, SQLSTATE katalogs, kā arī `db/pg/*` kopīgotie tipi un iebūvēto funkciju metadati.

## Moduļu struktūra

- `pg_err`: `PgDiag` ir PostgreSQL kanāla diagnostikas slodze, kas ir sinonīms kopīgajam `anydb_base::SqlDiag`.
- `pg_err_gen`: ģenerē SQLSTATE konstantes, nosacījumu nosaukumus un ziņojumu veidnes, eksportējot `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` un `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` uztur `pg_type` OID un masīvu OID; tā ir vienīgā PostgreSQL tipu numuru avota vieta visā darba telpā.
- `pg_type`: `PgTypeMeta` vienoti norāda katra tipa `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` un `typelem`, kā arī nodrošina paplašinājuma tipu nosaukumu kartēšanu un tipu nosaukumu analīzi.
- `builtin`: iebūvēto funkciju nosaukumu pilnais saraksts, ko kopīgi meklē bindētājs, pretanalizētājs un `pg_proc` vārdnīca.

## Funkcionalitātes

Noklusējuma funkcionalitātes ir tukšas. `errmsg-lookup` tiek aktivizēta tikai tad, ja rīkam vai testam nepieciešams pēc SQLSTATE pretmeklēt PostgreSQL ziņojuma veidni; ražošanas attēlos šī tabula noklusējuma nav iekļauta:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tipu metadati

`OidMap` un `PgTypeMeta` kopīgi izmanto `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` un `db/pg/sysview`. `pg_type` kataloga rindu, rindu aprakstu `typlen` un loģiskās kopēšanas paplašinājuma tipu paziņojumus vērtības ņem no šejienes, lai katrais slānis neuzturētu atsevišķu skaitļu tabulu.

Paplašinājuma tipi aptver `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` un `clob`; gan skaitlisko vērtību, gan viendimensionālo masīvu OID atrodas rezervētajā diapazonā pēc `OidMap::EXT_BASE`.
