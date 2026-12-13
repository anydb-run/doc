# anydb_autoid

Alocação adaptativa de IDs autoincrementáveis e janela de memória limitada do anydb.

Cada sequência mantém na memória um intervalo de IDs já reservados; inserções comuns não acessam mais o TiKV, e somente quando a janela se esgota uma única atualização condicional reserva o próximo intervalo. O passo inicia em 8; se a janela se esgotar em 1 minuto, ele é dobrado. Após expiração por inatividade, o passo é reduzido conforme o uso real, mantendo um número reduzido de RPCs em inserções em lote e minimizando os vazios após reinicialização ou remoção.

A janela é armazenada em um LRU de capacidade fixa, com no máximo `65536` sequências residentes por núcleo; assim, o crescimento no número de locatários não eleva o uso de memória heap.

## Uso

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Ao reexperimentar um conflito, o último ID não consumido é recuperado in loco, sem deixar vazios.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Um INSERT de múltiplas linhas reserva um intervalo contíguo de uma vez.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` é fornecido pelo chamador; em testes, permite controlar com precisão os limites de TTL; em produção, utiliza-se um relógio monótono em milissegundos.

## Interface

### Janela e passo

- `AutoIdKey`: construído por `AutoIdKey::system(kind, tenant_id, db_id)` ou `AutoIdKey::column(tenant_id, db_id, table_id, col_id)`; a sequência de coluna codifica 31 bits do número da tabela e 32 bits do número da coluna em `seq_id`, e o domínio de identificação do sistema é marcado pelo bit mais significativo. `from_raw(tenant_id, db_id, seq_id)` reconstrói a mesma chave a partir da tripla extraída de `SYS_AUTOID`.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` correspondem a sequências SQL; `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` correspondem a domínios de identificação globais do cluster.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Na inicialização a frio, `step = 8`; se a janela se esgotar dentro do TTL, `step = (step * 2).min(max_step)`.
- Se o TTL expirar e a janela ainda não estiver esgotada, os IDs restantes são descartados: não consumidos ou ociosos por mais de dois TTLs, o passo é redefinido para 8; se mais da metade já tiver sido consumida, o passo original é mantido para evitar oscilações próximas ao limiar; caso contrário, o passo é reduzido em um nível conforme `used.next_power_of_two()`.
- Cada reserva é limitada por `type_max - current`, nunca ultrapassando o limite do tipo da coluna; se o limite for efetivamente esgotado, retorna-se `AutoIdErr::Overflow`, com SQLSTATE `22003`.

### Cache limitado

- `BoundedAutoIdCache`: slots de `hio_slab::Slab`, lista duplamente ligada invasiva de `u32` e índice `ihash::HashMap`; acerto, inserção e remoção em O(1).
- Registra `hio::try_register_reclaim` para reduzir à metade a capacidade sob pressão de memória; `reclaim(target_cnt)` permite redução ativa.
- `sweep_expired(now_ms)` limpa janelas ociosas; `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` são usados para invalidação por DROP e DDL remoto; `clear()` esvazia todo o cache.
- Alocações concorrentes da mesma chave quente são unificadas localmente por `SingleFlight` em um único RPC de armazenamento; os aguardantes compartilham a nova janela.

### Lotes e ciclo de vida

- `alloc_batch(key, kind, count, now_ms)`: se o cache tiver espaço suficiente, os IDs são divididos diretamente; caso contrário, uma única reserva é feita com `step.max(count.next_power_of_two()).max(count)`, garantindo um intervalo contíguo e estritamente crescente; se o limite do tipo não for suficiente, retorna-se `Overflow`, mantendo no cache os IDs restantes para alocações de linha única.
- `try_rollback_last(key, allocated_id)`: reverte `next` somente se esse ID ainda for o último valor entregue na janela local, para uso em reexperimentações de `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: avança monotonicamente o nível do armazenamento e sincroniza a janela local com o nível retornado; após `INSERT` explícito, `setval` ou `RESTART`, não ocorrem colisões. A extremidade da janela local é elevada até o nível e, ao atingir o limite do tipo, solicitações inúteis ao armazenamento não são mais enviadas.

### Armazenamento

- A chave é `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: em `SYS_AUTOID`, realiza primeiro a leitura e depois a escrita com o mesmo `start_ts`; para linhas ausentes, usa `Assertion::NotExist`, e para linhas existentes, `Assertion::Exist`; após conflitos, reexperimenta com backoff de jitter limitado entre 1 e 16 milissegundos, em até 16 tentativas; se esgotadas, retorna `40001`.
- `AutoIdStore::fetch_add_budget`: propaga o `TimeoutBudget` da instrução do chamador para a leitura, a pré-escrita e o commit; o prazo é verificado antes de cada rodada e, se expirar, retorna `57014`.
- `MemAutoIdStore`: implementação em memória single-thread, destinada a testes e execução em máquina única; `pause_next_fetch()` é um gancho determinístico de teste exposto apenas pela implementação em memória.
- `SysIdAllocator`: fornece alocações de número de tabela, esquema, visão, sequência, OID, número de linha, documento GIN, número de tarefa GC e trabalho DDL sobre o mesmo cache de janela adaptativa; todos os nós sem estado compartilham a mesma linha de nível.
