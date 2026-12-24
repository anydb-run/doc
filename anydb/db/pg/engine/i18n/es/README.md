# anydb_pg_engine

Motor PostgreSQL 19 embebido. Integra directorios, sesiones, DDL, DML, rutinas, estado secundario y replicación lógica en un único módulo estático impulsado por un servidor de protocolo de línea.

## Problemas resueltos

La pila de ejecución de PostgreSQL es mucho más extensa que el propio protocolo de línea. Mezclar el motor con el servidor de protocolo en el mismo crate de la capa de aplicación obligaría a otros motores a enlazar también con este analizador y ejecutor, lo que provocaría un crecimiento continuo de la capa de aplicación y dificultaría su auditoría.

Este crate solo conserva la parte del motor PostgreSQL:

- Persistencia de directorios, organización de directorios y caché de descriptores
- Ejecución de sesiones: el flujo completo `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, particiones, índices, disparadores y rutinas PL/pgSQL
- Estado secundario (HNSW, GIN, búsqueda de texto completo, volcado)
- Replicación lógica bidireccional y el host de extensiones de complementos

El Keyspace independiente del protocolo, la suscripción a cambios de directorio, la recolección de basura y la configuración provienen de [`anydb_runtime`](https://crates.io/crates/anydb_runtime); el servidor de protocolo de línea proviene de `anydb_pg_server`.

## Uso

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` se conecta a la autenticación real de la organización, la replicación entrante, la salida mediante `pgoutput` y los tipos de servidor de protocolo de línea; la capa de aplicación puede registrarlo directamente, sin necesidad de código de relleno.

## Características

- Ninguna característica habilitada: núcleo del motor
- `mock`: habilita el simulador embebido de TiKV/PD para pruebas y depuración en un único nodo
- `pg_abi`: enlaza el host de extensiones C nativo
- `builtin_all` y las distintas características de extensión independientes (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): habilita las extensiones integradas

`mock` se excluye en las compilaciones de lanzamiento.
