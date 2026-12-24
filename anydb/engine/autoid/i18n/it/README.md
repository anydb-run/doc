# anydb_autoid

Assegnazione adattiva degli ID autoincremento e finestra di memoria a portata limitata per anydb.

Ogni sequenza conserva in memoria un blocco di ID già acquisiti; le inserzioni ordinarie non accedono più a TiKV, solo quando la finestra si esaurisce si effettua un singolo aggiornamento condizionato per acquisire il blocco successivo. Il passo parte da 8; se la finestra si esaurisce entro 1 minuto raddoppia, mentre dopo un timeout di inattività si ridimensiona in base all'effettivo utilizzo, così da mantenere poche RPC per le inserzioni batch e contenere al minimo le lacune dopo riavvio o espulsione.

Le finestre sono archiviate in una coda LRU a capacità fissa; un singolo core può trattenere al massimo `65536` sequenze residenti, pertanto l'aumento del numero di organizzazioni non incrementa l'utilizzo della memoria heap.

## Utilizzo

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Al conflitto, se l'ultimo ID non è stato consumato, viene recuperato in loco senza lasciare lacune.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Un INSERT multi-riga acquisisce un intervallo continuo in un'operazione.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` è fornito dal chiamante, permettendo ai test di controllare con precisione il confine del TTL; in ambiente di produzione si utilizza un orologio monotono in millisecondi.

## Interfaccia

### Finestra e passo

- `AutoIdKey`: viene costruito tramite `AutoIdKey::system(kind, org_id, db_id)` o `AutoIdKey::column(org_id, db_id, table_id, col_id)`; per le sequenze di colonna, i 31 bit del numero di tabella e i 32 bit del numero di colonna vengono codificati in `seq_id`, mentre il dominio di identificazione del sistema è contrassegnato dal bit più significativo. `from_raw(org_id, db_id, seq_id)` ricostruisce la stessa chiave a partire dalla terna estratta da `SYS_AUTOID`.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` corrispondono alle sequenze SQL; `Oid`, `PhysTable`, `Org`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` corrispondono ai domini di identificazione globali del cluster.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Al cold start `step = 8`; se la finestra si esaurisce entro il TTL, `step = (step * 2).min(max_step)`.
- Allo scadere del TTL con finestra non esaurita, gli ID residui vengono scartati: se non consumati o inattivi per più di due TTL, il passo si azzera a 8; se consumati oltre la metà si mantiene il passo originale per evitare oscillazioni vicino alla soglia; altrimenti si riduce di un livello con `used.next_power_of_two()`.
- Ogni acquisizione è clamped su `type_max - current`, non superando mai il limite del tipo di colonna; a esaurimento effettivo viene restituito `AutoIdErr::Overflow` con SQLSTATE `22003`.

### Cache a portata limitata

- `BoundedAutoIdCache`: slot di `hio_slab::Slab`, lista a doppio puntatore `u32` intrusiva e indice `ihash::HashMap`; hit, inserimento ed espulsione sono tutti in O(1).
- Registrazione di `hio::try_register_reclaim`: sotto pressione di memoria si riduce a metà capacità; `reclaim(target_cnt)` consente una riduzione attiva.
- `sweep_expired(now_ms)` rimuove le finestre inattive; `invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` vengono utilizzati per l'invalidazione in seguito a DROP e DDL remoti, mentre `clear()` svuota l'intera cache.
- Le allocazioni concorrenti sulla stessa chiave calda vengono aggregate in un'unica RPC di storage tramite `SingleFlight` locale; gli attensori condividono la nuova finestra.

### Batch e ciclo di vita

- `alloc_batch(key, kind, count, now_ms)`: se la cache ha margine sufficiente, taglia direttamente; in caso contrario effettua un'unica acquisizione con `step.max(count.next_power_of_two()).max(count)`, garantendo un intervallo continuo e strettamente crescente; se il margine del tipo non è sufficiente restituisce `Overflow` e conserva nella cache gli ID residui per l'allocazione su riga singola.
- `try_rollback_last(key, allocated_id)`: arretra `next` solo se quell'ID è ancora l'ultimo valore consegnato dalla finestra locale, a disposizione dei ritentativi `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: avanza in modo monotono il watermark di storage e sincronizza la finestra locale con il watermark restituito; dopo un `INSERT` esplicito, `setval` o `RESTART` non si verificano collisioni. L'estremità della finestra locale viene innalzata in sincronia al watermark; una volta raggiunto il limite del tipo, non vengono più emesse richieste di storage inutili.

### Storage

- La chiave è `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: su `SYS_AUTOID`, con lo stesso `start_ts`, esegue prima la lettura e poi la scrittura; per le righe assenti usa `Assertion::NotExist`, per le righe presenti usa `Assertion::Exist`; in caso di conflitto esegue un backoff ritentativo con jitter limitato a 1–16 ms, per un massimo di 16 round; a esaurimento restituisce `40001`.
- `AutoIdStore::fetch_add_budget`: trasmette la `TimeoutBudget` dello statement del chiamante alla lettura, alla pre-scrittura e al commit, verificando la scadenza all'inizio di ogni round; in caso di timeout restituisce `57014`.
- `MemAutoIdStore`: implementazione in-memory a singolo thread, destinata a test ed esecuzione su singola istanza; `pause_next_fetch()` è un hook di test deterministico esposto solo dall'implementazione in-memory.
- `SysIdAllocator`: sopra la medesima cache a finestra adattiva fornisce l'allocazione di tabelle, schemi, viste, sequenze, OID, numeri di riga, numeri di documento GIN, numeri di task GC e numeri di job DDL; tutti i nodi stateless condividono la stessa riga di watermark.
