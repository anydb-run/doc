# anydb_autoid

Shpërndarja adaptuese e ID-ve vetërritëse dhe dritarja me kufi e memorisë në anydb.

Çdo sekuencë ruan në memorie një interval ID-shë të marrë paraprakisht; futjet e zakonshme nuk i qasen më TiKV, ndërsa vetëm kur dritarja shterohet përdoret një përditësim kushtëz për të marrë intervalin tjetër. Hapi fillon nga 8; nëse shterohet brenda 1 minute, dyfishohet, ndërsa pas skadimit të kohës së qetësishme tkurret sipas përdorimit real. Kështu, futjet në grupe kanë pak RPC, dhe boshllëqet pas rindërtimit ose dëbimit mbajnë vlerë shumë të vogël.

Dritaret ruhen në një LRU me kapacitet të fiksuar; çdo bërthamë mund të mbajë deri në `65536` sekuencë në mënyrë të qëndrueshme, prandaj rritja e numrit të qiradhënësve nuk e rrit përdorimin e memorisë heap.

## Përdorimi

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Kur riprovohet për shkak të konfliktit, ID-ja e fundit e papërdorur rikthehet në vendin e saj pa lënë boshllëqe.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Një INSERT me shumë rreshta merr një herë një interval të vazhdueshëm.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` kalohet nga thirrësi; gjatë testimeve mund të kontrollohen me saktësi kufijtë e TTL-së, ndërsa në mjedisin prodhues përdoret një orë monotone në milisekonda.

## Interfaqet

### Dritarja dhe hapi

- `AutoIdKey`: krijohet me `AutoIdKey::system(kind, tenant_id, db_id)` ose `AutoIdKey::column(tenant_id, db_id, table_id, col_id)`; për sekuencat e kolonave, 31 bitët e numrit të tabelës dhe 32 bitët e numrit të kolonës kodohen në `seq_id`, ndërsa fusha e identifikuesit të sistemit shënohet me bit-in më të lartë. `from_raw(tenant_id, db_id, seq_id)` rindërton të njëjtin çelës nga treshja e nxjerrë nga `SYS_AUTOID`.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` i përgjigjen sekuencave SQL; `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` i përgjigjen fushave globale të identifikuesve të klasterit.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Në nisjen e ftohtë `step = 8`; nëse dritarja shterohet brenda TTL-së, `step = (step * 2).min(max_step)`.
- Nëse TTL-ja skadon por dritarja nuk është shteruar, ID-shet e mbetura hidhen: ato të papërdorura ose të qetë për më shumë se dy TTL rregullohen në 8; nëse më shumë se gjysma janë përdorur, ruhet hapi origjinal për të shmangur luhatjet pranë pragut; përndryshe, tkurret me një nivel sipas `used.next_power_of_two()`.
- Çdo marrje kufizohet sipas `type_max - current` dhe nuk e tepron kurrë kufirin e llojit të kolonës; kur shterohet plotësisht, kthehet `AutoIdErr::Overflow`, me SQLSTATE `22003`.

### Keshja me kufi

- `BoundedAutoIdCache`: slot-e të `hio_slab::Slab`, një listë e dyfishtë lidhëse intruzive me `u32` dhe një indeks `ihash::HashMap`; gjetja, futja dhe eliminimi janë të gjitha O(1).
- Regjistrohet `hio::try_register_reclaim` për ta tkurrur në gjysmën e kapacitetit kur memoria është e stresuar; `reclaim(target_cnt)` mund ta tkurret aktivisht.
- `sweep_expired(now_ms)` pastron dritaret e qetë; `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` përdoren për pavlefshmëri nga DROP dhe DDL nga distanca, ndërsa `clear()` zbraz të gjithë keshën.
- Shpërndarjet konkurrente të të njëjtit çelës të nxehtë bashkohen lokalisht me `SingleFlight` në një RPC të vetëm ndaj storazhit, ndërsa pritësit ndajnë dritaren e re.

### Grumbullimi dhe cikli i jetës

- `alloc_batch(key, kind, count, now_ms)`: kur në keshë ka mjaftueshëm vend, ndarja bëhet drejtpërdrejt; nëse jo, merret një herë sipas `step.max(count.next_power_of_two()).max(count)`, duke garantuar një interval të vazhdueshëm dhe rritje strikte; kur mbetet pak hapësirë sipas llojit, kthehet `Overflow` dhe ID-shet e mbetura në keshë ruhen për shpërndarjen e rreshtave të vetëm.
- `try_rollback_last(key, allocated_id)`: e kthen prapas `next` vetëm nëse kjo ID është ende vlera e fundit e dorëzuar në dritaren lokale, për përdorim gjatë riprovimit me `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: e ngre në mënyrë monotone nivelin e referencës në storazh dhe sinkronizon dritaren lokale me nivelin e kthyer; pas `INSERT`-eve të shprehura, `setval` ose `RESTART`, nuk krijohen përplasje. Skaji i dritares lokale ngrihet deri në nivelin e referencës dhe, kur arrihet kufiri i llojit, nuk nisin më kërkesa të kota ndaj storazhit.

### Storazhi

- Çelësi është `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: mbi `SYS_AUTOID` kryen fillimisht lexim dhe pastaj shkrim me të njëjtën `start_ts`; për rreshtat që mungojnë përdoret `Assertion::NotExist`, ndërsa për rreshtat ekzistues `Assertion::Exist`; pas konfliktit riprovohet me vonesë të kufizuar me ndryshim prej 1–16 milisekondash, deri në 16 raunde, dhe kur shterohen kthehet `40001`.
- `AutoIdStore::fetch_add_budget`: kalon `TimeoutBudget`-in e thirrësit në lexim, shkrim paraprak dhe dërgim; kufiri i kohës kontrollohet para çdo raundi dhe, nëse skadon, kthehet `57014`.
- `MemAutoIdStore`: implementim në memorie me një telashe, për teste dhe për funksionim në një makinë të vetme; `pause_next_fetch()` është një krahë testimi determinist i ekspozuar vetëm nga implementimi në memorie.
- `SysIdAllocator`: mbi të njëjtën keshë adaptuese të dritareve ofron shpërndarje për tabelat, skemat, pamjet, sekuencat, OID-të, numrat e rreshtave, dokumentet GIN, numrat e detyrave GC dhe numrat e detyrave DDL; të gjitha nyjet pa ruajtje gjendjeje ndajnë të njëjtën linjë niveli referimi.
