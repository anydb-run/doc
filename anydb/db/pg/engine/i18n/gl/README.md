# anydb_pg_engine

Motor PostgreSQL 19 integrado. Integra directorios, sesións, DDL, DML, rutinas, estado secundario e replicación lóxica nun único módulo estático impulsado por un servidor de protocolos de liña.

## Problema resolto

A pila de execución de PostgreSQL é moito máis ampla ca o propio protocolo de liña. Mesclar o motor co servidor do protocolo no mesmo crate da capa de aplicación obrigaría tamén outros motores a enlazar con este analizador e executor, facendo que a capa de aplicación medrase continuamente e se volvese difícil de auditar.

Este crate só conserva a parte do motor PostgreSQL:

- Persistencia de directorios, organización de directorios e caché de descritores
- Execución de sesións: fluxo completo `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, particións, índices, disparadores e rutinas PL/pgSQL
- Estado secundario (HNSW, GIN, busca de texto completo, volcado)
- Replicación lóxica bidireccional e o anfitrión de extensións de complementos

O Keyspace independente do protocolo, as subscricións a cambios de directorio, a GC e a configuración proceden de [`anydb_runtime`](https://crates.io/crates/anydb_runtime); o servidor de protocolos de liña procede de `anydb_pg_server`.

## Uso

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` conecta a autenticación organizativa real, a replicación entrante, a saída mediante `pgoutput` e os tipos de servidor de protocolos de liña; a capa de aplicación pode rexistralo directamente, sen necesidade de código de enchufe.

## Funcionalidades

- Sen ningunha característica activada: núcleo do motor
- `mock`: activa o simulador integrado de TiKV/PD para probas e depuración nun único nodo
- `pg_abi`: enlaza o anfitrión de extensións C nativo
- `builtin_all` e as características de extensión independentes (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): activa as extensións integradas

`mock` exclúese nas compilacións de publicación.
