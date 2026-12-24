# anydb_partition

La capa de particiones declarativa de anydb.

Las particiones `RANGE`, `LIST`, `HASH` y las subparticiones de múltiples niveles comparten un único directorio de particiones. Cada partición posee un `phys_table_id` independiente; `DROP PARTITION` solo requiere destruir un intervalo físico, y el tiempo de ejecución es independiente del número de filas históricas.

El recorte de particiones no depende de `TypePartitionTableScan`, aún no implementado en TiKV: el planificador primero recorta según los predicados y luego expande las particiones alcanzadas en un `Append` con concurrencia acotada. La enrutación por rango es una búsqueda binaria sobre límites contiguos, la enrutación por lista es una búsqueda de una tupla normalizada y la enrutación por hash es una búsqueda de módulo.

El `UPDATE` entre particiones prohíbe el compromiso de una fase cuando la tabla física de origen y la de destino difieren; se unifica en una sola transacción Percolator. La actualización de vistas materializadas y el mantenimiento incremental de CDC se documenta en `anydb_ddl`.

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
  // Al alcanzar una sola partición se emite una única escaneación; al alcanzar decenas de miles de particiones, la ventana no supera el presupuesto.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Interfaz

### Directorio de particiones

- `SchemeCfg`, `PartitionScheme::new`: declara las claves de partición, la estrategia y la identidad de la tabla raíz; al construir, valida el ancho de los límites, el tipo y la superposición.
- `PartitionMeta`: nombre de la partición, número de tabla lógica, número de tabla física, una cobertura opcional de `TierPolicy` y el estado de ciclo de vida.
- `PartitionDirectory::route`: enruta a la partición hoja mediante la clave de partición de cada nivel, para uso en `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: recorta según `PartPred` y devuelve una lista de hojas ordenada por rango; las particiones `Detached` se excluyen automáticamente.
- `PartitionDirectory::attach`, `create_default`: antes de agregar una partición, escanea las filas existentes de la partición `DEFAULT`; se rechaza si coincide con nuevos límites o con una partición explícita.
- `PartitionDirectory::set_tier_policy`: sobrescribe la estrategia de nivel de tabla por partición; las particiones `Hash` rechazan la estratificación automática basada en rangos.
- `begin_detach`, `poll_detach`, `drop_partition`: retiro en dos fases; primero se rechazan las escrituras nuevas y se espera a que las transacciones anteriores de cada tabla física hoja en dicha partición y su subárbol se agoten, luego se destruyen esas tablas físicas; puede reintentarse ante un fallo.
- `PartitionDirectory::publication_identity`: cuando `publish_via_partition_root` es verdadero, el número de tabla lógica toma la tabla raíz; el número de tabla física siempre apunta a la partición hoja.

### Fanout y terminación anticipada ordenada

- `FanoutBudget`: envuelve la ventana adaptativa de `kv/flow`; `max_in_flight` determina el límite de concurrencia por ventana.
- `AppendPlan::execute`: envía escaneaciones por ventana; el host las ejecuta en paralelo dentro de la ventana. El número de ventanas crece linealmente con el número de particiones, mientras el número de escaneaciones simultáneas en curso se mantiene acotado.
- `AppendPlan::execute_stream`: cada vez que se completa una página se entrega al llamador para su consumo sin retener filas de particiones anteriores; cuando el callback devuelve `ControlFlow::Break`, se detiene de inmediato, no se escanean más particiones y se verifica el presupuesto de la instrucción al inicio de cada ventana.
- `OrderedAppendPlan`: cuando `ORDER BY` comienza con la clave de partición de rango completa y no quedan predicados de filtrado residuales, escanea en orden de partición y termina anticipadamente; las particiones por defecto, las estrategias no de rango o las órdenes no alineadas revierten automáticamente a un `Append` normal. Una página corta no agotada se considera una violación del host.

### Movimiento de filas entre particiones

- `MovePlan`: rutas de origen/destino, claves de partición de dos niveles, fila antigua y fila nueva con sus elementos de índice, y las restricciones de unicidad que requieren revalidación.
- `move_row`: bloquea la fila antigua y verifica que sus valores coincidan con la fila antigua del plan; elimina la fila y los índices antiguos; verifica los límites y las restricciones de unicidad del destino; inserta la fila y los índices nuevos; y dispara `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` y `RETURNING` en el orden de PostgreSQL; el evento `BEFORE UPDATE` lleva simultáneamente los valores OLD y NEW. Ante una discrepancia en el valor bloqueado devuelve `40001`, evitando mover filas modificadas concurrentemente.
- Cuando las tablas físicas de origen y destino difieren, `MoveTxnReq::forbid_one_pc` es siempre verdadero; el backend aún reporta un error si se intenta el compromiso de una fase.
- `MoveHost`: actor del host `!Send` para el bloqueo, la lectura y escritura de filas e índices, la detección de unicidad y los disparadores dentro de la transacción.
