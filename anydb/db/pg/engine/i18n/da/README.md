# anydb_pg_engine

In-process PostgreSQL 19-motor. Den samler katalog, session, DDL, DML, rutiner, sekundær tilstand og logisk replikering i en statisk modul, der drives af wire-protokolserveren.

## Problemet, den løser

PostgreSQLs eksekveringsstak er langt større end selve wire-protokollen. Når motoren og protokolserveren blandes i ét applikationslags-crate, tvinges andre motorer til at linke denne parser og eksekverer, og applikationslaget blæses op, indtil det er svært at auditere.

Denne crate bevarer kun PostgreSQL-motordelen:

- Katalogpersistens, org-katalog og deskriptorcach
- Sessionseksekvering: hele pipelineen `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partitionering, indekser, triggers og PL/pgSQL-rutiner
- Sekundær tilstand (HNSW, GIN, fuldtekstsøgning, spill)
- Bidirektionel logisk replikering og pluginudvidelseshosten

Protokolagnostiske Keyspace, abonnement på katalogændringer, GC og konfiguration kommer fra [`anydb_runtime`](https://crates.io/crates/anydb_runtime); wire-protokolserveren kommer fra `anydb_pg_server`.

## Brug

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` kobler reel org-autentificering, indgående replikering, `pgoutput`-udgående og wire-protokolservertyper; applikationslaget registrerer den direkte—ingen placeholder-stubs er nødvendige.

## Funktioner

- Ingen funktioner aktiveret: motorens kerne
- `mock`: aktiverer en in-process TiKV/PD-simulator til test og fejlfinding på én node
- `pg_abi`: linker den native C-udvidelseshost
- `builtin_all` og individuelle udvidelsesfunktioner (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): aktiver indbyggede udvidelser

`mock` udelades fra release-bygninger.
