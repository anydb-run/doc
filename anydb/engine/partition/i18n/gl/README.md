# anydb_partition

Capa declarativa de partición de anydb.

`RANGE`, `LIST` e `HASH` comparten un único directorio de partición, incluídas as subparticións multinivel. Cada partición ten un `phys_table_id` independente; `DROP PARTITION` só precisa eliminar un intervalo físico, e o tempo de execución non depende do número histórico de filas.

A poda de particións non depende de `TypePartitionTableScan`, que aínda non está implementado en TiKV: o planificador primeiro poda segundo os predicados e, a continuación, expande as particións coincidentes en `Append` con concorrencia acoutada. O enrutamento por rango é unha busca binaria sobre límites contiguos; o enrutamento por lista é unha busca dunha tupla normalizada; e o enrutamento por hash é unha busca mediante módulo.

Os `UPDATE` entre particións están prohibidos na fase única cando as táboas físicas de orixe e destino son distintas; en todos os casos emprégase unha única transacción Percolator. Para a actualización das vistas materializadas e o mantemento incremental de CDC, véxase `anydb_ddl`.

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
  // Cando coincide cunha partición, só se emite un escaneo; mesmo ao coincidir con decenas de miles de particións, a xanela non supera o orzamento.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Interfaz

### Directorio de particións

- `SchemeCfg` e `PartitionScheme::new`: declaran a clave de partición, a estratexia e a identidade da táboa raíz; durante a construción compróbanse a anchura dos límites, o tipo e as superposicións.
- `PartitionMeta`: nome da partición, número da táboa lóxica, número da táboa física, unha posible sobreescritura de `TierPolicy` e estado do ciclo de vida.
- `PartitionDirectory::route`: enruta segundo a clave de partición de cada nivel ata as particións folla, para o seu uso en `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: poda segundo `PartPred` e devolve unha lista de particións folla ordenada por rango; as particións `Detached` exclúense automaticamente.
- `PartitionDirectory::attach` e `create_default`: antes de engadir unha partición, escanean as filas existentes na partición `DEFAULT` e rexeitan a operación se estas alcanzan o novo límite ou unha partición explícita.
- `PartitionDirectory::set_tier_policy`: sobreescribe a estratexia a nivel de táboa segundo a partición; as particións `Hash` rexeitan a estratificación automática baseada en rangos.
- `begin_detach`, `poll_detach` e `drop_partition`: eliminación en dúas fases; primeiro rexeitan as novas escrituras e agardan a que rematen as transaccións antigas da partición e de cada táboa física folla do seu subárbore; despois eliminan esas táboas físicas. En caso de fallo, pódense volver chamar.
- `PartitionDirectory::publication_identity`: cando `publish_via_partition_root` é verdadeiro, o número da táboa lóxica corresponde á táboa raíz, mentres que o número da táboa física sempre apunta á partición folla.

### Fanout e parada anticipada ordenada

- `FanoutBudget`: envuelve a xanela adaptativa de `kv/flow`; `max_in_flight` determina o límite máximo de concorrencia por xanela.
- `AppendPlan::execute`: envía os escaneos por xanelas; o anfitrión execútaos en paralelo dentro de cada xanela. O número de xanelas medra linealmente co número de particións, mentres que o número de escaneos simultáneos permanece acoutado.
- `AppendPlan::execute_stream`: cada vez que se completa unha páxina, entrégaselle ao chamador para o seu consumo, sen conservar filas históricas das particións. Se a devolución de chamada retorna `ControlFlow::Break`, detense de inmediato e non se escanean as particións seguintes; ademais, compróbase o orzamento da instrución ao comezo de cada xanela.
- `OrderedAppendPlan`: cando `ORDER BY` comeza cunha clave de partición de rango completo e non hai predicados de filtrado residuais, escanea as particións por orde e detense anticipadamente; as particións predeterminadas, as estratexias que non usan rangos ou as ordenacións non alineadas volven automaticamente a `Append` normal. Se non se esgota unha páxina curta, considérase un incumprimento do anfitrión.

### Desprazamento de filas entre particións

- `MovePlan`: rutas de orixe e destino, claves de partición de dous niveis, filas vellas e novas xunto cos seus índices, e restricións de unicidade que deben volver comprobarse.
- `move_row`: bloquea a fila vella e comprueba que o seu valor coincida coa fila vella do plan; elimina a fila vella e os seus índices, comprueba os límites de destino e as restricións de unicidade, e insire a fila nova e os seus índices. Activa, segundo a orde de PostgreSQL, `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` e `RETURNING`; o evento `BEFORE UPDATE` inclúe tanto os valores OLD como NEW. Se os valores bloqueados non coinciden, devólvese `40001` para evitar mover filas que xa foron modificadas concurrentemente.
- Cando as táboas físicas de orixe e destino son distintas, `MoveTxnReq::forbid_one_pc` é sempre verdadeiro; o backend segue devolvendo un erro se se intenta unha confirmación dunha fase.
- `MoveHost`: anfitrión `!Send` que realiza bloqueos dentro da transacción, le e escribe filas e índices, efectúa comprobacións de unicidade e activa ganchos.
