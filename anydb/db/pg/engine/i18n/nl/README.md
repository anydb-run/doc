# anydb_pg_engine

In-proces PostgreSQL 19-engine. Deze module combineert catalogus, sessie, DDL, DML, routines, second-tier state en logische replicatie tot een statische module die wordt aangestuurd door de wire-protocolserver.

## Het probleem dat het oplost

De uitvoeringsstack van PostgreSQL is aanzienlijk groter dan het wire-protocol zelf. Door de engine en de protocolserver in één application-layer-crate te combineren, worden andere engines gedwongen deze parser en executor te linken, waardoor de application layer zo opzwellt dat deze moeilijk te auditen is.

Deze crate behoudt uitsluitend het PostgreSQL-enginegedeelte:

- Cataloguspersistentie, org-catalogus en descriptorcache
- Sessie-uitvoering: de volledige `parser -> plan -> exec -> sysview -> gen`-pipeline
- DDL, DML, partitieverdeling, indexen, triggers en PL/pgSQL-routines
- Second-tier state (HNSW, GIN, full-text search, spill)
- Bidirectionele logische replicatie en de plugin-uitbreidingshost

Protocol-agnostische Keyspace, cataloguswijzigingssubscriptie, GC en configuratie zijn afkomstig van [`anydb_runtime`](https://crates.io/crates/anydb_runtime); de wire-protocolserver is afkomstig van `anydb_pg_server`.

## Gebruik

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` verbindt echte org-authenticatie, inkomende replicatie, `pgoutput`-uitgaande replicatie en wire-protocolserver-types; de application layer registreert deze rechtstreeks — er zijn geen placeholder-stubs vereist.

## Functies

- Geen functies ingeschakeld: de enginekern
- `mock`: schakelt een in-proces TiKV/PD-simulator in voor testen en single-node-debugging
- `pg_abi`: linkt de native C-uitbreidingshost
- `builtin_all` en individuele uitbreidingsfuncties (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): schakelen ingebouwde uitbreidingen in

`mock` is uitgesloten van release-builds.
