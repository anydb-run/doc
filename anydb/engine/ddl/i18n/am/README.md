# anydb_ddl

የ`anydb` በመስመር DDL እና የቁጥር ማሳያ ማሻሻል ንፅፅፍ።

`DdlJob` በ `hash64(org_id)` ወደ `SYS_DDL_JOB` ብዙ ክፍሎች ሲካፈል፣ የተለያዩ ድርጅቶች `CREATE`፣ `ALTER`፣ `DROP` እያንዳንዳቸው የራሱን ቁልፍ ይጠቀማሉ፣ ግሎባል ሎክ የለም፣ ሙቅ ሥዕላትም የሉም።

`TRUNCATE` እና `DROP TABLE` በአንድ የማጣቀሻ ተግባራዊ ንግሥት ውስጥ ሥጋዊ ሠሌዳ ቁጥርን ወይም ክልላውን በመቀያየር፣ የሠሌዳ መግለጫውን በመወግዳ፣ ያለፉትን ሥዕላት ክልሎችን እና ሁሉንም ኢንዲክስ ክልሎች ወደ GC ተቀናጅ በመጻጻፍ ይፈጸማል። የክልል መቁረጭ በእያንዳንዱ Keyspace `GcCoordinator` ይሹልዳል፦ የ PD API v2 የ GC ደህንነታዊ ነጥብ እና የአገልግሎት ደህንነታዊ ነጥብ ከ `drop_ts` በኋላ ከተሳገሩ ብቻ `unsafe_destroy_range` ይጠራል፣ ስለዚህ የፊት-ገጽ ጊዜ ከሠሌዳ መጠን ጋር አያገናኝም።

`CREATE INDEX` በአራት ስጥባ `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` ይገባል፦ `WriteOnly` ላይ አዳዲስ መጻጻፎች ኢንዲክሱን ይላወጡ፣ `WriteReorg` ጊዜ ውስጥ በየተጠበቀ ተግባራዊ ንግሥት ያሉ ሥዕላት ይመለሳሉ፣ `Public` ብቻ ለኦፕቲማይዘር ይታያል፣ የእያንዳንዱ ስጥብ ሂደት ወደ `SYS_DDL_JOB` ይጻፋል።

`ADD COLUMN DEFAULT <ቋሚ ዋጋ>` የ `ColumnMeta::default_val` ብቻ ይዛታዋል እና `table_version` ያሳድጋል፤ የመነባቢ ጎን በመቀመጫ ዋጋ ቅርንጫፉን ይሟላል፣ መፈተሻ አያስፈልግም። `random()`፣ ተከታታይ እና ሌሎች ተለዋጭ መቀመጫዎች ወደ የተጠበቀ ቢክ መመለሻ ይቀየራሉ።

`ALTER TABLE` የማጣቀሻ መግለጫን እና የ OID መገባበርን ብቻ ያሽንጣል፣ ሥጋዊ ሠሌዳ ቁጥርን ወይም ክልላውን ለመቀየር ይከብዳል፤ ሥጋዊ መለያን ለመቀየር `TRUNCATE` መጠቀም ግዴታ ነው።

የተጋራ Region Mode A ሠሌዳዎች `StaleRead(target_ts)` እና የተግባራዊ ንግሥት ልዩነት መመልሻ ይጠቀማሉ፣ Regionን አይቆዩም፤ ብቸኛ ሥጋዊ ሠሌዳ የአስተዳዳሪ ፈቃድ ሲኖር እና `target_ts >= gc_safe_point` ሲሆን ብቻ Region ደረጃ ማሳወር ይጠራል።

የቁጥር ማሳያ አቶምክ የሠሌዳ ማቀያቀሪያ ሙጽ ማሻሻል፣ እንዲሁም በልዩ ቁልፍ ውጭ ምድጋፍ ላይ የተመሠረተ ተመጣጣፊ ማሻሻል ይደግፋል። ተመጣጣፊ ማሻሻል በልዩ ቁልፍ ሰገራት ይነባል ሁለቱንም ምስሎች፣ በየተጠበቀ ተግባራዊ ንግሥት ያነሰ ልዩነት ያስገኛል፣ ምንም ምስል በሙሉ ወደ ጥላ አይሳጥም። የ CDC ተጨማሪ ጥገና ብቻ በአልጀብራ ሊጠገን የሚችሉ ጥያቄዎችን ይቀባል፣ እና `SYS_IVM_LEASE` አንድ-መጻጻፊያ ማዳን በመጠቀም ብዙ-ኖድ ማሻሻል ይከላከላል።

ሁሉም የማጣቀሻ መጻጻፎች ከ `commit_ts` በተጻጻፉ ተግባራዊ ንግሥት ይሳገራሉ፣ የ CDC የተቀየረ መዋቅራዊ ለውጥ እና DML በጥብቅ የማስገባት ተርታ ይደረደራሉ።

## መጠቀም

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
  // የአንድ ድርጅት DDL በተከታታይ ይሠራል፣ ሌሎች ክፍሎች አይጎዱም።
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## ኢንተርፌይስ

### የክፍል ተቀናጅ

- `DdlQueue::new`፣ `shard_of`፦ በድርጅት ወደ ቋሚ ክፍል ማድረስ።
- `DdlQueue::submit`፣ `next`፣ `pending`፣ `complete`፦ ክፍል ውስጥ ተግባራት መጻጻፍ፣ መነባብስ እና መወግዳ።
- `DdlQueue::try_lease`፦ ስታንድ ክፍልን ማዳን፤ የተለያዩ ክፍሎች በአንድ ጊዜ መታደን ይቻላል።

### የሠሌዳ ማደስ እና መወግዳ

- `DdlExecutor::truncate_table`፦ Mode B አዲስ ሥጋዊ ሠሌዳ ቁጥር ያስቀምጣል፣ Mode A ክልሉን ያሳድጋል፣ ያለፈው ክልል ከ GC ተግባር ጋር ይመለሳል።
- `DdlExecutor::drop_table`፦ የሠሌዳ መግለጫን እና የ OID መገባበርን ይወግዳል፣ ሁሉንም ክልሎች ይመዝግባል።
- `DdlExecutor::alter_table`፦ የሠሌዳ ሙዚቀኛን ያሳድጋል እና መግለጫን እና የ OID መገባበርን በአቶምክ ይሽጣል፤ ሥጋዊ መለያ ለውጥ ይወገዳል።
- `DdlExecutor::create_index`፦ በመስመር ኢንዲክስ ፍጠር፣ የመጨረሻ መግለጫ፣ የተመለሱ ሥዕላት ብዛት፣ `job_id` እና ክፍል ይመልሳል፤ ሲጋጭ ተግባሩን `Failed` ይገልጻል፣ ያለፉ ስጥቦች በዚህ መሠረት ዳግም መሥራት ይችላሉ።
- `DdlOutcome.reset_byte_li` / `ResetTableByte`፦ `DROP`፣ `TRUNCATE` በማስገባት ጊዜ ለዚህ ሠሌዳ የሎጂክ ባይት ቍጣ ወደ ነጠላ ይወስዳል፣ የክፍያ ጎን የመንፋት ቅጽ መጠበቅ አያስፈልገውም።
- `GcQueue::enqueue`፣ `drain`፣ `advance_and_drain`፦ ደህንነታዊ ነጥብ ከ `drop_ts` በኋላ ብቻ ክልሎች ይወገዳሉ።
- `GcQueue::acquire_lease`፦ በማጣቀሻ ሥዕል ማነጻጸር-እና-መጻጻፍ ማዳን ማግኘት ወይም ማራዘም፤ በተመጣጣፊ ግጭት አንድ ጥንዳ ብቻ ይሳካል፣ ያለፈ ማዳን በከፍተኛ `lease_epoch` ይከላከላል።
- `prefix_next`፣ `table_range`፦ ያለ ክፍልፋይ የክልል ላይ ወሰን፣ `i64::MAX` ሲሆን በ `b'u'` ይጠናውል።

### ቅርንጫፎች እና መልቀቅ

- `DdlExecutor::add_column`፦ የቋሚ ዋጋ መቀመጫ ወደ ማጣቀሻ በቀጥታ ይጻፋል፤ ተለዋጭ መቀመጫ `BackfillJob` ይመልሳል።
- `DdlExecutor::run_backfill`፦ በአካባቢያዊ Region ካሽ ላይ የመፈተሻ ተግባሮችን ይክፈላል፣ በቢክ የሚቀሙ ሥዕላትን ይሽጣል፤ ጥያቄው `not_fill_cache` እና `internal_ddl` ምንጭን ይሳፋል፣ የመጻጻፍ ግጭት ሲኖር ቢኩን በማሳንስ ዳግም ይሞክራል፣ በሆቶች በመካከል ማስተዋወቂያን ለሌሎች ይወጣል፣ ሁሉም በ `TimeoutBudget` ይገደባል።
- `DdlExecutor::flashback_shared`፦ `StaleRead` መፈተሻ እና ልዩነት መመልሻ፣ ሥዕላት እና ሁሉም ሁለተኛ ደረጃ ኢንዲክሶች በአንድ ተግባራዊ ንግሥት ይመለሳሉ፣ Regionን አይቆዩም።
- `DdlExecutor::flashback_isolated`፦ የአስተዳዳሪ ፈቃድን እና ደህንነታዊ ነጥብን ከማረጋገጥ በኋላ `RegionFlashbackHook` ይጠራል።
- `load_table`፦ በማጣቀሻ ነገር ቁልፍ ያገላለጉ ሥዕላት መግለጫ ይነባል።

### የቁጥር ማሳያ እና ተጨማሪ ጥገና

- `MatView`፦ የማሳያ መለያ፣ ስም፣ የሚታይ ሥጋዊ ሠሌዳ፣ ቀጥ-ተኮር የማሻሻል ሥርዓት፣ ተሟሟቹ መሆን እና የተመረጡ ልዩ ኢንዲክስ ዝርዝር፤ `MatView::new` የተሟሟ ማሳያ ይፈጥራል፣ `MatView::new_without_data` ያልተሟሟ ማሳያ ይፈጥራል።
- `UniqueIndex`፣ `UniqueIndexSpec`፦ ለተመጣጣፊ ማሻሻል የሚያስፈልግ የልዩ ኢንዲክስ መግለጫ፤ ትክክል፣ ያልተከፋፈለ፣ ያልተዘጋ፣ የቀመር ያልሆነ ቅልጥቀጥ ቅርንጫፍ ልዩ ኢንዲክስ ብቻ ለልዩነት ማጣመር ይጠቀማል።
- `validate_concurrent`፦ ያልተሟሟ ማሳያ ወይም ተስማሚ ልዩ ኢንዲክስ የሌላቸው ተመጣጣፊ ማሻሻል ይወግዳል፣ `55000` ይመልሳል።
- `refresh_full`፦ አቶምክ `phys_table_id` ማቀያቀሪያ፣ የቀድሞ ሠሌዳ ክልሉን `DestroyHost` ለግዴታዊ መወግዳ ይስጥ፣ እና የማሻሻል ሥርዓት ያሳድጋል።
- `refresh_concurrently`፡ በፍላጎነት ቁልፍ በምዕራፎች ያለ እና አዲስ ስኒፕሾቶችን ያነባሉ፣ በተወሰነ ትራንዛክሽን ውስጥ አነስተኛውን ልዩነት ያስገባሉ፤ `begin_refresh` በመጀመሪያ በእይታ-ተመሰረቶቹን የምላክ ጣቢያ ይቀብላል፣ ሁለተኛው ተመሳ᳣ ምላክ ቀጥታ `RefreshEpochChanged` ይቀበላል፣ በመካከል ሲጨርቅ ጣቢያውን ይለቃል እና እይታው ሙሉ እንደሚገነባ መዝገብ ያደርጋል፣ ከተታየው ጡባት በያይታጅ የማይታወቀ ክፉያ ምላክ ስለሆነ ለማስተኛት።
- `MatViewHost`፡ ጡባት ለውጥ፣ የጋራ ዓቀን ጊዜ-ኔታ፣ በምዕራፎች የስኒፕሾት ፍለጋ፣ በአንድ ትራንዛክሽን ልዩነት መተግበር፣ የምላክ ጣቢያ መቀበል እና በጨርቅ ጊዜ መለቀቅን የሚያስገድድ አርፋት፤ ልዩነት መተግበር ሁልጊዜ `expected_phys_table_id` እና `expected_refresh_epoch` መረጋገጫ አለበት።
- `ViewShape`፣ `action_for`፡ ጥያቄ ለጨመሪያ አስተዳደር ሊታመን ወይዶ መወሰን፤ አንድ-ጡባት ማጣሪያ ፕሮጀክሽን፣ ተወሰነ ዋና-ውጭ ቁልፍ የውስጥ ገጣጥ እና `COUNT`/`SUM`/`AVG` `Delta` ይፈጥራሉ፣ ሌሎች ሁኔታዎች ወደ ሙሉ ምላክ ይለይላሉ።
- `ivm_lease_key`፡ ጨመሪያ-አስተዳደር ቀንታ በ `SYS_IVM_LEASE` ውስጥ ይገኛል፣ ቁልፉ በድርጅት፣ በዳታቤዝ እና በእይታ ይገነባል።
- `acquire`፣ `renew`፣ `mark_applied`፣ `release`፡ በማነጻጸር-እና-መጻጃ የአስተዳደር ቀንታን ያስገድሳሉ፤ `acquire` የዜሮ-ባለቤት ጠልፊን ይግታሌራል (`22023` ይመልሳል)፣ የጫነ ቀንታ በከፍተኛ ነብስ-ቁጥር ይቀጣጥራል፣ ብርጭኛ ጻጭ በሚቀጥለው መጻጃ ጊዜ በጣቢያ ይጣብቃል።
