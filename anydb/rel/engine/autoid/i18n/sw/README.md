# anydb_autoid

Ugawaji wa ID inayozidiwa kijiwe na dirisha la kumbukumbu lenye kikomo la anydb.

Kila mfuatano huhifadhi kwenye kumbukumbu kipande cha ID zilizotolewa, hivyo uingizaji wa kawaida hauondoi tena mawasiliano na TiKV; kipande kipya hutolewa kwa sasisho la masharti mara moja tu dirisha linapokwisha. Urefu wa hatua huanzia 8; ukikwisha ndani ya dakika 1, huzidiwa maradufu, na baada ya muda wa utupu hupunguzwa kulingana na matumizi halisi. Hivyo, uingizaji wa wingi hubaki na RPC chache, huku mapengo yanayotokana na kuanzishwa upya au kuondolewa yakipunguzwa sana.

Madirisha huhifadhiwa katika LRU yenye uwezo thabiti, na kiini kimoja kinaweza kubaki na mfuatano hadi `65536` tu, hivyo kuongezeka kwa idadi ya mashirika hakuongezi matumizi ya kumbukumbu ya heap.

## Matumizi

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Wakati wa kujaribu tena kwa mgongano, ID ya mwisho ambayo haijatumiwa hurejeshwa mahali pake bila kuacha pengo.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // `INSERT` ya mistari mingi huchukua eneo mfululizo mara moja.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` hupitishwa na mteja, na katika majaribio inaweza kudhibitiwa kwa usahihi mipaka ya TTL; katika mazingira ya uzalishaji hutumiwa saa ya millisecundi inayoongezeka kijiwe.

## Kiolesura

### Vidirisha na urefu wa hatua

- `AutoIdKey`: Hujengwa kwa `AutoIdKey::system(kind, org_id, db_id)` au `AutoIdKey::column(org_id, db_id, table_id, col_id)`; mfuatano wa safu huainisha namba ya jedwali ya biti 31 pamoja na namba ya safu ya biti 32 ndani ya `seq_id`, huku kikoa cha utambulisho wa mfumo kikichapishwa kwa biti ya juu zaidi. `from_raw(org_id, db_id, seq_id)` hujenga upya ufunguo huo huo kutoka seti ya vitatu vilivyotolewa kutoka `SYS_AUTOID`.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` zinalingana na mifuatano ya SQL; `Oid`, `PhysTable`, `Org`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` zinalingana na vikoa vya utambulisho vya kimataifa vya kundi.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Wakati wa kuanza kutoka hali baridi `step = 8`; dirisha likikwisha ndani ya TTL, `step = (step * 2).min(max_step)`.
- TTL ikipita lakini dirisha likiwa bado halikwisha, ID zilizobaki huzinduliwa: zisizotumiwa au zilizo katika utupu kwa TTL mbili hurekebishwa hadi 8; zilizotumiwa zaidi ya nusu hudumisha urefu wa awali wa hatua ili kuepuka kuyumba karibu na kizingiti; vinginevyo, hupunguzwa kiwango kimoja kwa `used.next_power_of_two()`.
- Kila ukaguzi wa kutolewa huashiriawa hadi `type_max - current`, na hauwezi kamwe kuzidi kikomo cha aina ya safu; ukikwisha kabisa, `AutoIdErr::Overflow` hurudishwa, huku SQLSTATE ikiwa `22003`.

### Kumbukumbu yenye kikomo

- `BoundedAutoIdCache`: hutumia nafasi za `hio_slab::Slab`, orodha iliyosambazwa pande mbili ya `u32` iliyoingizwa ndani ya muundo, na fahirisi ya `ihash::HashMap`; kupatikana, uingizaji na kuondolewa vyote ni O(1).
- `hio::try_register_reclaim` hujazinduliwa, na wakati wa shinikizo la kumbukumbu uwezo hupunguzwa hadi nusu; `reclaim(target_cnt)` inaweza pia kupunguza kwa makusudi.
- `sweep_expired(now_ms)` huchuja madirisha yasiyo na shughuli; `invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` hutumiwa kulegeza kumbukumbu baada ya DROP na DDL za mbali, huku `clear()` ikifuta kumbukumbu yote.
- Ugawaji wa mfunguo mmoja unaotumiwa kwa wakati mmoja hujumuishwa na `SingleFlight` ya ndani kuwa RPC moja ya uhifadhi, na wale wanaosubiri hushiriki dirisha jipya.

### Uingizaji wa wingi na mzunguko wa maisha

- `alloc_batch(key, kind, count, now_ms)`: ikiwa kumbukumbu ina nafasi ya kutosha, ID hutenganishwa moja kwa moja; ikiwa haitoshi, eneo lote hutolewa mara moja kwa `step.max(count.next_power_of_two()).max(count)`, kuhakikisha kwamba ID zinazorudishwa ni mfululizo na zinaongezeka kikamilifu; ikiwa nafasi ya aina haitoshi, `Overflow` hurudishwa, huku ID zilizobaki kwenye kumbukumbu zikihifadhiwa kwa ugawaji wa mstari mmoja.
- `try_rollback_last(key, allocated_id)`: hurejesha `next` tu ikiwa ID hiyo bado ndiyo thamani ya mwisho iliyotolewa kwenye dirisha la ndani; hutumiwa katika kujaribu tena kwa `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: huinua kiwango cha uhifadhi kwa utaratibu usiorudi nyuma, na huendeleza dirisha la ndani kwa kiwango kilichorudishwa; baada ya `INSERT` ya wazi, `setval` au `RESTART`, hakuna mgongano utakaotokea. Mwisho wa dirisha la ndani huinuliwa hadi kiwango hicho, na ukifikia kikomo cha aina, maombi yasiyo ya lazima ya uhifadhi hayafanyiwi tena.

### Uhifadhi

- Ufunguo ni `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: kwenye `SYS_AUTOID`, hufanya kusoma kwanza kisha kuandika kwa `start_ts` ileile; mstari usipokuwepo hutumia `Assertion::NotExist`, na ukiwepo hutumia `Assertion::Exist`; baada ya mgongano, majaribio ya tena hufanywa kwa muda wa kupumzika wenye utata wa milisecundi 1–16, hadi mara 16 zaidi, na ukikwisha hukurudishwa `40001`.
- `AutoIdStore::fetch_add_budget`: hupitisha `TimeoutBudget` ya amri ya mteja katika kusoma, kuandika mapema na kuthibitisha; kikomo cha wakati huchunguzwa kabla ya kila mzunguko, na ukipita hukurudishwa `57014`.
- `MemAutoIdStore`: utekelezaji wa kumbukumbu wa utando mmoja, unaotumiwa kwa majaribio na kufanya kazi kwenye kifaa kimoja; `pause_next_fetch()` ni kiungo cha majaribio cha kutabirika kinachotolewa na utekelezaji wa kumbukumbu pekee.
- `SysIdAllocator`: juu ya kumbukumbu hiyo hiyo ya dirisha linalozidiwa kijiwe, hutoa ugawaji wa namba za jedwali, skema, maoni, mifuatano, OID, namba za mistari, namba za nyaraka za GIN, namba za kazi za GC na namba za kazi za DDL; nodi zote zisizo na hali hushiriki mstari uleule wa kiwango cha pamoja.
