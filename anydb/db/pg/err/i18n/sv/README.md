# anydb_pg_err

PostgreSQL 19-diagnostik, SQLSTATE-katalog samt metadata för delade typer och inbyggda funktioner i `db/pg/*`.

## Modulstruktur

- `pg_err`: `PgDiag` är en diagnostikpayload för PostgreSQL-anslutningar, alias för den delade `anydb_base::SqlDiag`.
- `pg_err_gen`: Genererade SQLSTATE-konstanter, villkorsnamn och meddelandemallar. Exponerar `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` och `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` hanterar OID:er för `pg_type` samt array-OID:er och är den enda källan till PostgreSQL-typnummer i hela arbetsytan.
- `pg_type`: `PgTypeMeta` tillhandahåller enhetligt för varje typ: `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` och `typelem`, samt mappning av utökade typnamn och typnamnsresolution.
- `builtin`: Komplett lista över inbyggda funktionsnamn, tillgänglig för bindaren, avparsern och `pg_proc`-ordlistan.

## Funktioner

Standardfunktionerna är tomma. `errmsg-lookup` aktiveras endast när ett verktyg eller en testmiljö behöver slå upp PostgreSQL-meddelandemallar utifrån SQLSTATE. Produktionsavbilder inkluderar inte denna tabell som standard:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Typmetadata

`OidMap` och `PgTypeMeta` delas av `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` och `db/pg/sysview`. Rader i `pg_type`-katalogen, `typlen` i radbeskrivningar samt tillkännagivanden av utökade typer vid logisk replikering hämtas alla härifrån, så att inget lager behöver underhålla en egen numerisk tabell.

Utökade typer omfattar `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` och `clob`. OID:er för både skalärer och endimensionella arrayer ligger inom det reserverade intervallet efter `OidMap::EXT_BASE`.
