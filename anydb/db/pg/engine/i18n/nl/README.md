# anydb_pg_engine

In-proces PostgreSQL 19-engine. Het assembleert catalogi, sessies, DDL, DML, routines, state op niveau 2 en logische replicatie tot statische modules die door een line-protocolserver kunnen worden aangedreven.

## Welk probleem lost het op

De uitvoeringsstack van PostgreSQL is veel groter dan het line-protocol zelf. Engine en protocolserver in één applicatielaagpakket mengen, dwingt andere engines om deze parser en executor te linken en laat de applicatielaag zo opzwellen dat ze niet meer goed te reviewen is.

Deze crate behoudt alleen het PostgreSQL-enginedeel:

- Persistente catalogi, tenantcatalogi en descriptorcache
- Volledige sessie-uitvoeringsketen: `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partities, indexen, triggers en PL/pgSQL-routines
- State op niveau 2 (HNSW, GIN, full-text search, spilling)
- Tweerichtingslogische replicatie en plugin-extensie-host

Protocolonafhankelijke Keyspace, abonnementen op cataloguswijzigingen, GC en configuratie komen van [`anydb_runtime`](https://crates.io/crates/anydb_runtime); de line-protocolserver komt van `anydb_pg_server`.

## Gebruik

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` bindt echte tenant-authenticatie, inkomende replicatie, `pgoutput`-uitgaande verbindingen en het line-protocolservertype; de applicatielaag registreert deze direct, zonder placeholder-implementaties.

## Features

- Geen features: de engine zelf
- `mock`: schakelt een in-proces TiKV/PD-simulator in voor tests en debuggen op een enkele machine
- `pg_abi`: linkt naar de host voor native C-extensies
- `builtin_all` en afzonderlijke extensiefuncties (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): schakelt ingebouwde extensies in

`mock` wordt niet opgenomen in release-builds.
