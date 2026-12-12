# anydb_pg_engine

Motor PostgreSQL 19 em processo. Ele agrega catálogo, sessões, DDL, DML, rotinas, estado de segundo nível e réplica lógica em um módulo estático dirigido pelo servidor do protocolo de linha.

## O problema que resolve

A pilha de execução do PostgreSQL é muito maior que o próprio protocolo de linha. Misturar motor e servidor de protocolo em um único pacote de camada de aplicação força outros motores a vincular esse conjunto de analisador e executor, e faz a camada de aplicação inchar a ponto de se tornar difícil de auditar.

Este crate mantém apenas a parte do motor PostgreSQL:

- Persistência de catálogo, catálogo de tenant e cache de descritores
- Ciclo completo de execução de sessão: `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, particionamento, índices, gatilhos e rotinas PL/pgSQL
- Estado de segundo nível (HNSW, GIN, busca full-text, transbordo)
- Réplica lógica bidirecional e anfitrião de extensões de plugin

Keyspace agnóstico de protocolo, assinatura de mudanças de catálogo, GC e configuração vêm de [`anydb_runtime`](https://crates.io/crates/anydb_runtime); o servidor do protocolo de linha vem de `anydb_pg_server`.

## Como usar

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` vincula autenticação de tenant real, réplica de entrada, saída `pgoutput` e tipos de servidor de protocolo de linha; a camada de aplicação registra diretamente, sem implementações placeholder.

## Features

- Sem features: o corpo do motor
- `mock`: habilita simulador em processo de TiKV/PD, para testes e depuração em máquina única
- `pg_abi`: vincula anfitrião nativo de extensões C
- `builtin_all` e features de extensão individual (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): habilitam extensões incorporadas

`mock` não é incluído em builds de release.
