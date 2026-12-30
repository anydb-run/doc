# anydb_autoid

Asignación adaptativa de IDs autoincrementales y ventana de memoria acotada de anydb.

Cada secuencia conserva en memoria un rango de IDs ya reclamados; las inserciones ordinarias ya no acceden a TiKV y solo cuando se agota la ventana se utiliza una actualización condicional para reclamar el siguiente rango. El paso parte de 8; si se agota en 1 minuto se duplica, y tras el tiempo de inactividad se reduce según el uso real. Así, las inserciones por lotes mantienen un número reducido de RPC y los huecos tras un reinicio o una expulsión se minimizan.

Las ventanas se almacenan en un LRU de capacidad fija; un solo núcleo puede mantener como máximo `65536` secuencias residentes, por lo que el aumento en el número de organizaciones no incrementa el uso de memoria del montón.

## Uso

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Al reintentar por conflicto, el último ID no consumido se recicla in situ sin dejar huecos.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Un INSERT de varias filas reclama de una vez un rango contiguo.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` lo proporciona el llamador; en pruebas permite controlar con precisión los límites del TTL; en producción se utiliza un reloj monótono de milisegundos.

## Interfaz

### Ventanas y tamaño del paso

- `AutoIdKey`: se construye mediante `AutoIdKey::system(kind, org_id, db_id)` o `AutoIdKey::column(org_id, db_id, table_id, col_id)`. En la secuencia de columnas, el número de tabla de 31 bits y el número de columna de 32 bits se codifican en `seq_id`, mientras que el bit más significativo marca el dominio de identificación del sistema. `from_raw(org_id, db_id, seq_id)` reconstruye la misma clave a partir de la terna extraída de `SYS_AUTOID`.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` corresponden a secuencias SQL; `Oid`, `PhysTable`, `Org`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask` y `DdlJob` corresponden a dominios de identificación globales del clúster.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- En el arranque en frío, `step = 8`; si la ventana se agota dentro del TTL, `step = (step * 2).min(max_step)`.
- Si el TTL expira pero la ventana aún no se ha agotado, se descartan los IDs restantes: los no consumidos o inactivos durante más de dos TTL se reinician a 8; si se ha consumido más de la mitad, se mantiene el paso original para evitar oscilaciones cerca del umbral; en caso contrario, se reduce un nivel según `used.next_power_of_two()`.
- Cada reclamación se limita a `type_max - current`, de modo que nunca supere el límite del tipo de columna; si realmente se agota, se devuelve `AutoIdErr::Overflow` con SQLSTATE `22003`.

### Caché acotado

- `BoundedAutoIdCache`: ranuras de `hio_slab::Slab`, lista enlazada doble invasiva de `u32` e índice de `ihash::HashMap`; los aciertos, las inserciones y las expulsiones son todos O(1).
- Se registra `hio::try_register_reclaim` para reducir a la mitad la capacidad bajo presión de memoria; `reclaim(target_cnt)` permite un recorte activo.
- `sweep_expired(now_ms)` limpia las ventanas inactivas; `invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` se utilizan para invalidar claves tras operaciones DROP y DDL remotos, mientras que `clear()` vacía por completo la caché.
- Las asignaciones concurrentes de la misma clave caliente se agrupan mediante `SingleFlight` local en una única RPC de almacenamiento, y los esperantes comparten la nueva ventana.

### Lotes y ciclo de vida

- `alloc_batch(key, kind, count, now_ms)`: si queda espacio suficiente en la caché, se divide directamente; en caso contrario, se reclama de una vez según `step.max(count.next_power_of_two()).max(count)`, garantizando un rango contiguo y estrictamente creciente; si el espacio restante del tipo no es suficiente, se devuelve `Overflow` y se conservan los IDs restantes en la caché para asignaciones de una sola fila.
- `try_rollback_last(key, allocated_id)`: solo si ese ID sigue siendo el último valor entregado en la ventana local, revierte `next`, para su uso en reintentos de `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: avanza de forma monótona el nivel de agua del almacenamiento y sincroniza la ventana local con el nivel devuelto; tras un `INSERT` explícito, un `setval` o un `RESTART`, no se producen colisiones. El extremo de la ventana local se eleva hasta dicho nivel y, al alcanzar el límite del tipo, ya no se emiten solicitudes de almacenamiento innecesarias.

### Almacenamiento

- La clave es `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: en `SYS_AUTOID`, realiza primero lectura y luego escritura con el mismo `start_ts`; para filas inexistentes utiliza `Assertion::NotExist` y, para las existentes, `Assertion::Exist`; tras un conflicto, reintenta con un retroceso aleatorio acotado de 1–16 milisegundos, hasta un máximo de 16 rondas; si se agota, devuelve `40001`.
- `AutoIdStore::fetch_add_budget`: transmite el `TimeoutBudget` de la sentencia del llamador a la lectura, la preescritura y el commit; al inicio de cada ronda comprueba el plazo y, si se excede, devuelve `57014`.
- `MemAutoIdStore`: implementación en memoria de un solo hilo, destinada a pruebas y a ejecuciones en una sola máquina; `pause_next_fetch()` es un gancho de prueba determinista expuesto únicamente por la implementación en memoria.
- `SysIdAllocator`: sobre la misma caché de ventanas adaptativas, proporciona la asignación de tablas, esquemas, vistas, secuencias, OID, números de fila, números de documentos GIN, números de tareas de GC y números de trabajos DDL; todos los nodos sin estado comparten la misma fila de nivel de agua.
