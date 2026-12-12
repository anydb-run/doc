# anydb_pg_err

Diagnósticos do PostgreSQL 19, diretório SQLSTATE e metadados de tipos e funções integradas compartilhados em `db/pg/*`.

## Estrutura dos módulos

- `pg_err`: `PgDiag` é a carga de diagnóstico de linha do PostgreSQL, com alias para o `anydb_base::SqlDiag` compartilhado.
- `pg_err_gen`: constantes SQLSTATE, nomes de condição e modelos de mensagem gerados; expõe externamente `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` e `lookup_errmsg_sqlstate`.
- `oid`: o `OidMap` mantém os OIDs e OIDs de array do `pg_type`, sendo a fonte única de numeração de tipos PostgreSQL em todo o workspace.
- `pg_type`: o `PgTypeMeta` fornece de forma unificada o `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` e `typelem` de cada tipo, além de mapear nomes de tipos estendidos e resolver nomes de tipos.
- `builtin`: tabela completa de nomes de funções integradas, consultada em conjunto pelo binder, pelo deparser e pelo dicionário `pg_proc`.

## Recursos

Os recursos padrão são vazios. O `errmsg-lookup` só é ativado quando ferramentas ou testes precisam consultar modelos de mensagem do PostgreSQL por SQLSTATE; as imagens de produção não incluem essa tabela por padrão:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadados de tipos

`OidMap` e `PgTypeMeta` são compartilhados por `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` e `db/pg/sysview`. As linhas do diretório `pg_type`, o `typlen` nas descrições de linha e os anúncios de tipos estendidos da replicação lógica obtêm seus valores aqui, evitando que cada camada mantenha sua própria tabela numérica.

Os tipos estendidos cobrem `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` e `clob`; os OIDs de escalares e arrays unidimensionais ficam todos no intervalo reservado após `OidMap::EXT_BASE`.
