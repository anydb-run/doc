# anydb_pg_engine

Embedded PostgreSQL 19 engine. Pinagsasama nito ang catalog, session, DDL, DML, routine, secondary state, at logical replication sa isang static module na pinapatakbo ng wire protocol server.

## Mga problemang nasolusyonan

Ang execution stack ng PostgreSQL ay malaki kaysa sa wire protocol mismo. Ang paghahalo ng engine at protocol server sa iisang application-layer crate ay pipilitin sa ibang engine na i-link din ang parser at executor na ito, na magdudulot ng patuloy na paglaki ng application layer at magpapahirap sa pag-audit.

Pinapanatili lamang ng crate na ito ang bahagi ng PostgreSQL engine:

- Catalog persistence, pag-organisa ng catalog, at descriptor cache
- Session execution: kumpletong pipeline na `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partitioning, index, trigger, at mga PL/pgSQL routine
- Secondary state (HNSW, GIN, full-text search, spill)
- Bidirectional logical replication at ang plugin extension host

Ang protocol-agnostic na Keyspace, subscription sa mga pagbabago ng catalog, GC, at configuration ay mula sa [`anydb_runtime`](https://crates.io/crates/anydb_runtime); ang wire protocol server ay mula sa `anydb_pg_server`.

## Paggamit

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

Ang `PgModule` ay sumasakop sa tunay na organizational authentication, inbound replication, `pgoutput` outbound, at wire protocol server types; maaaring direktang irehistro ng application layer—hindi na kailangan ng placeholder stub code.

## Mga Feature

- Walang feature na naka-enable: engine core
- `mock`: Nag-e-enable ng embedded TiKV/PD simulator para sa testing at single-node debugging
- `pg_abi`: ini-link ang native C extension host
- `builtin_all` at ang mga indibidwal na extension feature (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Nag-e-enable ng mga built-in extension

Ang `mock` ay hindi isinasama sa release build.
