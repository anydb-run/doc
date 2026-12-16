# anydb_pg_engine

Motor PostgreSQL 19 integrado. Combina o catálogo, a sesión, DDL, DML, as rutinas, o estado de segundo nivel e a replicación lóxica nun módulo estático impulsado polo servidor do protocolo de rede.

## O problema que resolve

A pila de execución de PostgreSQL é moito máis grande ca o propio protocolo de rede. Combinar o motor e o servidor do protocolo nunha única caixa da capa de aplicación obriga os demais motores a enlazar este analizador e executor, e inchan a capa de aplicación ata facer difícil a súa auditoría.

Esta caixa conserva unicamente a parte do motor PostgreSQL:

- Persistencia do catálogo, catálogo da organización e caché de descritores
- Execución de sesións: a canalización completa `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, particionamento, índices, activadores e rutinas PL/pgSQL
- Estado de segundo nivel (HNSW, GIN, busca de texto completo, volcado)
- Replicación lóxica bidireccional e o anfitrión de extensións de complementos

Keyspace independente do protocolo, subscrición a cambios do catálogo, GC e configuración proceden de [`anydb_runtime`](https://crates.io/crates/anydb_runtime); o servidor do protocolo de rede procede de `anydb_pg_server`.

## Uso

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` conecta a autenticación real da organización, a replicación entrante, a saída `pgoutput` e os tipos de servidor do protocolo de rede; a capa de aplicación rexístrao directamente, sen necesidade de simulacros.

## Funcionalidades

- Ningunha funcionalidade activada: o núcleo do motor
- `mock`: activa un simulador TiKV/PD integrado para probas e depuración nun único nodo
- `pg_abi`: enlaza o anfitrión de extensións C nativo
- `builtin_all` e funcionalidades individuais de extensións (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): activan as extensións integradas

`mock` exclúese das compilacións de lanzamento.
