# anydb_pg_engine

Indlejret PostgreSQL 19-motor. Den integrerer kataloger, sessioner, DDL, DML, rutiner, sekundær tilstand og logisk replikering i én statisk modul drevet af en linjeprotokolserver.

## Problemer der løses

PostgreSQLs eksekveringsstak er langt større end selve linjeprotokollen. At blande motor og protokolserver i samme applikationslags crate tvinger andre motorer til ligeledes at linke denne parser og eksekverer, hvilket får applikationslaget til konstant at vokse og blive svært at revidere.

Denne crate bevarer kun PostgreSQL-motordelen:

- Katalogpersistens, organisering af kataloger og cache af deskriptorer
- Sessionseksekvering: den komplette `parser -> plan -> exec -> sysview -> gen`-pipeline
- DDL, DML, partitionering, indeksering, triggere og PL/pgSQL-rutiner
- Sekundær tilstand (HNSW, GIN, fuldtextsøgning, spild)
- Bidirektionel logisk replikering og pluginudvidelseshosten

Protokoluafhængig keyspace, abonnement på katalogændringer, GC og konfiguration stammer fra [`anydb_runtime`](https://crates.io/crates/anydb_runtime); linjeprotokolserveren stammer fra `anydb_pg_server`.

## Brug

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` forvolder ægte organisationsautentificering, indgående replikering, `pgoutput`-udgående og linjeprotokolservertyper; applikationslaget kan registrere dem direkte — uden placeholder-stubkode.

## Funktioner

- Ingen features aktiveret: motorens kerne
- `mock`: aktiverer en indlejret TiKV/PD-simulator til test og fejlfinding på én node
- `pg_abi`: linker den native C-udvidelseshost
- `builtin_all` samt de enkelte udvidelsesfeatures (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): aktiverer indbyggede udvidelser

`mock` udelades i release-bygninger.
