# anydb_pg_engine

Innebygd PostgreSQL 19-motor. Den integrerer kataloger, økter, DDL, DML, rutiner, sekundærtilstand og logisk replikering i en statisk modul drevet av en linjeprotokollserver.

## Problemer som løses

PostgreSQLs eksekveringsstabel er betydelig større enn selve linjeprotokollen. Å blande motor og protokollserver i samme applikasjonslagscrate tvinger også andre motorer til å lenke denne parseren og eksekutoren, noe som fører til at applikasjonslaget stadig vokser og blir vanskelig å auditere.

Denne crate-en beholder bare PostgreSQL-motordelen:

- Katalogpersistens, organisering av kataloger og hurtigbuffer for deskriptorer
- Økteksekvering: komplett `parser -> plan -> exec -> sysview -> gen`-pipeline
- DDL, DML, partisjonering, indekser, triggere og PL/pgSQL-rutiner
- Sekundærtilstand (HNSW, GIN, fulltekst-søk, spill-over)
- Toveis logisk replikering og verten for pluginutvidelser

Protokolluavhengige Keyspace, abonnementer på katalogendringer, GC og konfigurasjon kommer fra [`anydb_runtime`](https://crates.io/crates/anydb_runtime); linjeprotokollserveren kommer fra `anydb_pg_server`.

## Bruk

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` kobles til ekte organisasjonsautentisering, innkommende replikering, `pgoutput`-utgående og linjeprotokollservertyper; applikasjonslaget kan registrere dem direkte – uten stubbkode.

## Funksjoner

- Ingen funksjoner aktivert: motorkjernen
- `mock`: Aktiverer innebygd TiKV/PD-emulator for testing og feilsøking på én node
- `pg_abi`: kobler til den native C-utvidelsesverten
- `builtin_all` og de enkelte utvidelsesfunksjonene (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Aktiverer innebygde utvidelser

`mock` utelates i publiseringsbygg.
