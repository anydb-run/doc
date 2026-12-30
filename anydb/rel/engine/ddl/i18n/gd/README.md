# anydb_ddl

An ìre DDL air-loidhne agus ùrachadh nan seallaidhean stèidhichte aig anydb.

Tha `DdlJob` air a sgaoileadh thar shligean iom-lgach `SYS_DDL_JOB` a rèir `hash64(org_id)`; tha `CREATE`, `ALTER`, agus `DROP` aig eagarachdan eile a' leantainn iom-chlàran eadar-dhealaichte, gun ghiùlan cruinneil agus gun roinnean teth.

Can `TRUNCATE` no `DROP TABLE` ach ann an aon thrasact chatalog ag agasachadh àireamh bhùird fhisigeach no raon, a' toirt air falbh tuairisgeul a' bhùird, agus a' sgrìobhadh nan roinnean-seòlainn seann is gach roinn-innleachd don sgìth GC. Tha smachd smùid roinnean air a stiùireadh le `GcCoordinator` airson gach Keyspace: chan eil `unsafe_destroy_range` air a ghairm ach a-mhàin nuair a bhios puing shàbhail GC PD API v2 agus puing shàbhail an t-sèirbhìs an dàrna cuid thairis air `drop_ts`, mar sin chan eil ùine air an aghaidh an urra ri meud a' bhùird.

Tha `CREATE INDEX` a' gabhail aghaidh tro ceithir ìrean `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`: bho `WriteOnly` thosaidh sgrìobhadh ùr a' cumail an t-innleachd; rè `WriteReorg` thath na seòrainn ann mu thràth air an lìonadh a-ris ann an trasactaichean crìochail; chan eil `Public` a-mhàin a' nochdadh don optamaire; tha prògram gach ìre air a sgrìobhadh do `SYS_DDL_JOB`.

Can `ADD COLUMN DEFAULT <seasmhach>` ach `ColumnMeta::default_val` a nuaidheachd agus `table_version` a mhòrachd; bidh an taobh leughaidh a' cur a-steach a' cholbh a rèir an luach-làimh, gun sganadh a dhìth. Thathar a' toirt aire do luachan-làimh eadar-atharrachaidh mar `random()` no sreathan le lìonadh a-ris ann an grùpaichean crìochail.

Tha `ALTER TABLE` a' ath-sgrìobhadh tuairisgeul chatalog agus ceangal OID a-mhàin; tha atharrachadh àireimh bhùird fhisigeach no raon air a bhiann; gus an aithne fhisigeach atharrachadh, feumaidh `TRUNCATE` a bhith air a chleachdadh.

Bidh bùird Mode A a' roinn Roinn a' cleachdadh `StaleRead(target_ts)` le sgrìobhadh-dhifair trasact, gun Roinn a reubh; chan eil bualadh air ais aig ìre Roinn air a ghairm ach do bhrùigh fiosa-gu-leòr nuair a bhios ùghdarras an smàilraiche agus `target_ts >= gc_safe_point` an làthair.

Tha seallaidhean stèidhichte a' cur taic ris ath-ùrachadh lom tro agasachadh atomaigeach bùird, agus ri ùrachadh co-bhonn stèidhichte air cheangail a-muigh le earrann uile-ainmichte. Lèughaidh ùrachadh co-bhonn dealbhan-dhual air an dà thaobh le duilleagan a rèir an earrainn uile-ainmichte, cuiridh e an t-eadar-dhealachadh as lugha a phasgadh ann an trasactaichean crìochail, agus cha chleugh e dealbh-dhual gu lèir gu cuimhne. Gabhaidh cumail suas meudachadh CDC sgrùdaidhean algabhrach-coimheadach a-mhàin, agus bidh iasg-sgrìobhaiche aonair `SYS_IVM_LEASE` a' crìochnachadh ùrachadh ioma-nòid.

Tha sgrìobhadh chatalog a h-uile rud air a chur ann an aon thrasact leis a `commit_ts`; tha atharrachaidhean structar a tha CDC a' faicinn agus DML air an càradh a rèir òrdugh pasgaidh gu teann.

## Cleachdadh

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
  // Tha DDL aig an aon eagarachd ann an sreath; chan eil buaidh air na sligean eile.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Eilearan

### Sreath sgàthan

- `DdlQueue::new`, `shard_of`: sgaoileadh a rèir eagarachd chun an sligean stèidhichte.
- `DdlQueue::submit`, `next`, `pending`, `complete`: sgrìobhadh, leughadh agus toirt air falbh obraichean san sgàthan.
- `DdlQueue::try_lease`: iasg aon sgàthan; faodaidh sligean eile a bhith air an cur seachad aig an aon àm.

### Ath-thogail is cruinneachadh bùird

- `DdlExecutor::truncate_table`: bidh Mode B a' toirt àireamh bhùird fhisigeach ùr, bidh Mode A a' putadh an raon, a' tilleadh gnìomh GC a tha a' freagairt air an t-àireimh seann.
- `DdlExecutor::drop_table`: toir air falbh tuairisgeul a' bhùird agus ceangal OID, agus clàraich gach roinn.
- `DdlExecutor::alter_table`: mòraich dreach a' bhùird agus ath-sgrìobh gu fìor-thomhas tuairisgeul agus ceangal OID; bidh atharrachadh aithne fhisig a' gabhail a-nais.
- `DdlExecutor::create_index`: togail innleachd air-loidhne, tilleadh tuairisgeud deireannach, àireamh nan seòrnan lìonta a-ris, `job_id` agus an sgàthan; air tuiteam, chomharraich an gnìomh `Failed`, agus faodaidh na h-ìrean a chaidh a phasgadh leantainn bho sin.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP` agus `TRUNCATE` a' dèanamh cunntas bhiotagan loidsigeach a' bhùird co-fhreagrachaidh null nuair a thathas a' pasgadh, gun fheum air an taobh chosgaidh feitheamh air co-mheas drifite.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: toir air falbh roinnean a-mhàin nuair a bhios a' phuing shàbhail air `drop_ts` a thoirt thairis.
- `GcQueue::acquire_lease`: gabh no leudaich le coimeas-is-sgrìobh air roinn chatalog; ann am farpais co-bhonn, chan eil ach aon chridhe a' soirbheachadh, bidh crìoch ùr aig ìre nas àirde de `lease_epoch` a' crìochnachadh iasg dhàilte.
- `prefix_next`, `table_range`: crìoch àrd roinnean gun leagail a-mach; nuair a tha `i64::MAX`, crìochnaich e aig `b'u'`.

### Colbhan is Ath-thòiseachadh

- `DdlExecutor::add_column`: sgrìobh luach-làimh seasmhach gu dìreach don chatalog; tilleaidh `BackfillJob` airson luachan-làimh eadar-atharrachaidh.
- `DdlExecutor::run_backfill`: roinn obraichean sganadh a rèir cuimhne Roinn ionadail, ath-sgrìobh seòrainn ann an grùpaichean; tha tagradh a' toirt `not_fill_cache` agus tùs `internal_ddl`, air buairt sgrìobhaidh lughdaich an grùpa agus feuch a-rithist, fàg an cridhe eile a' siubhal eadar cearcallan, agus `TimeoutBudget` a' cur crìoch air an dàil gu lèir.
- `DdlExecutor::flashback_shared`: sganadh `StaleRead` le sgrìobhadh-dhifair, seòrainn agus gach innleachd thoir-thaobh air an ath-thòiseachadh ann an aon thrasact, gun Roinn a reubh.
- `DdlExecutor::flashback_isolated`: gheibh `RegionFlashbackHook` a ghairm an dèidh dearbhadh ùghdarras an smàilraiche agus a' phuing shàbhail.
- `load_table`: leugh tuairisgeul as ùire a' bhùird a rèir earrann chatalog.

### Seallaidhean stèidhichte is cumail suas meudachadh

- `MatView`: aithne, ainm, bùird fhisig a chìtear, àireamh ath-ùrachaidh mionaid, ma tha e lìonta no nach eil, agus liosta innleachdan uile-ainmichte tagraich; cruthaich `MatView::new` sealladh lìonta, `MatView::new_without_data` sealladh mì-lìonta.
- `UniqueIndex`, `UniqueIndexSpec`: tuairisgeul air innleachd uile-ainmichte a tha riatanach airson ùrachadh co-bhonn; chan eil ach innleachd uile-ainmichte simplidh colbhan a tha dligheach, neo-phàirteach, neo-dhàilte, agus neo-slait ri fhaighinn airson freagairt-dhifair.
- `validate_concurrent`: gheibh ùrachadh co-bhonn air sealladh mì-lìonta no gun innleachd uile-ainmichte freagarrach a' bhruidhinn; tilleadh `55000`.
- `refresh_full`: agasachadh atomaigeach `phys_table_id`, a' toirt roinnean seann bùird do `DestroyHost` airson cruinneachadh dàilte, agus a' putadh àireamh ath-ùrachaidh.
- `refresh_concurrently`: leugh snàpadairean ùra is seann gu duilleagan a-rèir iuchraidh aonaranach; cuir an t-atharrachadh mìn as lugha gu deireadh le gluasad cuibhrichte; `begin_refresh` a' gabhail gèaradh ath-nuadhachaidh a' bheachd aig toiseach; faighidh an dà ath-nuadhachadh far-choitcheann `RefreshEpochChanged` gu dìreach; ma thilleas gu brath sa mheadhan, fuasglaidh an gèaradh is comharraich gu bheil ath-luchdadh slàn a dhìoth air a' bheachd, gus an taigh fhaicinn a chumail ann an stàite ath-nuadhachaidh leth-mhòrach gun chomharra a sheachnadh.
- `MatViewHost`: prìomh-thiodhlacaidh airson taighean a chur an àite, ùine-cuimhne aithnichte, sganadh snàpadairean gu duilleagan, cur an atharrachadh mìn gu deireadh le aon ghlusad, gabhail gèaradh ath-nuadhachaidh is fuasgladh air tilleadh; feumaidh cur an atharrachadh mìn `expected_phys_table_id` is `expected_refresh_epoch` a dhearbhadh.
- `ViewShape`, `action_for`: a' dearbhadh an urrainn do sgrùdadh a bhith air a chumail suas gu crìochnaichte; sgrìonadh is pròiseact air aon taigh, ceangal a-staighe prìomh-iuchair gun iuchair-àiridh cuibhrichte is `COUNT`/`SUM`/`AVG` a' cruthachadh `Delta`, anns a' chùis eile a' tilleadh gu ath-nuadhachadh slàn.
- `ivm_lease_key`: tha seasmhachd cumail suas crìochnaichte ann an `SYS_IVM_LEASE`, iuchair air a chruthachadh bho ghluasad, bun-taigh, is beachd.
- `acquire`, `renew`, `mark_applied`, `release`: seasmhachd cumail suas le dàimh agus sgrìobhadh; tha `acquire` a' dhiùltadh sanntair nollan-innill (a' tilleadh `22023`), gheibh seasmhachd dhubhach eadar-dhìleab nas àirde a-steach, is bidh an t-sgrìobhaiche seann air a ghèarradh aig an ath-sgrìobhadh.
