# anydb_pg_engine

Motor PostgreSQL 19 dins del procés. Assembla el directori, les sessions, el DDL, el DML, les rutines, l'estat de segon nivell i la replicació lògica en mòduls estàtics que pot impulsar un servidor de protocol de línia.

## Quin problema resol?

La pila d'execució de PostgreSQL és molt més gran que el protocol de línia mateix. Mesclar el motor amb el servidor de protocol dins d'un únic paquet de capa d'aplicació obliga altres motors a enllaçar amb aquest analitzador i executor, i fa que la capa d'aplicació es torni tan voluminosa que resulta difícil de revisar.

Aquest crate només conserva la part del motor PostgreSQL:

- Persistència del directori, directoris de locataris i memòria cau de descriptors
- Execució completa de sessions segons el flux `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, particions, índexs, disparadors i rutines PL/pgSQL
- Estat de segon nivell (HNSW, GIN, cerca de text complet i desbordament)
- Replicació lògica bidireccional i allotjament d'extensions de complements

El Keyspace independent del protocol, la subscripció als canvis del directori, la GC i la configuració provenen de [`anydb_runtime`](https://crates.io/crates/anydb_runtime); el servidor de protocol de línia prové de `anydb_pg_server`.

## Com utilitzar-lo

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` vincula l'autenticació real del locatari, la replicació entrant, la sortida mitjançant `pgoutput` i el tipus de servidor de protocol de línia; la capa d'aplicació el registra directament, sense necessitat d'implementacions fictícies.

## Funcionalitats

- Funcionalitat buida: el motor mateix
- `mock`: activa l'emulador TiKV/PD dins del procés, per a proves i depuració en una sola màquina
- `pg_abi`: enllaça amb l'allotjament d'extensions C natives
- `builtin_all` i funcionalitats d'extensions individuals (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): activen les extensions integrades

`mock` no s'inclou en les compilacions de publicació.
