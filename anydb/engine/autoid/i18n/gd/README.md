# anydb_autoid

Allocation dhin-mheudach ID fèin-àrdachadh anydb agus uinneag cuimhne le crìoch.

Chumaidh gach sreath earrann de h-IDan air an toirt a-steach a chumail sa chuimhne, agus chan eil feum air TiKV a ruigsinn tuilleadh airson in-leasachaidhean àbhaisteach; dìreach nuair a bhios an uinneag air a chaitheamh a-mach, cleachdar ùrachadh cumha aon uair gus an ath earrann a ghabhail. Tòisichidh an ceum bho 8; ma thèid a chaitheamh a-mach taobh a-staigh 1 mhionaid, dùblaich; às dèidh ùine-falbhachd gun ghnìomh, lùghdaich a rèir an fheumachd fhìor — a chumas in-leasachaidhean-bhuidhinn ri àireamh bheag RPC, agus a chuireas na beàrnan às dèidh ath-thòiseachaidh no cur às ri ìre glè bheag.

Tha na h-uinneagan air an glèidheadh ann an LRU le comas seasmhach; chan urrainn do chridhe aon a bhith a' cumail a' dol ach suas ri `65536` sreath, agus mar sin cha leudaich àireamh nan còisichean cuimhne-ruigsinneachd na h-àrd-ùrlair.

## Cleachdadh

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Nuair a thèid an ID mu dheireadh nach deach a chleachdadh ath-chur air adhart air sgàth còmhstri, ath-gabhail e san àite agus na fàg beàrn.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Airson `INSERT` ioma-loidhneach, gabh raon leantainneach aon uair.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

Tha `now_ms` air a thoirt a-steach leis an neach-cleachdaidh; ann an deuchainnean, faodar crìochan TTL a smachdachadh gu mionaideach; ann an àrainneachd riochdachaidh, cleachdar uaireadair millisecond monotonach.

## Eadar-aghaidh

### Uinneag agus ceum

- `AutoIdKey`: thathar ga chreachadh le `AutoIdKey::system(kind, tenant_id, db_id)` no `AutoIdKey::column(tenant_id, db_id, table_id, col_id)`; ann an sreath colbh, chodaidh e àireamh a' chlàir 31-bit agus àireamh a' cholbh 32-bit a-steach do `seq_id`, agus chleachdar am bith as àirde gus raon comharra-siostaim a chomharrachadh. Faodaidh `from_raw(tenant_id, db_id, seq_id)` an aon iuchair ath-thogail bho thriùir a chaidh a sgaradh bho `SYS_AUTOID`.
- `AutoIdKind`: tha `Int2` / `Int4` / `Int8` a' freagairt ri sreathan SQL; tha `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` a' freagairt ri raon comharra sgrùdaidh coitcheann.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Air tòiseachadh fuar, `step = 8`; ma thèid an uinneag a chaitheamh a-mach taobh a-staigh TTL, `step = (step * 2).min(max_step)`.
- Ma thèid TTL seachad ach nach eil an uinneag air a chaitheamh a-mach, cuiridh e às do na h-IDan a tha air fhàgail: ma tha iad gun chleachdadh no gun ghnìomh airson dà TTL, ath-shuidhich gu 8; ma chaidh còrr is leth a chleachdadh, cum an ceum tùsail gus crith timcheall air an uachdar a sheachnadh; air neo, lùghdaich aon ìre a rèir `used.next_power_of_two()`.
- Gach turas a ghabhar ID, cuiridh e crìoch air a rèir `type_max - current`, agus cha tèid e thairis air uachdar seòrsa a' cholbh; ma thèid e dha-rìribh a chaitheamh a-mach, till `AutoIdErr::Overflow`, le SQLSTATE `22003`.

### Tasglann le crìoch

- `BoundedAutoIdCache`: slòcan `hio_slab::Slab`, slabhraidh dhùbailte-intrusive `u32`, agus clàr-innse `ihash::HashMap`; tha buail, cur a-steach agus cur às uile O(1).
- Clàraich `hio::try_register_reclaim`; nuair a bhios cuideam cuimhne ann, lùghdaich gu leth a' chomais; faodar `reclaim(target_cnt)` a chleachdadh gus a ghearradh gu proactach.
- `sweep_expired(now_ms)` glanaidh uinneagan gun ghnìomh; `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` airson DROP agus mì-èifeachdachadh DDL iomallach; `clear()` glanaidh an tasglann gu lèir.
- Thathar a' co-aonadh allocation co-shìnte air an aon iuchair theth gu aon RPC stòraidh tro `SingleFlight` ionadail, agus roinnidh an fheadhainn a tha a' feitheamh an t-uinneag ùr.

### Buidhnean agus cearcall-beatha

- `alloc_batch(key, kind, count, now_ms)`: ma tha gu leòr air fhàgail sa chache, roinn e dìreach; mura h-eil, gabh aon turas a rèir `step.max(count.next_power_of_two()).max(count)`, gus dèanamh cinnteach gun till e raon leantainneach agus gu bheil e ag àrdachadh gu teann; mura h-eil gu leòr air fhàgail sa sheòrsa, till `Overflow` agus cum na h-IDan a tha air fhàgail sa chache airson allocation aon-loidhneach.
- `try_rollback_last(key, allocated_id)`: ma tha an ID fhathast na luach mu dheireadh a chaidh a lìbhrigeadh san uinneag ionadail, till `next` air ais; airson ath-chur air adhart `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: brùth ìre an stòraidh air adhart gu monotonach, agus co-òrdanaich an t-uinneag ionadail leis an ìre a thill; às dèidh `INSERT` follaiseach, `setval` no `RESTART`, cha bhi còmhstri ann. Àrdaich crìoch an uinneig ionadail gu co-ionann ris an ìre; nuair a ruigeas e uachdar a' sheòrsa, cuir stad air iarrtasan stòraidh gun fheum.

### Stòradh

- Tha an iuchair `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: air `SYS_AUTOID`, leugh an toiseach agus sgrìobh an dèidh leis an aon `start_ts`; airson loidhne a tha a dhìth, cleachd `Assertion::NotExist`; airson loidhne a tha ann, cleachd `Assertion::Exist`; às dèidh còmhstri, ath-chuireadh le crith bheag le crìoch 1–16 millisecond, suas ri 16 cuairtean; ma thèid iad a-mach, till `40001`.
- `AutoIdStore::fetch_add_budget`: cuir `TimeoutBudget` an stàt-mhionaid an neach-cleachdaidh a-steach don leughadh, ro-sgrìobhadh agus cur gu buil; mus tòisich gach cuairt, sgrùdaich an crìoch-ùine, agus ma thèid seachad air, till `57014`.
- `MemAutoIdStore`: implementation cuimhne aon-shnàithleach airson deuchainn agus ruith aon-mheasgachain; `pause_next_fetch()` is e easgann deuchainn cinnteach a tha air a nochdadh a-mhàin airson an implementation cuimhne.
- `SysIdAllocator`: air mullach an aon chache uinneig dhin-mheudachail, solàraich allocation airson clàran, sgeamaichean, seallaidhean, sreathan, OID, àireamhan loidhne, àireamhan sgrìobhainn GIN, àireamhan gnìomh GC agus àireamhan obair DDL; co-roinneas a h-uile nòd gun staid an aon loidhne ìre.
