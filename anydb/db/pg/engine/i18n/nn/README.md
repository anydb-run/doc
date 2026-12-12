# anydb_pg_engine

PostgreSQL 19-motor i prosessen. Han set katalogar, økter, DDL, DML, rutinar, L2-tilstand og logisk replikering saman til ein statisk modul som kan drivast av ein linjeprotokollserver.

## Kva problem løyser han?

PostgreSQL-utføringsstakken er langt større enn sjølve linjeprotokollen. Dersom ein blander motor og protokollserver i eitt applikasjonslagspakke, blir andre motorar tvinga til å lenke til denne parsaren og utføraren, og applikasjonslaget blir så stort at det er vanskeleg å granske.

Denne crate-en held berre på PostgreSQL-motordelen:

- Katalogpersistens, leigetakarkatalogar og deskriptorcache
- Øktutføring over heile kjeda `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partisjonering, indeksar, triggerar og PL/pgSQL-rutinar
- L2-tilstand (HNSW, GIN, fulltekstsøking, overskriving)
- Tovegss logisk replikering og pluginutvidingsvertskap

Protokolluavhengig Keyspace, abonnement på katalogendringar, GC og konfigurasjon kjem frå [`anydb_runtime`](https://crates.io/crates/anydb_runtime); linjeprotokollserveren kjem frå `anydb_pg_server`.

## Bruksmåte

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` bind verkeleg leigetakarautentisering, innkommande replikering, utgåande `pgoutput` og linjeprotokollservertypar, og applikasjonslaget registrerer det direkte utan placeholder-implementasjonar.

## Funksjonar

- Ingen funksjonar: sjølve motoren
- `mock`: Aktiverer ein TiKV/PD-emulator i prosessen for testing og feilsøking på éin maskin
- `pg_abi`: Lenkjer opphavleg C-utvidingsvertskap
- `builtin_all` og individuelle utvidingsfunksjonar (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Aktiverer innebygde utvidingar

`mock` blir ikkje teken med i releasbygget.
