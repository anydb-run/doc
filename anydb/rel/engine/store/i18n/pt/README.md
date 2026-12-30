# anydb_store

Armazenamento de linhas e roteamento de transações do anydb.

Os dados de linha são codificados no TiKV Row Format v2 com verificação CRC32; `values` contém a carga v2 sem rótulos (inteiros em little-endian com menor largura, ponto flutuante em codificação comparável de 8 bytes, texto e vetores como bytes brutos), alinhado ao `write_v2_as_datum` do TiKV; os bytes de verificação são calculados conforme a especificação `i64_le`, `u64_le`, `u32_le(len) || raw` do `encode_for_checksum`. A verificação é recalculada diretamente sobre a fatia da carga bruta; a projeção de colunas parciais não decodifica nem copia colunas não solicitadas. Na leitura, projeta-se por máscara de coluna; colunas ausentes recebem automaticamente `ColumnMeta::default_val`, portanto `ADD COLUMN DEFAULT <constante>` não requer reescrita de linhas existentes.

Cada chave de leitura/escrita das tabelas compartilhadas do Mode A carrega `_scope_id`; os intervalos de varredura são confinados a `[0x04 || scope, 0x04 || (scope + 1))`, impedindo leitura cruzada entre organizações.

A camada de transações conduz uniformemente os três modos — pessimista, otimista e pipeline: o bloqueio de ponto para uma chave usa `WakeUpModeForceLock`; o bloqueio em lote para múltiplas chaves usa `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` mapeiam para o lock compartilhado do TiKV 9, `FOR UPDATE` / `FOR NO KEY UPDATE` mapeiam para lock exclusivo; ambos suportam `NOWAIT` e `SKIP LOCKED`.

`READ COMMITTED` habilita `RcCheckTs` por padrão: conflitos realizam retries limitados dentro do `TimeoutBudget`; varreduras paginadas reabrem a varredura inteira ao atualizar o timestamp, evitando que a mesma instrução veja snapshots diferentes entre páginas.

`SAVEPOINT` salva na camada de sobreposição local, por profundidade, as escritas, `NOTIFY` e a intensidade de lock de cada chave; a reversão da subtransação libera apenas os locks de linha novos desta camada; quando a camada atual faz upgrade de um lock compartilhado externo para exclusivo, a reversão o degrada de volta para compartilhado, mantendo o lock externo intacto. Os locks a liberar são deduplicados em um conjunto hash, e o custo da reversão é proporcional ao número de locks desta camada.

`SERIALIZABLE` valida, no commit, a `Mutation::Lock` das chaves de leitura pontual e a linha de versão `SYS_SSI_EPOCH` em nível de tabela, rejeitando write skew concorrente e retornando `40001`. Tanto os locks do read set quanto a pré-escrita da linha de época incluem `DoConstraintCheck`, evitando que o TiKV 9 pule a verificação de conflito de versão. Ao chamar `SqlTxn::scan*` diretamente, a época é registrada por prefixo de intervalo: a chave primária sem sinal ou com handle comum é indistinguível em bytes do escopo do Mode A, portanto registram-se simultaneamente as épocas do escopo nulo e do escopo candidato, evitando que varreduras do Mode B percam o phantom read em nível de tabela. A época da mesma tabela ou escopo é lida apenas uma vez.

## Uso

Os exemplos a seguir habilitam a feature `mock` e dirigem diretamente um cluster simulado in-process:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // As escritas permanecem na camada de sobreposição local; só entram no TiKV no commit.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Interface

### Armazenamento de linhas

- `TableStore::new`: vincula a descrição da tabela e as colunas de chave primária; valida o número físico da tabela e o escopo do Mode A.
- `TableStore::row_key`, `row_range`: chave e intervalo de linha com escopo.
- `TableStore::get`, `batch_get`, `scan`: leitura por máscara de coluna, colunas ausentes completadas com valores padrão do catálogo; `batch_get` consulta primeiro a camada de sobreposição da transação, as demais chaves são consolidadas em uma única leitura de lote de snapshot, para uso em `BatchPointGet` e `IndexLookUp`.
- `TableStore::scan_index`: varredura de índice secundário; sob `SERIALIZABLE`, também registra a versão do predicado em nível de tabela. Os pontos terminais `Included` / `Excluded` são convertidos em fronteiras de varredura semiabertas.
- `TableStore::put_row`, `insert`, `update`, `delete`: escrita e manutenção de índices secundários; `put_row` não mantém índices; `tier_policy` rejeita a escrita retornando `Error::ReadOnlyTier` (`25006`). `insert` adiciona `Assertion::NotExist` para a chave primária da linha e para chaves de índice único não-downgraded `NULL`; inserções duplicadas são rejeitadas pela pré-escrita. Remoção e atualização reutilizam o comprimento da linha bruta já lida; remoção decodifica apenas a chave e as colunas necessárias para o predicado; remoção em índice cobrindo usa apenas `IndexSpec::key_of` para construir a chave, portanto colunas `INCLUDE` não precisam entrar na projeção de remoção.
- `TableStore::prepare_backfill`: gera uma especificação de índice reutilizável para criação de índice on-line, para uso nas etapas de backfill do DDL linha a linha.
- `encode_row`, `decode_row`: codificação/decodificação do Row v2; carga sem rótulos, `decode_row` recalcula CRC32 sobre a carga bruta conforme a especificação do TiKV.

### Transações

- `SqlTxn::begin_mock`, `begin_tikv`: cria transação; `SqlTxnCfg` especifica nível de isolamento, modo de concorrência, `txn_source` e orçamento de tempo limite. `begin_mock` só é compilado com a feature `mock` habilitada; builds de produção não incluem por padrão um cluster simulado in-process.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: leitura pontual consulta primeiro a camada de sobreposição, depois o snapshot do TiKV; `batch_get` envia apenas as chaves ausentes da camada de sobreposição em uma única leitura de lote de snapshot; varredura paginada lê e mescla escritas locais; remoções locais não reduzem o resultado abaixo de `limit`; varredura por intervalo após flush em pipeline retorna não suportado.
- `SqlTxn::lock_key_li`, `get_for_update`: aplica lock conforme `LockStrength` e `LockWait`; `NoWait` retorna `55P03`, `SkipLocked` pula chaves conflitantes.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: buffer de escritas e notificações de subtransação; a profundidade base não registra log de reversão das camadas superiores; `RELEASE` e `ROLLBACK TO` removem diretamente o log da subtransação e o fundem no nível pai, sem clonagem por chave.
- `SqlTxn::flush_chunk`: ativa a gravação em pipeline apenas quando não há bloqueio pessimista nem ponto de salvamento; após a gravação, recusa `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: executa a verificação SSI antes do commit; no rollback, libera imediatamente todos os bloqueios. O TiKV real usa o conjunto de leitura pontual do `RcCheckTs` em `start_ts` para detectar commits concorrentes de uma só vez, sem solicitar adicionalmente um timestamp ao PD; o simulador consulta a tabela de versões local.
- `SqlTxn::attach_schema_validator`: anexa a prova de locação local do nó; quando a locação é válida e a versão é consistente, o commit omite a leitura do diretório; se a locação expirou ou a versão não corresponde, recorre à verificação autoritativa da barreira de diretório.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: registra o `UsageDelta` (bytes de linhas, bytes de índices, número de linhas escritas) de acordo com a profundidade do ponto de salvamento; no `RELEASE`, os valores são mesclados; no `ROLLBACK TO`, são descartados; somente no `TxnOutcome.usage` do `COMMIT` são compactados.

### Estado e erros

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; após a falha, somente o rollback é permitido, código de erro `25P02`.
- `Error::sqlstate`: `40001` falha de serialização, `55P03` bloqueio indisponível, `57014` tempo limite da instrução esgotado, `25P04` tempo limite da transação esgotado, `25P03` tempo limite de inatividade dentro da transação esgotado, `25006` camada somente leitura, `0A000` não suportado; os erros de diretório e índice encapsulados mantêm seus próprios SQLSTATE, que são consistentes com `to_pg_diag().sqlstate`.
