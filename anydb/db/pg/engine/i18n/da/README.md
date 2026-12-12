# anydb_pg_engine

In-process PostgreSQL 19-motor. Den samler kataloger, sessioner, DDL, DML, rutiner, L2-tilstand og logisk replikering til statiske moduler, som kan drives af en wire-protokolserver.

## Hvilket problem løser den?

PostgreSQLs eksekveringsstak er langt større end wire-protokollen selv. At blande motor og protokollserver i én applikationslags-pakke tvinger andre motorer til at linke denne parser og eksekutor, og får applikationslaget til at vokse til det er svært at gennemgå.

Denne crate beholder kun PostgreSQL-motordelen:

- Katalogpersistens, lejer-kataloger og deskriptor-cache
- Sessionseksekvering af hele kæden `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partitionering, indekser, triggere og PL/pgSQL-rutiner
- L2-tilstand (HNSW, GIN, fuldtextsøgning, spill)
- Tovejs logisk replikering og vært for pluginudvidelser

Protokoluafhængig Keyspace, abonnementer på katalogændringer, GC og konfiguration stammer fra [`anydb_runtime`](https://crates.io/crates/anydb_runtime); wire-protokolserveren stammer fra `anydb_pg_server`.

## Sådan bruges den

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` binder ægte lejer-godkendelse, indgående replikering, `pgoutput`-udgående og wire-protokolserver-typen; applikationslaget registrerer den direkte uden behov for placeholder-implementeringer.

## Funktioner

- Ingen funktioner: selve motoren
- `mock`: Aktiverer en TiKV/PD-emulator i processen til test og fejlfinding på én maskine
- `pg_abi`: Lænker til værten for native C-udvidelser
- `builtin_all` og individuelle udvidelsesfunktioner (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Aktiverer indbyggede udvidelser

`mock` medtages ikke i releases.
