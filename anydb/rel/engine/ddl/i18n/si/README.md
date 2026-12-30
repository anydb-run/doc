# anydb_ddl

anydb හි ඔන්ලයින් DDL සහ මැටරියලයිස්ඩ් වීව් ප්‍රතිසජීවීකරණ ස්තරය.

`DdlJob` විසින් `hash64(org_id)` අනුව `SYS_DDL_JOB` හි කොටස් කිහිපයකට බෙදා යවනු ලැබේ; විවිධ සංවිධානවල `CREATE`, `ALTER`, `DROP` ක්‍රියාකාරකම් තම තමන්ගේ යතුරු මඟින් ස්වාධීනව ක්‍රියා කරන අතර, සමස්ත ලොක්කක් හෝ උණුසුම් පෙළක් නොමැත.

`TRUNCATE` සහ `DROP TABLE` ක්‍රියාකාරකම් එකම ඩිරෙක්ටරි ගනුදෙනුවක් තුළ භෞතික වගන්ති අංකය හෝ පරිධිය හුවමාරු කර, වගන්ති විස්තරය ඉවත් කර, පැරණි පේළි පරාස සහ සියලු දර්ශක පරාස GC පෝලිමට ලියයි. පරාස විනාශ කිරීම සෑම Keyspace එකකම `GcCoordinator` විසින් පාලනය කෙරේ: PD API v2 හි GC ආරක්ෂිත ලක්ෂ්‍යය සහ සේවා ආරක්ෂිත ලක්ෂ්‍යය යන දෙකම `drop_ts` ඉක්මවා ගිය පසුව පමණක් `unsafe_destroy_range` කැඳවනු ලැබේ, එබැවින් ඉදිරිපෙළේ කාලය වගන්තියේ ප්‍රමාණය මත රඳා නොපවතී.

`CREATE INDEX` ක්‍රියාවලිය `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` යන අදියර හතර හරහා ඉදිරියට යයි: `WriteOnly` අදියරේදී නව ලේඛන සඳහා දර්ශකය පවත්වාගෙන යනු ලැබේ, `WriteReorg` අදියරේදී සීමිත ගනුදෙනු මඟින් පැරණි පේළි නැවත පිරවේ, `Public` අදියරේදී පමණක් ප්‍රශස්තිකරණයට එය දෘශ්‍යමාන වේ, සෑම අදියරකගේ ප්‍රගතිය `SYS_DDL_JOB` තුළ ලියනු ලැබේ.

`ADD COLUMN DEFAULT <නියතය>` විසින් `ColumnMeta::default_val` පමණක් යාවත්කාලීන කර `table_version` එකකින් වැඩි කරයි; කියවන පැත්ත සාමාන්‍ය අගය අනුව තීරුව පුරවන අතර ස්කෑන් කිරීමක් අවශ්‍ය නොවේ. `random()`, අනුක්‍රම වැනි වෙනස් විය හැකි සාමාන්‍ය අගයන් සීමිත පිටපත්වලට බෙදා නැවත පිරීමට වෙනස් කර ඇත.

`ALTER TABLE` විසින් ඩිරෙක්ටරි විස්තරය සහ OID සම්බන්ධතාව පමණක් නැවත ලියයි; භෞතික වගන්ති අංකය හෝ පරිධිය වෙනස් කිරීම තහනම්ය. භෞතික හැඳුනුම වෙනස් කිරීම සඳහා `TRUNCATE` භාවිත කළ යුතුය.

බෙදාගත් Region එකක Mode A වගන්ති `StaleRead(target_ts)` සහ ගනුදෙනු වෙනස්කම් නැවත ලිවීම භාවිත කරන අතර Region එක නොසකුටු කරයි; පෞද්ගලික භෞතික වගන්තියක් සඳහා පමණක් පරිපාලක අවසරය ලැබී `target_ts >= gc_safe_point` වන විට Region මට්ටමේ flashback කැඳවනු ලැබේ.

මැටරියලයිස්ඩ් වීව්වලට පූර්ණ ප්‍රතිසජීවීකරණය සඳහා ප්‍රමාණික වගන්ති හුවමාරුවක් සහ අනන්‍ය යතුරු සහිත පිටත සම්බන්ධතා මත පදනම් වූ සමකාලීන ප්‍රතිසජීවීකරණයක් සඳහා සහාය ඇත. සමකාලීන ප්‍රතිසජීවීකරණය අනන්‍ය යතුරු අනුව පිටු බෙදා දෙපැත්තේ ස්නැප්ෂොට් කියවන අතර, සීමිත ගනුදෙනු මඟින් අවම වෙනස්කම් ජමා කරයි; කිසිදු ස්නැප්ෂොට් එකක් සම්පූර්ණයෙන් මතකයට කියවනු නොලැබේ. CDC ආවර්ධන ප්‍රතිපෝෂණයට වීජීය වශයෙන් පවත්වාගෙන යා හැකි ප්‍රශ්න පමණක් පිළිගන්නා අතර, බහු-නෝඩ් ප්‍රතිසජීවීකරණය `SYS_IVM_LEASE` හි එකම ලේඛක කුලිය මඟින් සීමා කරයි.

සියලු ඩිරෙක්ටරි ලේඛන එහි `commit_ts` සමඟ එකම ගනුදෙනුවකින් ජමා කෙරේ; CDC විසින් නිරීක්ෂණය කරන ව්‍යුහාත්මක වෙනස්කම් සහ DML ගනුදෙනු ජමා කළ අනුපිළිවෙළටම දැඩිව පෙළගස්වනු ලැබේ.

## භාවිතය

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
  // එකම සංවිධානයක DDL ක්‍රියාකාරකම් අනුක්‍රමිකව ක්‍රියා කරන අතර, අනෙකුත් කොටස්වලට බලපෑමක් නොවේ.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## අතුරුමුහුණත

### කොටස් පෝලිම්

- `DdlQueue::new`, `shard_of`: සංවිධානය අනුව නියත කොටස්වලට හැෂ් කිරීම.
- `DdlQueue::submit`, `next`, `pending`, `complete`: කොටස් තුළ කාර්යයන් ලිවීම, කියවීම සහ ඉවත් කිරීම.
- `DdlQueue::try_lease`: එක් කොටසක් කුලියට ගැනීම; විවිධ කොටස් එකවර කුලියට ගත හැකිය.

### වගන්ති ප්‍රතිනිර්මාණය සහ ප්‍රතිසාධනය

- `DdlExecutor::truncate_table`: Mode B හි නව භෞතික වගන්ති අංකයක් වෙන් කරයි; Mode A හි පරිධිය ඉදිරියට යවයි; පැරණි පරාසයට අනුරූප GC කාර්යයන් ආපසු ලබා දෙයි.
- `DdlExecutor::drop_table`: වගන්ති විස්තරය සහ OID සම්බන්ධතාව ඉවත් කර, සියලු පරාස ලියාපදිංචි කරයි.
- `DdlExecutor::alter_table`: වගන්ති අංකය එකකින් වැඩි කර, විස්තරය සහ OID සම්බන්ධතාව ප්‍රමාණිකව නැවත ලියයි; භෞතික හැඳුනුම වෙනස් කිරීම ප්‍රතික්ෂේප කෙරේ.
- `DdlExecutor::create_index`: ඔන්ලයින්ව දර්ශකයක් නිර්මාණය කර, අවසාන විස්තරය, නැවත පිරවූ පේළි සංඛ්‍යාව, `job_id` සහ කොටස් ආපසු ලබා දෙයි; අසාර්ථක වූ විට කාර්යය `Failed` ලෙස සලකුණු කරයි, එමඟින් දැනටමත් ජමා කර ඇති අදියරන් ප්‍රගුණ කළ හැකිය.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP`, `TRUNCATE` ජමා කිරීමේදී අදාළ වගන්තිවල තාර්කික බයිට් ගණන ශුන්‍ය කරයි; ගාස්තු පැත්තට විස්ථාපන ගිණුම් ගැළපීම බලා සිටීමට අවශ්‍ය නොවේ.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: `drop_ts` ඉක්මවා ගිය ආරක්ෂිත ලක්ෂ්‍යයෙන් පසුව පමණක් පරාස ඉවත් කරයි.
- `GcQueue::acquire_lease`: ඩිරෙක්ටරි පේළි සංසන්දනය සහ ලේඛන මඟින් කුලිය ලබාගනී හෝ දිගු කරයි; සමකාලීන තරගයකදී එකක් පමණක් සාර්ථක වේ; කල් ඉකුත් වූ කුලි ඉහළ `lease_epoch` මඟින් සීමා කරයි.
- `prefix_next`, `table_range`: ඕවර්ෆ්ලෝ නොවන පරාසයේ ඉහළ සීමාව; `i64::MAX` වන විට `b'u'` දක්වා අවසන් වේ.

### තීරු සහ ප්‍රතිස්ථාපනය

- `DdlExecutor::add_column`: නියත සාමාන්‍ය අගය සෘජුවම ඩිරෙක්ටරියට ලියයි; වෙනස් විය හැකි සාමාන්‍ය අගයක් සඳහා `BackfillJob` එකක් ආපසු ලබා දෙයි.
- `DdlExecutor::run_backfill`: ප්‍රාදේශීය Region කැෂ් එක අනුව ස්කෑන් කාර්යයන් බෙදා, පිටපත්වලට බෙදා පැරණි පේළි නැවත ලියයි; ඉල්ලීම්වල `not_fill_cache` සහ `internal_ddl` මූලාශ්‍ර සලකුණු ඇතුළත් වේ. ලේඛන ගැටුම් ඇති වූ විට පිටපත් ප්‍රමාණය අඩු කර නැවත උත්සාහ කරයි; චක්‍ර අතර සහයෝගයෙන් කාලසූචකයට කොටස් භාර දෙයි; සමස්ත ක්‍රියාවලිය `TimeoutBudget` මඟින් සීමා කෙරේ.
- `DdlExecutor::flashback_shared`: `StaleRead` ස්කෑන් කිරීම සහ වෙනස්කම් නැවත ලිවීම භාවිත කරයි; පේළි සහ සියලු ද්විතීයික දර්ශක එකම ගනුදෙනුවකින් ප්‍රතිස්ථාපනය කෙරෙන අතර Region එක නොසකුටු කරයි.
- `DdlExecutor::flashback_isolated`: පරිපාලක අවසරය සහ ආරක්ෂිත ලක්ෂ්‍යය තහවුරු කළ පසු `RegionFlashbackHook` කැඳවයි.
- `load_table`: ඩිරෙක්ටරි වස්තු යතුර අනුව නවතම වගන්ති විස්තරය කියවයි.

### මැටරියලයිස්ඩ් වීව් සහ ආවර්ධන ප්‍රතිපෝෂණය

- `MatView`: දෘශ්‍ය හැඳුනුම, නම, දෘශ්‍යමාන භෞතික වගන්තිය, ඒකාකාරීව වැඩි වන ප්‍රතිසජීවීකරණ වීජීය අගය, පෙර පිරවූ බව සහ විකල්ප අනන්‍ය දර්ශක ලැයිස්තුව; `MatView::new` විසින් පෙර පිරවූ දෘශ්‍යයක් නිර්මාණය කරන අතර, `MatView::new_without_data` විසින් නොපිරූ දෘශ්‍යයක් නිර්මාණය කරයි.
- `UniqueIndex`, `UniqueIndexSpec`: සමකාලීන ප්‍රතිසජීවීකරණයට අවශ්‍ය අනන්‍ය දර්ශක විස්තර; වලංගු, පූර්ණ, කල් දැමීමක් නොමැති සහ ප්‍රකාශනාත්මක නොවන සරල තීරු අනන්‍ය දර්ශක පමණක් වෙනස්කම් ගැළපීමට භාවිත කළ හැකිය.
- `validate_concurrent`: නොපිරූ දෘශ්‍ය හෝ සුදුසු අනන්‍ය දර්ශකයක් නොමැති සමකාලීන ප්‍රතිසජීවීකරණයක් ප්‍රතික්ෂේප කර `55000` ආපසු ලබා දෙයි.
- `refresh_full`: `phys_table_id` ප්‍රමාණිකව හුවමාරු කර, පැරණි වගන්තියේ පරාස `DestroyHost` වෙත කල් දැමූ ප්‍රතිසාධනය සඳහා යවයි, සහ ප්‍රතිසජීවීකරණ වීජීය අගය ඉදිරියට යවයි.
- `refresh_concurrently`：unique key එකෙන් පිටු ලාංඡනයෙන් old සහ new snapshot එක්කෙන් read කරයි, bounded transaction එකකින් minimal diff commit කරයි; `begin_refresh` මුලින්ම view-wise refresh fence එක acquire කරයි, දෙවන concurrent refresh එකට `RefreshEpochChanged` ක්ෂණිකව ලැබේ, මැදදී fail වුණොත් fence එක release කර view එක full reload අවශ්‍ය බව mark කරයි, visible table එක unmarked half-refreshed state එකේ රැඳී නොයන්න වලංගු කරයි.
- `MatViewHost`：table swap, shared read timestamp, paginated snapshot scan, single-transaction diff apply, refresh fence acquire සහ fail release හි host role; diff apply එකේදී `expected_phys_table_id` සහ `expected_refresh_epoch` validate කිරීම අවශ්‍යයි.
- `ViewShape`、`action_for`：query එක incremental maintenance වලට අනුකූල බව තීරණය කරයි; single-table filter projection, bounded PK-FK inner join සහ `COUNT`/`SUM`/`AVG` සඳහා `Delta` generate කරයි, අනෙක් අවස්ථා වලදී full refresh වෙත fallback කරයි.
- `ivm_lease_key`：incremental maintenance lease එක `SYS_IVM_LEASE` table එකේ පවතී; key එක organization, database, view මගින් සමන්විතයි.
- `acquire`、`renew`、`mark_applied`、`release`：compare-and-write ඔස්සේ lease maintain කරයි; `acquire` zero-owner sentinel එක reject කරයි（`22023` return කරයි）, expired lease එක higher epoch එකකින් take-over කරයි, old writer ඊළඟ write එකේදී fence වේ.
