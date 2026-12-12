# anydb_pg_err

Diagnostikk for PostgreSQL 19, SQLSTATE-katalogen samt felles type- og innebygd funksjonsmetadata i `db/pg/*`.

## Modulstruktur

- `pg_err`: `PgDiag` er en PostgreSQL-tilkoblingsdiagnostikkbody og er et alias for den delte `anydb_base::SqlDiag`.
- `pg_err_gen`: Genererte SQLSTATE-konstanter, betingelsesnavn og meldingsskabeloner. Eksponerer `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` og `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` vedlikeholder OID-ene og array-OID-ene fra `pg_type` og er den eneste kilden til PostgreSQL-typenumre i hele arbeidsområdet.
- `pg_type`: `PgTypeMeta` gir enhetlig tilgang til `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` og `typelem` for hver type, samt kartlegging av utvidede typenavn og oppløsning av typenavn.
- `builtin`: En fullstendig liste over innebygde funksjonsnavn, som binderen, avparseren og `pg_proc`-ordboken kan slå opp i sammen.

## Funksjonalitet

Standardfunksjonaliteten er tom. `errmsg-lookup` aktiveres bare når et verktøy eller en test trenger å slå opp PostgreSQL-meldingsskabeloner ut fra SQLSTATE. Produksjonsbilder inkluderer ikke denne tabellen som standard:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Type-metadata

`OidMap` og `PgTypeMeta` deles av `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` og `db/pg/sysview`. Rekker i `pg_type`-katalogen, `typlen` i rekkebeskrivelsene og kunngjøringer av utvidede typer for logisk replikering hentes alle herfra, slik at hvert lag slipper å vedlikeholde sin egen numeriske tabell.

Utvidede typer dekker `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` og `clob`. OID-ene for både skalartyper og endimensjonale array ligger i det reserverte området etter `OidMap::EXT_BASE`.
