# anydb_pg_err

PostgreSQL 19-diagnostik, SQLSTATE-katalogen samt metadata för delade typer och inbyggda funktioner under `db/pg/*`.

## Modulstruktur

- `pg_err`: `PgDiag` är det diagnostiska nyttolastobjektet för PostgreSQL-anslutningar och är aliaserat till den delade `anydb_base::SqlDiag`.
- `pg_err_gen`: Genererade SQLSTATE-konstanter, villkorsnamn och meddelandemallar; exponerar `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` och `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` hanterar OIDs och array-OIDs från `pg_type` och fungerar som den enda källan till PostgreSQL-typnummer i hela arbetsytan.
- `pg_type`: `PgTypeMeta` tillhandahåller enhetligt varje typs `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` och `typelem`, samt erbjuder mappningar för utökningstypnamn och upplösning av typnamn.
- `builtin`: Ett komplett register över inbyggda funktionsnamn, som delas av bindaren, avparsern och `pg_proc`-ordlistan.

## Funktioner

Inga funktioner är aktiverade som standard. `errmsg-lookup` aktiveras endast när ett verktyg eller en test behöver slå upp PostgreSQL-meddelandemallar baklänges med SQLSTATE; produktionsversioner inkluderar inte denna tabell som standard:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Typmetadata

`OidMap` och `PgTypeMeta` delas av `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` och `db/pg/sysview`. `typlen`-värdena i rader och radbeskrivningar i `pg_type`-katalogen, liksom tillkännagivanden av utökningstyper för logisk replikering, hämtas alla härifrån för att undvika att varje lager underhåller sin egen numeriska tabell.

Utökningstyper omfattar `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` och `clob`. OIDs för både skalärer och endimensionella arrayer ligger inom det reserverade intervallet efter `OidMap::EXT_BASE`.
