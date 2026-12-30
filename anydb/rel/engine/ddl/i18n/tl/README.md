# anydb_ddl

Ang online DDL at materialized view refresh layer ng anydb.

Ang `DdlJob` ay pinapa-scatter sa maraming shard ng `SYS_DDL_JOB` gamit ang `hash64(org_id)`; ang `CREATE`, `ALTER`, at `DROP` ng iba't ibang organisasyon ay dumadaan sa sariling key — walang global lock at walang hot row.

Ang `TRUNCATE` at `DROP TABLE` ay nagpapalit lamang ng physical table ID o scope sa loob ng iisang catalog transaction, inaalisan ang table description, at isinasulat ang lumang row range at lahat ng index range sa GC queue. Pinapanatili ng `GcCoordinator` ng bawat Keyspace ang range destruction: tanging pagkatapos lumampas ang GC safe point ng PD API v2 at ang service safe point sa `drop_ts`, paunang tawagin ang `unsafe_destroy_range`, kaya ang foreground latency ay hindi konektado sa laki ng table.

Ang `CREATE INDEX` ay tumatadbang sa apat na yugto: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; simula sa `WriteOnly`, ang mga bagong write ay pangangalaga na ng index; sa `WriteReorg`, ang mga existing row ay na-backfill gamit ang bounded transaction; tanging ang `Public` ay nakikita ng optimizer; at ang progress ng bawat yugto ay sinusulat sa `SYS_DDL_JOB`.

Ang `ADD COLUMN DEFAULT <konstante>` ay nag-a-update lamang ng `ColumnMeta::default_val` at nag-a-increment ng `table_version`; ang read side ay nag-a-add ng kolum base sa default value — walang kailangan ng scan. Ang mga volatile default value tulad ng `random()` at sequence ay pinapalit sa bounded batch backfill.

Ang `ALTER TABLE` ay nagre-rewrite lamang ng catalog description at OID mapping; bawal baguhin ang physical table ID o scope; kung kailangang baguhin ang physical identity, kailangang gumamit ng `TRUNCATE`.

Ang mga Mode A table na may shared Region ay gumagamit ng `StaleRead(target_ts)` kasama ang transactional delta write-back — hindi pinipigil ang Region; tanging ang exclusive physical table ay tumatawag ng Region-level flashback kapag may admin authorization at `target_ts >= gc_safe_point`.

Ang materialized view ay suporta ang atomic table-swap full refresh at concurrent refresh base sa unique key outer join. Ang concurrent refresh ay binababatch-read ang dalawang snapshot gamit ang unique key, isinasama ang minimum delta gamit ang bounded transaction, at hindi iniaalam ang buong snapshot sa memory. Ang CDC incremental maintenance ay tinitanggap lamang ang algebraically maintainable queries, at ginagamit ang `SYS_IVM_LEASE` single-writer lease upang i-fence ang multi-node refresh.

Ang lahat ng catalog write ay pinagsasama sa `commit_ts` sa iisang transaction; ang mga schema change na nakikita ng CDC at DML ay mahigpit na ayon sa commit order.

## Paggamit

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
  // Ang DDL ng iisang organisasyon ay serial; hindi naaapektuhan ang ibang shard.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Interfeys

### Pila ng Shard

- `DdlQueue::new`, `shard_of`: hash ng organisasyon patungo sa fixed shard.
- `DdlQueue::submit`, `next`, `pending`, `complete`: pagsulat, pagbasa, at pag-alis ng mga task sa loob ng shard.
- `DdlQueue::try_lease`: nag-lease ng isang shard; ang iba't ibang shard ay maaaring sabay-sabay na i-lease.

### Pag-rebuild at Pag-reclaim ng Lamesa

- `DdlExecutor::truncate_table`: sa Mode B, may bagong physical table ID; sa Mode A, napapalagpas ang scope; inuulit ang GC task na tumutukoy sa lumang range.
- `DdlExecutor::drop_table`: inalis ang table description at OID mapping, at nirehistro ang lahat ng range.
- `DdlExecutor::alter_table`: nag-a-increment ng table version at nagre-rewrite ng description at OID mapping nang atomic; ang pagbabago ng physical identity ay tatanagin.
- `DdlExecutor::create_index`: online index creation; inuulit ang final description, backfill row count, `job_id`, at shard; kapag nabagsak, itinatag ang task bilang `Failed` at ang mga committed stage ay maaaring ituloy batay dito.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: ang `DROP` at `TRUNCATE` ay nag-zero ng logical byte count ng table sa pag-commit — hindi kailangan ng billing side na maghintay ng drift reconciliation.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: tanging pagkatapos lumampas ang safe point sa `drop_ts` ay binabura ang range.
- `GcQueue::acquire_lease`: compare-and-write sa catalog row para sa pagkuha o pagpapatuloy ng lease; kapag may concurrent contention, isang core lamang ang matagumpay; ang expired lease ay i-fence gamit ang mas mataas na `lease_epoch`.
- `prefix_next`, `table_range`: walang overflow na upper bound ng range; sa `i64::MAX`, nagtatapos sa `b'u'`.

### Kolum at Recovery

- `DdlExecutor::add_column`: ang constant default value ay direktang isusulat sa catalog; ang volatile default value ay inuulit ang `BackfillJob`.
- `DdlExecutor::run_backfill`: binabahagi ang scan task base sa local Region cache, binabago ang mga existing row nang batch-batch; ang request ay may `not_fill_cache` at `internal_ddl` source; kapag may write conflict, pinapaikli ang batch at pinai-retry; collaborative yield sa pagitan ng mga loop; sa kabuuan ay iniaasahan ng `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: `StaleRead` scan kasama ang delta write-back; ang mga row at lahat ng secondary index ay na-restore sa iisang transaction — hindi pinipigil ang Region.
- `DdlExecutor::flashback_isolated`: pagkatapos i-verify ang admin authorization at safe point, tinatawag ang `RegionFlashbackHook`.
- `load_table`: binabasa ang pinakabagong table description gamit ang catalog object key.

### Materyalisadong View at Incremental Maintenance

- `MatView`: view identifier, pangalan, visible physical table, monotonically increasing refresh generation, kung filled na o hindi, at listahan ng candidate unique index; `MatView::new` ay lumilikha ng filled view; `MatView::new_without_data` ay lumilikha ng unfilled view.
- `UniqueIndex`, `UniqueIndexSpec`: description ng unique index na kailangan ng concurrent refresh; tanging valid, hindi partial, hindi deferred, at hindi expression-based na simple column unique index ay ginagamit para sa delta matching.
- `validate_concurrent`: tinatanggi ang concurrent refresh ng unfilled view o kung kulang ang appropriate unique index; inuulit ang `55000`.
- `refresh_full`: atomic swap ng `phys_table_id`; inilalipat ang lumang table range sa `DestroyHost` para sa delayed reclamation; pinapalagpas ang refresh generation.
- `refresh_concurrently`: Binabasa ang lumang at bagong snapshot nang pahina-pahina gamit ang tanging susi, at inipapasa ang pinakamaliit na pag-iiba gamit ang transaksyon na may limit; ang `begin_refresh` ay unang kumukuha ng refresh fence ayon sa view, at ang ikalawang concurrent refresh ay direkang natatanggap ng `RefreshEpochChanged`; kung nabigo sa gitna, ipinalalayog ang fence at tatak ang view na kailangan ng full reload, upang hindi manatili ang visible table sa walang-markang kalahat na estado ng refresh.
- `MatViewHost`: host role para sa pagpapalit ng table, shared read timestamp, pag-scan ng snapshot nang pahina-pahina, pag-apply ng pag-iiba sa isang transaksyon, at pagkukuha at paglilipat ng refresh fence kapag nabigo; ang pag-apply ng pag-iiba ay dapat pumansin ng `expected_phys_table_id` at `expected_refresh_epoch`.
- `ViewShape`, `action_for`: nagpapalagay kung maaaring mapangasiwaan nang incremental ang query; ang single-table filter projection, bounded primary-foreign key inner join, at `COUNT`/`SUM`/`AVG` ay gumagawa ng `Delta`, habang ang lahat ibang sitwasyon ay bumabalik sa full refresh.
- `ivm_lease_key`: ang incremental maintenance lease ay nasa `SYS_IVM_LEASE`, at ang key ay binubuo ng organization, database, at view.
- `acquire`, `renew`, `mark_applied`, `release`: nangangasiwa ng lease gamit ang compare-and-swap; ang `acquire` ay tumatanggi sa zero-owner sentinel (naghahain ng `22023`), ang expired lease ay tinatanggap ng mas mataas na epoch, at ang lumang writer ay pinipigil ng fence sa susunod na pag-write.
