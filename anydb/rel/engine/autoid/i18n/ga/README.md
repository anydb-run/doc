# anydb_autoid

Riarachán ID uathoibríoch agus fuinneog chuimhne theoranta ag anydb.

Coinníonn gach seicheamh réigiún IDanna a tugadh isteach cheana sa chuimhne; ní bhíonn gá le TiKV a thadhmú in iontrálacha gnáth. Nuair a bheidh an fhuinneog ídithe, déantar athnuashonrú coinníollach amháin chun an chéad réigiún eile a ghlacadh. Tosóidh an céim ag 8; má íditear í laistigh de nóiméad amháin, déantar í a dhúbailt. Tar éis tréimhse fánach, laghdaítear í de réir an úsáide iarbhír, chun líon beag RPC a choinneáil le haghaidh iontrálacha mórshiúil agus chun bogaí tar éh atosaigh nó díbirte a chur go mór in iarracht.

Stóráiltear fuinneoga i LRU le toilleadh seasta; ní bhíonn níos mó ná `65536` seicheamh i gcónaí ar chroí amháin, agus mar sin ní ardaíonn fás líon eagraíochtaí an chumhann cuimhne.

## Úsáid

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Nuair a athdhéantar iarracht ar an ID deireanach nach raibh sé á chaitheamh, glactar leis in aonar chéanna gan bogaí a fhágáil.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Glactar le réigiún leanúnach amháin le haghaidh INSERT ilróna.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

Cuirtear `now_ms` isteach ag an gcallálaí; is féidir le tástáil teorainneacha TTL a rialú go beacht, agus úsáidtear clog monotonach milliseicindí sa timpeallacht táirge.

## Comhéadan

### Fuinneoga agus céimeanna

- `AutoIdKey`: cruthaítear é le `AutoIdKey::system(kind, org_id, db_id)` nó `AutoIdKey::column(org_id, db_id, table_id, col_id)`; i seicheamh colúin, chódítear uimhir an tábla 31-bit agus uimhir an cholúin 32-bit isteach in `seq_id`, agus úsáidtear an bit is airde chun an réimse comharthaíochta córais a shainaithint. Athchruthaítear an eochair chéanna le `from_raw(org_id, db_id, seq_id)` ón triúr a díchódófar as `SYS_AUTOID`.
- `AutoIdKind`: freagraíonn `Int2` / `Int4` / `Int8` do shéimeanna SQL; freagraíonn `Oid`, `PhysTable`, `Org`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` do réimsí comharthaíochta domhanda an chnuais.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Ag tosú fuar, `step = 8`; má ídithear an fhuinneog laistigh den TTL, `step = (step * 2).min(max_step)`.
- Má théann an TTL in éag ach nach bhfuil an fhuinneog ídithe, díbrítear na h-IDanna atá fágtha: má tá siad gan chaitheamh nó fánach ar feadh dhá TTL, athshocraítear iad go 8; má tá breis ná leath díobh caite, coinnítear an céim bhunaidh chun oscailteacht timpeall na tairseacha a sheachaint; ar shlí eile, laghdaítear í faoi leibhéal amháin de réir `used.next_power_of_two()`.
- Ag gach glacadh, déantar teorannú de réir `type_max - current` chun uasteorainn an chineáil a sheachaint; nuair a bheidh sé ídithe i ndáirí, aisíocfar `AutoIdErr::Overflow`, agus beidh `22003` mar SQLSTATE.

### Taisce teoranta

- `BoundedAutoIdCache`: sliotán `hio_slab::Slab`, slabhra dhá-threo ionsáiteach `u32` agus innéacs `ihash::HashMap`; tá buailte, cur isteach agus díbirte go léir O(1).
- Cláraítear `hio::try_register_reclaim` chun an toilleadh a ghearradh go leath faoi bhrú cuimhne; is féidir `reclaim(target_cnt)` a úsáid chun é a ghearradh go gníomhach.
- Glantar fuinneoga fánacha le `sweep_expired(now_ms)`; úsáidtear `invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` chun bailíocht a bhriseadh tar éis DROP nó DDL iargúlta, agus glantar an taisce iomlán le `clear()`.
- Déanann `SingleFlight` áitiúil riaracháin comhthráthacha eochair theasa chéanna a chomhcheangal ina RPC stórála amháin; roinnfidh fanntóirí an fhuinneog nua.

### Mórshiúl agus saolré

- `alloc_batch(key, kind, count, now_ms)`: má tá go leor fágtha sa taisce, roinntear é go díreach; mura leor, glactar le glacadh amháin de réir `step.max(count.next_power_of_two()).max(count)`, rud a chinntíonn réigiún leanúnach agus méadú docht; má theipeann ar leathar an chineáil, aisíocfar `Overflow`, agus coinneofar na h-IDanna atá fágtha sa taisce le haghaidh rialaithe aonróna.
- `try_rollback_last(key, allocated_id)`: aisíocfar `next` ach amháin má tá an ID sin fós mar an luach deireanach seolta ag an bhfuinneog áitiúil; úsáidtear é le haghaidh athdhéanamh `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: ardófar leibhéal an stórála go monotonach, agus comhthráthófar an fhuinneog áitiúil leis an leibhéal a aisíocfar; tar éis `INSERT` follasach, `setval` nó `RESTART`, ní bheidh aon imbhualadh ann. Ardófar deireadh na fuinneoge áitiúil go dtí an leibhéal; nuair a shroichtear uasteorainn an chineáil, ní sheolfar aon iarracht stórála gan ghá.

### Stóráil

- Is é an eochair `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: ar `SYS_AUTOID`, déantar léamh ar dtús agus scríobh ina dhiaidh ag an `start_ts` céanna; úsáidtear `Assertion::NotExist` má tá an rón in easnamh agus `Assertion::Exist` má tá sé ann; tar éis imbhualadh, déantar athdhéanamh le sceidealaithe teoranta idir 1–16 milliseicindí, suas le 16 babhta; má dhéantar iad sin a ídithe, aisíocfar `40001`.
- `AutoIdStore::fetch_add_budget`: cuirtear `TimeoutBudget` an tseolta ón gcallálaí isteach sa léamh, sa réamhscríobh agus sa chur chun iarmhair; seiceáiltear an t-am teoranta roimh thús gach babhta, agus má théann sé in éag, aisíocfar `57014`.
- `MemAutoIdStore`: cur i bhfeidhm cuimhne aon-théadach le haghaidh tástála agus feidhmiú aon-ghlúine; is é `pause_next_fetch()` an crocach tástála cinntitheach a nochtann an cur i bhfeidhm cuimhne-amháin.
- `SysIdAllocator`: ar bhonn an chéad chéad taisce fuinneoga uathoibríoch chéanna, soláthraíonn sé rialaithe táblacha, scéimeanna, radharcanna, seicheamh, OIDanna, uimhreacha rón, uimhreacha doiciméad GIN, uimhreacha tasc GC agus uimhreacha oibre DDL; roinneann gach nód gan staid an róin leibhéil chéanna.
