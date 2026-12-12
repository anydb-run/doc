# anydb_base

anydb በሁሉም ንብርብሮች የሚጋራ መሠረታዊ ዓይነቶች፦ የተከካና የኦብጀክት መለያዎች፣ የፍቃድ ቢትዎች፣ የቁልፍ ክልሎች፣ የቨርዥን ማኅተሞች፣ የPostgreSQL ቁጥሮች፣ ዜሮ-ኮፒ `Datum`፣ የኮሎም ማይክሮባችዎች እና ወጥ የስህተት አሠራር።

ይህ `anydb_int`ን ብቻ ይወራወራል እና IO አያደርግም። ከላይ ያሉት ንብርብሮች የተከካ ለይቶ ማቆያን፣ የቁልፍ ስፔስ ወሰኖችን፣ የመስመር ላይ ዓይነቶችን እና የስህተት ስልተ ቀመሮችን ለመግለጽ ይጠቀሙበታል።

`OwnedDatum`፣ `SqlDecimal` እና የጊዜ ማኅተም ዓይነቶች በSQL ኢንጂን፣ በ`core/tuple` የመስመር ኢንኮዲንግ እና በ`kv/tikv` የዲኮዲንግ መንገዶች በአንድ ጊዜ ይጠቀሙባቸዋል፤ ስለዚህ ከፍተኛ ትክክለኛነት ያላቸው ዲሲማልዎች እና ጊዜ ጥገኝነቶች በcrate ደረጃ ይጋራሉ፣ በSQL ዳይለክት መሠረትም ባህሪያቸው አይከፋፈሉም።

## አጠቃቀም

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // ቁጥር 0 የተከካ ለስርዓት ዲራክተሪ የተቀመጠ ሲሆን፣ የንግድ ተከካዎች ዜሮ ሊሆኑ አይችሉም።
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // ግማሽ ክፍት ክልል [prefix, strinc(prefix))፤ ሁሉም 0xFF የሆነ ፕሬፊክስ እስከ ቁልፍ ስፔስ መጨረሻ ይዘልቃል።
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric NaN እና አዎንታዊ/አሉታዊ ወሰን አልባ ቁጥሮችን ይደግፋል።
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // የኮሎም ማይክሮባችዎች ቋሚ ስፋት ያላቸውን ኮሎሞች ይቀምጣሉ፣ ባዶ እሴቶችንም በተናጠል ቢትማፕ ይመዘግባሉ።
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## መገናኛዎች

### መለያዎች እና ፍቃዶች

- `TenantId`፦ `u64` የተከካ መለያ፤ `SYS` 0 ሲሆን ለስርዓት ዲራክተሪ የተቀመጠ ነው፤ `check_user` የስርዓት ተከካን ይገድባል።
- `DatabaseId`፣ `SchemaId`፣ `TableId`፣ `ScopeId`፣ `ColId`፣ `IndexId`፣ `RoleId`፣ `Oid`፦ የአራት ደረጃ ኔምስፔስ እና የዲራክተሪ ኦብጀክት መለያዎች (`ScopeId` ለMode A የጋራ ቅርጸት መነሻ ለይቶ ማቆያ ሲጠቀም፣ `ColId` ደግሞ ለFory Tag ID ሆኖ ይጠቀማል)።
- `RoleScope`፦ የሚደራጅ የግዛት ስፋት፤ `ClusterSuperuser`፣ `TenantAdmin`፣ `DatabaseScoped`። በመላው ጋሻ ውስጥ ትርጉም ብቻ የሚገኝ ሲሆን፣ `to_u8` / `from_u8` ለመታሰቢያ ኢንኮዲንግ እና ዲኮዲንግ ይገለጻሉ።
- `StorageEpoch`፦ የስቶረጅ ዘመን፤ `advance` ለO(1) ቁርጠኝነት እና ለአሮጌ ተግባራት ለይቶ ለማቆያ ይጠቀማል።
- `PrivFlag`፦ `USAGE`፣ `CREATE`፣ `CONNECT`፣ `SELECT`፣ `INSERT`፣ `UPDATE`፣ `DELETE`፣ `TRUNCATE`፣ `REFERENCES`፣ `TRIGGER`፣ `MAINTAIN` የፍቃድ ቢትዎች፤ የቢት ስሌት እና `ALL` ማዋሃድን ይደግፋል።

### የስቶረጅ ንብርብር

- `StorageTier`፦ `Hot`፣ `Hybrid`፣ `Cold`፤ ለሙቅ መንገድ መነሻው `Hot` ነው።
- `TierWritePolicy`፦ `ReadWrite`፣ `AppendOnly`፣ `ReadOnly`።
- `TierPolicy`፦ የ`Copy` ንብርብር እና የጽሑፍ ፖሊሲ፤ `HOT_ONLY` ያለ ወጪ የመነሻ እሴት ነው፣ `is_hot_only` እና `allows_write` ደግሞ `const fn` ናቸው፤ `Cold` ወይም `ReadOnly` ሁለቱም ጽሑፍን ይገድባሉ።

### የቁልፍ ክልሎች

- `KeyBound`፦ `Unbounded`፣ `Included`፣ `Excluded` የሆኑ ሦስት የመዳረሻ ዓይነቶች።
- `KeyRange`፦ ግማሽ ክፍት ክልል `[begin, end)`፤ `new`፣ `checked`፣ `all`፣ `prefix_range`፣ `contains`፣ `is_empty` እና `fingerprint` ይሰጣል።
- `strinc`፦ ከፕሬፊክስ በቀጥታ የሚመጣ ቀጣዩ፤ ባዶ ፕሬፊክስ ወይም ሁሉም `0xFF` የሆነ ፕሬፊክስ `None` ይመልሳል።

### ቨርዥን እና የቁልፍ ስፔስ

- `Tso`፦ በTiKV PD የሚሰጥ 64-ቢት ቀጣይነት ያለው Timestamp Oracle (ከፍተኛ 46 ቢት ፊዚካዊ ሚሊሰከንድ + ታችኛ 18 ቢት ሎጂካዊ ቆጣሪ)፤ `compose`፣ `physical_ms`፣ `logical`፣ `to_be_bytes` / `from_be_bytes` ይሰጣል።
- `KeyspaceId`፦ የTiKV API v2ን 24-bit የክላስተር keyspace ID የሚፈትሽ (ከፍተኛው `MAX_KEYSPACE_ID = 0x00FF_FFFF` ነው)፤ `api_v2_prefix` 4-ባይት `[b'x', b2, b1, b0]` ይመልሳል፤ `api_v2_upper_bound` ለይቶ የሚያወጣውን የላይኛው ወሰን ይሰጣል፣ የመጨረሻው keyspace ደግሞ ከTiKV የባዶ ያልሆነ `end_key` ደንብ ጋር ለመስማማት `[b'y']` ይመልሳል።
- `KeyPrefix`፦ በውስጥ ስታክ ስቶረጅ የሚጠቀም የፊዚካዊ ቁልፍ ፕሬፊክስ (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`)፤ `from_keyspace`፣ `from_slice`፣ `pack` / `strip`፣ `pack_range` እና `range` ይሰጣል።
- `RootScope`፦ የTiKV ክላስተር ደረጃ ያለው የመሠረት ለይቶ ማቆያ ዶሜይን፤ `Default` (`"anydb"`)፣ `Named` (`named` በመገንባት ባዶ ያልሆነ እና `'/'` የሌለው እንደሆነ ይፈትሻል) እና `Id(KeyspaceId)`ን ያካትታል።

### ቁጥሮች እና ዓይነቶች

- `PgNumeric`፦ ውስን ዲሲማል እና `NaN`፣ `Infinity`፣ `-Infinity`፤ ቅደም ተከተሉ PostgreSQLን ይከተላል፤ ትንታኔን፣ ማቅለያን እና ከዜሮ ለራስ ለራስ የሚርቀውን ማጠጋገያ ይደግፋል።
- `SqlType`፦ የPostgreSQL 19 የውስጥ ዓይነቶች፣ ያልተገደቡ እና ከፍተኛ ስፋት ያላቸው የተስፋፉ ዓይነቶች (`i8`፣ `u8`፣ `u16`፣ `u32`፣ `u64`፣ `i128`፣ `u128`፣ `vector`)፣ እንዲሁም የMariaDB እና Oracle `year`፣ `set64`፣ `binary_float`፣ `binary_double`፣ `raw`፣ `blob`፣ `clob`፤ `oid` / `from_oid` ሁለት-አቅጣጫ ማሰራረብ ይሰጣል፣ የተስፋፉ ዓይነቶችም የአሬይ OIDን በአዎንታዊና በተቃራኒ አቅጣጫ ያሰራራሉ።
- `OidMap`፦ የPostgreSQL ተፈጥሯዊ OID እና የቋሚ የተስፋፉ ክልሎች `EXT_BASE`።

### የውሂብ ሞዴል

- `Datum<'a>`፦ ጽሑፍን፣ ባይት ሕዋስን እና ቁጥሮችን በማግዘት ዜሮ-ኮፒ ዲኮዲንግ ያደርጋል፤ በተጨማሪም `Date` (የUnix ምንጭ ቀናት)፣ `Time` / `TimeTz` (ማይክሮሰከንድ)፣ `Interval`፣ `Vector`፣ `Oid` እና `Jsonb` አሉት።
- `OwnedDatum`፦ ጽሑፍን፣ ባይት ሕዋስን እና ቬክተሮችን የሚያዝ ሲሆን፣ እንደ `Datum` እንደገና ማግዘት ይችላል።
- `PgInterval`፦ የPostgreSQL `interval` የወር፣ የቀን እና የማይክሮሰከንድ ሦስት ክፍሎችን የሚወክል ሲሆን፣ ወሩና ቀኑ ቋሚ ጊዜ ሳይሆኑ የቀን መቶኛ መጠኖች ናቸው።
- `RowSlice<'a>`፡ በ`SmallVec` ውስጥ 16 እሴቶችን በቀጥታ የሚያኖር ረድፍ።
- `BatchChunk`፡ ቋሚ ስፋት ያለው የኮሉምን ቅጠፈት፣ የባዶ እሴት ቢትማስክ እና `SelVec` የተጠናከረ ረድፍ ምርጫ፤ `SelVec` ሙሉ ምርጫንና የቢት ማስክን ይደግፋል።

### የጊዜ ማብቂያ

- `TimeoutKind`፡ ስምምነት፣ ትራንዜክሽን፣ በትራንዜክሽን ውስጥ የቁም ነገር ጊዜ፣ የቁልፍ ማጠበቂያ እና የስሪት የቁም ነገር ጊዜ የሚሉ አምስት ዓይነት የጊዜ ማብቂያዎች፤ `sqlstate` እና `message` በPostgreSQL 19 የSQLSTATE እና የመጀመሪያውን ጽሑፍ ይወክላሉ፣ `is_fatal` ደግሞ `ERROR` እና `FATAL`ን ይለያያል።
- `TimeoutCeiling`፡ በተካኔ፣ በዳታቤዝ ወይም በባህሪ ደረጃ የሚጣል ጥብቅ ከፍተኛ ወሰን፤ `strict_multi_tenant` ለባለብዙ ተካኔ ለይቶ ማከላከያ መነሻ እሴትን ይሰጣል፤ `0` በዚያ ደረጃ ወሰን እንደሌለ ያመለክታል። `validate_child` ከወላጁ ደረጃ የበለጠ ሰፊ የሆነ የልጅ ደረጃ አወቃቀርን ይገድባል፤ `validate_explicit_set` ወላጁ ዜሮ ካልሆነ በተጨማሪ ከወሰን ውጭ ያሉ እሴቶችንና ግልጽ የተጻፈውን `0` ይገድባል (በምትኩ `RESET` በመጠቀም ወላጁን ይወርሳል)፤ `clamp_to` በሥራ ጊዜ
- `TimeoutCfg`፡ የማገናኛ ጥያቄ የጊዜ ገደብ ዋጋ፣ `0` ከሆነ ያልተጠየቀ መሆኑን ያሳያል፣ ማንኛውንም ዜሮ ያልሆነ ላይኛ ገደብ መቋረጥ አይችልም።
- `EffectiveTimeout`፡ `resolve` ከማገናኛ ጥያቄ እና ባለቤት፣ ዳታቤዝ፣ ሮል አራቱ ደረጃዎች ውስጥ ያለውን ትንሹን ዜሮ ያልሆነ ዋጋ ይጠቀማል፤ `lock_ttl_cap_ms` በመጨረሻዎቹ ሦስት ደረጃዎች ብቻ ይወሰናል፣ የፕሮሰስ ደረጃ ጂሎባል ገደብ አይኖርም።
- `resolve_conn_limit`፡ ከባለቤት፣ ዳታቤዝ፣ ሮል ሦስቱ ደረጃዎች ውስጥ ያለውን ትንሹን ተግባራዊ የመገኛ ገደብ ይጠቀማል፣ `0` እና አሉታዊ ቁጥር የእያንዳንዱን ደረጃ ገደብ የለውም ወይም ስሪት መሆኑን ያሳያሉ፣ ሦስቱም ደረጃዎች ገደብ አያስቀምጡ ሲሆን `0` ይመልሳል።
- `TimeoutBudget`፡ ለቁልፍ፣ ለንግድ እና ለንጣፍ ሦስት የ`Instant` የመጨረሻ ጊዜ ቀጥቆች፤ `effective_deadline`፣ `remaining_ms`፣ `remaining_dur` እና `expired_kind` ይሰጣሉ፤ ሲደራረቡ ንጣፍ ቅድሚያ ይኖረዋል፣ የንግድ ጊዜ ገደብ በ`FATAL` ምክንያት በመጀመሪያ ይገልጻል።

### ስህተቶች እና መሣሪያዎች

- `Error`፡ የተፋቀለ ስህተት፣ `sqlstate` ከ PostgreSQL SQLSTATE ጋር ይጣመራል፣ `is_retryable` እንደገና መቋረጥ የሚቻለ ተፈልጋት ይገልጻል፣ `to_pg_diag` ወደ ኦንላይን ምርመራ ይቀይራል።
- `PgDiag`፡ የ PostgreSQL v3 `ErrorResponse` የ`C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` መስኮችን ይጣመራል፣ `with_detail`፣ `with_hint`፣ `with_position`፣ `with_object` እና ብዙ ጊዜ የሚመጡ የስህተት ጭራጮችን ይሰጣል።
- `pg_err`፡ በ`tool/pgErrSync.js` ከ PostgreSQL 19 የተፈጠሩ 269 SQLSTATE ቋሚዎች እና 3603 የስህተት መልእክት ቅጦች፤ `lookup_errmsg_sqlstate` በቃል ክፍሎች መልእክቶችን ይጣመራል እና SQLSTATE ይመልሳል።
- `Result<T>`፡ ሁልጊዜ `Error`ን የሚጠቀም የውጤት ሌላ ስም።
- `crc32`፣ `now_us`፡ የምዝገባ ማረጋገጫ እና ማይክሮሰከን ደረጃ ኮርስ ግራኩላሪቲ ሰዓት።
