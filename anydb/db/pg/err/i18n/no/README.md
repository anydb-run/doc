# anydb_pg_err

PostgreSQL 19 diagnostisk informasjon, SQLSTATE-katalog, samt delte typer og innebygd funksjonsmetadata under `db/pg/*`.

## Modulstruktur

- `pg_err`: `PgDiag` er det diagnostiske datainnholdet for en PostgreSQL-kobling, en alias for den delte `anydb_base::SqlDiag`.
- `pg_err_gen`: genererte SQLSTATE-konstanter, vilkårsnavn og meldingsmal; stiller til rådighet `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` og `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` vedlikeholder OID-er og array-OID-er fra `pg_type`, og fungerer som den eneste kilde til PostgreSQL type-ID-er i hele arbeidsplassen.
- `pg_type`: `PgTypeMeta` gir en samlet oversikt over hver types `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` og `typelem`, samt mapping for utvidede typenavner og utleding av typenavner.
- `builtin`: fullstendig register over innebygde funksjonsnavn, delt mellom binder, deparser og `pg_proc`-ordboken.

## Funksjoner

Ingen funksjoner er aktivert som standard. `errmsg-lookup` aktiveres kun når verktøy eller tester må slå opp PostgreSQL-meldingsmal ved omvendt SQLSTATE-oppslag; produktjonsbilder inneholder som standard ikke dette tabellet:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Type-metadata

`OidMap` og `PgTypeMeta` deles av `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` og `db/pg/sysview`. `typlen`-verdier i `pg_type`-kataloglinjer og røbeskrivelinger, samt utvidede typedeclarasjoner for logisk replikering, stammer alle herfra, for å unngå at hvert lag vedlikeholder sine egne verditabeller.

Utvidede typer inkluderer `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` og `clob`. OID for skalarer og eindimensjonale arrayer ligger innenfor det reserverte området etter `OidMap::EXT_BASE`.
