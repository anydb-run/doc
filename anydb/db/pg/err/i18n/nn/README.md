# anydb_pg_err

Diagnostikkinformasjon for PostgreSQL 19, SQLSTATE-katalogen og metadata om delte typar og innebygde funksjonar under `db/pg/*`.

## Modulstruktur

- `pg_err`: `PgDiag` er diagnostikklasta for PostgreSQL-tilkoplingar, med aliaset den delte `anydb_base::SqlDiag`.
- `pg_err_gen`: Genererte SQLSTATE-konstantar, vilkårnamn og meldingsskjema; tilbyr `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` og `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` held oversikt over OID-ar og array-OID-ar frå `pg_type` og fungerer som den einaste kjelda til PostgreSQL-typenummer i heile arbeidsområdet.
- `pg_type`: `PgTypeMeta` gir uniform tilgang til `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` og `typelem` for kvar type, samt kartlegging av utvida typenamn og namneløysing for typar.
- `builtin`: Ei fullstendig registerliste over namn på innebygde funksjonar, delt mellom bindaren, antiparsaren og `pg_proc`-ordboka.

## Funksjonar

Ingen funksjonar er aktiverte som standard. `errmsg-lookup` blir berre aktivert når eit verktøy eller ein test treng å slå opp PostgreSQL-meldingsskjema ut frå SQLSTATE; produksjonsavbildingar inneheld som standard ikkje denne tabellen:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Type-metadata

`OidMap` og `PgTypeMeta` blir delte av `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` og `db/pg/sysview`. Verdiane for `typlen` i katalogradene og radskildringane for `pg_type`, samt deklarasjonar av utvida typar frå logisk replikering, kjem alle herfrå, slik at kvar lag ikkje treng å halde ved ein eigen numerisk tabell.

Utvida typar omfattar `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` og `clob`. OID-ar for både skalarar og eindimensjonale array ligg i det reserverte området etter `OidMap::EXT_BASE`.
