# anydb_autoid

Ang adaptive na paglalaan ng auto-increment ID at bounded memory window ng anydb.

Bawat sequence ay nagpapanatili sa memorya ng isang hanay ng mga ID na nakuha na, kaya hindi na kailangang kumontak sa TiKV ang ordinaryong insert; kapag naubos na ang window, isang beses lamang na conditional update ang gagamitin para kumuha ng susunod na hanay. Nagsisimula ang step sa 8; kung maubos ito sa loob ng 1 minuto, dadoblehan. Pagkatapos ng idle timeout, babawiin ito ayon sa aktwal na paggamit. Sa ganitong paraan, mananatiling kaunti ang RPC para sa mga batch insert, habang pinipilit na maging kaunti ang mga puwang matapos ang restart o eviction.

Nakalagay ang mga window sa isang LRU na may fixed capacity; bawat core ay maaaring magpanatili ng hanggang `65536` na sequence, kaya hindi tataas ang heap memory habang lumalaki ang bilang ng tenant.

## Paggamit

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Kapag conflict retry ang hindi pa nagagamit na huling ID, bawiin ito sa mismong posisyon, walang puwang ang iiwan.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Ang multi-row INSERT ay kumuha ng isang tuloy-tuloy na range sa isang pagkakataon.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

Ang `now_ms` ay ipinapasa ng caller, kaya sa test ay eksaktong makokontrol ang mga hangganan ng TTL; sa production environment, gumagamit ito ng monotonic millisecond clock.

## Mga interface

### Window at step

- `AutoIdKey`: binubuo gamit ang `AutoIdKey::system(kind, tenant_id, db_id)` o `AutoIdKey::column(tenant_id, db_id, table_id, col_id)`; ang column sequence ay naka-encode sa `seq_id` ang 31-bit na table number at 32-bit na column number, habang ang system identifier domain ay minamarkahan ng pinakamataas na bit. Ang `from_raw(tenant_id, db_id, seq_id)` ay muling bumubuo ng iisang key mula sa triplet na nakuha mula sa `SYS_AUTOID`.
- `AutoIdKind`: ang `Int2` / `Int4` / `Int8` ay tumutugma sa mga SQL sequence; ang `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` ay tumutugma sa mga cluster-wide global identifier domain.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Sa cold start, `step = 8`; kung maubos ang window sa loob ng TTL, magiging `step = (step * 2).min(max_step)`.
- Kapag nag-expire ang TTL pero hindi pa naubos ang window, itatapon ang mga natitirang ID: kung hindi pa nagagamit o idle nang higit sa dalawang TTL, i-reset sa 8; kung mahigit sa kalahati na ang nagamit, pananatilihin ang orihinal na step para maiwasan ang pag-ugoy malapit sa threshold; kung hindi, babawiin ng isang antas gamit ang `used.next_power_of_two()`.
- Sa bawat pagkuha, i-clamp ito ayon sa `type_max - current` para kailanman hindi lumampas sa limitasyon ng column type; kapag talagang naubos na, ibabalik ang `AutoIdErr::Overflow` na may SQLSTATE na `22003`.

### Bounded cache

- `BoundedAutoIdCache`: mga slot ng `hio_slab::Slab`, isang intrusive na `u32` bidirectional linked list, at `ihash::HashMap` index; ang hit, insert, at eviction ay lahat O(1).
- I-rehistro ang `hio::try_register_reclaim` para bawasan ito sa kalahati ng kapasidad kapag may memory pressure; maaaring aktibong bawasan gamit ang `reclaim(target_cnt)`.
- Nililinis ng `sweep_expired(now_ms)` ang mga idle window; ginagamit ang `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` para sa DROP at remote DDL invalidation, at nililinis ng `clear()` ang buong cache.
- Ang concurrent allocation para sa iisang hot key ay pinagsasama sa isang storage RPC gamit ang lokal na `SingleFlight`, at ibinabahagi ng mga naghihintay na caller ang bagong window.

### Batch at lifecycle

- `alloc_batch(key, kind, count, now_ms)`: kung sapat ang natitira sa cache, direktang hahatiin ito; kung hindi, kukuha ng isang beses gamit ang `step.max(count.next_power_of_two()).max(count)`, na tinitiyak ang tuloy-tuloy at mahigpit na pataas na range; kung hindi sapat ang remaining capacity ng type, ibabalik ang `Overflow` habang pinapanatili ang mga natitirang ID sa cache para sa single-row allocation.
- `try_rollback_last(key, allocated_id)`: ibabalik lamang ang `next` kung ang ID na iyon ay iisa pang huling na-deliver na value sa lokal na window; ginagamit para sa `ON CONFLICT` retry.
- `rebase(key, kind, min_next_val, now_ms)`: monotonic na itataas ang storage watermark at isasabay ang lokal na window gamit ang ibinalik na watermark; pagkatapos ng explicit na `INSERT`, `setval`, o `RESTART`, walang magkakaroon ng collision. Itataas din ang dulo ng lokal na window hanggang sa watermark, at kapag naabot na ang type limit, hindi na magpapadala ng mga walang kabahaging storage request.

### Storage

- Ang key ay `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: sa `SYS_AUTOID`, isasagawa ang read-then-write gamit ang iisang `start_ts`; para sa nawawalang row, gagamitin ang `Assertion::NotExist`, at para sa umiiral na row, `Assertion::Exist`; pagkatapos ng conflict, muling susubukan nang may bounded jitter na 1–16 millisecond, hanggang 16 na round; kapag naubos na, ibabalik ang `40001`.
- `AutoIdStore::fetch_add_budget`: ipinapasa ang `TimeoutBudget` ng statement ng caller sa read, pre-write, at commit; bago magsimula ang bawat round, susuriin ang deadline, at kapag nag-timeout, ibabalik ang `57014`.
- `MemAutoIdStore`: isang single-threaded na memory implementation para sa test at single-node operation; ang `pause_next_fetch()` ay isang deterministic test hook na inilalantap lamang ng pure-memory implementation.
- `SysIdAllocator`: nag-aalok ng allocation para sa table, schema, view, sequence, OID, row number, GIN document number, GC task number, at DDL job number sa ibabaw ng iisang adaptive window cache; ibinabahagi ng lahat ng stateless node ang iisang watermark row.
