# anydb_store

የ anydb የረድፍ ማከማቻ እና የግብጽ መስጠጢያ።

የረድፍ መረጃ በ TiKV Row Format v2 ይቆጠባል፣ CRC32 ማረጋገጫ እንዲሁ ይጨመራል፤ `values` ውስጥ ትግል የሌለው የ v2 ፔይሎድ ይገኛል። ፍጹም ቁጥሮች በትንሹ ውፅኃል ሊትል-ኢንዲያን ይቆጠባሉ፣ የፍላዊ ቁጥሮች በ 8 ባይት ምትኬያ ኮድንጊን ይቆጠባሉ፣ ጽሕፈት እና ቬክተሮች እንደ ቅድመ ባይት ይቀመጣሉ፤ ይህም ከ TiKV `write_v2_as_datum` ጋር ይጣጣማል። ማረጋገጫ ባይቶች ደግሞ በ `encode_for_checksum` `i64_le`፣ `u64_le`፣ `u32_le(len) || raw` መደብ ስር ይሰላሉ። ማረጋገጫው በቀጥታ በቅድመ ፔይሎድ ጥቅል ላይ ዳግም ይሰላል፤ አካላዊ የኮሎን ፕሮጀክሽን ያልተጠየቁ ኮሎኖችን ሳይቺረትም ወይም ሳይቻት አይሰራም። ሲነበብ በኮሎን ማስክ ፕሮጀክሽን ይገኛል፤ የሌሉ ኮሎኖች በራስ-ሰር `ColumnMeta::default_val` ይወስዳሉ፣ ስለዚህ `ADD COLUMN DEFAULT <ቋሚ>` የነበሩ ረድፎችን ማጻጠፍ አያስፈልግም።

የ Mode A የጋራ ጅኔብ ላይ እያንዳንዱ የመነቀስ/የመክፈት ቁልፍ `_scope_id` ይይዛል፤ የመርመራ ክልል ወደ `[0x04 || scope, 0x04 || (scope + 1))` ይጣበቃል፤ በማህበራት መካከል የሌላ ድርጅት መረጃ መተንበያ አይከሰትም።

የግብጽ ደረጃ ገዳቢ፣ ፀላማማ እና ግሪፕ ዘዴዎችን በአንድ ያስተዋውቃል። የአንድ ቁልፍ ነጥብ ልክ `WakeUpModeForceLock` ይጠቀማል፣ የብዙ ቁልፎች ባች ልክ ደግሞ `WakeUpModeNormal` ይጠቀማል፤ `FOR SHARE` / `FOR KEY SHARE` ወደ TiKV 9 የጋራ ልክ ይገባሉ፣ `FOR UPDATE` / `FOR NO KEY UPDATE` ደግሞ ወደ ግል-ልክ ይገባሉ፤ ሁሉም `NOWAIT` እና `SKIP LOCKED`ን ይደግፋሉ።

`READ COMMITTED` በድምቀት `RcCheckTs` ያብራል። ውድፅ በ `TimeoutBudget` ውስጥ ደው የተሰጠ ዳግም-አደረገ ይሠራል፤ ገጽ-ተከፋ መርመራ ጊዜ-ቅጽ ሲገልብ ሙሉውን መርመራ ዳግም ይከፈታል፤ በአንድ ቋንቋ በገጾች መካከል የተለያየ ሳፓ እንዳይታይ ይከላከላል።

`SAVEPOINT` በአጠገብ የመጨመሪያ ደረጃ ላይ በጥልቀት መጻጠፍ፣ `NOTIFY` እና እያንዳንዱ ቁልፍ ልክ ኃይል ይቀመጣል፤ የንዑስ ግብጽ መመለሻ የዚህ ደረጃ አዲስ የተጨመሩ የረድፍ ልኮችን ብቻ ይተጣቃል። ይህ ደረጃ የውጭ ተሸጋጊ የጋራ ልክን ወደ ግል-ልክ ሲያብቃ፣ መመለሹ ወደ ኋላ ተሸጋጊ ልክ ያወርዳል፣ የውጭ ልኩ ደግሞ ይቆያል። ለማተጣቀ ያለቡ ልኮች በሃሺ ቡድን ይጣራሉ፤ የመመለስ ክፍያ ከዚህ ደረጃ ልኮች ቁጥር ጋር ቀጥተኛ አገናዝገብ አለው።

`SERIALIZABLE` በነጥብ-ንባብ ቁልፎች ላይ በ`Mutation::Lock` እና በሠንጠረዥ-ደረጃ `SYS_SSI_EPOCH` የስሪት ረድፍ ማረጋገጫ በኩል፣ በማስገባት ጊዜ ተመሳሳይ ጊዜ ያሉ የጽሑፍ መዛነፎችን ይከለክላል እና `40001` ይመልሳል። የንባብ-ስብስብ መቆለፊያዎች እና የዘመን ረድፍ ቅድመ-ጽሑፍ ሁሉም `DoConstraintCheck` ይይዛሉ፣ TiKV 9 የስሪት ግጭት ማረጋገጫን እንዳይዘልል ለመከላከል። `SqlTxn::scan*`ን በቀጥታ ሲጠራ በክልል ቅድመ-ቅጥያ መሠረት ዘመንን ይመዘግባል፦ ያልተፈረመ ወይም የሕዝብ እጀታ ዋና ቁልፍ ከ Mode A ወሰን ጋር በባይቶች ሊለያይ አይችልም፣ ስለዚህ ሁለት ዘመኖችን—ያለ ወሰን እና እጩ ወሰን—በአንድ ጊዜ ይመዘግባል፣ Mode B ማሰራጫ የሠንጠረዥ-ደረጃ ምናባዊ ንባብን እንዳያመልጠው። የአንድ ሠንጠረዥ ወይም ወሰን ዘመን አንድ ጊዜ ብቻ ይነበባል።

## አጠቃቀም

የሚከተሉት ምሳሌዎች የ`mock` ባህሪን ያነቃሉ፣ በሂደት ውስጥ ያለውን የማስመሰያ ክላስተር በቀጥታ ይመራሉ፦

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // ጽሑፎች በአካባቢው ተደራቢ ንብርብር ውስጥ ይቆያሉ፣ በማስገባት ጊዜ ብቻ TiKV ይገባሉ።
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## በይነገጽ

### የረድፍ ማከማቻ

- `TableStore::new`፦ የሰንጠረዥ መግለጫውን ከዋና ቁልፍ አምዶች ጋር ያያይዛል፤ የፊዚካል ሰንጠረዥ ቁጥሩንና የ Mode A ክልሉን ያረጋግጣል።
- `TableStore::row_key`፣ `row_range`፦ ክልል ያላቸው የረድፍ ቁልፎችና ክልሎች።
- `TableStore::get`፣ `batch_get`፣ `scan`፦ በአምድ ማስክ ያነባል፤ የጎደሉ አምዶች የካታሎግ ነባሪ እሴት ይሞላሉ፤ `batch_get` መጀመሪያ የግብይት ተደራራቢ ሽፋኑን ይመረምራል፣ ቀሪዎቹ ቁልፎች ደግሞ በአንድ የስናፕሾት ስብስብ ንባብ ይዋሃዳሉ፤ ይህም ለ `BatchPointGet` እና `IndexLookUp` ወደ ሠንጠረዥ መመለስ ያገለግላል።
- `TableStore::scan_index`፦ ሁለተኛ ደረጃ ኢንዴክስን ይቃኛል፤ በ `SERIALIZABLE` ሥር የሠንጠረዥ ደረጃ ፕሪዲኬት ቨርዥንንም ይመዘግባል። የቁልፍ ክልሉ የ `Included` / `Excluded` ጫፎችን ወደ ግማሽ-ክፍት የመቃኛ ወሰኖች ይለውጣል።
- `TableStore::put_row`፣ `insert`፣ `update`፣ `delete`፦ መጻፍና የሁለተኛ ደረጃ ኢንዴክስ ጥገና፤ `put_row` ኢንዴክስን አይጠግንም፤ `tier_policy` ጽሑፍን ሲከለክል `Error::ReadOnlyTier`（`25006`）ይመልሳል። `insert` ለዋናው የረድፍ ቁልፍና ላልወረደው `NULL` ልዩ ኢንዴክስ ቁልፍ `Assertion::NotExist` ይጨምራል፤ ተደጋጋሚ ማስገባት በቅድመ-ጽሑፍ ይከለከላል። ማጥፋትና ማዘመን የተነበበውን የመጀመሪያ ረድፍ ርዝመት ይጠቀማሉ፤ ማጥፋት ቁልፉንና ፕሪዲኬቱን ለሚፈልጉት አምዶች ብቻ ይቀልጣል፤ የሽፋን ኢንዴክስ ማጥፋት ቁልፉን ለመሥራት `IndexSpec::key_of` ብቻ ይጠቀማል፤ ስለዚህ `INCLUDE` አምዶች ወደ ማጥፋት ፕሮጀክሽን መግባት አያስፈልጋቸውም።
- `TableStore::prepare_backfill`፦ በመስመር ላይ ኢንዴክስ ለመገንባት እንደገና ሊያገለግሉ የሚችሉ የኢንዴክስ ስፔሲፊኬሽኖችን ያመነጫል፤ DDL በረድፍ በረድፍ እንዲጠቀምባቸው ነው።
- `encode_row`፣ `decode_row`፦ የ Row v2 ኢንኮዲንግና ዲኮዲንግ፤ ጭነቱ መለያ ይወገዳል፣ `decode_row` በ TiKV ደንብ መሠረት በዋናው ጭነት ላይ CRC32 እንደገና ያሰላል።

### ግብይት

- `SqlTxn::begin_mock`፣ `begin_tikv`፦ ግብይት ይፈጥራሉ፤ `SqlTxnCfg` የመነጫጨት ደረጃውን፣ የተመሳሳይነት ሁነታውን፣ `txn_source`ንና የጊዜ ገደብ በጀትን ይወስናል። `begin_mock` የሚገነባው `mock` ባህሪ ሲነቃ ብቻ ነው፤ የምርት ግንባታ በነባሪ በፕሮሰስ ውስጥ ያለ ማስመሰያ ክላስተር አያስገባም።
- `SqlTxn::get`፣ `batch_get`፣ `scan`፣ `put`፣ `delete`፦ የነጥብ ንባብ መጀመሪያ ተደራራቢውን ሽፋን ይመረምራል፣ ቀጥሎም የ TiKV ስናፕሾት ያነባል፤ `batch_get` በተደራራቢው ሽፋን ያልተመቱትን ቁልፎች ብቻ ወደ አንድ የስብስብ ስናፕሾት ንባብ ይልካል፤ መቃኘት በገጽ እያነበበ በአካባቢው የተጻፈውን ያዋህዳል፣ የአካባቢ ማጥፋት ውጤቱን ከ `limit` እንዲያንስ አያደርገውም፤ በፓይፕላይን ከተጻፈ በኋላ የሚደረግ የክልል መቃኘት አይደገፍም።
- `SqlTxn::lock_key_li`፣ `get_for_update`፦ በ `LockStrength` እና `LockWait` መሠረት ቁልፍ ይቆልፋሉ፤ `NoWait` `55P03` ይመልሳል፣ `SkipLocked` የሚጋጩትን ቁልፎች ይዘልላል።
- `SqlTxn::savepoint`፣ `release_savepoint`፣ `rollback_to_savepoint`፣ `notify`፦ የንዑስ ግብይት ጽሑፍና የማሳወቂያ ቋት፤ መሠረታዊው ጥልቀት በተደራራቢው ላይ የመሻር ምዝገባ አይመዘግብም፣ `RELEASE` እና `ROLLBACK TO` ከንዑስ ግብይት ምዝገባ በቀጥታ አውጥተው ወደ ወላጅ ሽፋን ያዋህዳሉ፣ ለእያንዳንዱ ቁልፍ ክሎን አያደርጉም።
- `SqlTxn::flush_chunk`፦ ፔጊኒስቲክ መቆለፊያና ሴብፐወንት ሳይኖሩ ጊዜ ብቻ የፒፕላይን ፍሌሽግ ይገልጥ፤ ከፍሌሽ በኋላ `ROLLBACK TO SAVEPOINT`ን ይከለከላል።
- `SqlTxn::commit`፣ `rollback`፦ ከማጠናቀቅ በፊት SSI ማረጋገጫን ያከናውናል፤ ሪቆል በዲያው ሁሉንም መቆለፊያዎች ይገፋ። እውነተኛ TiKV በ `start_ts` ላይ ያለውን `RcCheckTs` የነጥብ ንባብ ስብስብ በአንድ ጊዜ በመጠቀም ተዓሪ-ጊዜ ማጠናቀቂያዎችን ያገኛል፤ ተጨማሪ የPD ጊዜ-ማከፋ ይዘትን አይጠይቅም፤ ሲሙሌተሩ ግን ከባለጊዜ የቨርዥን ሰንጠረዥ ይፈልጋል።
- `SqlTxn::attach_schema_validator`፦ የኖድ አካባቢያዊ የኪራይ ማረጋገጫ ያያያዛል፤ ኪራዩ ሲሰራና ቨርዥኑ ሲስማማ ማጠናቀቅ የዳይሬክቶሪ ንባብን ያሳልፋል፤ ጊዜው ሲያልፍ ወይም ቨርዥኑ ሲያይንዝ ወደ ማኅተሚያ የዳይሬክቶሪ ግድግዳ ምርመራ ይመለሳል።
- `SqlTxn::record_usage`፣ `usage_pending`፣ `TxnUsageBuf`፦ በሴብፐወንት ጥልቀት መሠረት `UsageDelta`ን (የረድፍ ባይቶች፣ የኢንዴክስ ባይቶች፣ የተጻፉ የረድፍ ብዛት) ይመዘግባል፤ `RELEASE` ይዋሃዳል፣ `ROLLBACK TO` ይጣላል፤ በ `COMMIT` የ `TxnOutcome.usage` ውስጥ ብቻ ይቀራረባል።

### ሁኔታና ስህተቶች

- `IsolationLevel`፦ `ReadCommitted`፣ `RepeatableRead`፣ `Serializable`።
- `TxnStateTag`፦ `Idle`፣ `Active`፣ `Failed`፤ ከጥጋት በኋላ ሪቆል ብቻ ይፈቀዳል፤ የስህተት ኮድ `25P02`።
- `Error::sqlstate`፦ `40001` ማቅረጫ አልተሳካም፣ `55P03` መቆለፊያ አይገኝም፣ `57014` የመግለጫ ጊዜ ገደብ፣ `25P04` የግብረ-ሠራ ጊዜ ገደብ፣ `25P03` በግብረ-ሠራ ውስጥ የመቆየት ጊዜ ገደብ፣ `25006` የማንበስ ብቻ ማቅረጫ፣ `0A000` አይደገፍም፤ ታጠፉ የመዝገብ እና የዳሴ ስሕተቶች የራሳቸውን SQLSTATE ይጠብቃሉ፣ ከ `to_pg_diag().sqlstate` ጋርም ተጣጣፏል።
