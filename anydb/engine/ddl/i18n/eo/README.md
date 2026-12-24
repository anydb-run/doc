# anydb_ddl

La enreta DDL kaj la refreŝigotablo de materialigitaj vidoj de anydb.

`DdlJob` estas disigita laŭ `hash64(org_id)` al pluraj fragmentoj de `SYS_DDL_JOB`; por malsamaj organizoj, `CREATE`, `ALTER` kaj `DROP` uzas siajn proprajn ŝlosilojn, sen ĝenerala bloko kaj sen varmpunktaj vicoj.

`TRUNCATE` kaj `DROP TABLE` nur en unu kataloga transakcio interŝanĝas la fizikan tabelnumeron aŭ kampon, forigas la tabelpriskribon kaj skribas la malnovajn vicointervalojn kaj ĉiujn indeksointervalojn en la GC-veston. La detruo de intervaloj estas stirata de la `GcCoordinator` de ĉiu Keyspace: `unsafe_destroy_range` estas vokata nur post kiam kaj la GC-safpunkto de PD API v2 kaj la serva safpunkto superas `drop_ts`; do la antaŭflanka daŭro ne dependas de la tabelgrando.

`CREATE INDEX` progresas tra kvar fazoj: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; en `WriteOnly` novaj skriboj komencas prizorgi la indekson, dum `WriteReorg` la ekzistantaj vicoj estas retroplenigitaj per limigita transakcio, nur `Public` estas videbla al la optimumigilo, kaj la progreso de ĉiu fazo estas registrita en `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <konstanto>` nur ĝisdatigas `ColumnMeta::default_val` kaj pliigas `table_version`; la leanta flanko kompletigas la kolonon per la defaŭlta valoro sen skanado. Ŝanĝeblaj defaŭltoj kiel `random()` kaj sekvencoj estas anstataŭigitaj per retroplenigo en limigitaj aroj.

`ALTER TABLE` nur reskribas la katalogan priskribon kaj la OID-korrespondon; ŝanĝi la fizikan tabelnumeron aŭ kampon estas malpermesite. Por ŝanĝi la fizikan identecon, necesas uzi `TRUNCATE`.

Tabeloj de Reĝimo A en kundividata Region uzas `StaleRead(target_ts)` kun transakcia diferenc-retskribo, sen frostigi la Region; nur ekskluziva fizika tabelo voku Region-nivelan flashback kiam la administranto donis permeson kaj `target_ts >= gc_safe_point`.

Materialigitaj vidoj subtenas atoman tabelan interŝanĝon por plena refreŝigo kaj paralelan refreŝigon bazitan sur unika ŝlosilo kaj eksteraj ligiloj. La paralela refreŝigo legas la instantajn bildojn de ambaŭ flankoj paĝe laŭ la unika ŝlosilo kaj submetas la minimuman diferencon per limigita transakcio, sen ŝargi iun instantan bildon tutan en memoron. La inkrementa prizorgado per CDC akceptas nur demandojn, kiujn algebraj operacioj povas prizorgi, kaj uzas la unu-skribantan koncesion de `SYS_IVM_LEASE` por bari refreŝigojn de pluraj nodoj.

Ĉiuj katalogaj skriboj estas submetataj en la sama transakcio kiel ilia `commit_ts`; struktura ŝanĝo kaj DML observitaj de CDC estas strikte ordigitaj laŭ la submetordo.

## Uzo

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
  // DDL de la sama organizo estas seriale plenumata; aliaj fragmentoj ne estas influitaj.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Interfacoj

### Fragmentaj vestoj

- `DdlQueue::new`, `shard_of`: disigas laŭ organizo al fiksaj fragmentoj.
- `DdlQueue::submit`, `next`, `pending`, `complete`: skribas, legas kaj forigas taskojn ene de fragmento.
- `DdlQueue::try_lease`: luas unu fragmenton; malsamaj fragmentoj povas esti luitaj samtempe.

### Rekonstruado kaj reakiro de tabeloj

- `DdlExecutor::truncate_table`: en Reĝimo B asignas novan fizikan tabelnumeron; en Reĝimo A antaŭenigas la kampon; returnas GC-taskojn por la intervaloj de la malnova tabelo.
- `DdlExecutor::drop_table`: forigas la tabelpriskribon kaj la OID-korrespondon, kaj registras ĉiujn intervalojn.
- `DdlExecutor::alter_table`: pliigas la tabelversion kaj atomike reskribas la priskribon kaj la OID-korrespondon; ŝanĝo de la fizika identeco estas rifuzata.
- `DdlExecutor::create_index`: kreas indekson enrete; returnas la finan priskribon, la nombron de retroplenigitaj vicoj, `job_id` kaj la fragmenton; ĉe fiasko la tasko estas markita kiel `Failed`, kaj jam submetitaj fazoj povas esti daŭrigitaj surbaze de tio.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: ĉe submeto de `DROP` aŭ `TRUNCATE` nuliĝas la logika bajta nombrado de la koncerna tabelo, tiel ke la fakturoflanko ne devas atendi postkorektan kongruigon.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: forigas intervalojn nur post kiam la safpunkto superas `drop_ts`.
- `GcQueue::acquire_lease`: akiras aŭ renovigas koncesion per kompara skribo de katalogaj vicoj; ĉe konkurenca konkurso nur unu kerno sukcesas, kaj eksvalidiĝintaj koncesioj estas barataj per pli alta `lease_epoch`.
- `prefix_next`, `table_range`: la netroverŝa supra limo de intervalo; kiam ĝi estas `i64::MAX`, la intervalo finiĝas ĉe `b'u'`.

### Kolumnoj kaj restarigo

- `DdlExecutor::add_column`: konstantaj defaŭltaj valoroj estas rekte skribataj en la katalogon; ŝanĝeblaj defaŭltaj valoroj returnas `BackfillJob`.
- `DdlExecutor::run_backfill`: dividas skanajn taskojn laŭ la loka Region-memorkesto kaj reskribas la ekzistantajn vicojn laŭ aroj; la petoj portas la fontajn flagojn `not_fill_cache` kaj `internal_ddl`; ĉe skribaj konfliktoj la arogrando estas malgrandigata kaj la provo ripetata; inter cikloj la tasko kunlaboras por cedi la programanton; la tuta procezo estas limigata de `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: skanas per `StaleRead` kaj retroskribas la diferencojn; la vicoj kaj ĉiuj sekundaraj indeksoj estas restarigitaj en la sama transakcio, sen frostigi la Region.
- `DdlExecutor::flashback_isolated`: post kontrolo de la administranta permeso kaj la safpunkto, vokas `RegionFlashbackHook`.
- `load_table`: legas la plej novan tabelpriskribon laŭ la ŝlosilo de la kataloga objekto.

### Materialigitaj vidoj kaj inkrementa prizorgado

- `MatView`: identigilo de la vido, nomo, videbla fizika tabelo, mona refreŝiga algebra versio, indikilo ĉu la vido jam estas plenigita, kaj listo de kandidataj unika indeksoj; `MatView::new` kreas plenigitan vidon, dum `MatView::new_without_data` kreas neplenigitan vidon.
- `UniqueIndex`, `UniqueIndexSpec`: priskriboj de unika indekso bezonataj por paralela refreŝigo; nur valida, ne-parta, ne-prokrastita kaj ne-espresia simpla kolumna unika indekso povas esti uzata por diferenc-kongruigo.
- `validate_concurrent`: rifuzas paralelan refreŝigon de neplenigita vido aŭ de vido sen taŭga unika indekso, kaj returnas `55000`.
- `refresh_full`: atomike interŝanĝas `phys_table_id`, transdonas la intervalojn de la malnova tabelo al `DestroyHost` por prokrastita reakiro, kaj antaŭenigas la refreŝigan algebran version.
- `refresh_concurrently`: laŭ unika ŝlosilo paĝe legas novajn kaj malnovajn momentbildojn kaj per limigita transakcio komitas la minimuman diferencon; `begin_refresh` unue okupas la refreŝigan barilon de la vidaĵo, dum la dua samtempa refreŝigo rekte ricevas `RefreshEpochChanged`; se ĝi malsukcesas meze, ĝi liberigas la barilon kaj markas la vidaĵon por plena reŝargo, evitante ke la videbla tabelo restu en senmarka duonrefreŝigita stato.
- `MatViewHost`: la gastiganta rolo por tabelŝanĝo, kundividita legado-tempstempo, paĝa skanado de momentbildoj, apliko de diferencoj en unu transakcio, okupo kaj liberigo je malsukceso de refreŝigaj bariloj; la apliko de diferencoj nepre kontrolu `expected_phys_table_id` kaj `expected_refresh_epoch`.
- `ViewShape`, `action_for`: determinas, ĉu demando povas esti pligrandige konservata; filtrado-projekcio de unu tavolo, limigita interna kunligo de ĉefaj kaj eksteraj ŝlosiloj kaj `COUNT`/`SUM`/`AVG` generas `Delta`, en aliaj kazoj revenas al plena refreŝigo.
- `ivm_lease_key`: la leaso por pligrandiga konservado troviĝas en `SYS_IVM_LEASE`; la ŝlosilo konsistas el organizaĵo, datumbazo kaj vidaĵo.
- `acquire`, `renew`, `mark_applied`, `release`: per kompara skribo ili prizorgas la leason; `acquire` rifuzas sentinelon kun nula posedanto (respondante `22023`), eksvalidiĝintan leason transprenas pli alta epoko, kaj la malnova verkanto estas barita dum la sekva skribo.
