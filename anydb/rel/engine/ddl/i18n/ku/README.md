# anydb_ddl

Qatî DDL-a enlîn û nûkirina dîtina materyalî ya anydb.

`DdlJob` li ser `hash64(org_id)` di nav çend parçeyên `SYS_DDL_JOB` de tê belavkirin; `CREATE`, `ALTER`, `DROP` yên rêzistiyên cuda her yek bi xwekeya xwe ve diçe, qûfla global tune ye û rêla bixebûnê jî nîne.

`TRUNCATE` û `DROP TABLE` tenê di yek kirîna katalogê de hejmara tabloya fîzîkî an qada karûbeyê diguherînin, nûsîna tabloyê jê dikin, û navbera rêyan a kevn û hemû navbera îndeksê di rêzika GC de dinivîsin. Vegerandina navbaran ji hêla `GcCoordinator` a her Keyspace ve tê lêtdayîn: tenê dema ku xalê ewlehiya GC ya PD API v2 û xalê ewlehiya xizmetê her du li ber `drop_ts` derbas bibin, `unsafe_destroy_range` tê bixwazin, ji ber vê yekê dema pêşberî bi mezinahiya tabloyê ve girêdayî nîne.

`CREATE INDEX` bi çar qonaxan pêş dikeve `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`: ji `WriteOnly` ve nivîsandina nû îndeksa diparêze, di navbera `WriteReorg` de li gorî kirînên bi sînor rêyên heyî ji nû ve tên nivîsîn, tenê `Public` ji optimîzer re diyar e, pêşketina her qonaxê di `SYS_DDL_JOB` de tê nivîsîn.

`ADD COLUMN DEFAULT <常量>` tenê `ColumnMeta::default_val` nûdike û `table_version` zêde dike; alîya xwendinê li gorî nirxa berdest stûnê diparêze, lêkerîn ne hewce ye. Nirxên berdest ê wek `random()`, rêz û hwd. ku guherbar in, bi valahiyên bi sînor ji nû ve tên nivîsîn.

`ALTER TABLE` tenê nûnûsîna bersîva katalogê û veguhertina OID diparêze, guhertina hejmara tabloya fîzîkî an jî qada karûbeyê qedexeyê ye; guhertina naskîna fîzîkî divê `TRUNCATE` were bikaranîn.

Tabloyên Mode A yên herdu Region `StaleRead(target_ts)` û nûnûsîna cûdahiya kirînê bikar tînin, Region nayê qefelkirin; tenê tabloya fîzîkî ya serbixwe dema ku destûra admin heye û `target_ts >= gc_safe_point` be, flashback a asta Regionê tê bixwazin.

Dîtina materyalî nûkirina tevahî ya atomî ya guhertina tabloyê û nûkirina paralel a li ser bingeha girêdana derve ya lewheyê yekta piştrast dike. Nûkirina paralel li gorî lewheyê yekta li her du alî snapshot'ên li ser rûpelan dixwîne, herî kêm cûdahiyê bi kirînên bi sînor destnîşan dike, snapshota bi serî ve di bîrê de nayê xwendin. Parastina zêdekirî ya CDC tenê pirsên ku ji alîbêrî ve tên parastin qebûl dike, û bi kirîna nivîsbarê yekane ya `SYS_IVM_LEASE` nûkirina pir-girêkê diwarkirî dike.

Hemû nûnûsîna katalogê bi `commit_ts` yê wê di heman kirînê de destnîşan dibin; guherîna avahî ya ji alîya CDC ve dîtî û DML bi rêza destnîşankirinê ve qasî qasî di rêzê de tên rêzkirin.

## Bikaranîn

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
  // DDL-a heman rêzistiyê bi rêzê tê kirin, parçeyên din bandor nabin.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Enterfîs

### Rêzika Parçeyan

- `DdlQueue::new`, `shard_of`: li gorî rêzistiyê li parçeya sabît tê belavkirin.
- `DdlQueue::submit`, `next`, `pending`, `complete`: nivîsîn, xwendin û jêbirina kar di nav parçeyê de.
- `DdlQueue::try_lease`: kirina parçeyekê; parçeyên cuda dikarin di heman demê de werin kirîn.

### Avakirina dîrokî ya tabloyê û vegerandin

- `DdlExecutor::truncate_table`: Mode B hejmara tabloya fîzîkî nû belav dike, Mode A qada karûbeyê pêş dikeve, kara GC ya li gorî navbera kevn vedigere.
- `DdlExecutor::drop_table`: nûsîna tabloyê û veguhertina OID jê dike, û hemû navberan tomar dike.
- `DdlExecutor::alter_table`: jenerasyona tabloyê zêde dike û bi awayekî atomî bersîv û veguhertina OID ji nû ve dinivîse; guhertina naskîna fîzîkî tê qedexekirin.
- `DdlExecutor::create_index`: îndeksê di enlînê de çêdike, bersîva dawî, hejmara rêyan ku ji nû ve hatine nivîsîn, `job_id` û parçe vedigere; di têkçûnê de kare wekî `Failed` nîşan dike, qonaxên destnîşankirî dikarin li gorî vê ji nû ve dest pêkin.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP`, `TRUNCATE` di dema destnîşankirinê de hejmarî ji bo baytên lojîk ê tabloya têkilîdar sifir dike, alîya bihayê hewce nîne heta hesabûheva bêgirtinê bide.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: tenê piştî ku xalê ewlehiyê li ber `drop_ts` derbas bibe, navber jê dike.
- `GcQueue::acquire_lease`: bi berhevkirin û nivîsîna rêya katalogê kirin an jî nûkirina kirînê; dema ku pêşxistina paralel heye, tenê yek nuke serkeftî ye, kirîna qirêjiya derbasbûyî bi `lease_epoch` ya bilindtir tê diwarkirin.
- `prefix_next`, `table_range`: sînorê jorî yê navberê bê lêgerînê, di `i64::MAX` de di `b'u'` de diqede.

### Stûn û vegerandin

- `DdlExecutor::add_column`: nirxa berdest ya sabît rasterast di katalogê de tê nivîsîn; nirxa berdest a guherbar `BackfillJob` vedigere.
- `DdlExecutor::run_backfill`: li ser kûşîna Region-a herêmî karê lêgerînê dike, rêyên heyî bi batch'an ji nû ve dinivîse; daxwaz `not_fill_cache` û çavkaniya `internal_ddl` heye, dema têkiliya nivîsînê be, batch'ê biçûktir dike û ji nû ve hewl dide, di navbera qurîlan de bi hev re rê dide planbûnê, bi giştî bi `TimeoutBudget` ve sînorkirî ye.
- `DdlExecutor::flashback_shared`: lêgerîna `StaleRead` û nûnûsîna cûdahiya kirînê, rê û hemû îndeksa duyemîn di heman kirînê de vedigerin, Region nayê qefelkirin.
- `DdlExecutor::flashback_isolated`: piştî kontrolkirina destûra admin û xalê ewlehiyê `RegionFlashbackHook` tê bixwazin.
- `load_table`: li gorî lewheyê kirrê katalogê nûsîna tabloya herî nû dixwîne.

### Dîtina materyalî û parastina zêdekirî

- `MatView`: naskîna dîtinê, nav, tabloya fîzîkî ya diyar, jenerasyona nûkirinê ya monoton, çi xweber e an na û lîsteya îndeksên yekta yên amade; `MatView::new` dîtineke xweber çêdike, `MatView::new_without_data` dîtineke nexweber çêdike.
- `UniqueIndex`, `UniqueIndexSpec`: bersîva îndeksa yekta ya pêwîst ji bo nûkirina paralel; tenê îndeksa yekta ya stûneya sadî, bi bandor, neqismî, nêdereng, ne-expressionî dikare ji berhevkirina cûdahiyan were bikaranîn.
- `validate_concurrent`: nûkirina paralel a dîtina nexweber an jî kêmasî di îndeksa yekta ya guncawer de radibe, `55000` vedigere.
- `refresh_full`: bi awayekî atomî `phys_table_id` diguhêre, navbera tabloya kevn ji `DestroyHost` re ji bo vegerandina dereng bihêle, û jenerasyona nûkirinê pêş dixe.
- `refresh_concurrently`：Bi mifteya yekta, snapshotên nû û kevn bi rûpelan dixwîne û cudahiyên herî kêm bi transekseke bi sînor radigihîne; `begin_refresh` pêşî parastina nûvekirinê ya li gorî dîmenê dagir dike, nûvekirina duyem a hevdem rasterast `RefreshEpochChanged` werdigire, heke di nîvê rê de têk biçe, parastinê berdidê û nîşan dide ku dîmen divê bi temamî ji nû ve bar bike, da ku tabloya dîtbar di rewşa nîv-nûvekirî ya bênîşan de nemîne.
- Rola sereke ya guherandina tabloyan, parvekirina demnîşana xwendinê, skanîkirina snapshotan bi rûpelan, sepandina cudahiyên di transekseke yek de, dagirkirina parastina nûvekirinê û berdana wê di dema têkçûnê de; di sepandina cudahiyên de divê `expected_phys_table_id` û `expected_refresh_epoch` bên kontrolkirin.
- `ViewShape`、`action_for`：Diyarkirin ka daxwaz dikare bi awayê zêdekirî were parastin an na; parzûn û projeksiyona tabloyeke yekane, girêdana hundirîn a bi mifteya sereke û biyanî ya bi sînor, û hilberandina `Delta` bi `COUNT`/`SUM`/`AVG`; di rewşên din de, nûvekirina temam tê bikaranîn.
- `ivm_lease_key`：Kirêya parastina zêdekirî di `SYS_IVM_LEASE` de ye û mifte ji rêxistin, bangehewl û dîmenê pêk tê.
- `acquire`、`renew`、`mark_applied`、`release`：Kirê bi nivîsandina berawirdkirî diparêzin; `acquire` sentinelê xwediyê sifir red dike (`22023` vedigire), kirêya derbasbûyî bi epocheke bilindtir tê kontrolkirin, û nivîskarê kevn di nivîsandina din de bi parastinê tê astengkirin.
