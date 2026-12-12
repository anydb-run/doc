# anydb_pg_engine

Inomprocess-motor för PostgreSQL 19. Den sätter ihop kataloger, sessioner, DDL, DML, rutiner, lager-2-tillstånd och logisk replikering till statiska moduler som kan drivas av en linjeprotokollserver.

## Vilket problem löser den?

PostgreSQLs exekveringsstack är betydligt större än själva linjeprotokollet. Att blanda motor och protokollserver i ett enda applikationslager tvingar andra motorer att länka till parser och exekutor, och sväller applikationslagret till svårgranskad omfång.

Denna crate innehåller endast PostgreSQL-motordelen:

- Katalogpersistens, hyresgästkataloger och deskriptorcachning
- Sessionsexekvering av hela kedjan `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partitionering, index, triggare och PL/pgSQL-rutiner
- Lager-2-tillstånd (HNSW, GIN, fulltextsökning, spillning)
- Tvåvägs logisk replikering och värdmiljö för pluginut tillägg

Protokolloberoende Keyspace, prenumerationer på katalogändringar, GC och konfiguration kommer från [`anydb_runtime`](https://crates.io/crates/anydb_runtime); linjeprotokollservern kommer från `anydb_pg_server`.

## Användning

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` binder till verklig hyresgästanteckning, inkommande replikering, `pgoutput`-utgående och linjeprotokollservertypen; applikationslagret registrerar den direkt utan platshållarimplementationer.

## Funktioner

- Inga funktioner: motorn i sig
- `mock`: Aktiverar en inomprocess-simulator för TiKV/PD för testning och felsökning på en enskild maskin
- `pg_abi`: Länkar till värdmiljö för nativa C-tillägg
- `builtin_all` och enskilda tilläggsfunktioner (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Aktiverar inbyggda tillägg

`mock` inkluderas inte i releasabyggen.
