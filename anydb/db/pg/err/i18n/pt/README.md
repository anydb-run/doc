# anydb_pg_err

Diagnósticos do PostgreSQL 19, o diretório SQLSTATE e os metadados compartilhados de tipos e funções integradas em `db/pg/*`.

## Estrutura do módulo

- `pg_err`: `PgDiag` é a carga útil de diagnóstico para conexões PostgreSQL, com alias para o tipo compartilhado `anydb_base::SqlDiag`.
- `pg_err_gen`: Constantes SQLSTATE, nomes de condições e modelos de mensagem gerados; expõe `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` e `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` mantém os OIDs e OIDs de arrays de `pg_type`, servindo como fonte única de números de tipos PostgreSQL em todo o espaço de trabalho.
- `pg_type`: `PgTypeMeta` fornece uniformemente o `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` e `typelem` de cada tipo, além de oferecer mapeamentos de nomes de tipos de extensão e resolução de nomes de tipos.
- `builtin`: Um registro completo de nomes de funções integradas, compartilhado pelo binder, deparser e dicionário `pg_proc`.

## Recursos

Nenhum recurso está habilitado por padrão. `errmsg-lookup` só é habilitado quando uma ferramenta ou teste precisa fazer a busca reversa de modelos de mensagem do PostgreSQL por SQLSTATE; imagens de produção não incluem esta tabela por padrão:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadados de tipo

`OidMap` e `PgTypeMeta` são compartilhados por `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` e `db/pg/sysview`. Os valores de `typlen` nas linhas do diretório `pg_type` e nas descrições de linhas, bem como os anúncios de tipos de extensão para replicação lógica, são todos obtidos aqui para evitar que cada camada mantenha sua própria tabela numérica.

Os tipos de extensão cobrem `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` e `clob`. Os OIDs tanto para escalares quanto para arrays unidimensionais estão dentro do intervalo reservado após `OidMap::EXT_BASE`.
