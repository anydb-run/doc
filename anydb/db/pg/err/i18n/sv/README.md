# anydb_pg_err

Diagnostiska meddelanden för PostgreSQL 19, SQLSTATE-katalogen samt delad typ- och inbyggd funktions-metadata under `db/pg/*`.

## Modulstruktur

- `pg_err`: `PgDiag` är den diagnostiska lasten för PostgreSQL-anslutningar, med aliaset den delade `anydb_base::SqlDiag`.
- `pg_err_gen`: Genererade SQLSTATE-konstanter, villkorsnamn och meddelandemallar; tillhandahåller `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` och `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` underhåller OID och array-OID från `pg_type` och är den enda källan för PostgreSQL-typnummer i hela arbetsområdet.
- `pg_type`: `PgTypeMeta` tillhandahåller enhetligt `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` och `typelem` för varje typ, samt mappning av utökade typnamn och namnupplösning för typer.
- `builtin`: Fullständig registerlista över inbyggda funktionsnamn, delad av bindaren, deparsern och `pg_proc`-ordlistan.

## Funktioner

Inga funktioner är aktiverade som standard. `errmsg-lookup` aktiveras endast när ett verktyg eller test behöver slå upp PostgreSQL-meddelandemallar baklänges via SQLSTATE; produktionsavbilder inkluderar inte denna tabell som standard:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Typmetadata

`OidMap` och `PgTypeMeta` delas av `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` och `db/pg/sysview`. Värdena för `typlen` i katalograder och radbeskrivningar för `pg_type`, liksom deklarationer av utökade typer för logisk replikering, hämtas alla härifrån för att undvika att varje lager underhåller egna numeriska tabeller.

Utökade typer inkluderar `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` och `clob`. OID för skalärer och endimensionella arrayer ligger alla inom det reserverade intervallet efter `OidMap::EXT_BASE`.
