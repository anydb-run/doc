# anydb_autoid

Assignació adaptativa d'IDs autoincrementals i finestra de memòria acotada d'anydb.

Cada seqüència reserva a la memòria un interval d'IDs ja assignats, de manera que les insercions normals ja no accedeixen a TiKV; només quan s'esgota la finestra es fa una actualització condicional per obtenir el següent interval. El pas parteix de 8 i, si s'esgota en menys d'un minut, es duplica; després d'un temps d'inactivitat, es redueix segons l'ús real. Això permet que les insercions per lots mantinguin pocs RPC i, alhora, redueix considerablement els buits després d'un reinici o una expulsió.

Les finestres es guarden en una estructura LRU de capacitat fixa, i cada nucli pot mantenir com a màxim `65536` seqüències resident, de manera que l'augment del nombre de locataris no eleva l'ús de memòria heap.

## Ús

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // En reintentar per conflicte l'últim ID no consumit, es recupera in situ i no es deixen buits.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Un INSERT de diverses files obté d'una sola vegada un interval contigu.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` el proporciona el cridador; en proves es pot controlar amb precisió el límit de TTL, mentre que en entorn de producció s'utilitza un rellotge monòton de mil·lisegons.

## Interfície

### Finestres i passos

- `AutoIdKey`: es construeix mitjançant `AutoIdKey::system(kind, tenant_id, db_id)` o `AutoIdKey::column(tenant_id, db_id, table_id, col_id)`; per a les seqüències de columnes, el número de taula de 31 bits i el número de columna de 32 bits s'encodegen a `seq_id`, mentre que el bit més significatiu marca el domini d'identificació del sistema. `from_raw(tenant_id, db_id, seq_id)` reconstrueix la mateixa clau a partir de la tripleta extreta de `SYS_AUTOID`.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` corresponen a seqüències SQL; `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` corresponen a dominis d'identificació globals del clúster.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- En la iniciació en fred, `step = 8`; si la finestra s'esgota dins del TTL, `step = (step * 2).min(max_step)`.
- Quan expira el TTL però la finestra encara conté IDs, es descarten els restants: si no s'han consumit o han estat inactius durant més de dos TTL, el pas es reinicialitza a 8; si se n'ha consumit més de la meitat, es manté el pas original per evitar oscil·lacions al voltant del llindar; en cas contrari, es redueix un nivell segons `used.next_power_of_two()`.
- Cada assignació es limita a `type_max - current` i mai no supera el límit del tipus de columna; si realment s'esgota, es retorna `AutoIdErr::Overflow` amb SQLSTATE `22003`.

### Memòria cau acotada

- `BoundedAutoIdCache`: ranures de `hio_slab::Slab`, llista enllaçada doble intrusiva d'`u32` i índex d'`ihash::HashMap`; les coincidències, les insercions i les expulsions tenen complexitat O(1).
- S'registra `hio::try_register_reclaim` per reduir la capacitat a la meitat quan hi ha pressió de memòria; `reclaim(target_cnt)` permet fer aquest ajust de manera explícita.
- `sweep_expired(now_ms)` neteja les finestres inactives; `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` s'utilitzen per invalidar les dades després de DROP i DDL remots, i `clear()` buida tota la memòria cau.
- Les assignacions concurrents de la mateixa clau calenta es fusionen localment mitjançant `SingleFlight` en un únic RPC d'emmagatzematge, i els esperants comparteixen la nova finestra.

### Llots i cicle de vida

- `alloc_batch(key, kind, count, now_ms)`: si queda prou espai a la memòria cau, es divideix directament; si no, s'obté d'una sola vegada segons `step.max(count.next_power_of_two()).max(count)`, garantint un interval contigu i estrictament creixent; si no queda prou espai segons el tipus, es retorna `Overflow` i es conserven els IDs restants de la memòria cau per a assignacions d'una sola fila.
- `try_rollback_last(key, allocated_id)`: només si aquest ID continua sent l'últim valor lliurat de la finestra local, retrocedeix `next` per reutilitzar-lo en un reintent d'`ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: eleva monòtonament el nivell d'aigua d'emmagatzematge i sincronitza la finestra local amb el nivell retornat; després d'un `INSERT` explícit, `setval` o `RESTART`, no es produeixen col·lisions. L'extrem de la finestra local s'eleva fins al nivell d'aigua i, quan s'assoleix el límit del tipus, ja no es fan sol·licituds innecessàries a l'emmagatzematge.

### Emmagatzematge

- La clau és `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: sobre `SYS_AUTOID`, primer llegeix i després escriu amb el mateix `start_ts`; si la fila falta, utilitza `Assertion::NotExist`, i si existeix, `Assertion::Exist`; després d'un conflicte, reintenta amb un retard aleatori acotat d'1–16 mil·lisegons, fins a un màxim de 16 intents; si s'esgota, retorna `40001`.
- `AutoIdStore::fetch_add_budget`: transmet el `TimeoutBudget` de l' instrucció del cridador a la lectura, l'escriptura preliminar i la confirmació; comprova el termini abans de cada intent i, si s'excedeix, retorna `57014`.
- `MemAutoIdStore`: implementació en memòria d'un únic fil, destinada a proves i a l'execució en una sola màquina; `pause_next_fetch()` és un ganxo determinista per a proves, exposat només per a aquesta implementació.
- `SysIdAllocator`: sobre la mateixa memòria cau de finestres adaptatives, proporciona assignacions per a taules, esquemes, vistes, seqüències, OID, números de fila, documents GIN, números de tasques GC i treballs DDL; tots els nodes sense estat comparteixen la mateixa fila de nivell d'aigua.
