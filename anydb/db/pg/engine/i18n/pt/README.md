# anydb_pg_engine

Mecanismo PostgreSQL 19 integrado no processo. Ele reúne o catálogo, a sessão, DDL, DML, rotinas, estado de segundo nível e replicação lógica em um módulo estático controlado pelo servidor de protocolo de rede.

## O Problema que Resolve

A pilha de execução do PostgreSQL é muito maior do que o próprio protocolo de rede. Misturar o mecanismo e o servidor de protocolo em um único crate da camada de aplicação força outros mecanismos a vincularem este parser e executor, além de inflar a camada de aplicação a ponto de dificultar a auditoria.

Este crate mantém apenas a parte do mecanismo PostgreSQL:

- Persistência do catálogo, catálogo da organização e cache de descritores
- Execução da sessão: o pipeline completo `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, particionamento, índices, gatilhos e rotinas PL/pgSQL
- Estado de segundo nível (HNSW, GIN, busca em texto integral, spill)
- Replicação lógica bidirecional e o host de extensão de plugins

Keyspace agnóstico ao protocolo, assinatura de alterações de catálogo, GC e configuração vêm de [`anydb_runtime`](https://crates.io/crates/anydb_runtime); o servidor de protocolo de rede vem de `anydb_pg_server`.

## Uso

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` configura a autenticação real da organização, a replicação de entrada, a saída `pgoutput` e os tipos de servidor de protocolo de rede; a camada de aplicação o registra diretamente — sem necessidade de stubs de placeholder.

## Recursos

- Nenhum recurso ativado: o núcleo do mecanismo
- `mock`: ativa um simulador TiKV/PD integrado no processo para testes e depuração em nó único
- `pg_abi`: vincula o host de extensão C nativo
- `builtin_all` e recursos de extensões individuais (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): ativam extensões integradas

`mock` é excluído de builds de lançamento.
