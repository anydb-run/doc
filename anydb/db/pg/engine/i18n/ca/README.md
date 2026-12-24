# anydb_pg_engine

Motor PostgreSQL 19 integrat. Integra el directori, les sessions, el DDL, el DML, les rutines, l'estat secundari i la replicació lògica en un mòdul estàtic impulsat pel servidor del protocol de línies.

## Problemes que resol

La pila d'execució de PostgreSQL és molt més àmplia que el protocol de línies mateix. Mesclar el motor amb el servidor del protocol en el mateix crate de la capa d'aplicació obligaria també els altres motors a enllaçar-se amb aquest analitzador i executor, fet que faria créixer contínuament la capa d'aplicació i la faria difícil d'auditar.

Aquest crate només conserva la part del motor PostgreSQL:

- Persistència del directori, organització del directori i memòria cau de descriptors
- Execució de sessions: el canal complet `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, particions, índexs, disparadors i rutines PL/pgSQL
- Estat secundari (HNSW, GIN, cerca de text complet, descàrregues)
- Replicació lògica bidireccional i l'amfitrió d'extensions de connectors

El Keyspace independent del protocol, la subscripció als canvis del directori, la GC i la configuració provenen de [`anydb_runtime`](https://crates.io/crates/anydb_runtime); el servidor del protocol de línies prové de `anydb_pg_server`.

## Ús

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` incorpora autenticació d'organització real, replicació entrant, sortida mitjançant `pgoutput` i tipus de servidor del protocol de línies; la capa d'aplicació el pot registrar directament, sense necessitat de codi de marcador.

## Funcionalitats

- Sense cap característica activada: nucli del motor
- `mock`: activa l'emulador integrat de TiKV/PD per a proves i depuració en un únic node
- `pg_abi`: enllaça l'amfitió d'extensions C natiu
- `builtin_all` i les diverses extensions independents (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): activa les extensions integrades

`mock` s'exclou de les compilacions de publicació.
