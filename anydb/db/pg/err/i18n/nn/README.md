# anydb_pg_err

PostgreSQL 19-diagnostikk, SQLSTATE-katalogen og metadata om delte typar og innebygde funksjonar i `db/pg/*`.

## Modulstruktur

- `pg_err`: `PgDiag` er diagnostikklast for PostgreSQL-tilkoplingar og er eit alias for den delte `anydb_base::SqlDiag`.
- `pg_err_gen`: Genererte SQLSTATE-konstantar, vilkårnamn og meldingsskjema; eksponerer `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` og `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` held oversikt over OID-ar og array-OID-ar frå `pg_type` og er den einaste kjelda til PostgreSQL-typenummer i heile arbeidsområdet.
- `pg_type`: `PgTypeMeta` gir uniformt `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` og `typelem` for kvar type, og handterer òg kartlegging av utvidingstypenamn og oppklaring av typenamn.
- `builtin`: Fullstendig liste over namn på innebygde funksjonar, til felles oppslag for bindaren, avparseren og `pg_proc`-ordboka.

## Eigenskapar

Standard eigenskapar er tom. `errmsg-lookup` blir berre aktivert når eit verktøy eller ein test treng å slå opp PostgreSQL-meldingsskjema ut frå SQLSTATE. Produksjonsavbildingar inneheld ikkje denne tabellen som standard:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadata om typar

`OidMap` og `PgTypeMeta` blir delte mellom `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` og `db/pg/sysview`. Katalogrekkjer i `pg_type`, `typlen` i rekkjebeskrivingar og kunngjeringar om utvidingstypar for logisk replikering hentar alle verdiar herfrå, slik at ingen lag skal halde ved like ein eigen numerisk tabell.

Utvidingstypar omfattar `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` og `clob`. OID-ar for både skalarar og eindimensjonale arrayar ligg i det reserverte området etter `OidMap::EXT_BASE`.
