# anydb_pg_engine

Motor PostgreSQL 19 integrado. Combina el catálogo, la sesión, DDL, DML, rutinas, estado de segundo nivel y replicación lógica en un módulo estático impulsado por el servidor de protocolo de red.

## Problema que resuelve

La pila de ejecución de PostgreSQL es mucho más grande que el propio protocolo de red. Mezclar el motor y el servidor de protocolo en una única caja de la capa de aplicación obliga a otros motores a enlazar este analizador y ejecutor, e infla la capa de aplicación hasta el punto de dificultar su auditoría.

Esta caja conserva únicamente la parte del motor PostgreSQL:

- Persistencia del catálogo, catálogo de la organización y caché de descriptores
- Ejecución de sesiones: el flujo completo `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, particionamiento, índices, disparadores y rutinas PL/pgSQL
- Estado de segundo nivel (HNSW, GIN, búsqueda de texto completo, desbordamiento)
- Replicación lógica bidireccional y el host de extensiones de complementos

El Keyspace agnóstico al protocolo, la suscripción a cambios del catálogo, la recolección de basura y la configuración provienen de [`anydb_runtime`](https://crates.io/crates/anydb_runtime); el servidor de protocolo de red proviene de `anydb_pg_server`.

## Uso

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` configura la autenticación real de la organización, la replicación entrante, la salida `pgoutput` y los tipos de servidor de protocolo de red; la capa de aplicación lo registra directamente, sin necesidad de stubs de marcador de posición.

## Características

- Sin características activadas: el núcleo del motor
- `mock`: activa un simulador TiKV/PD integrado para pruebas y depuración en un solo nodo
- `pg_abi`: enlaza el host de extensiones C nativo
- `builtin_all` y características de extensiones individuales (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): activan las extensiones integradas

`mock` se excluye de las compilaciones de lanzamiento.
