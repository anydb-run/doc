# anydb_autoid

anydb:s adaptiva fördelning av självökande ID:n med begränsade minnesfönster.

Varje sekvens behåller ett hämtat ID-intervall i minnet, så vanliga insättningar behöver inte längre anropa TiKV; först när fönstret är slut används en enda villkorsuppdatering för att hämta nästa intervall. Steglängden börjar på 8 och dubblas om den tar slut inom 1 minut; efter en inaktivitetstid minskas den i enlighet med den faktiska användningen, vilket håller antalet RPC-anrop nere vid batchinsättningar och begränsar tomrum efter omstarter eller borttagning.

Fönstren lagras i en LRU med fast kapacitet; en enskild kärna kan som mest ha `65536` sekvenser aktiva, så en ökning av antalet hyresgäster höjer inte heap-minnesanvändningen.

## Användning

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Vid återförsök på grund av konflikt återanvänds det oåterkallade sista ID:t på plats utan att lämna några tomrum.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // En INSERT med flera rader hämtar ett sammanhängande intervall på ett enda anrop.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` skickas in av anroparen så att TTL-gränserna kan styras exakt i tester. I produktionsmiljö används en monoton millisekundklocka.

## Gränssnitt

### Fönster och steglängd

- `AutoIdKey`: konstruerad med `AutoIdKey::system(kind, tenant_id, db_id)` eller `AutoIdKey::column(tenant_id, db_id, table_id, col_id)`; kolumnsekvenser kodar 31 bitar för tabellnummer och 32 bitar för kolumnnummer i `seq_id`, medan systemets identitetsområde markeras med den högsta biten. `from_raw(tenant_id, db_id, seq_id)` återskapar samma nyckel från den trippel som extraherats från `SYS_AUTOID`.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` motsvarar SQL-sekvenser; `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` motsvarar klustrets globala identitetsområden.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Vid kallstart är `step = 8`; om fönstret tar slut inom TTL-tiden blir `step = (step * 2).min(max_step)`.
- Om TTL-tiden löper ut men fönstret inte är slut kasseras de återstående ID:n: de oåterkallade eller inaktiva efter mer än två TTL-perioder återställs till 8; om mer än hälften har använts behålls den ursprungliga steglängden för att undvika oscillationer kring tröskelvärdet; annars minskas den med en nivå enligt `used.next_power_of_two()`.
- Varje tilldelning begränsas med `type_max - current` så att den aldrig överskrider kolumntypens övre gräns; när gränsen faktiskt nås returneras `AutoIdErr::Overflow` med SQLSTATE `22003`.

### Begränsad cache

- `BoundedAutoIdCache`: `hio_slab::Slab`-platser, en invasiv `u32`-dubbellänkad lista och ett `ihash::HashMap`-index; träffar, insättningar och borttagningar är alla O(1).
- Registrerar `hio::try_register_reclaim`; vid minnespress klippas kapaciteten till hälften. `reclaim(target_cnt)` kan anropas för att aktivt minska.
- `sweep_expired(now_ms)` rensar inaktiva fönster; `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` används för att ogiltigförklara poster vid DROP och fjärrstyrda DDL-operationer; `clear()` rensar hela cachen.
- Samtidiga tilldelningar av samma heta nyckel slås samman lokalt med `SingleFlight` till ett enda lagrings-RPC; väntande anropare delar det nya fönstret.

### Batchning och livscykel

- `alloc_batch(key, kind, count, now_ms)`: om det finns tillräckligt med utrymme i cachen delas det direkt upp; annars hämtas ett intervall i ett enda anrop enligt `step.max(count.next_power_of_two()).max(count)`, vilket garanterar ett sammanhängande och strikt växande intervall; om typens återstående utrymme inte räcker returneras `Overflow`, medan de återstående ID:n i cachen bevaras för tilldelning av enskilda rader.
- `try_rollback_last(key, allocated_id)`: återställer endast `next` om ID:t fortfarande är det sista levererade värdet i det lokala fönstret, för att användas vid återförsök med `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: flyttar fram lagringsnivån monotont och synkroniserar det lokala fönstret med den återställda nivån; efter explicita `INSERT`, `setval` eller `RESTART` uppstår inga kollisioner. Slutet på det lokala fönstret höjs i synk med nivån, och när typens övre gräns nås görs inga fler meningslösa anrop till lagringen.

### Lagring

- Nyckeln är `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: läser först och skriver sedan på `SYS_AUTOID` med samma `start_ts`; saknade rader använder `Assertion::NotExist` och befintliga rader använder `Assertion::Exist`; vid konflikt görs återförsök med begränsad slumpmässig fördröjning på 1–16 ms, upp till 16 runder; när alla försök är slut returneras `40001`.
- `AutoIdStore::fetch_add_budget`: skickar anroparens anrops `TimeoutBudget` till läsning, förskrivning och commit; tidsgränsen kontrolleras innan varje runda börjar, och vid överskridning returneras `57014`.
- `MemAutoIdStore`: en enkeltrådad minnesimplementation för tester och körning på en enskild maskin; `pause_next_fetch()` är en deterministisk testkrok som endast exponeras för minnesimplementationen.
- `SysIdAllocator`: tillhandahåller tilldelning av tabell-, schema-, vy-, sekvens-, OID-, radnummer-, GIN-dokument-, GC-uppgifts- och DDL-jobb-ID på samma adaptiva fönstercache; alla tillståndslösa noder delar samma nivårad i lagringen.
