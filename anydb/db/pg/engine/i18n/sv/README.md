# anydb_pg_engine

Inbäddad PostgreSQL 19-motor. Den integrerar kataloger, sessioner, DDL, DML, rutiner, sekundära tillstånd och logisk replikering i en statisk modul som drivs av en linjeprotokollserver.

## Problem som löses

PostgreSQLs exekveringsstack är betydligt större än själva linjeprotokollet. Att blanda motorn med protokollservern i samma applikationslager tvingar även andra motorer att länka till denna parser och exekverare, vilket leder till att applikationslagret ständigt växer och blir svårt att granska.

Denna crate behåller endast PostgreSQL-motorns delar:

- Katalogpersistens, organisering av kataloger och cachelagring av deskriptorer
- Sessionsexekvering: en komplett pipeline med `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partitionering, index, triggers samt PL/pgSQL-rutiner
- Sekundära tillstånd (HNSW, GIN, fulltextsökning, spillning)
- Bidirektionell logisk replikering och värd för plugin-tillägg

Protokolloberoende Keyspace, prenumerationer på katalogändringar, GC och konfiguration kommer från [`anydb_runtime`](https://crates.io/crates/anydb_runtime); linjeprotokollservern kommer från `anydb_pg_server`.

## Användning

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` ansluter till verklig organisationsautentisering, inkommande replikering, `pgoutput`-utgående samt linjeprotokollservertyper; applikationslagret kan registrera direkt – utan behov av platshållarkod.

## Funktioner

- Inga funktioner aktiverade: motorns kärna
- `mock`: aktiverar inbäddade TiKV/PD-emulatorer för testning och felsökning på en enda nod
- `pg_abi`: länkar den inbyggda C-värden för tillägg
- `builtin_all` samt de enskilda utökningsfunktionerna (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): aktiverar inbyggda utökningar

`mock` exkluderas i release-byggen.
