# anydb_autoid

Alocare adaptivă a ID-urilor auto-incrementate și ferestre de memorie cu limită în anydb.

Fiecare secvență păstrează în memorie un interval de ID-uri deja revendicate, astfel încât inserările obișnuite nu mai accesează TiKV; abia când fereastra se epuizează se utilizează o actualizare condiționată pentru a revendica intervalul următor. Pasul pornește de la 8; dacă se epuizează în decurs de 1 minut, se dublează, iar după expirarea timpului de inactivitate se reduce în funcție de utilizarea reală. Astfel, inserările în lot mențin un număr redus de RPC-uri, iar golurile apărute după repornire sau eliminare sunt reduse la minimum.

Ferestrele sunt stocate într-o structură LRU cu capacitate fixă; un singur nucleu poate menține cel mult `65536` de secvențe rezidente, astfel încât creșterea numărului de chiriași nu duce la o creștere a memoriei heap.

## Utilizare

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // La reîncercarea din cauza unui conflict, se recuperează pe loc ultimul ID neconsumat, fără a lăsa goluri.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Pentru INSERT pe mai multe rânduri, se revendică o singură dată un interval continuu.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` este transmis de către apelant; în teste, permite controlul precis al limitelor TTL, iar în mediul de producție se utilizează un ceas monoton în milisecunde.

## Interfețe

### Ferestre și pași

- `AutoIdKey`: se construiește prin `AutoIdKey::system(kind, tenant_id, db_id)` sau `AutoIdKey::column(tenant_id, db_id, table_id, col_id)`; secvențele de coloane codifică 31 de biți ai ID-ului tabelului și 32 de biți ai ID-ului coloanei în `seq_id`, iar domeniul de identificare al sistemului marchează bitul de ordin superior. `from_raw(tenant_id, db_id, seq_id)` reconstruiește aceeași cheie din tripletul extras din `SYS_AUTOID`.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` corespund secvențelor SQL; `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` corespund domeniilor de identificare globale ale clusterului.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- La pornirea la rece, `step = 8`; dacă fereastra se epuizează în intervalul TTL, `step = (step * 2).min(max_step)`.
- Când TTL-ul expiră, dar fereastra nu s-a epuizat, ID-urile rămase sunt abandonate: dacă nu au fost consumate sau au rămas inactive mai mult de două TTL-uri, pasul se resetează la 8; dacă s-a consumat mai mult de jumătate, se menține pasul curent pentru a evita oscilațiile în jurul pragului; în caz contrar, se reduce cu un nivel conform `used.next_power_of_two()`.
- Fiecare preluare este limitată la `type_max - current` și nu depășește niciodată limita tipului de coloană; după epuizarea efectivă se returnează `AutoIdErr::Overflow`, cu SQLSTATE `22003`.

### Cache cu limită

- `BoundedAutoIdCache`: sloturi `hio_slab::Slab`, listă bidirecțională cu `u32` de tip intruziv și indexare cu `ihash::HashMap`; găsirea, inserarea și eliminarea au complexitate O(1).
- Se înregistrează `hio::try_register_reclaim` pentru a reduce capacitatea la jumătate sub presiune de memorie; `reclaim(target_cnt)` permite reducerea activă.
- `sweep_expired(now_ms)` curăță ferestrele inactive; `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` sunt folosite pentru invalidare la DROP și la DDL-uri remote, iar `clear()` golește întregul cache.
- Alocările concurente pentru aceeași cheie activă sunt consolidate local printr-un `SingleFlight` într-un singur RPC de stocare, iar așteptătorii partajează noua fereastră.

### Loturi și ciclu de viață

- `alloc_batch(key, kind, count, now_ms)`: dacă există suficient spațiu în cache, se împarte direct; în caz contrar, se preia o singură dată conform `step.max(count.next_power_of_two()).max(count)`, garantând un interval continuu și strict crescător; dacă spațiul pentru tip este insuficient, se returnează `Overflow`, păstrând ID-urile rămase în cache pentru alocări pe o singură linie.
- `try_rollback_last(key, allocated_id)`: anulează `next` doar dacă acel ID este încă ultima valoare livrată din fereastra locală, pentru reîncercări `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: avansează monoton nivelul de stocare și sincronizează fereastra locală cu nivelul returnat; după `INSERT` explicit, `setval`, `RESTART` nu apar coliziuni. Capătul ferestrei locale este ridicat sincronizat la nivelul de stocare, iar la atingerea limitei tipului nu se mai emit cereri inutile către stocare.

### Stocare

- Cheia este `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: pe `SYS_AUTOID`, citește mai întâi și scrie apoi cu același `start_ts`; pentru rândurile lipsă se folosește `Assertion::NotExist`, iar pentru cele existente se folosește `Assertion::Exist`; în caz de conflict, se reîncearcă cu un jitter limitat între 1–16 ms, până la maximum 16 runde; la epuizare se returnează `40001`.
- `AutoIdStore::fetch_add_budget`: transmite `TimeoutBudget`-ul instrucțiunii apelante către citire, pre-scriere și commit; înainte de fiecare rundă se verifică termenul limită, iar la depășire se returnează `57014`.
- `MemAutoIdStore`: implementare în memorie, single-thread, pentru teste și rulare pe o singură mașină; `pause_next_fetch()` este un hook de testare determinist expus doar de implementarea în memorie.
- `SysIdAllocator`: oferă alocări pentru tabele, scheme, vizualizări, secvențe, OID-uri, numere de rând, numere de documente GIN, numere de sarcini GC și numere de joburi DDL peste același cache de fereastră adaptivă; toate nodurile fără stare partajează același rând de nivel.
