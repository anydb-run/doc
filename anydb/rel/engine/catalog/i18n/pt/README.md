# anydb_catalog

Diretórios ilimitados de `u64`, layout físico de via única `phys_table_id` e invalidação em milissegundos do anydb.

O namespace de quatro níveis `OrgId -> DatabaseId -> SchemaId -> TableId` não possui limite superior. Os metadados são armazenados em tabelas de sistema reservadas cujo `phys_table_id` está em `1..=1023`, permitindo consulta pontual de objetos individuais sob demanda. A retenção em memória depende apenas do número de tabelas de acesso frequente.


## Uso

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Os identificadores globais são alocados uniformemente por `anydb_autoid::SysIdAllocator`; a camada de diretório não mantém mais um alocador local.

## Interfaces

### Namespace e tabelas de sistema

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: organizam linhas de consulta pontual por `(org, database, schema, table)`.
- `SYS_META_OID`: busca reversa `(org, database, oid) -> obj_key`; os valores `1..=16383` são reservados a objetos de inicialização integrados, e os objetos do usuário começam em `16384`.
- O intervalo de metadados CDC é `[SYS_META_DB, 64)`, abrangendo bancos de dados, esquemas, objetos, OID reverso, tabelas de funções e tabelas de sistema de organização; o `meta_stream_range` utiliza um prefixo de tabela de nove bytes como fronteira, cobrindo simultaneamente o espaço de linhas `_r` e o espaço de índices `_i`.
- As tabelas de coordenação estão em `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; a de alta frequência `SYS_SSI_EPOCH=72`. Nenhuma delas entra no fluxo de metadados CDC.
- A área de sistema não-CDC é `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` cobre todo o segmento, e a codificação/decodificação de chaves termina em `org_id_be || db_id_be || ... || node_id`, suportando atualizações sem bloqueio por nó.
- `SYS_AUTOID`: nível de água da janela de autoincremento, com chave `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` definem o intervalo exato para limpeza por organização.
- `SYS_GC_LEASE`: arrendamento de cada coordenador de GC por Keyspace. O detentor é um identificador único de processo de 128 bits, e o tempo de expiração é obtido dos milissegundos físicos do TSO do PD; `Catalog::acquire_gc_lease` utiliza o mesmo `start_ts` para leitura, verificação de expiração e escrita CAS; a ausência do registro gera `Assertion::NotExist`.
- `SYS_NODE_LEASE`: batimento cardíaco do nó, registrando o número do nó, o detentor do arrendamento, a versão do esquema já aplicada e o `start_ts` da transação ativa mais antiga.

Todas as tabelas de sistema seguem o formato `b't' || encode_i64(id) || b"_r"`, podendo usar diretamente transações TiKV, Row v2 e CDC. O diretório e a camada de autoincremento compartilham o mesmo núcleo de submissão: em uma única região e com número de chaves dentro do limite, tenta-se a submissão em uma fase; ao encontrar `already_committed_ts`, o sucesso é imediato; enquanto a primeira fase permanece pendente, uma consulta somente lê o estado da chave primária; após entrar na segunda fase, nenhum rollback é emitido para chaves secundárias.

### Layout físico de via única `phys_table_id`

- Tabelas físicas, esquemas, visões, sequências, OIDs, números de linha, números de documentos GIN, números de tarefas de GC e números de jobs de DDL são alocados uniformemente pela janela monotônica sem estado do `anydb_autoid`; todos os nós de computação compartilham a mesma linha de nível de água.

### Cache e invalidação

- `BoundedLru`: slots de `hio_slab::Slab` combinados com lista duplamente ligada intrusiva, com acerto, inserção e eliminação em O(1); a tabela de slots e os índices crescem sob demanda, e a reciclagem de espaço livre reduz e libera o contêiner.
- `CatalogCache` armazena `Rc<TableMeta>` e extensões de dialeto, com zero cópia em caso de acerto; `get_cached` retorna diretamente a entrada compartilhada.
- `CatalogInvalidation`: mensagem `Copy` contendo apenas cinco `u64`, que pode ser transmitida entre núcleos via mesh `hio`; `table_id == 0` indica a limpeza de todo o cache, enquanto os demais casos eliminam apenas a tabela alvo. `apply_invalidation` empresta somente `&self`.
- `MetaStream::invalidation`: projeta eventos CDC dentro do intervalo de metadados de nove bytes em mensagens de invalidação; chaves que não são metadados são ignoradas sem alocação.

### Modelo de metadados

- `ColumnMeta`: `col_id >= 1`; `default_val` suporta a adição de colunas sem reescrita no Row v2, e `attgenerated` distingue entre colunas normais, geradas por armazenamento e geradas virtualmente.
- `ConstraintMeta`: suporta a restrição `NOT NULL` de primeira classe no PostgreSQL 17+ (`contype = 'n'`) e os campos `conenforced`, `conperiod`.
- `IndexMeta`: armazena os bytes da expressão ordinal, `nulls_not_distinct`, colunas `INCLUDE` e o estado online.
- `OrgMeta`: `timeout_ceiling` é a autoridade máxima no nível da organização; `max_conn` limita o número de conexões da organização (`0` = ilimitado); `require_tls` impõe TLS por organização.
- `DatabaseMeta`: além do nome do banco, do proprietário e das informações de ordenação, novos campos `timeout_ceiling` e `max_conn`; na gravação, os valores não podem ser mais amplos que os da organização de origem.
- `RoleMeta`: armazenamento por `(org_id, role_id)` e índice de nomes por `(org_id, name)`; inclui `scope`, `allowed_db_id`, bandeiras de login e de criação de banco/papel/auditoria/replicação, `conn_limit`, `rolvaliduntil`, verificador SCRAM e `timeout_ceiling`. Organizações distintas podem ter papéis com o mesmo nome, como `app` ou `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: na gravação, valida que o nível inferior não seja mais amplo que a organização; violação de limite retorna SQLSTATE `42501` e papel de mesmo nome na mesma organização retorna `42710`; criação e renomeação garantem a unicidade do índice de nomes por asserção de inexistência; exclusão e renomeação mantêm o índice de nomes de forma síncrona.
- `TableMeta.tier_policy`: política de tiering quente/frio e estratégia de escrita, padrão `HOT_ONLY`.
- `DatabaseMeta`: complementação dos campos `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`.
- O encoding possui um único formato canônico compacto: campos core fixos seguidos de uma cauda TLV de dialeto opcional. Colunas de array mantêm simultaneamente as representações específicas `*Array` e `AnyArray + elem_type`; `elem_type` permite ida e volta sem perda.
- Todas as operações de escrita compostas concluem leitura, validação e pré-escrita dentro do mesmo `start_ts`; `register_table` registra a marca de invalidação observada antes da gravação e, após o commit, reabastece o cache de acordo com a frescor.
