# anydb_pg_engine

Motor PostgreSQL 19 integrat. Combina el catàleg, la sessió, DDL, DML, rutines, l'estat de segona capa i la replicació lògica en un mòdul estàtic gestionat pel servidor de protocol de xarxa.

## El problema que resol

L'entorn d'execució de PostgreSQL és molt més gran que el protocol de xarxa mateix. Combinar el motor i el servidor de protocol en un únic crat de la capa d'aplicació obliga altres motors a enllaçar aquest analitzador i executor, i infla la capa d'aplicació fins a fer-ne difícil l'auditoria.

Aquest crat només conserva la part del motor PostgreSQL:

- Persistència del catàleg, catàleg d'organització i memòria cau de descriptors
- Execució de sessions: tota la cadena `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, particionament, índexs, desencadenants i rutines PL/pgSQL
- Estat de segona capa (HNSW, GIN, cerca de text complet, desbordament)
- Replicació lògica bidireccional i l'amfitrió d'extensions de connectors

Keyspace independent del protocol, subscripció a canvis del catàleg, GC i configuració provenen de [`anydb_runtime`](https://crates.io/crates/anydb_runtime); el servidor de protocol de xarxa prové de `anydb_pg_server`.

## Ús

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` configura l'autenticació real d'organització, la replicació entrant, la sortida `pgoutput` i els tipus de servidor de protocol de xarxa; la capa d'aplicació el registra directament, sense necessitat d'esquelets ficticis.

## Funcionalitats

- Sense cap funcionalitat activada: nucli del motor
- `mock`: activa un simulador TiKV/PD integrat per a proves i depuració en un únic node
- `pg_abi`: enllaça l'amfitió d'extensions C natiu
- `builtin_all` i funcionalitats d'extensions individuals (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): activen les extensions integrades

`mock` s'exclou de les compilacions de publicació.
