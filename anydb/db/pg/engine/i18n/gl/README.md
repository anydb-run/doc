# anydb_pg_engine

Motor de PostgreSQL 19 dentro do proceso. Agrupa o catálogo, as sesións, DDL, DML, rutinas, estado de segundo nivel e a réplica lóxica nun módulo estático que pode ser impulsado por un servidor de protocolo en liña.

## Que problema resolve

A pila de execución de PostgreSQL é moito maior que o propio protocolo en liña. Mezclar o motor co servidor de protocolo nun só paquete de capa de aplicación obrigaría a outros motores a enlazar este conxunto de analisador e executor, e faría que a capa de aplicación se inflase ata ser difícil de revisar.

Este crate só conserva a parte do motor de PostgreSQL:

- Persistencia do catálogo, catálogos de inquilino e caché de descritores
- Execución da sesión por todo o camiño: `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, particións, índices, disparadores e rutinas PL/pgSQL
- Estado de segundo nivel (HNSW, GIN, busca en texto completo, desbordamento)
- Réplica lóxica bidireccional e hóspede de extensións de enchufe

A Keyspace independente de protocolo, a suscripción a cambios no catálogo, o GC e a configuración proceden de [`anydb_runtime`](https://crates.io/crates/anydb_runtime); o servidor de protocolo en liña procede de `anydb_pg_server`.

## Modo de uso

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` enlaza a autenticación real de inquilino, a réplica de entrada, `pgoutput` de saída e o tipo de servidor de protocolo en liña; a capa de aplicación rexístrase directamente, sen necesidade de implementación de comodín.

## Características

- Característica baleira: o propio motor
- `mock`: activa o simulador de TiKV/PD dentro do proceso, para probas e depuración en un só nodo
- `pg_abi`: enlaza o hóspede de extensións nativas en C
- `builtin_all` e características de extensión individual (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): activan as extensións integradas

`mock` non se inclúe na compilación de publicación.
