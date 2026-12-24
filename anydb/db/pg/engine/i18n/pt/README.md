# anydb_pg_engine

Engine de PostgreSQL 19 embutido. Integra diretórios, sessões, DDL, DML, rotinas, estado secundário e replicação lógica em um único módulo estático, conduzido por um servidor de protocolo de linha.

## Problemas resolvidos

A pilha de execução do PostgreSQL é muito maior que o próprio protocolo de linha. Misturar o motor e o servidor de protocolo no mesmo crate de camada de aplicação forçaria outros motores a se vincularem a este analisador e executor, fazendo a camada de aplicação crescer continuamente e se tornar difícil de auditar.

Este crate mantém apenas a parte do motor PostgreSQL:

- Persistência de diretórios, organização de diretórios e cache de descritores
- Execução de sessões: pipeline completo `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, particionamento, índices, gatilhos e rotinas PL/pgSQL
- Estado secundário (HNSW, GIN, busca em texto integral, despejo)
- Replicação lógica bidirecional e o host de extensão de plugins

Keyspace independente de protocolo, assinatura de alterações de diretório, GC e configurações vêm de [`anydb_runtime`](https://crates.io/crates/anydb_runtime); o servidor de protocolo de linha vem de `anydb_pg_server`.

## Uso

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

O `PgModule` se conecta à autenticação real da organização, replicação de entrada, saída `pgoutput` e ao tipo de servidor de protocolo de linha; a camada de aplicação pode registrá-lo diretamente — sem necessidade de código stub.

## Recursos

- Nenhuma funcionalidade habilitada: núcleo do motor
- `mock`: habilita o simulador embutido TiKV/PD para testes e depuração em nó único
- `pg_abi`: vincula o host de extensão C nativo
- `builtin_all` e as extensões individuais (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): habilita as extensões integradas

`mock` é excluído em builds de lançamento.
