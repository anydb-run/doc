# anydb_pg_err

Informações de diagnóstico do PostgreSQL 19, diretório SQLSTATE e metadados de tipos compartilhados e funções integradas em `db/pg/*`.

## Estrutura do módulo

- `pg_err`: `PgDiag` é a carga útil de diagnóstico da conexão com o PostgreSQL, com o alias compartilhado `anydb_base::SqlDiag`.
- `pg_err_gen`: constantes SQLSTATE, nomes de condições e modelos de mensagem gerados; fornece `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` e `lookup_errmsg_sqlstate`.
- `oid`: o `OidMap` mantém os OIDs e os OIDs de arrays provenientes de `pg_type`, servindo como a única fonte de numeração de tipos do PostgreSQL em todo o espaço de trabalho.
- `pg_type`: o `PgTypeMeta` fornece de forma unificada o `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` e `typelem` de cada tipo, além de mapeamentos de nomes de tipos estendidos e resolução de nomes de tipos.
- `builtin`: registro completo de nomes de funções integradas, compartilhado pelo vinculador, pelo desvinculador e pelo dicionário `pg_proc`.

## Funcionalidades

Nenhuma funcionalidade é habilitada por padrão. `errmsg-lookup` só é ativado quando uma ferramenta ou teste precisar localizar inversamente modelos de mensagem do PostgreSQL por meio do SQLSTATE; as imagens de produção não incluem esta tabela por padrão:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadados de tipo

`OidMap` e `PgTypeMeta` são compartilhados por `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` e `db/pg/sysview`. Os valores de `typlen` nas linhas e descrições do diretório `pg_type`, bem como as declarações de tipos estendidos da replicação lógica, são todos derivados daqui, evitando que cada camada mantenha sua própria tabela de valores.

Os tipos estendidos incluem `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` e `clob`. Os OIDs de escalares e arrays unidimensionais estão todos no intervalo reservado após `OidMap::EXT_BASE`.
