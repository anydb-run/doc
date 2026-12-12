# anydb_pg_engine

Motor PostgreSQL 19 integrado en el proceso. Combina directorios, sesiones, DDL, DML, rutinas, estado de capa 2 y replicación lógica en módulos estáticos que pueden ser impulsados por un servidor de protocolo de línea.

## Qué problema resuelve

La pila de ejecución de PostgreSQL es mucho más grande que el propio protocolo de línea. Mezclar el motor con el servidor de protocolo en un único paquete de capa de aplicación obliga a otros motores a enlazar con este analizador y ejecutor, además de inflar la capa de aplicación hasta hacerla difícil de revisar.

Este crate solo conserva la parte del motor PostgreSQL:

- Persistencia de directorios, directorios de inquilinos y caché de descriptores
- Ejecución completa de sesiones a través de `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, particiones, índices, disparadores y rutinas PL/pgSQL
- Estado de capa 2 (HNSW, GIN, búsqueda de texto completo, volcado)
- Replicación lógica bidireccional y alojamiento de extensiones de complementos

Keyspace independiente del protocolo, suscripción a cambios de directorio, GC y configuración provienen de [`anydb_runtime`](https://crates.io/crates/anydb_runtime); el servidor de protocolo de línea proviene de `anydb_pg_server`.

## Modo de uso

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` vincula la autenticación real del inquilino, la replicación entrante, la salida mediante `pgoutput` y el tipo de servidor de protocolo de línea; la capa de aplicación lo registra directamente, sin necesidad de implementaciones de marcador de posición.

## Características

- Característica vacía: el motor en sí
- `mock`: activa el simulador integrado de TiKV/PD para pruebas y depuración en una sola máquina
- `pg_abi`: enlaza con el alojamiento nativo de extensiones en C
- `builtin_all` y características de extensiones individuales (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): activa las extensiones integradas

`mock` no se incluye en las compilaciones de lanzamiento.
