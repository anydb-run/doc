# anydb_ddl

Camada de DDL on-line e atualização de visões materializadas do anydb.

`DdlJob` é distribuído por `hash64(org_id)` em vários shards de `SYS_DDL_JOB`; `CREATE`, `ALTER` e `DROP` de organizações distintas utilizam chaves independentes, sem bloqueio global e sem linhas quentes.

`TRUNCATE` e `DROP TABLE`, em uma única transação de catálogo, trocam o identificador físico da tabela ou o escopo, removem a descrição da tabela e registram no GC Queue os intervalos antigos de linhas e todos os intervalos de índices. A destruição de intervalos é conduzida pelo `GcCoordinator` de cada Keyspace: apenas quando o safe point de GC da PD API v2 e o safe point do serviço tiverem ultrapassado o `drop_ts` é que se chama `unsafe_destroy_range`, de modo que o tempo de resposta no plano de frente é independente do tamanho da tabela.

`CREATE INDEX` avança em quatro etapas: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; a partir de `WriteOnly`, novas escritas mantêm o índice; durante `WriteReorg`, as linhas existentes são reprocessadas em transações acotadas; apenas `Public` é visível ao otimizador, e o progresso de cada etapa é gravado em `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <constante>` atualiza apenas `ColumnMeta::default_val` e incrementa `table_version`; o lado de leitura preenche a coluna com o valor padrão, sem necessidade de varredura. Valores padrão voláteis como `random()`, sequências etc. passam a ser reprocessados em lotes acotados.

`ALTER TABLE` reescreve apenas a descrição do catálogo e o mapeamento OID; é proibida a alteração do identificador físico da tabela ou do escopo. Para mudar a identidade física, é obrigatório usar `TRUNCATE`.

Tables Mode A com Região compartilhada usam `StaleRead(target_ts)` com gravação transacional das diferenças, sem congelar a Região; apenas tabelas com Região física exclusiva invocam flashback em nível de Região quando o administrador autoriza e `target_ts >= gc_safe_point`.

Visões materializadas suportam atualização completa com troca atômica de tabela, bem como atualização concorrente com base em anti-join sobre a chave única. A atualização concorrente lê os snapshots de ambos os lados paginados pela chave única e envia a diferença mínima em transações acotadas, sem carregar nenhum snapshot inteiro em memória. A manutenção incremental via CDC aceita apenas consultas algebricamente mantíveis e usa o lease de escritor único `SYS_IVM_LEASE` para isolar a atualização em nós múltiplos.

Todos os registros de catálogo são confirmados na mesma transação que o respectivo `commit_ts`; as alterações de estrutura observadas pelo CDC e as DMLs são estritamente ordenadas pela sequência de confirmação.

## Uso

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_kv::MockCluster;

async fn demo(
  cluster: MockCluster,
  queue: DdlQueue<MockCluster>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(cluster, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // DDL da mesma organização é serializado; os demais shards não são afetados.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Interface

### Fila de shards

- `DdlQueue::new`, `shard_of`: distribui por organização em shards fixos via hash.
- `DdlQueue::submit`, `next`, `pending`, `complete`: grava, lê e remove tarefas dentro de um shard.
- `DdlQueue::try_lease`: adquire o lease de um único shard; shards distintos podem ser alocados simultaneamente.

### Recriação e reciclagem de tabelas

- `DdlExecutor::truncate_table`: no Mode B, aloca um novo identificador físico; no Mode A, avança o escopo; retorna a tarefa GC correspondente aos intervalos antigos.
- `DdlExecutor::drop_table`: remove a descrição da tabela e o mapeamento OID, e registra todos os intervalos.
- `DdlExecutor::alter_table`: incrementa a versão da tabela e reescreve atomicamente a descrição e o mapeamento OID; mudanças de identidade física são rejeitadas.
- `DdlExecutor::create_index`: cria índice on-line; retorna a descrição final, o número de linhas reprocessadas, o `job_id` e o shard; em caso de falha, a tarefa é marcada como `Failed`, e etapas já confirmadas podem ser retomadas a partir daí.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP` e `TRUNCATE` zeram a contagem de bytes lógicos da tabela correspondente no momento do commit; o lado de faturamento não precisa aguardar a conciliação de deriva.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: remove intervalos somente após o safe point ter ultrapassado o `drop_ts`.
- `GcQueue::acquire_lease`: adquire ou renova o lease por comparação e gravação atômica em uma linha de catálogo; em disputa concorrente, apenas um nó tem sucesso; leases expirados são invalidados com um `lease_epoch` maior.
- `prefix_next`, `table_range`: limite superior de intervalo sem estouro; em `i64::MAX`, termina em `b'u'`.

### Colunas e recuperação

- `DdlExecutor::add_column`: valores padrão constantes são gravados diretamente no catálogo; valores padrão voláteis retornam um `BackfillJob`.
- `DdlExecutor::run_backfill`: particiona a varredura de tarefas ao longo do cache local de Regiões e reescreve linhas existentes em lotes; as requisições levam origem `not_fill_cache` e `internal_ddl`; em conflito de escrita, o lote é reduzido e a operação é tentada novamente; entre iterações o agendamento cede de forma cooperativa; o processo é limitado por `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: varredura por `StaleRead` com gravação das diferenças; linhas e todos os índices secundários são recuperados na mesma transação, sem congelar a Região.
- `DdlExecutor::flashback_isolated`: valida a autorização do administrador e o safe point antes de invocar `RegionFlashbackHook`.
- `load_table`: lê a descrição mais recente da tabela pela chave de objeto do catálogo.

### Visões materializadas e manutenção incremental

- `MatView`: identificador da visão, nome, tabelas físicas visíveis, geração de atualização monotônica, se está preenchida e lista de índices únicos candidatos; `MatView::new` cria uma visão preenchida; `MatView::new_without_data` cria uma visão ainda sem dados.
- `UniqueIndex`, `UniqueIndexSpec`: descrição do índice único necessário para a atualização concorrente; apenas índices únicos simples em colunas, válidos, não parciais, não diferridos e não baseados em expressão podem ser usados no casamento de diferenças.
- `validate_concurrent`: rejeita atualização concorrente em visões não preenchidas ou sem índice único adequado; retorna `55000`.
- `refresh_full`: troca atomicamente o `phys_table_id`, entrega os intervalos da tabela antiga ao `DestroyHost` para reciclagem diferida e avança a geração de atualização.
- `refresh_concurrently`：lê paginação de snapshots antigo e novo pela chave única e aplica a diferença mínima numa transação delimitada; `begin_refresh` reserva antes a cerca de refresh por vista; o segundo refresh concorrente recebe diretamente `RefreshEpochChanged`; em caso de falha intermediária, libera a cerca e marca a vista para recarga completa, evitando que a tabela visível permaneça num estado de refresh parcial sem marcação.
- `MatViewHost`：papel de host para troca de tabela, timestamp de leitura compartilhada, varredura paginada de snapshots, aplicação de diferenças numa única transação, ocupação e liberação em falha da cerca de refresh; a aplicação de diferenças deve validar `expected_phys_table_id` e `expected_refresh_epoch`.
- `ViewShape`、`action_for`：determina se a consulta é passível de manutenção incremental; projeção com filtro em tabela única, junção interna delimitada por chave primária-estrangeira e `COUNT`/`SUM`/`AVG` geram `Delta`; nos demais casos, recorre a um refresh completo.
- `ivm_lease_key`：o lease de manutenção incremental reside em `SYS_IVM_LEASE`, e a chave é composta por organização, banco de dados e vista.
- `acquire`、`renew`、`mark_applied`、`release`：mantém o lease por compare-and-write; `acquire` rejeita o sentinela de zero donos (retorna `22023`); leases expirados são assumidos com epoch superior, e o antigo escritor é cercaado na próxima escrita.
