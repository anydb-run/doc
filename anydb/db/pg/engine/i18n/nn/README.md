# anydb_pg_engine

Innebygd PostgreSQL 19-motor. Den integrerer katalogar, økter, DDL, DML, rutinar, sekundærstatus og logisk replikering i ein statisk modul driven av ein linjeprotokollserver.

## Problema som blir løyste

PostgreSQL-utføringstapet er mykje større enn sjølve linjeprotokollen. Dersom motoren og protokollserveren blir blanda inn i same applikasjonslagcrate, blir andre motorar òg tvinga til å kople til denne parsaren og utføraren, noko som gjer at applikasjonslaget stadig veks og blir vanskelegare å granske.

Denne crate-en inneheld berre PostgreSQL-motordelen:

- Varig lagring av katalogar, organisering av katalogar og hurtigbufring av deskriptorar
- Økteutføring: heile piperleiinga `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partisjonering, indeksar, triggerar og PL/pgSQL-rutinar
- Sekundærstatus (HNSW, GIN, fulltekstsøking og overskriving)
- To-vegs logisk replikering og verten for pluginutvidingar

Protokolluavhengige Keyspace, abonnement på katalogendringar, GC og konfigurasjon kjem frå [`anydb_runtime`](https://crates.io/crates/anydb_runtime); linjeprotokollserveren kjem frå `anydb_pg_server`.

## Bruk

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` koplar til reell organisasjonsautentisering, innkomande replikering, `pgoutput`-utgåande og typar linjeprotokollserverar; applikasjonslaget kan registrere direkte – utan stubbkode.

## Funksjonar

- Ingen funksjonar er aktiverte: motorkjernen
- `mock`: Aktiverer innebygde TiKV/PD-emulatorar for testing og feilsøking på éin node
- `pg_abi`: lenkjer til den native C-utvidingsverten
- `builtin_all` og kvar einskild utvidingsfunksjon (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Aktiverer innebygde utvidingar

`mock` blir utelaten i releasbygg.
