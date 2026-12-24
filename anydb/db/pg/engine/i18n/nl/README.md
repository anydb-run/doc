# anydb_pg_engine

Ingebedde PostgreSQL 19-engine. Deze integreert catalogi, sessies, DDL, DML, routines, secundaire staten en logische replicatie in één statische module, aangedreven door een line-protocolserver.

## Opgeloste problemen

De uitvoerstack van PostgreSQL is veel groter dan het line-protocol zelf. De engine en de protocolserver in dezelfde crate op applicatieniveau verpakken, dwingt andere engines om deze parser en executor eveneens te linken, waardoor de applicatielaag blijft groeien en lastig te auditen is.

Deze crate bevat uitsluitend het PostgreSQL-enginedeel:

- Catalogus-persistentie, catalogusorganisatie en descriptorcache
- Sessie-uitvoering: de volledige `parser -> plan -> exec -> sysview -> gen`-pipeline
- DDL, DML, partities, indexen, triggers en PL/pgSQL-routines
- Secundaire staten (HNSW, GIN, fulltext search, spilling)
- Bidirectionele logische replicatie en de plugin-uitbreidingshost

Protocolonafhankelijke Keyspace, abonnementen op cataloguswijzigingen, GC en configuratie afkomstig uit [`anydb_runtime`](https://crates.io/crates/anydb_runtime); de line-protocolserver afkomstig uit `anydb_pg_server`.

## Gebruik

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` integreert echte organisatie-authenticatie, inkomende replicatie, `pgoutput`-uitgaande data en line-protocolservertypen; de applicatielaag kan deze direct registreren — zonder stubcode.

## Functies

- Geen enkele feature ingeschakeld: de engine-kern
- `mock`: schakelt de ingebouwde TiKV/PD-simulator in voor testing en single-node-debugging
- `pg_abi`: linkt de native C-uitbreidingshost
- `builtin_all` en de afzonderlijke extensiefeatures (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): schakelt ingebouwde extensies in

`mock` wordt uitgesloten in release-builds.
