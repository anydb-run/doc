# anydb_pg_engine

Innebygd PostgreSQL 19-motor. Den samler katalog, økt, DDL, DML, rutiner, sekundærtilstand og logisk replikering i en statisk modul som drives av serveren for trådprotokollen.

## Problemet den løser

PostgreSQLs eksekveringsstabel er langt større enn selve trådprotokollen. Å blande motoren og protokollserveren i én enkelt applikasjonslagskiste tvinger andre motorer til å koble til denne parseren og eksekutoren, og blåser opp applikasjonslaget til det blir vanskelig å auditere.

Denne kisten beholder bare PostgreSQL-motordelen:

- Katalogpersistens, org-katalog og deskriptorcache
- Økt-eksekvering: hele røret `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partisjonering, indekser, triggere og PL/pgSQL-rutiner
- Sekundærtilstand (HNSW, GIN, fulltekstsøk, spill)
- Toveis logisk replikering og verten for pluginutvidelser

Protokollagnostisk Keyspace, abonnement på katalogendringer, GC og konfigurasjon kommer fra [`anydb_runtime`](https://crates.io/crates/anydb_runtime); serveren for trådprotokollen kommer fra `anydb_pg_server`.

## Bruk

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` kobler opp ekte org-autentisering, innkommende replikering, `pgoutput`-utgående og typer for trådprotokollserver; applikasjonslaget registrerer den direkte – ingen plassholder-stubber kreves.

## Funksjoner

- Ingen funksjoner aktivert: motorkjernen
- `mock`: aktiverer en innebygd TiKV/PD-simulator for testing og feilsøking på én node
- `pg_abi`: kobler til den native C-utvidelsesverten
- `builtin_all` og individuelle utvidelsesfunksjoner (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): aktiver innebygde utvidelser

`mock` utelates fra releasbygg.
