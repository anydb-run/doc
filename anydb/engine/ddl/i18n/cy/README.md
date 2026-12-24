# anydb_ddl

Haen DDL ar-lein a diweddaru gweithiau gweledol anydb.

Rhannir `DdlJob` i sawl rhannell o `SYS_DDL_JOB` yn ôl `hash64(org_id)`; mae `CREATE`, `ALTER` ac `DROP` sefydliadau gwahanol yn defnyddio allweddau eu hunain, heb clo byd-eang na rhesi gwres.

Mae `TRUNCATE` ac `DROP TABLE` ond yn newid rhif delwynol ffisegol neu amrediad mewn un trasnewidiad catelogs, yn tynnu disgrifiad y ddelwynol, ac yn ysgrifennu amrediad hyn y rhesi ac amrediad holl indexau i'r ciaw GC. Mae dinistrio amrediadau wedi'i gyfarwedd gan `GcCoordinator` pob Keyspace: dim ond pan fo pwynt diogelwch GC PD API v2 a phwynt diogelwch y gwasanaeth wedi croesaw `drop_ts` y caiff `unsafe_destroy_range` ei alw, felly mae amser ymlaen llaw annibynnol ar maint y ddelwynol.

Mae `CREATE INDEX` yn gweithredu trwy bedwar cam: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`: o `WriteOnly` ymlaen, mae ysgrifennu newydd yn cynnal yr index; yn ystod `WriteReorg`, mae rhesi presennol yn cael eu llenwi'n ôl mewn trasnewidiadau ffiniedig; dim ond `Public` sydd yn weladwy i'r optimeiddiwr; mae cynnydd pob cam yn cael ei ysgrifennu i `SYS_DDL_JOB`.

Mae `ADD COLUMN DEFAULT <cysonyn>` ond yn diweddaru `ColumnMeta::default_val` ac yn cynyddu `table_version`; mae'r ochr darllen yn llenwi'r colofn yn ôl y gwerth osod, heb orfod gwelediad. Gwerthoedd osod annibynnol fel `random()` a dilyniannau: ail-lenwi mewn batchiau ffiniedig.

Mae `ALTER TABLE` ond yn ail-ysgrifennu disgrifiad catelogs a mapio OID; newid rhif delwynol ffisegol neu amrediad yn cael ei wahardd; rhaid defnyddio `TRUNCATE` i newid hunaniaeth ffisegol.

Mae tablau Mod A gyda Rhifennau rhannedig yn defnyddio `StaleRead(target_ts)` gyda gwrithychwarae wahanoldeb trasnewidiadol, heb rhewi'r Rhifenn; dim ond tablau ffisegol hunanol sydd yn galw flashback lefel Rhifenn pan fo awbwdi gweinydd a `target_ts >= gc_safe_point`.

Mae gweithiau gweledol yn cefnogi adnewyddu llawn trwy gyfnewid tabl atomig, ac adnewyddu cydlynol seiliedig ar ymateb allanol allwedd unigol. Mae adnewyddu cydlynol yn darllen snasotiau'r ddwy ochr yn ddalen yn ôl allwedd unigol, yn cyflwyno gwahanolebb fachaf mewn trasnewidiadau ffiniedig, heb darllen unrhyw snasot cyfan i mewn i gof. Mae cadw cyd-yncrementol CDC yn derbyn dim ond ymholiadau cadwraidd algebraig, ac yn defnyddio cyfansawdd un-ysgrifennydd `SYS_IVM_LEASE` i gynnau adnewyddu llawer noda.

Mae pob gysgrifennu catelogs a'i `commit_ts` yn cael eu cyflwyno mewn un trasnewidiad; mae newidiadau strwythur a'u sylw gan CDC a DML wedi'u trefnu'n llym yn ôl drefn cyflwyno.

## Defnydd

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
  // DDL yr un sefydliad yn gyfoethlog, rhannell eraill heb eu effeithio.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Rhyngwyneb

### Ciaw rhannell

- `DdlQueue::new`, `shard_of`: gwasgadu sefydliad i rhannell sefydlog.
- `DdlQueue::submit`, `next`, `pending`, `complete`: ysgrifennu, darllen a dileu tasgau o fewn rhannell.
- `DdlQueue::try_lease`: mwynglwytho rhannell unigol; gall rhannell gwahanol gael eu mwynglwytho ar yr un pryd.

### Ailadeiladu a giladu tablau

- `DdlExecutor::truncate_table`: Mod B yn darganfeydd rhif delwynol ffisegol newydd, Mod A yn symud amrediad ymlaen, yn dychwelyd tasg GC sy'n cyfateb i'r hen amrediad.
- `DdlExecutor::drop_table`: tynnu disgrifiad y ddelwynol a mapio OID, a chofnodi'r amrediad cyfan.
- `DdlExecutor::alter_table`: cynyddu fersiwn y ddelwynol ac ail-ysgrifennu atomig y disgrifiad a mapio OID; caiff newid hunaniaeth ffisegol ei wrthod.
- `DdlExecutor::create_index`: creu index ar-lein, yn dychwelyd disgrifiad terfynol, nifer y rhesi a ail-lenwiwyd, `job_id` a'r rhannell; ar wall, nodir y tasg fel `Failed`, gall camau wedi'u cyflwyno barhau o hynny.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: ar gyflwyno, mae `DROP`, `TRUNCATE` yn golygu cyfrifnoda bitynau logic y ddelwynol gyfateb; nid oes angen i'r ochr fridio aros am gymhariaeth derymu.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: dim ond pan fo pwynt diogelwch wedi croesaw `drop_ts` y caiff amrediadau eu dileu.
- `GcQueue::acquire_lease`: cael neu estyn mwynglwyth trwy gymhariaeth-a-ysgrifennu rhes catelogs; mewn gystadleuaeth gydlynol dim ond un craidd sy'n llwyddiannus, defnyddir `lease_epoch` uwch i gynnau mwynglwyth gosh.
- `prefix_next`, `table_range`: terfyn uchaf amrediad heb orlif, yn gorffedd â `b'u'` ar `i64::MAX`.

### Colofnau a adfer

- `DdlExecutor::add_column`: gwerth osod cysonyn yn cael ei ysgrifennu'n uniongyrchol i'r catelogs; gwerthoedd osod annibynnol yn dychwelyd `BackfillJob`.
- `DdlExecutor::run_backfill`: rhannu tasgau scan trwy gysgwrdd Rhifenn lleol, ail-ysgrifennu rhesi presennol mewn batchiau; mae cais yn dal `not_fill_cache` a `internal_ddl` ymddatganaeth, ar gwrthdaro ysgrifennu lleihau bach ac ailgeisio, cydweithio gadael cyfaddawdd rhwng cylchoedd, gyfan gwbl dan `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: gwelediad `StaleRead` gyda gwrithychwarae wahanoldeb, rhesi a holl indexau ail-lefel yn cael eu hadfywio mewn un trasnewidiad, heb rhewi Rhifenn.
- `DdlExecutor::flashback_isolated`: ar wirio awbwdi gweinydd a phwynt diogelwch, galw `RegionFlashbackHook`.
- `load_table`: darllen disgrifiad ddelwynol diweddaraf yn ôl allwedd gwrthrych catelogs.

### Gweithiau gweledol a chadw cyd-yncrementol

- `MatView`: dynwedd gweith, enw, tabl ffisegol gweledwy, cyfrif genhedlaeth adnewyddu monotoneg, a oes wedi'i lenwi a rhestr indexau unigol canlyniadol; `MatView::new` yn creu gweith wedi'i lenwi, `MatView::new_without_data` yn creu gweith heb ei lenwi.
- `UniqueIndex`, `UniqueIndexSpec`: disgrifiad o index unigol sydd ei angof ar gyfer adnewyddu cydlynol; dim ond index unigol colofn syml, dilys, heb ei rannu, heb ei atal, ac nad yw'n mynegiad sydd ar gael ar gyfer cydgyfeirio gwahanolebb.
- `validate_concurrent`: gwrthod adnewyddu cydlynol ar gyfer gweith heb ei lenwi neu heb index unigol addas, yn dychwelyd `55000`.
- `refresh_full`: cyfnewid atomig `phys_table_id`, pasio amrediad y hen ddelwynol i `DestroyHost` ar gyfer giladu oed, ac yn symud cyfrif genhedlaeth adnewyddu ymlaen.
- `refresh_concurrently`：Darllen delweddiadau newydd a hen yn hawdd ar allwedd unigryw, cyflwyna'r gwahaniaeth lleiaf mewn trafnidiant cyfyngedig; mae `begin_refresh` yn cymryd y warch ddiweddaru ar gyfer y golygfa yn gyntaf, derbynna'r ail ddiweddaru cydamserol `RefreshEpochChanged` yn uniongyrchol, os yw'n methu hanner ffordd caiff y warch ei rhyddhau a nodir bod angen ail-lwytho llawn ar y golygfa, i atal i'r tabl gweladwy aros mewn cyflwr hanner-ddiweddaru di-nod.
- `MatViewHost`：Rhan swyddog sy'n gyfrifol am newid y tabl, stamp amser darllen gyfrannogol, synhwyro delweddiad hawdd, cymhwyso gwahaniaeth mewn trafnidiant sengl, cymryd a rhyddhau warch ddiweddaru ar fal; rhaid i gymhwyso'r gwahaniaeth wirio `expected_phys_table_id` a `expected_refresh_epoch`.
- `ViewShape`、`action_for`：Pennu a all cais ei gynnal yn gynyddiol; mae taflun ffiltreiddiedig tabl sengl, cysylltiad mewnol allwedd bennaf-gwedd allanol gyfyngedig a `COUNT`/`SUM`/`AVG` yn cynhyrchu `Delta`, ac mae achosion eraill yn disgyn yn ôl i ddiweddaru llawn.
- `ivm_lease_key`：Mae meddiant cynnal gynyddiol wedi'i leoli yn `SYS_IVM_LEASE`, a ffurfir y allwedd o'r sefydliad, y datafaen a'r golygfa.
- `acquire`、`renew`、`mark_applied`、`release`：Cadw meddiant drwy gymharu a ysgrifennu; gwrthod `acquire` sentinel berchennog-nwydd (dychwelyd `22023`), caiff meddiant wedi dod yn hynafol ei gymryd drosodd â epoch uwch, a chaiff yr ysgrifennwr cynharol ei warchaedu ar yr ysgrifiad nesaf.
