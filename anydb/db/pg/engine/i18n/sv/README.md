# anydb_pg_engine

In-process PostgreSQL 19-motor. Den samlar katalog, session, DDL, DML, rutiner, andra ordningens tillstånd och logisk replikering till en statisk modul som drivs av trådprotokollservern.

## Problemet den löser

PostgreSQLs exekveringsstack är betydligt större än själva trådprotokollet. Att blanda motorn och protokollservern i en enda applikationslager-komponent tvingar andra motorer att länka denna parser och exekverare, vilket sväller applikationslagret tills det blir svårt att granska.

Denna komponent behåller endast PostgreSQL-motorns del:

- Katalogpersistens, organisationskatalog och deskriptorcache
- Sessionsexekvering: hela pipeline `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partitionering, index, triggers och PL/pgSQL-rutiner
- Andra ordningens tillstånd (HNSW, GIN, fulltextsökning, spill)
- Bidirektionell logisk replikering och värd för plugin-tillägg

Protokolloberoende Keyspace, prenumeration på katalogändringar, GC och konfiguration kommer från [`anydb_runtime`](https://crates.io/crates/anydb_runtime); trådprotokollservern kommer från `anydb_pg_server`.

## Användning

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` kopplar upp verklig organisationsautentisering, inkommande replikering, `pgoutput`-utgående och trådprotokollservertyper; applikationslagret registrerar den direkt – inga platshållarstubs krävs.

## Funktioner

- Inga funktioner aktiverade: motorns kärna
- `mock`: aktiverar en in-process TiKV/PD-simulator för testning och felsökning på en enda nod
- `pg_abi`: länkar den inbyggda C-värden för tillägg
- `builtin_all` och enskilda tilläggsfunktioner (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): aktiverar inbyggda tillägg

`mock` exkluderas från releas-byggen.
