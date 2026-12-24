# anydb_autoid

anydb se aanpasbare self-incrementsende ID-toekenning en begrensde geheuevensters.

Elke reeks behou in die geheue ’n segment van reeds toegekenne ID’s; gewone invoegings benader TiKV nie meer nie. Eerstens word ’n enkele voorwaardelike opdatering gebruik om die volgende segment toe te ken wanneer die venster uitgeput is. Die stapgrootte begin by 8; indien dit binne 1 minuut uitgeput word, word dit verdubbel. Ná ’n leegte-oortreding word dit volgens die werklike gebruik gekrimp, sodat massale invoegings min RPC’s behou en leemtes na herstarts of verdrywing tot ’n minimum beperk word.

Vensters word in ’n LRU met vaste kapasiteit geberg; een kern kan hoogstens `65536` reekse tegelyk gereserveer hou, dus sal ’n toename in die aantal organisasies nie die stapelgeheue verhoog nie.

## Gebruik

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Wanneer ’n konflik die laaste onbenutte ID herprobeer, word dit op sy oorspronklike plek herwin sonder om leemtes agter te laat.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Meerdere reëls in ’n INSERT ken in een keer ’n aaneenlopende interval toe.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` word deur die aanroeper oorgedra; in toetsing kan TTL-grense presies beheer word, terwyl die produksieomgewing ’n monotone millisekondklok gebruik.

## Interface

### Vensters en stapgroottes

- `AutoIdKey`: word deur `AutoIdKey::system(kind, org_id, db_id)` of `AutoIdKey::column(org_id, db_id, table_id, col_id)` geskep; vir kolomreekse word die 31-bis-tabelidentifiseerder en die 32-bis-kolomidentifiseerder in `seq_id` gekodeer, terwyl die hoogste bis die stelselidentifiseerveld merk. `from_raw(org_id, db_id, seq_id)` herbou dieselfde sleutel uit die drietal wat uit `SYS_AUTOID` ontsluit word.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` stem ooreen met SQL-reekse; `Oid`, `PhysTable`, `Org`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask` en `DdlJob` stem ooreen met die kluster se globale identifiseervelde.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Tydens ’n koue opstart is `step = 8`; indien die venster binne die TTL uitgeput word, dan `step = (step * 2).min(max_step)`.
- As die TTL verstryk het maar die venster nog nie uitgeput is nie, word die oorblywende ID’s weggegooi: onbenutte of leë vir langer as twee TTL’s word na 8 teruggestel; indien meer as die helfte reeds gebruik is, word die oorspronklike stapgrootte behou om skommelings naby die drempel te voorkom; andersins word dit met een vlak gekrimp volgens `used.next_power_of_two()`.
- Elke toekenning word met `type_max - current` begrens en mag nooit die boonste limiet van die kolomtipe oorskry nie; wanneer dit werklik uitgeput is, word `AutoIdErr::Overflow` teruggegee, met SQLSTATE `22003`.

### Begrensde kas

- `BoundedAutoIdCache`: `hio_slab::Slab`-gleuwe, ’n invasiewe dubbelrigting-gekoppelde lys met `u32`-elemente en ’n `ihash::HashMap`-indeks; tref, invoeging en uitskakeling is almal O(1).
- Registreer `hio::try_register_reclaim` om onder geheuedruk tot die helfte van die kapasiteit te verminder; `reclaim(target_cnt)` kan dit ook aktief verklein.
- `sweep_expired(now_ms)` skoonmaak onaktiewe vensters; `invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` word gebruik om sleutels tydens DROP en eksterne DDL-invalideerings ongeldig te maak, terwyl `clear()` die volledige kas leegmaak.
- Gelyktydige toekenning van dieselfde warm sleutel word plaaslik deur `SingleFlight` saamgevoeg tot een stoor-RPC; wagende aanroeiers deel die nuwe venster.

### Massatoekenning en lewensiklus

- `alloc_batch(key, kind, count, now_ms)`: indien daar genoeg oorblyf in die kas, word dit direk verdeel; indien nie, word eenmalig `step.max(count.next_power_of_two()).max(count)` toegeken, wat verseker dat ’n aaneenlopende en streng stygende interval teruggegee word. As die tipe nie genoeg ruimte het nie, word `Overflow` teruggegee, terwyl die oorblywende ID’s in die kas vir enkelreëltoekenning behou word.
- `try_rollback_last(key, allocated_id)`: rol slegs `next` terug indien dié ID steeds die laaste reeds afgelewerde waarde in die plaaslike venster is; dit word vir `ON CONFLICT`-herprobering gebruik.
- `rebase(key, kind, min_next_val, now_ms)`: beweeg die stoorwaterstand monotoon vorentoe en sinchroniseer die plaaslike venster met die teruggegee waterstand; ná ’n eksplisiete `INSERT`, `setval` of `RESTART` sal daar geen botsing wees nie. Die einde van die plaaslike venster word na die waterstand opgetrek; wanneer die tipe se boonste limiet bereik word, word geen verdere nuttelose stoorversoeke ingestel nie.

### Stoor

- Die sleutel is `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: op `SYS_AUTOID` word met dieselfde `start_ts` eers gelees en dan geskryf; vir ontbrekende reëls word `Assertion::NotExist` gebruik, en vir bestaande reëls `Assertion::Exist`. Ná ’n konflik word herprobeer met ’n begrensde onstuurring van 1–16 millisekonde, tot hoogstens 16 rondes; indien uitgeput, word `40001` teruggegee.
- `AutoIdStore::fetch_add_budget`: dra die aanroeper se opdrag `TimeoutBudget` oor na die lees-, voorafskryf- en indieningsfases. Voor elke ronde word die sperdatum gekontroleer; indien dit verstryk, word `57014` teruggegee.
- `MemAutoIdStore`: ’n enkeldraad-geheueimplementering vir toetsing en enkelmasjienbedryf; `pause_next_fetch()` is ’n deterministiese toetshaak wat slegs deur die geheueimplementering bekendgestel word.
- `SysIdAllocator`: bied toekenning van tabel-, skema-, besigtigings-, reeks-, OID-, reël-, GIN-dokument-, GC-taak- en DDL-identifiseerders bo-op dieselfde aanpasbare vensterkas; alle toestandlose nodusse deel dieselfde waterstandreël.
