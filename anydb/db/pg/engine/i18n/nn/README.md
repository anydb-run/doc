# anydb_pg_engine

Innprosess PostgreSQL 19-motor. Han set saman katalog, økt, DDL, DML, rutinar, sekundærtilstand og logisk replikering til ein statisk modul styrt av wire-protokollserveren.

## Problemet han løyser

Utføringssstakken til PostgreSQL er mykje større enn sjølve wire-protokollen. Å blande motoren og protokollserveren i éin og same applikasjonslagskiste tvingar andre motorar til å lenkje til denne parsaren og utføraren, og svulmar opp applikasjonslaget til det blir vanskeleg å granske.

Denne kista beheld berre PostgreSQL-motordelen:

- Katalogvedvaring, organisasjonskatalog og deskriptor-cache
- Øktutføring: heile røyrleidningen `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partisjonering, indeksar, triggerar og PL/pgSQL-rutinar
- Sekundærtilstand (HNSW, GIN, fulltekstsøking, spill)
- To-vegs logisk replikering og verten for pluginutvidingar

Protokolluavhengig Keyspace, abonnement på katalogendringar, GC og konfigurasjon kjem frå [`anydb_runtime`](https://crates.io/crates/anydb_runtime); wire-protokollserveren kjem frå `anydb_pg_server`.

## Bruk

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` koplar opp reell organisasjonsautentisering, innkomande replikering, `pgoutput`-utgåande og typar for wire-protokollserver; applikasjonslaget registrerer han direkte—ingen plasshaldarstubb trengst.

## Funksjonar

- Ingen funksjonar aktiverte: motorkjernen
- `mock`: aktiverer ein innprosess TiKV/PD-simulator for testing og feilsøking på éin node
- `pg_abi`: lenkjer til den native C-utvidingsverten
- `builtin_all` og individuelle utvidingsfunksjonar (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): aktiverer innebygde utvidingar

`mock` er utelaten frå releasbygg.
