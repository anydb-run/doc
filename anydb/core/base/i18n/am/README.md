# anydb_base

በanydb ውስጥ በሁሉም ንብርብሮች የሚካፈሉ መሠረታዊ ዓይነቶች፦ የኦርጋናይዜሽን እና የኦብጀክት መለያዎች፣ የፍቃድ ቢቶች፣ የቁልፍ ክልሎች፣ የቨርዥን ማኅተሞች፣ የPostgreSQL ቁጥሮች፣ ዜሮ-ኮፒ `Datum`፣ የኮሎም ማይክሮ-ባችዎች እና ወደ አንድ የተዋሃዱ ስህተቶች።

ይህ `anydb_int`ን ብቻ ይመረኮዛል እና ምንም I/O አያከናውንም። ከላይ ያሉ ንብርብሮች ለኦርጋናይዜሽን መገለል፣ የኪስፔስ ወሰኖች፣ የወረዳ ዓይነቶች እና የስህተት ስሜንቲክስ ለመግለጽ ይጠቀሙበታሉ።

`OwnedDatum`፣ `SqlDecimal` እና የጊዜ ማኅተም ዓይነቶች በSQL ኢንጂን፣ በ`core/tuple` የምሰሶ ኢንኮዲንግ እና በ`kv/tikv` የዲኮድ መንገድ በአንድ ጊዜ ይጠቀሙበታሉ። ስለዚህ ከከፍተኛ ትክክለኛነት ያላቸው ዲሲማል እና የጊዜ ጥገኝነቶች በክሬት ደረጃ የተካፈሉ ሆነው ይቆያሉ እና በእያንዳንዱ SQL ዳያሌክት ለተለያዩ ሁኔታዎች አይከፋፈሉም።

## አጠቃቀም

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // ኦርጋ 0 ለሲስተም ካታሎግ ተቀርጿል፤ የንግድ ኦርጋናይዜሽኖች ዜሮ ሊሆኑ አይችሉም።
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // ግማሽ-ክፍት ክልል [prefix, strinc(prefix))፤ ሁሉም 0xFF የሆነ ቅድመ ቅጥያ ወደ ኪስፔሱ መጨረሻ ይስፋፋል።
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL ቁጥር NaN እና አዎንታዊ/አሉታዊ ወሰን አልባን ይደግፋል።
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // የኮሎም ማይክሮ-ባችዎች ቋሚ ስፋት ያላቸው ኮሎሞችን ይቀምጣሉ እና ዜሮዎችን ለመመዝገብ የተለየ ቢትማፕ ይጠቀማሉ።
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## መትላለጊያ

### ማንነት እና ፍቃዶች

- `OrgId`፦ የ`u64` ኦርጋናይዜሽን መለያ፤ `SYS` 0 ሲሆን ለሲስተም ካታሎግ ተቀርጿል። `check_user` የሲስተም ኦርጋናይዜሽንን ውድቅ ያደርጋል።
- `DatabaseId`፣ `SchemaId`፣ `TableId`፣ `ScopeId`፣ `ColId`፣ `IndexId`፣ `RoleId`፣ `Oid`፦ የአራት ደረጃ የስም ክልል እና የካታሎግ ኦብጀክት መለያዎች (`ScopeId` ለMode A የተካፈሉ ቅርጸቶች የመነሻ መገለልን ይሰጣል፤ `ColId` እንዲሁም ለFory Tag ID ሆኖ ያገለግላል)።
- `RoleScope`፦ የአንድ ሚና አስተዳደራዊ ስፋት — `ClusterSuperuser`፣ `OrgAdmin`፣ `DatabaseScoped`። ይህ በመላው ሪፖዚቶሪ ውስጥ ብቸኛው ትርጓሜ ነው፤ `to_u8` / `from_u8` ለመታወቂያ ኢንኮዲንግ እና ዲኮዲንግ ይሰጣሉ።
- `StorageEpoch`፦ የስቶረጅ ምርት። `advance` ለO(1) ማጥለል እና ጥንታዊ ተግባራትን ለመገለል ይጠቀማል።
- `PrivFlag`፦ ለ`USAGE`፣ `CREATE`፣ `CONNECT`፣ `SELECT`፣ `INSERT`፣ `UPDATE`፣ `DELETE`፣ `TRUNCATE`፣ `REFERENCES`፣ `TRIGGER` እና `MAINTAIN` የፍቃድ ቢቶች፤ የቢትዋይዝ ክዋኔዎችን እና የ`ALL` ጥምረትን ይደግፋል።

### የስቶረጅ ንብርብር ማደራጀት

- `StorageTier`፡ `Hot`፣ `Hybrid`፣ `Cold`፤ የሙቅ መንገዱ በነባሪነት `Hot` ይሆናል።
- `TierWritePolicy`፡ `ReadWrite`፣ `AppendOnly`፣ `ReadOnly`።
- `TierPolicy`፡ ለ`Copy` የደረጃ ማደረግ እና የጻፍያ ፖሊሲ፤ `HOT_ONLY` ዜሮ-ጭነት በነባሪነት ነው፤ `is_hot_only` እና `allows_write` `const fn` ናቸው፤ `Cold` ወይም `ReadOnly` ሁለቱም ጻፍያን ይከለክላሉ።

### የቁልፍ ክልሎች

- `KeyBound`፡ ሶስት የመጨረሻ ነጥብ አይነቶች — `Unbounded`፣ `Included`፣ `Excluded`።
- `KeyRange`፡ ካፋሊ-ክፍት ክፍተት `[begin, end)`፤ `new`፣ `checked`፣ `all`፣ `prefix_range`፣ `contains`፣ `is_empty` እና `fingerprint` ይሰጣል።
- `strinc`፡ የፊት-ግብር ቀጣይ-ተከታይ፤ ከትኝ ፊት-ግብር ወይም ሁሉም-`0xFF` ፊት-ግብር ሲሆን `None` ይመልሳል።

### ቅጽል እና keyspace

- `Tso`፡ በTiKV PD የሚመደብ 64-ቢት ቀጣይ-አቅጣጫዊ (monotonic) የጊዜ ማጣት (Timestamp Oracle) (46 ላዕለማዊ የፊዚካል-ሚሊሰከንድ ቢቶች + 18 ታችኛ የሎጂካል-ቆጣጠሪ ቢቶች)፤ `compose`፣ `physical_ms`፣ `logical`፣ `to_be_bytes` / `from_be_bytes` ይሰጣል።
- `KeyspaceId`፡ ለTiKV API v2 24-ቢት የክላስተር keyspace መታወቂያ ያረጋግጣል (የላይኛ ወሰን `MAX_KEYSPACE_ID = 0x00FF_FFFF`)፤ `api_v2_prefix` 4 ባይቶች `[b'x', b2, b1, b0]` ይሰጣል፤ `api_v2_upper_bound` ደገፋዊ (exclusive) የላይኛ ወሰን ይሰጣል፤ ለመጨረሻው keyspace `[b'y']` ይመልሳል፣ ይህም ከትኝ-`end_key` ደንብ ለTiKV ይስማማል።
- `KeyPrefix`፡ በውስጣዊ ስታክ (inline stack) `SmallVec<[u8; KEYSPACE_PREFIX_LEN]>` ውስጥ ጭመቅ የሆነ የፊዚካል ቁልፍ ፊት-ግብር፤ `from_keyspace`፣ `from_slice`፣ `pack` / `strip`፣ `pack_range` እና `range` ይሰጣል።
- `RootScope`፡ የTiKV ክላስተር-ደረጃ ሥሩዕ ወለዳ-ለጋ (root isolation scope)፣ `Default` (`"anydb"`)፣ `Named` (በ`named` የሚገጥ፣ ባዶ-ምድብ እና `'/'` ከዘረፋ ተጠቒቶ) እና `Id(KeyspaceId)` ያካትታል።

### ቁጥራዊ እና አይነቶች

- `PgNumeric`፡ ተጠገን ዴሲማላት እና `NaN`፣ `Infinity`፣ `-Infinity`፤ ውድድር ከPostgreSQL ጋር ይስማማል፤ ማንበስ (parsing)፣ ማቅረብ (formatting)፣ እና ከዜሮ-ከላይ ግማሽ ማጠጋጋት (half-away-from-zero rounding) ይደግፋል።
- `SqlType`፡ የPostgreSQL 19 የተሠሩ ውስጣዊ አይነቶች፣ ፖዘቲቭ-ማይቆ (unsigned) እና ረጅም (wide) ዘርፊ-ሰፊ አይነቶች (`i8`፣ `u8`፣ `u16`፣ `u32`፣ `u64`፣ `i128`፣ `u128`፣ `vector`)፣ እንዲሁም MariaDB እና Oracle `year`፣ `set64`፣ `binary_float`፣ `binary_double`፣ `raw`፣ `blob`፣ `clob`፤ `oid` / `from_oid` በሁለት አቅጣጫዎች ጫጭምና ጋር ነው፣ ዘርፊ-ሰፊ አይነቶችም የቀድሞ/ተገላቢ (forward/reverse) የአራይ-OID ማጣመሪያዎችን ይዘው ይሄዳሉ።
- `OidMap`፡ የPostgreSQL ዋናዊ OID እና ቋሚ ዘርፊ-ሰፊ ክልል `EXT_BASE`።

### የመረጃ ሞዴል

- `Datum<'a>`፡ ለዜሮ-ጥግተኛ (zero-copy) ማስተካከል (decoding) ጽሑፍ፣ ባይት ሰንሰለቶች እና ቁጥራዊ ዋጋዎችን ይብራታል (borrows)፤ በተጨማሪም `Date` (ከUnix epoch ጀምሮ ቀናት)፣ `Time` / `TimeTz` (ማይክሮሰከንድ)፣ `Interval`፣ `Vector`፣ `Oid` እና `Jsonb` ያካትታል።
- `OwnedDatum`፡ ጽሑፍ፣ ባይት ሰንሰለቶች እና ቬክተሮችን ይያዛል፣ እና እንደ `Datum` ደጋግሞ ሊወሰድ (re-borrow) ይችላል።
- የPostgreSQL `interval`ን በወራት፣ ቀናት እና ማይክሮሰክንዶች የሚያወክል ሦስት-ክፍሉ ውክልና፤ ወራትና ቀናት ቋሚ ጊዜ ሳይሆኑ በካሌንዳር ላይ የተመሠረቱ መጠኖች ናቸው።
- በ`SmallVec` ውስጥ 16 እሴቶችን በቀጥታ የሚያካትት ረድፍ።
- ቋሚ-ስፋት የኮሉም ቆታ፣ ኖል ቢትማፕ እና የንቁ-ረድፍ መምረጫ `SelVec`፤ `SelVec` ሁሉንም-ምረጥን እና ቢትማስክን ይደግፋል።

### የጊዜ ገደብ

- አምስት የጊዜ-ገደብ ምድቦች—የአሰጋጅ፣ የትራንዚክሽን፣ በትራንዚክሽን ውስጥ ቆሞ ማቆየት፣ የሎክ ማታለያ እና የሰሴሽን ቆሞ ማቆየት። `sqlstate` እና `message` ከPostgreSQL 19 SQLSTATE እና ከመጀመሪያው የመልእክት ጽሑፍ ጋር ይዛመዳሉ፤ `is_fatal` ደግሞ `ERROR`ን ከ`FATAL` ይለያይባል።
- በድርጅት፣ በዳታቤዝ ወይም በሮል ደረጃ የሚጣል ጠንካራ የጊዜ-ገደብ ጣብያ። `strict_multi_org` ለባለ-ብዙ-ድርጅት መጠገን መደበኛውን ይሰጣል፤ `0` በዚያ ደረጃ ምንም ገደብ የለም ማለት ነው። `validate_child` ከወላጁ ደረጃ የበለጠ ለስላሳ የሆነ የልጅ-ደረጃ ቅንብርን ውድቅ ያደርጋል፤ `validate_explicit_set` ከወቅቱ ውጭ እሴቶችን እና ወላጁ ዜሮ ሳይሆን ግልጽ `0`ን ውድቅ ያደርጋል (በምትኩ ለመቀበል `RESET` ተጠቀም)፤ `clamp_to` በሥራ-ጊዜ ነባር ቅንብሮችን ወደ ወላጁ የጊዜ-ገደብ ጣብያ ያጠናክራል።
- በሰሴሽን የተጠየቀው የጊዜ-ገደብ እሴት፤ `0` ማለት አልተጠየቀም ሲሆን ማንኛውንም ዜሮ-ያልሆነ ገደብ ማለፍ አይችልም።
- `resolve` ከሰሴሽን ጥያቄ፣ ድርጅት፣ ዳታቤዝ እና ሮል የሚመጡትን አራት ደረጃዎች ውስጥ ትንሹን ዜሮ-ያልሆነ እሴት ይመርጣል፤ `lock_ttl_cap_ms` በመጨረሻዎቹ ሦስት ደረጃዎች ብቻ የሚወሰን ሲሆን በፕሮሰስ-ደረጃ አጠቃላይ ገደብ የለውም።
- `resolve_conn_limit`: ከድርጅት፣ ዳታቤዝ እና ሮል ደረጃዎች ውስጥ ትንሹን ውጤታማ የኮኔክሽን ገደብ ይመርጣል፤ `0` ወይም አሉታዊ እሴት በዚያ ደረጃ ምንም ገደብ የለም ወይም ከወላጁ ይቀበል ማለት ነው። ከሦስቱም ደረጃዎች አንዳቸውም ገደብ ካልቀመጠ `0` ይመልሳል።
- ለአሰጋጆች፣ ለትራንዚክሽኖች እና ለሎኮች ሦስት የ`Instant` ጊዜ-ገደቦች፤ `effective_deadline`፣ `remaining_ms`፣ `remaining_dur` እና `expired_kind`ን ያቀርባል። ሲመጣጠኑ የሎክ ጊዜ-ገደቦች ቅድሚያ ይኖራቸዋል፤ የትራንዚክሽን ጊዜ-ገደቦች `FATAL` ስለሆኑ በመጀመሪያ ይታያሉ።

### ስህተቶች እና መሳሪያዎች

- በምድብ የተከፋፈሉ ስህተቶች። `sqlstate` ከPostgreSQL SQLSTATE ጋር ይዛመዳል፣ `is_retryable` እንደገና ለመሞከር የሚችሉ ግጭቶችን ይገልጻል፤ `to_pg_diag` ደግሞ ወደ ኔትወርክ-ላይ ዲያግኖስቲክ ይለውጣል።
- የPostgreSQL v3 `ErrorResponse` የ`C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` ሜዳዎችን ይዛመዳል፤ `with_detail`፣ `with_hint`፣ `with_position`፣ `with_object` እና ለተለመዱ የስህተት ሁኔታዎች ገንቢዎችን ይሰጣል።
- `pg_err`: በ`tool/pgErrSync.js` ከPostgreSQL 19 የተፈጠሩ 269 የSQLSTATE ቋሚዎች እና 3,603 የስህተት መልእክት ሞዴሎች፤ `lookup_errmsg_sqlstate` መልእክቶችን በቃላዊ ክፍሎች ይዛምና SQLSTATEን ይመልሳል።
- `Result<T>`: ሁልጊዜ `Error`ን የሚጠቀም የውጤት አማራጭ።
- `crc32`, `now_us`: የመዝገብ ቼክሰሞችን እና በማይክሮሰከንድ ልዩነት የሚለካ ሰፊ-ደረጃ ሰዓትን ይመዘግባሉ።
