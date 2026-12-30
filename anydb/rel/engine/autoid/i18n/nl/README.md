# anydb_autoid

Adaptieve toewijzing van auto-incrementeerbare IDs en begrensde geheugenvenster in anydb.

Elke sequentie houdt een reeks reeds toegekende IDs in het geheugen; gewone inserts hebben geen toegang meer tot TiKV. Pas wanneer het venster is uitgeput, wordt met één conditionele update de volgende reeks aangevraagd. De stap begint bij 8; als deze binnen een minuut is uitgeput, wordt hij verdubbeld. Na een inactietimeout wordt de stap teruggeschaald op basis van het daadwerkelijke verbruik, zodat bulkinserts slechts weinig RPC's vereisen en gaten na een herstart of evictie tot een minimum worden beperkt.

Vensters worden opgeslagen in een LRU met vaste capaciteit; op één kern kunnen maximaal `65536` reeksen gelijktijdig in het geheven geheugen verblijven, waardoor een toenemend aantal organisaties het heap-geheugengebruik niet opdrijft.

## Gebruik

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Bij een conflict-retry wordt de laatste onbruikte ID op zijn plaats teruggehaald, zonder gaten te laten.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Een multi-row INSERT vraagt in één keer een continu interval aan.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` wordt door de aanroeper meegegeven, waardoor tests de TTL-grenzen precies kunnen sturen; in productie wordt een monotone millisecondeklok gebruikt.

## Interface

### Venster en stap

- `AutoIdKey`: geconstrueerd via `AutoIdKey::system(kind, org_id, db_id)` of `AutoIdKey::column(org_id, db_id, table_id, col_id)`; reeksen voor kolommen coderen het 31-bit tabelnummer en het 32-bit kolomnummer in `seq_id`, waarbij het systeemidentificatieveld met de hoogste bit wordt gemarkeerd. `from_raw(org_id, db_id, seq_id)` reconstrueert dezelfde sleutel uit het triplet dat wordt ontdekt in `SYS_AUTOID`.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` komen overeen met SQL-reeksen; `Oid`, `PhysTable`, `Org`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` komen overeen met globale identificatievelden van de cluster.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Bij koude start: `step = 8`; als het venster binnen de TTL is opgebruikt, dan `step = (step * 2).min(max_step)`.
- Is de TTL verlopen maar het venster niet opgebruikt, dan worden de resterende IDs weggegooid: onbruikt of inactief langer dan twee TTL-cycli worden teruggeset naar 8; bij meer dan de helft verbruikt wordt de oorspronkelijke stap behouden om oscillatie nabij de drempel te vermijden; anders wordt er één trap gereduceerd via `used.next_power_of_two()`.
- Elke aanvraag wordt begrensd door `type_max - current` en overschrijdt nooit de kolomtypemaximum; bij werkelijk opgebruikte reservering wordt `AutoIdErr::Overflow` teruggegeven, met SQLSTATE `22003`.

### Begrensd cache

- `BoundedAutoIdCache`: `hio_slab::Slab`-slots, invasieve `u32` dubbelzijdige lijsten en `ihash::HashMap`-index; hit, invoeging en evictie zijn allen O(1).
- Registreert `hio::try_register_reclaim`; bij geheugendruk wordt de cache tot de helft van de capaciteit ingekort; `reclaim(target_cnt)` kan actieve inkorting toepassen.
- `sweep_expired(now_ms)` ruimt inactieve vensters op; `invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` dienen voor invalidatie bij DROP en externe DDL-operaties, en `clear()` wist de volledige cache.
- Concurrente toewijzingen van dezelfde hotkey worden via een lokale `SingleFlight` samengevoegd tot één storage-RPC; wachtende aanroevers delen het nieuwe venster.

### Batch en levenscyclus

- `alloc_batch(key, kind, count, now_ms)`: bij voldoende cachevoorraad wordt direct opgedeeld; bij tekort wordt in één keer aangevraagd via `step.max(count.next_power_of_two()).max(count)`, wat een continu interval met strikt stijgende waarden garandeert; bij onvoldoende typevoorraad wordt `Overflow` teruggegeven en blijven de resterende IDs in de cache beschikbaar voor enkele-regeltoewijzing.
- `try_rollback_last(key, allocated_id)`: trekt `next` terug alleen als dit ID nog de laatste geleverde waarde in het lokale venster is; bedoeld voor `ON CONFLICT`-retries.
- `rebase(key, kind, min_next_val, now_ms)`: stuwt het storage-watermerk monotoon vooruit en synchroniseert het lokale venster met het teruggekoppelde watermerk; na een expliciete `INSERT`, `setval` of `RESTART` komt er geen botsing. Het eindpunt van het lokale venster wordt synchronisch verhoogd tot het watermerk; nadat de typemax is bereikt, worden er geen onnodige storage-opvragingen meer gedaan.

### Opslag

- De sleutel is `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: leest en schrijft op `SYS_AUTOID` met hetzelfde `start_ts` (eerst lezen, dan schrijven); voor ontbrekende regels wordt `Assertion::NotExist` gebruikt, voor bestaande regels `Assertion::Exist`; bij conflicten wordt er met een begrensde jitter backoff van 1–16 milliseconden geprobeerd, maximaal 16 ronden; bij opgebruikte retries wordt `40001` teruggegeven.
- `AutoIdStore::fetch_add_budget`: geeft de `TimeoutBudget` van de aanroeper door aan het lezen, de voorschrijf en de commit; vóór elke ronde wordt de deadline gecontroleerd en bij tijdsoverschrijding wordt `57014` teruggegeven.
- `MemAutoIdStore`: een een-threadgeheugenimplementatie voor tests en single-node-uitvoering; `pause_next_fetch()` is een deterministische testhaak die uitsluitend door de geheugenimplementatie wordt blootgelegd.
- `SysIdAllocator`: biedt op basis van dezelfde adaptieve venstercache toewijzing van tabellen, schema's, weergaven, sequenties, OIDs, regelnummers, GIN-documentnummers, GC-taaknummers en DDL-jobnummers; alle stateless-knooppunten delen hetzelfde watermerk-regel.
