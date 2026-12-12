# anydb_pg_engine

PostgreSQL 19-motor i prosessen. Den setter sammen kataloger, økter, DDL, DML, rutiner, L2-tilstand og logisk replikering til statiske moduler som kan drives av en linjeprotokollserver.

## Hvilke problemer løser den?

Kjørestakken til PostgreSQL er langt større enn selve linjeprotokollen. Å blande motoren og protokollserveren i én applikasjonslagspakke tvinger andre motorer til å koble til denne parseren og dette kjøremiljøet, samtidig som applikasjonslaget vokser til det blir vanskelig å granske.

Denne crate-en beholder kun PostgreSQL-motordelen:

- Katalogpersistens, leierkataloger og deskriptorhurtigbuffer
- Full kjede for øktkjøring: `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partisjonering, indekser, triggere og PL/pgSQL-rutiner
- L2-tilstand (HNSW, GIN, fulltekstsøk, spilling)
- Toveis logisk replikering og vertskap for pluginutvidelser

Protokolluavhengige Keyspace, abonnementer på katalogendringer, GC og konfigurasjon kommer fra [`anydb_runtime`](https://crates.io/crates/anydb_runtime); linjeprotokollserveren kommer fra `anydb_pg_server`.

## Slik brukes den

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` kobler til ekte leierautentisering, innkommende replikering, `pgoutput`-utgående kommunikasjon og type for linjeprotokollserver. Applikasjonslaget registrerer den direkte, uten behov for placeholder-implementasjoner.

## Funksjoner

- Ingen funksjoner: selve motoren
- `mock`: Aktiverer en TiKV/PD-emulator i prosessen, for testing og feilsøking på én maskin
- `pg_abi`: Kobler til vertskap for native C-utvidelser
- `builtin_all` og individuelle utvidelsesfunksjoner (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Aktiverer innebygde utvidelser

`mock` inkluderes ikke i publiseringsbygg.
