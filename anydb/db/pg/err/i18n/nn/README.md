# anydb_pg_err

PostgreSQL 19-diagnostikk, SQLSTATE-katalogen, og metadataa for delte typar og innebygde funksjonar under `db/pg/*`.

## Modulstruktur

- `pg_err`: `PgDiag` er diagnostikkinnhaldet for PostgreSQL-tilkoplingar, med alias til den delte `anydb_base::SqlDiag`.
- `pg_err_gen`: Genererte SQLSTATE-konstantar, vilkårsnamn og meldingsskjem; eksponerer `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` og `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` held oversikt over OID-ane og array-OID-ane frå `pg_type`, og fungerer som den einaste kjelda til PostgreSQL-typenummer i heile arbeidsområdet.
- `pg_type`: `PgTypeMeta` gir uniformt tilgang til `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` og `typelem` for kvar type, og tilbyr òg namnemappingar for utvidingstypar og oppløysing av typenamn.
- `builtin`: Eit fullstendig register over namn på innebygde funksjonar, delt mellom binderen, deparsaren og `pg_proc`-ordlista.

## Funksjonar

Ingen funksjonar er aktiverte som standard. `errmsg-lookup` blir berre aktivert når eit verktøy eller ein test treng å slå opp PostgreSQL-meldingsskjem ved hjelp av SQLSTATE; produksjonsversjonar inneheld ikkje denne tabellen som standard:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Type-metadata

`OidMap` og `PgTypeMeta` blir delte mellom `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` og `db/pg/sysview`. `typlen`-verdiane i katalogradene og radbeskrivingane i `pg_type`, i tillegg til kunngjeringar av utvidingstypar for logisk replikering, blir alle henta herfrå for å unngå at kvart lag må halde ved lag sin eigen numeriske tabell.

Utvidingstypar omfattar `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` og `clob`. OID-ane for både skalarar og éindimensjonale arrayar ligg innanfor det reserverte området etter `OidMap::EXT_BASE`.
