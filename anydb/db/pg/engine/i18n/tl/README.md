# anydb_pg_engine

In-prosesong PostgreSQL 19 engine. Pinagsasama-sama nito ang directory, session, DDL, DML, routine, layer-2 state, at logical replication sa mga static module na maaaring patakbuhin ng line-protocol server.

## Anong problema ang nilulutas nito

Ang execution stack ng PostgreSQL ay malaki na kaysa sa line protocol mismo. Ang pagsasama ng engine at protocol server sa iisang application-layer package ay magpipilit sa ibang engine na i-link ang parser at executor na ito, at magpapalaki rin sa application layer hanggang sa maging mahirap itong suriin.

Pinapanatili lang ng crate na ito ang bahagi ng PostgreSQL engine:

- Directory persistence, tenant directory, at descriptor cache
- Buong execution chain ng session: `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partitioning, index, trigger, at mga PL/pgSQL routine
- Layer-2 state (HNSW, GIN, full-text search, spill)
- Dual-way logical replication at host para sa mga plugin extension

Ang protocol-agnostic na Keyspace, directory-change subscription, GC, at configuration ay mula sa [`anydb_runtime`](https://crates.io/crates/anydb_runtime); ang line-protocol server ay mula sa `anydb_pg_server`.

## Paano gamitin

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

Ang `PgModule` ay nagba-bind sa tunay na tenant authentication, inbound replication, `pgoutput` outbound, at uri ng line-protocol server; direktang ire-rehistro ito ng application layer nang hindi nangangailangan ng placeholder implementation.

## Mga feature

- Walang feature: ang mismong engine
- `mock`: I-enable ang in-process TiKV/PD simulator para sa testing at single-node debugging
- `pg_abi`: I-link ang native C extension host
- `builtin_all` at mga indibidwal na extension feature (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): I-enable ang mga built-in na extension

Hindi isasama ang `mock` sa release build.
