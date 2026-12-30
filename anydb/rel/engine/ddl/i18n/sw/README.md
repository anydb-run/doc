# anydb_ddl

Tabaka la DDL ya mtandaoni na kufufua maoni ya kimadi ya anydb.

`DdlJob` hupandikizwa kwa `hash64(org_id)` kwenye vipande vya `SYS_DDL_JOB` vingi; `CREATE`, `ALTER` na `DROP` za mashirika tofauti hutumia vifunguo vyao mawili mawili, bila funguo ya jumla wala mstari wa moto.

`TRUNCATE` na `DROP TABLE` hutumia muamala mmoja wa katalogi kubadilisha nambari ya jedwali la kimwili au kikoa, kuondoa maelezo ya jedwali, na kuandika vipindi vya zamani vya mistari pamoja na vipindi vyote vya fahirisi kwenye folio la GC. Uharibifu wa vipindi huendeshwa na `GcCoordinator` ya kila Keyspace: `unsafe_destroy_range` huitwa tu baada ya pointi ya usalama ya GC ya PD API v2 na pointi ya usalama ya huduma kuzopita `drop_ts`, hivyo muda wa mbele hauingani na ukubwa wa jedwali.

`CREATE INDEX` hupita hatua nne: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; `WriteOnly` huanzisha ulinzi wa fahirisi kwa maandishi mapya, `WriteReorg` hurejesha mistari iliyopo kwa muamala wenye mipaka, na ni `Public` tu inayoonekana kwa kuboresha swali; maendeleo ya kila hatua huandikwa kwenye `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <常量>` hubadilisha tu `ColumnMeta::default_val` na kuongeza `table_version`; upande wa kusoma hujaza safu kwa thamani ya chaguo-msingi bila kukagua. Thamani za chaguo-msingi zinazobadilika kama `random()` na mifuatano zimebadilishwa ili zirejeshwe kwa vipande vyenye mipaka.

`ALTER TABLE` huandika upya tu maelezo ya katalogi na uhusiano wa OID, na hairuhusu kubadilisha nambari ya jedwali la kimwili au kikoa; kubadilisha utambulisho wa kimwili kunahitaji `TRUNCATE`.

Majedwali ya Mode A yanayoshiriki Region hutumia `StaleRead(target_ts)` pamoja na kuandika upya tofauti za muamala, bila kuziba Region; flashback ya kiwango cha Region hutumiwa tu kwa jedwali la kimwili la pekee baada ya idhini ya mtendaji na `target_ts >= gc_safe_point`.

Maoni ya kimadi hufifiajiwa kwa kubadilisha jedwali kwa atomiki au kwa uhusiano wa nje wa ufunguo wa kipekee kwa kufifiajiwa kwa wakati mmoja. Kufifiajiwa kwa wakati mmoja husoma snapshoti za pande zote kwa kuruka kuruka kwa kutumia ufunguo wa kipekee, huzingatisha tofauti ndogo zaidi kwa muamala wenye mipaka, na haiisomwi snapshoti yoyote yote kwenye kumbukumbu. Udumishaji wa ongezeko wa CDC unakubali tu maswali yanayoweza kudumishwa kimahesabu, na hutumia kibao cha uandishi pekee cha `SYS_IVM_LEASE` kuzuia kufifiajiwa kwa nodi nyingi.

Maandishi yote ya katalogi huwasilishwa katika muamala mmoja na `commit_ts` yake; mabadiliko ya muundo na DML yanayoonekana na CDC huorodheshwa kwa utaratibu kamili wa kuwasilishwa.

## Matumizi

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_kv::MockCluster;

async fn demo(
  cluster: MockCluster,
  queue: DdlQueue<MockCluster>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(cluster, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // DDL za shirika moja hutekelezwa kwa mfululizo; vipande vingine havithirikiwi.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Vifaa

### Folio la vipande

- `DdlQueue::new`, `shard_of`: kugawanya kwenye kipande kilichowekwa kwa kutumia hashi ya shirika.
- `DdlQueue::submit`, `next`, `pending`, `complete`: kuandika, kusoma na kufuta kazi ndani ya kipande.
- `DdlQueue::try_lease`: kukodisha kipande kimoja; vipande tofauti vinaweza kukodishwa kwa wakati mmoja.

### Ujenzi upya na urejeshaji wa jedwali

- `DdlExecutor::truncate_table`: Mode B hutoa nambari mpya ya jedwali la kimwili, Mode A hahamasisha kikoa, na hurejesha kazi za GC zinazolingana na vipindi vya zamani.
- `DdlExecutor::drop_table`: kuondoa maelezo ya jedwali na uhusiano wa OID, na kurekodi vipindi vyote.
- `DdlExecutor::alter_table`: kuongeza toleo la jedwali na kuandika upya maelezo pamoja na uhusiano wa OID kwa atomiki; mabadiliko ya utambulisho wa kimwili yatakanushwa.
- `DdlExecutor::create_index`: kujenga fahirisi mtandaoni, na kurejesha maelezo ya mwisho, idadi ya mistari iliyorejeshwa, `job_id` na kipande; ikiwa itashindwa, kazi huwekwa kwenye `Failed`, na hatua zilizowasilishwa tayari zinaweza kuendelea kutokana na hali hiyo.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: wakati wa `DROP` na `TRUNCATE`, huweka sifuri hesabu ya baiti ya kimantiki ya jedwali linalohusika wakati wa kuwasilisha; upande wa utoaji wa bili hauhitaji kusubiri usawazishaji wa tofauti.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: hufuta vipindi tu baada ya pointi ya usalama kupita `drop_ts`.
- `GcQueue::acquire_lease`: kupata au kuendeleza kukodisha kwa kulinganisha na kuandika upya mstari wa katalogi; wakati wa ushindani wa wakati mmoja, kiini kimoja tu hufanikiwa, na vikao vilivyopita huzuia kwa `lease_epoch` ya juu zaidi.
- `prefix_next`, `table_range`: mpaka wa juu wa kipindi usiopitiliza; wakati ni `i64::MAX`, huisha kwenye `b'u'`.

### Safu na urejeshaji

- `DdlExecutor::add_column`: thamani ya chaguo-msingi isiyobadilika huandikwa moja kwa moja kwenye katalogi; thamani ya chaguo-msingi inayobadilika hurejesha `BackfillJob`.
- `DdlExecutor::run_backfill`: kugawanya kazi za kukagua kwa kufuata kumbukumbu ya ndani ya Region, na kuandika upya mistari iliyopo kwa vipande; ombi huwa na chanzo cha `not_fill_cache` na `internal_ddl`, mgongano wa uandishi hupunguza ukubwa wa kipande na kajaribu tena, kati ya mizunguko kazi hushirikiana na kutoa nafasi ya upangaji, na zote zimezingatiwa na `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: kukagua kwa `StaleRead` pamoja na kuandika upya tofauti, mistari pamoja na fahirisi zote za pili hurejeshwa katika muamala mmoja, bila kuziba Region.
- `DdlExecutor::flashback_isolated`: kuthibitisha idhini ya mtendaji na pointi ya usalama, kisha kuita `RegionFlashbackHook`.
- `load_table`: kusoma maelezo ya hivi karibuni ya jedwali kwa kutumia ufunguo wa kitu cha katalogi.

### Maoni ya kimadi na udumishaji wa ongezeko

- `MatView`: utambulisho wa maoni, jina, jedwali la kimwili linaloonekana, aljebra ya kufifiajiwa inayoongezeka, hali ya kuwa imejazwa, na orodha ya fahirisi za kipekee zinazoweza kutumiwa; `MatView::new` huunda maoni yamejaza tayari, huku `MatView::new_without_data` ikiunda maoni yasiyajazwa.
- `UniqueIndex`, `UniqueIndexSpec`: maelezo ya fahirisi ya kipekee yanayohitajika kwa kufifiajiwa kwa wakati mmoja; ni fahirisi rahisi za safu pekee ambazo ni halali, si sehemu, si za kuchelewa, na si za kielelezo tu zinazoweza kutumiwa kwa ulinganishaji wa tofauti.
- `validate_concurrent`: kukanusha kufifiajiwa kwa wakati mmoja kwa maoni yasiyajazwa au yasiyo na fahirisi ya kipekee inayofaa, na kurejesha `55000`.
- `refresh_full`: kubadilisha `phys_table_id` kwa atomiki, kuhamisha vipindi vya jedwali la zamani kwa `DestroyHost` ili virejeshwe baadaye, na kuongeza aljebra ya kufifiajiwa.
- `refresh_concurrently`: Huchukua snapshoti za zamani na mpya kwa ukurasa kulingana na ufunguo wa kipekee, kutoa tofauti ndogo zaidi kwa shughali yenye mipaka; `begin_refresh` hatawalia kwanza kizuizi cha kufufua kinacholingana na mtazamo, kufufua kwa pamoja cha pili hupokea moja kwa moja `RefreshEpochChanged`, ikiwa inashindwa nusu njiani kizuizi hurudishwa na mtazamo huwekwa alama ya kuhitaji kupakuliwa upya kikamilifu, ili kuepuka jedwali linaloonekana kubaki katika hali ya nusu-kufufuliwa isiyo na alama.
- `MatViewHost`: Mhusika mkuu wa mwenyeji wa kubadilisha jedwali, tamshi ya wakati ya kusoma shirikishi, kuchunguza snapshoti kwa ukurasa, kutumia tofauti kwa shughali moja, na kutawalia kizuizi cha kufufua pamoja na kurejesha baada ya kushindwa; wakati wa kutumia tofauti, lazima kuthibitishwa `expected_phys_table_id` na `expected_refresh_epoch`.
- `ViewShape`, `action_for`: Kuhitimisha kama uchunguzi unaweza kudumishwa kwa mbinu ya ongezeko; kuchuja na kuonyesha kwa jedwali moja, kuunganisha ndani kwa ufunguo mkuu na wa kigeni wenye mipaka, pamoja na `COUNT`/`SUM`/`AVG` hutengeneza `Delta`, katika hali nyingine zote hudumishwa kufufua kikamilifu.
- `ivm_lease_key`: Kikomo cha muda cha kudumisha kwa ongezeko hupatikana `SYS_IVM_LEASE`, ufunguo wake hutengenezwa kwa shirika, hifadhidata na mtazamo.
- `acquire`, `renew`, `mark_applied`, `release`: Kudumisha kikomo cha muda kwa ulinganisho na uandishi; `acquire` hukataa alama ya mlinzi yenye mmiliki sifuri (hurejesha `22023`), kikomo cha muda kilichopita huchukuliwa na epoch ya juu zaidi, mwandishi wa zamani huzuiliwa na kizuizi wakati wa uandishi unaofuata.
