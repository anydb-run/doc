# anydb_index

Índices secundarios, valores de clúster, índices vectoriales y reconstrucción en línea de anydb.

La codificación de clave-valor se alinea estrictamente con `IndexScanExecutor` de TiKV 9: los índices de clúster únicos se escriben en `IndexValueForClusteredIndexVersion1`; los índices ordinarios añaden el manejador al final de la clave, y tanto `NULLS DISTINCT` como `NULLS NOT DISTINCT` de PostgreSQL tienen una semántica definida. Los índices parciales y los índices de expresión se evalúan localmente antes de escribirse; las columnas cubiertas por `INCLUDE` se almacenan como valores locales y son decodificadas por `KvScan`, sin enviarse a TiKV.

Los índices vectoriales proporcionan una tabla de adyacencia KV y un formato binario `VectorFloat32`, particionados según `[0x04, scope]` del Modo A, y admiten búsquedas por L2, coseno y producto interno. La creación en línea utiliza la máquina de estados `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`, y solo el estado `Public` es visible para el optimizador.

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

  // Decodifica las columnas de clave, las columnas INCLUDE y el manejador sin necesidad de volver a la tabla.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Interfaz

### Clave y valor

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` de ocho bytes fijos; `Common` (que incluye todas las tablas del Modo A) utiliza un encabezado versionado `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: decide si añadir el manejador y el marcador de valor según `UNIQUE NULLS [NOT] DISTINCT`; `IndexSpec::key_of` solo codifica la clave, para reutilización en índices de eliminación y sobreescritura.
- La primera vez que se utiliza `IndexSpec`, se almacena en caché el prefijo compartido de la clave; las entradas y decodificaciones posteriores ya no vuelven a validar el formato.
- `IndexSpec::decode`: restaura las columnas de clave, las columnas `INCLUDE` y el manejador.
- `supports_tikv_index_pushdown`: devuelve `false` cuando existen columnas `INCLUDE`.

### Índices parciales y de expresión

- `ExprPlan`: se compila a partir de los bytes del directorio mediante `compile_expr` y reutiliza la evaluación del IR plano de `anydb_expr`.
- `Maintainer::on_update`: cuando el predicado cambia entre `false/NULL <-> true`, solo se añaden o eliminan las entradas correspondientes.

### Índices vectoriales

- `KvHnsw`: intervalos de clave para filas de adyacencia, filas de vectores, filas de tumbas y la cola de fusiones pendientes; el ámbito del Modo A proporciona un aislamiento natural.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: escritura, fusión, marcación de tumbas y búsqueda; la búsqueda se completa en el grafo disperso mediante un vecindario acotado, sin degradarse a un escaneo completo de vectores.
- `KvHnswIndex::with_logical_prefix`: sustituye el prefijo de la tabla física SQL por el prefijo lógico del llamador, permitiendo que motores no SQL como Valkey Search compartan la misma implementación en dominios de organización y recuperación independientes.
- `KvHnswIndex::with_hnsw_params`: especifica los valores de `M` y `EF_CONSTRUCTION` que se utilizan al escribir la primera fila de configuración.
- `UpperLayerCache`: caché de solo lectura de filas de adyacencia basado en `BoundedLru`; en caso de acierto, no se leen filas de tumbas adicionales, y la fusión solo invalida las claves modificadas.

### Reconstrucción en línea

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: deciden si mantener las escrituras y eliminaciones según el estado.
- `write_reorg_batch`: escribe una cantidad acotada de entradas históricas dentro de una transacción de TiKV; si la fase de preparación devuelve `one_pc_commit_ts`, finaliza directamente sin enviar un `Commit` adicional. En la fase de dos fases, se toma el mayor valor entre `min_commit_ts` y `tso`; si la confirmación falla, se intenta revertir el bloqueo. Las entradas degradadas de `NULLS DISTINCT` ya no incluyen `Assertion::NotExist`, y las reconstrucciones duplicadas no generarán falsos positivos de conflicto de unicidad.
