# anydb_autoid

Asignación adaptativa e autoincrementable de IDs en anydb e xanela de memoria limitada.

Cada secuencia conserva na memoria un intervalo de IDs xa reclamados, de modo que as insercións habituais xa non acceden a TiKV; só cando se esgota a xanela se realiza unha actualización condicional para reclamar o intervalo seguinte. O paso parte de 8; se se esgota no prazo dun minuto, duplícase, e tras un período de inactividade redúcese segundo o uso real. Así, as insercións por lotes manteñen poucos RPC e os baleiros tras un reinicio ou unha expulsión redúcense ao mínimo.

As xanelas almacénanse nun LRU de capacidade fixa, e cada núcleo pode manter como máximo `65536` secuencias residentes; por iso, o crecemento do número de inquilinos non incrementa a memoria heap.

## Uso

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Ao reintentar por conflito o último ID non consumido, recupérao no seu lugar para non deixar baleiros.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Un INSERT de varias liñas reclama dunha soa vez un intervalo continuo.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` pásao o chamador; nas probas permite controlar con precisión os límites do TTL, mentres que no entorno de produción se usa un reloxo monótono de milisegundos.

## Interfaz

### Xanelas e pasos

- `AutoIdKey`: constrúese mediante `AutoIdKey::system(kind, tenant_id, db_id)` ou `AutoIdKey::column(tenant_id, db_id, table_id, col_id)`; nas secuencias de columnas, o número de táboa de 31 bits e o número de columna de 32 bits codifícanse en `seq_id`, mentres que o bit máis significativo marca o ámbito do identificador do sistema. `from_raw(tenant_id, db_id, seq_id)` reconstrúe a mesma clave a partir da tripla extraída de `SYS_AUTOID`.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` corresponden ás secuencias SQL; `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` corresponden aos ámbitos de identificadores globais do clúster.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Nun arranque en frío, `step = 8`; se a xanela se esgota dentro do TTL, `step = (step * 2).min(max_step)`.
- Cando expira o TTL pero a xanela aínda non se esgotou, descártanse os IDs restantes: se non se consumiron ou permanecen inactivos durante máis de dous TTL, restáuranse a 8; se se consumiu máis da metade, mantense o paso orixinal para evitar oscilacións arredor do limiar; noutro caso, redúcese un nivel segundo `used.next_power_of_two()`.
- Cada reclamación limítase a `type_max - current` para non superar nunca o límite do tipo da columna; se realmente se esgota, devólvese `AutoIdErr::Overflow` e o SQLSTATE é `22003`.

### Caché limitado

- `BoundedAutoIdCache`: ranuras de `hio_slab::Slab`, unha lista dobremente enlazada invasiva de `u32` e un índice de `ihash::HashMap`; as coincidencias, insercións e expulsións teñen todas complexidade O(1).
- Rexístrase `hio::try_register_reclaim` para reducir a capacidade á metade cando hai presión de memoria; `reclaim(target_cnt)` permite realizar un recorte de forma explícita.
- `sweep_expired(now_ms)` elimina as xanelas inactivas; `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` úsanse para invalidar tras un DROP ou un DDL remoto, e `clear()` baleira toda a caché.
- As asignacións concurrentes da mesma clave quente combínanse localmente mediante `SingleFlight` nun único RPC de almacenamento, e os esperantes comparten a nova xanela.

### Lotes e ciclo de vida

- `alloc_batch(key, kind, count, now_ms)`: se queda capacidade suficiente na caché, divídese directamente; se non, reclámase dunha soa vez segundo `step.max(count.next_power_of_two()).max(count)`, garantindo un intervalo continuo e estritamente crecente. Se non queda capacidade suficiente para o tipo, devólvese `Overflow` e consérvanse os IDs restantes na caché para asignacións dunha soa liña.
- `try_rollback_last(key, allocated_id)`: só se retrocede o `next` cando ese ID segue sendo o último valor entregado da xanela local; úsase para reintentos de `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: avanza de maneira monótona o nivel de almacenamento e sincroniza a xanela local co nivel devolto; tras un `INSERT` explícito, `setval` ou `RESTART` non se producen colisións. O extremo da xanela local ascende ata ese nivel e, ao alcanzar o límite do tipo, deixan de enviarse solicitudes inútiles ao almacenamento.

### Almacenamento

- A clave é `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: en `SYS_AUTOID` realiza primeiro unha lectura e despois unha escritura co mesmo `start_ts`; se a liña non existe, usa `Assertion::NotExist`, e se existe, `Assertion::Exist`. Tras un conflito, reintenta con atrasos aleatorios limitados entre 1 e 16 milisegundos, ata un máximo de 16 intentos; se se esgota, devólvese `40001`.
- `AutoIdStore::fetch_add_budget`: pasa o `TimeoutBudget` da instrución do chamador á lectura, á preescritura e á confirmación; compróbase o prazo antes de cada intento e, se expira, devólvese `57014`.
- `MemAutoIdStore`: implementación en memoria de un só fío, destinada a probas e a execución nunha única máquina; `pause_next_fetch()` é un gancho determinista para probas, exposto unicamente pola implementación en memoria.
- `SysIdAllocator`: sobre a mesma caché de xanelas adaptativas proporciona asignacións para táboas, esquemas, vistas, secuencias, OID, números de liña, documentos GIN, números de tarefas GC e traballos DDL; todos os nós sen estado comparten a mesma liña de nivel.
