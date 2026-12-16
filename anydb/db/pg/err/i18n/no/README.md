# anydb_pg_err

PostgreSQL 19-diagnostikk, SQLSTATE-katalogen og delte metadata for typer og innebygde funksjoner under `db/pg/*`.

## Modulstruktur

- `pg_err`: `PgDiag` er diagnostikklasten for PostgreSQL-tilkoblinger, aliasset til den delte `anydb_base::SqlDiag`.
- `pg_err_gen`: Genererte SQLSTATE-konstanter, betingelsesnavn og meldingssjablonger; eksponerer `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` og `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` vedlikeholder OID-ene og array-OID-ene fra `pg_type` og fungerer som den eneste kilden til PostgreSQL-typenumre i hele arbeidsområdet.
- `pg_type`: `PgTypeMeta` gir enhetlig tilgang til hver types `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` og `typelem`, og tilbyr dessuten kartlegging av utvidelsestypers navn og oppløsning av typenavn.
- `builtin`: Et komplett register over navn på innebygde funksjoner, delt mellom binderen, avparseren og `pg_proc`-ordboken.

## Funksjoner

Ingen funksjoner er aktivert som standard. `errmsg-lookup` aktiveres bare når et verktøy eller en test trenger å slå opp PostgreSQL-meldingssjablonger baklengs via SQLSTATE; produksjonsbilder inneholder ikke denne tabellen som standard:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Type-metadata

`OidMap` og `PgTypeMeta` deles av `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` og `db/pg/sysview`. `typlen`-verdiene i katalogradene og radbeskrivelsene i `pg_type`, samt kunngjøringer av utvidelsestyper for logisk replikering, hentes alle herfra for å unngå at hvert lag vedlikeholder sin egen numeriske tabell.

Utvidelsestyper omfatter `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` og `clob`. OID-ene for både skalarer og endimensjonale arrayer ligger innenfor det reserverte området etter `OidMap::EXT_BASE`.
