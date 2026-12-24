# anydb_index

Índices secundários, valores agrupados, índices vetoriais e backfill on-line do anydb.

A codificação de chave-valor está estritamente alinhada com `IndexScanExecutor` do TiKV 9: índices únicos agrupados gravam `IndexValueForClusteredIndexVersion1`, índices comuns adicionam o handle ao final da chave, e `NULLS DISTINCT` e `NULLS NOT DISTINCT` do PostgreSQL têm semântica determinística. Índices parciais e índices de expressão são avaliados localmente antes da gravação; as colunas de cobertura `INCLUDE` são armazenadas como valores locais e decodificadas por `KvScan`, sem pushdown para o TiKV.

O índice vetorial fornece uma tabela de adjacência KV e layout binário `VectorFloat32`, particionado por `[0x04, scope]` do Mode A, com suporte a busca L2, cosseno e produto interno. A construção on-line do índice usa a máquina de estados `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; apenas `Public` é visível ao otimizador.

## Uso

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // Decodifica as colunas de chave, colunas INCLUDE e o handle, sem necessidade de consulta à tabela base.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Interface

### Chave e valor

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` fixo em oito bytes; `Common` (incluindo todas as tabelas Mode A) usa cabeçalho versionado `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: decide se adiciona o handle e a marcação de valor conforme `UNIQUE NULLS [NOT] DISTINCT`; `IndexSpec::key_of` codifica apenas a chave, para reutilização em exclusões e índices de cobertura.
- `IndexSpec` faz cache do prefixo de chave compartilhado no primeiro uso; entradas subsequentes e decodificações não validam o layout repetidamente.
- `IndexSpec::decode`: restaura as colunas de chave, colunas `INCLUDE` e o handle.
- `supports_tikv_index_pushdown`: retorna `false` quando há colunas `INCLUDE`.

### Índices parciais e índices de expressão

- `ExprPlan`: compilado por `compile_expr` a partir dos bytes do diretório, reutilizando a avaliação de IR plano do `anydb_expr`.
- `Maintainer::on_update`: quando o predicado alterna entre `false/NULL <-> true`, apenas adiciona ou remove a entrada correspondente.

### Índice vetorial

- `KvHnsw`: intervalos de chaves para linhas de adjacência, linhas de vetor, linhas de túmulo e fila de fusão pendente; o escopo do Mode A isola naturalmente.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: gravação, fusão, túmulo e busca; a busca usa completamento por vizinhança limitada em grafos esparsos, sem degenerar para varredura vetorial total.
- `KvHnswIndex::with_logical_prefix`: substitui o prefixo de tabela física SQL pelo prefixo lógico do chamador, permitindo que engines não SQL como Valkey Search compartilhem a mesma implementação em domínios de organização e reutilização independentes.
- `KvHnswIndex::with_hnsw_params`: especifica os valores de `M` e `EF_CONSTRUCTION` usados na gravação inicial da linha de configuração.
- `UpperLayerCache`: cache somente leitura de linhas de adjacência baseado em `BoundedLru`; em acerto não lê linhas de túmulo adicionalmente, e a fusão invalida apenas as chaves reescritas.

### Backfill on-line

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: decidem se mantêm gravações e exclusões conforme o estado.
- `write_reorg_batch`: grava um número limitado de itens históricos em uma transação TiKV; no commit em uma fase que retorna `one_pc_commit_ts`, finaliza diretamente sem reenviar `Commit`. No commit em duas fases, usa o maior valor entre `min_commit_ts` e `tso`; em caso de falha de commit, rola as travas com esforço máximo. Entradas degradadas por `NULLS DISTINCT` não recebem mais `Assertion::NotExist`, e backfill repetido não gera falso conflito de unicidade.
