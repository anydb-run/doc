# anydb_autoid

Adaptivní přidělování autoincrementálních ID a omezené paměťové okno v anydb.

Každá sekvence si v paměti drží segment již převzatých ID, běžné vložení už nevyžaduje přístup k TiKV; až se okno vyčerpá, provede se jednorázová podmíněná aktualizace k převzetí dalšího segmentu. Krok začíná na 8; pokud se během jedné minuty vyčerpá, zdvojnásobí se. Po uplynutí doby nečinnosti se zmenšuje podle skutečného využití, takže hromadné vložení si zachovává nízký počet RPC a zároveň omezuje mezery po restartu nebo vyřazení na minimum.

Okna se uchovávají v LRU s pevnou kapacitou; na jedno jádro může být současně rezidentních maximálně `65536` sekvencí, takže růst počtu tenantů nezvyšuje spotřebu halda paměti.

## Použití

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Při opakování kvůli konfliktu se nespotřebované poslední ID zpět použije na místě, takže nevznikají mezery.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Víceřádkové INSERT si jednorázově vezme souvislý interval.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` předává volající; v testech lze přesně řídit hranice TTL, v produkčním prostředí se používá monotónní milisekundové hodiny.

## Rozhraní

### Okna a krok

- `AutoIdKey`: konstruuje se pomocí `AutoIdKey::system(kind, tenant_id, db_id)` nebo `AutoIdKey::column(tenant_id, db_id, table_id, col_id)`; u sloupcových sekvencí se 31bitové číslo tabulky a 32bitové číslo sloupce zakódují do `seq_id`, systémová identifikační doména se označí nejvyšším bitem. `from_raw(tenant_id, db_id, seq_id)` znovu vytvoří tentýž klíč ze tripletu extrahovaného z `SYS_AUTOID`.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` odpovídají SQL sekvencím; `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` odpovídají globálním identifikátorovým doménám clusteru.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Při studeném startu `step = 8`; pokud se okno vyčerpá v rámci TTL, nastaví se `step = (step * 2).min(max_step)`.
- Při vypršení TTL, ale ještě před vyčerpáním okna, se zbývající ID zahodí: pokud nebyla spotřebována nebo jsou nečinná déle než dvě TTL, krok se resetuje na 8; pokud bylo spotřebováno více než polovina, původní krok se zachová, aby se předešlo oscilacím u prahu; jinak se krok zmenší o jednu úroveň podle `used.next_power_of_two()`.
- Při každém převzetí se hodnota omezí na `type_max - current`, takže nikdy nepřekročí horní mez typu sloupce; po skutečném vyčerpání se vrátí `AutoIdErr::Overflow`, SQLSTATE `22003`.

### Omezená mezipaměť

- `BoundedAutoIdCache`: sloty `hio_slab::Slab`, intruzivní dvousměrný seznam `u32` a index `ihash::HashMap`; zásah, vložení i vyřazení mají složitost O(1).
- Registruje se `hio::try_register_reclaim`, který při paměťovém tlaku ořízne kapacitu na polovinu; `reclaim(target_cnt)` umožňuje aktivní oříznutí.
- `sweep_expired(now_ms)` odstraní nečinná okna; `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` slouží k zneplatnění po DROP a vzdáleném DDL, `clear()` vymaže celou mezipaměť.
- Souběžná přidělení stejného horkého klíče se prostřednictvím lokálního `SingleFlight` sloučí do jednoho RPC do úložiště; čekající operace sdílejí nové okno.

### Hromadové a životní cyklus

- `alloc_batch(key, kind, count, now_ms)`: když mezipaměť má dostatek ID, jednoduše je rozřeže; když ne, jednorázově vezme `step.max(count.next_power_of_two()).max(count)` a zaručí souvislý a přísně rostoucí interval; pokud v daném typu nestačí zbývající ID, vrátí `Overflow` a ponechá zbývající ID v mezipaměti pro přidělení jednotlivých řádků.
- `try_rollback_last(key, allocated_id)`: vrátí `next` pouze tehdy, je-li toto ID stále poslední úspěšně předanou hodnotou v lokálním okně; slouží k opakování v rámci `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: monotónně posune vodní hladinu v úložišti a pomocí vrácené hladiny synchronizuje lokální okno; po explicitním `INSERT`, `setval` nebo `RESTART` nedojde ke kolizi. Horní okraj lokálního okna se zvedne na hladinu a po dosažení horní meze typu se už neposílají zbytečné požadavky do úložiště.

### Úložiště

- Klíč má tvar `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: u `SYS_AUTOID` provede s tímž `start_ts` nejdřív čtení, pak zápis; pro chybějící řádek použije `Assertion::NotExist`, pro existující `Assertion::Exist`; po konfliktu opakuje s omezeným náhodným posunem 1–16 ms, maximálně 16 kol; po vyčerpání vrací `40001`.
- `AutoIdStore::fetch_add_budget`: předává `TimeoutBudget` příkazu volajícího do čtení, předpsání i potvrzení; před každým kolem zkontroluje.deadline, při překročení vrací `57014`.
- `MemAutoIdStore`: jednovláknová implementace v paměti pro testování a běh na jednom stroji; `pause_next_fetch()` je deterministický testovací háček dostupný pouze u této paměťové implementace.
- `SysIdAllocator`: na téže adaptivní mezipaměti oken zajišťuje přidělování čísel tabulek, schémat, zobrazení, sekvencí, OID, řádků, dokumentů GIN, úloh GC a úloh DDL; všechny bezstavové uzly sdílejí stejný řádek vodní hladiny.
