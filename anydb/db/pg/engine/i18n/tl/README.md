# anydb_pg_engine

In-process na PostgreSQL 19 engine. Pinagsasama nito ang catalog, session, DDL, DML, mga routine, second-tier state, at logical replication sa isang static na module na pinapatakbo ng wire-protocol server.

## Ang Problema na Nilulutas Nito

Ang execution stack ng PostgreSQL ay malaki kaysa sa wire protocol mismo. Ang pagsasama ng engine at protocol server sa iisang application-layer crate ay nagpipilit sa ibang mga engine na i-link ang parser at executor na ito, at nagpapalaki sa application layer hanggang sa maging mahirap itong i-audit.

Pinapanatili lamang ng crate na ito ang bahagi ng PostgreSQL engine:

- Catalog persistence, org catalog, at descriptor cache
- Session execution: ang buong `parser -> plan -> exec -> sysview -> gen` pipeline
- DDL, DML, partitioning, mga index, triggers, at mga PL/pgSQL routine
- Second-tier state (HNSW, GIN, full-text search, spill)
- Bidirectional logical replication at ang plugin extension host

Ang protocol-agnostic na Keyspace, catalog change subscription, GC, at configuration ay mula sa [`anydb_runtime`](https://crates.io/crates/anydb_runtime); ang wire-protocol server ay mula sa `anydb_pg_server`.

## Paggamit

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

Ang `PgModule` ay nag-i-setup ng tunay na org authentication, inbound replication, `pgoutput` outbound, at mga uri ng wire-protocol server; direktang nirerehistro nito ang application layer—hindi kailangan ng mga placeholder stub.

## Mga Feature

- Walang feature na naka-enable: ang core ng engine
- `mock`: nag-e-enable ng in-process na TiKV/PD simulator para sa testing at single-node debugging
- `pg_abi`: ini-link ang native C extension host
- `builtin_all` at mga indibidwal na extension feature (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): nag-e-enable ng mga built-in extension

Ang `mock` ay hindi kasama sa mga release build.
