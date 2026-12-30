# anydb_partition

Camada declarativa de particionamento do anydb.

`RANGE`, `LIST`, `HASH` e o subparticionamento multinível compartilham um único diretório de particionamento. Cada partição possui um `phys_table_id` independente; `DROP PARTITION` apenas destrói um intervalo físico, com tempo de execução independente do volume histórico de linhas.

A poda de partições não depende do `TypePartitionTableScan`, ainda não implementado no TiKV: o planejador primeiro aplica os predicados para poda e, em seguida, expande as partições atingidas em `Append` com concorrência limitada. O roteamento por intervalo é uma busca binária sobre fronteiras contínuas; o roteamento por lista é uma única busca de tupla normalizada; e o roteamento por hash é uma única busca por módulo.

O `UPDATE` entre partições, quando as tabelas físicas de origem e destino são diferentes, proíbe o commit em uma única fase, recorrendo uniformemente a uma única transação Percolator. A atualização de visões materializadas e a manutenção incremental do CDC são descritas em `anydb_ddl`.

## Uso

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // Ao atingir uma partição, apenas uma varredura é emitida; mesmo ao atingir dezenas de milhares de partições, a janela permanece dentro do orçamento.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Interfaces

### Diretório de particionamento

- `SchemeCfg`, `PartitionScheme::new`: declaram a chave de particionamento, a política e a identidade da tabela raiz; durante a construção, validam a largura das fronteiras, o tipo e as sobreposições.
- `PartitionMeta`: nome da partição, identificador da tabela lógica, identificador da tabela física, sobreposição opcional de `TierPolicy` e estado do ciclo de vida.
- `PartitionDirectory::route`: roteia para a partição folha com base na chave de particionamento de cada camada, para uso em `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: poda com base em `PartPred` e retorna a lista de folhas ordenada por intervalo; partições `Detached` são automaticamente excluídas.
- `PartitionDirectory::attach`, `create_default`: antes de adicionar uma nova partição, varrem as linhas existentes na partição `DEFAULT`; rejeitam se atingirem uma nova fronteira ou uma partição explícita.
- `PartitionDirectory::set_tier_policy`: sobrepõe a política de nível de tabela por partição; partições `Hash` rejeitam o escalonamento automático baseado em intervalo.
- `begin_detach`, `poll_detach`, `drop_partition`: desconexão em duas fases; primeiro rejeitam novas gravações e aguardam a drenagem das transações antigas de cada tabela física folha sob a partição e sua subárvore; em seguida, destroem essas tabelas físicas. Em caso de falha, a operação pode ser reiniciada.
- `PartitionDirectory::publication_identity`: quando `publish_via_partition_root` é verdadeiro, o identificador da tabela lógica corresponde à tabela raiz; o identificador da tabela física sempre aponta para a partição folha.

### Fan

- `FanoutBudget`: encapsula a janela adaptativa do `kv/flow`, em que `max_in_flight` define o limite de concorrência por janela.
- `AppendPlan::execute`: submete as varreduras por janela; o hospedeiro as executa concorrentemente dentro de cada janela. O número de janelas cresce linearmente com o número de partições, mantendo limitado o total de varreduras em andamento.
- `AppendPlan::execute_stream`: ao concluir cada página, esta é entregue ao chamador para consumo, sem reter linhas de partições anteriores; se o callback retornar `ControlFlow::Break`, a execução é interrompida imediatamente, sem varrer partições subsequentes, e o orçamento da instrução é verificado no início de cada janela.
- `OrderedAppendPlan`: quando a cláusula `ORDER BY` inicia com a chave de partição de intervalo completa e não há predicados de filtro residuais, a varredura segue a ordem de partição e encerra antecipadamente; partições padrão, políticas não-intervalo ou ordenações desalinhadas revertem automaticamente ao `Append` comum. Páginas curtas não esgotadas são consideradas violação do hospedeiro.

### Movimentação de linhas entre partições

- `MovePlan`: caminhos de origem e destino, duas camadas de chaves de partição, linha antiga e linha nova com seus itens de índice, além das restrições de unicidade a revalidar.
- `move_row`: bloqueia a linha antiga e valida que seus valores correspondam à linha antiga do plano; exclui a linha antiga e seus índices; valida os limites de destino e as restrições de unicidade; insere a nova linha e seus índices; aciona, na ordem do PostgreSQL, `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` e `RETURNING`. O evento `BEFORE UPDATE` carrega simultaneamente os valores OLD e NEW. Se os valores bloqueados não coincidirem, retorna `40001`, evitando a movimentação de linhas já alteradas por concorrência.
- Quando as tabelas físicas de origem e destino forem diferentes, `MoveTxnReq::forbid_one_pc` é sempre verdadeiro; o backend ainda retorna erro ao tentar confirmação em uma única fase.
- `MoveHost`: papel `!Send` do hospedeiro, responsável por bloqueios dentro da transação, leitura e escrita de linhas e índices, detecção de unicidade e gatilhos.
