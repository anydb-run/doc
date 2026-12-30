# anydb_base

የ anydb ሁሉም ደረጃዎች በጋራ የሚጠቀሙ መሠረታዊ ዓይነቶች፡ የአቋቋሚ እና የንጥረ ነገር መለዩ፣ ማስፍጠሪያ ቢት፣ የቁልፍ ክፍል፣ የተለዋዋጭ ጊዜ ምቤሪ፣ የ PostgreSQL ግምታዊ ዓይነቶች፣ ዜሮ-ኮፒ `Datum`፣ አጫዒከፋዊ ሜክሮ-ባች እና ማጠቃለያ ወረራ።

ይህ ሞዱል `anydb_int` ብቻ ይመጣጥናል፤ ምንም I/O ድርጊት አይጠበቅም። ከላይ ያሉ ሞዱሎች ይህን ለአቋቋሚ ማጭራት፣ የቁልፍ መካከለኛ ወሰኖች፣ የአልባት ማስተላለፊያ ዓይነቶች እና የጥገና ሥሌት መግለጫ ለመግለጽ ይጠቀማሉ።

`OwnedDatum`፣ `SqlDecimal` እና የጊዜ ምቤሪ ዓይነቶች በ SQL እንጅን፣ በ `core/tuple` ረድት ኮዲንግ እና በ `kv/tikv` ኪድ ኤንኮዲንግ መንገድ በአንድ ጊዜ በብዙ ተጠቃሚዎች ይጠቀማሉ። ስለዚህ፣ ከፍተኛ ስለታዊ ዴሲማል እና ጊዜ ከሚመሟጠኑ አምሳላዎች በ crate ደረጃ ላይ በጋራ ቆይተው፣ በ SQL ዘፈን መሠረት ለተፋጠነ ይዘት አይለያዩም።

## CPU በጠያቂ መለኪያ

`cpu::CpuMeter` የሌሎ ጊዜ ተግባራት በሚጀምሩት እና በሚያቂሉት ጊዜ ተንቀሳቃሽ CPU ሰዓት ይንበባል። ለአልባት እና ለፍጆታ መጠበቅ ያልቋፈተ ጊዜ አይቆጠርም። የክፍያ አገልጋይ የፊት ለፊት ጋራ ቡድን ለአንድ CPU ወሰን 1 ሰከንድ ነው።

`UsageSlice` ተግባራዊ ሜዳ ለማጠቃለያ በቋሚ 128 ባይት ምዝገባ የሚሰጥ ነው። `user_id` በማረጋገጫ ጊዜ የሚጠበቀው የስታቢል ዲታቤሽን ተጠቃሚ ቁጥር ነው፤ ዜሮ ያልተመሰከረ ማለት ነው። `cpu_ns` ተንቀሳቃሽ CPU ናኖሰከንድን ይይዛል፣ በተጠቃሚ ይጠቅላል ከዚያ ይቀየራል። የማስገባት ሚና እና በማይክሮሰከንድ የሚቆጠረ የመገናኛ ክብደት ለክፍያ አይሳተፉም።

## የተጠቃሚ ምሳሌ

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // አቋቋሚ 0 ለስርዓት ዳይሬክቶሪ ጸንቷል፤ የንግድ አቋቋሚያ የግዢ ዜሮ ዋጋ መሆን አለበት።
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // ግራ ዝጋ ጊዜ የጆረ ወሰን [prefix, strinc(prefix))፤ ሙሉ 0xFF ፊት እስከ የቁልፍ መካከለኛ መጨረሻ ድረስ ይሽፋገራል።
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // የ PostgreSQL ግምታዊ ዓይነቶች NaN እና አዎንታዊ/አሉታዊ ገደብ-ያለ አወሳሰል ያግዛሉ።
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // አጫዒከፋዊ ሜክሮ-ባች ቋሚ ስፋት ያላቸው አረጋዎችን ያቀድሳል፤ ጫግ ያለ ማህጘንን ለማስታወስ የተለየ ቢትማፕ ይጠቀማል።
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## መትላለጊያ

### ማንነት እና ማስፍጠሪያ

- `OrgId`፡ `u64` ዓይነት የአቋቋሚ መለዩ፤ `SYS` ከ 0 ጋር ሊገጥም ይችላል፣ ለስርዓት ዳይሬክቶሪ ጸንቷል። `check_user` የስርዓት አቋቋሚ ይገድባል።
- `DatabaseId`፣ `SchemaId`፣ `TableId`፣ `ColId`፣ `IndexId`፣ `RoleId`፣ `Oid`፡ አራት ደረጃ የመስመር ስያሚ እና ዳይሬክቶሪ ንጥረ ነገር መለዩ።
- `RoleScope`፡ የሚና ሥርጭት — `ClusterSuperuser`፣ `OrgAdmin`፣ `DatabaseScoped`። ይህ ግለጫ በሙሉ የኮድ መካከለኛ ውስጥ ባህሪ ነው፤ ለሜታዳታ ኮዲንግ እና ኪድ ኤንኮዲንግ `to_u8` / `from_u8` ዘዴዎች ይሰጣል።
- `StorageEpoch`፡ የማከማቻ ትውልድ። `advance` ለ O(1) ማጭላት እና ያለፉ ተግባራትን ለማጭራት ይጠቀማል።
- `PrivFlag`፡ ከ `USAGE`፣ `CREATE`፣ `CONNECT`፣ `SELECT`፣ `INSERT`፣ `UPDATE`፣ `DELETE`፣ `TRUNCATE`፣ `REFERENCES`፣ `TRIGGER` እና `MAINTAIN` ጋር የሚገጥሙ ማስፍጠሪያ ቢት፣ ቢት-በ-ቢት ውጤት እና `ALL` ማጠቃለያ ይደግፋል።

### የስቶረጅ ንብርብር ማደራጀት

- `StorageTier`፡ `Hot`፣ `Hybrid`፣ `Cold`፤ ሙቅ መንገድ በፊት-ለ-ፊት `Hot` ነው።
- `TierWritePolicy`፡ `ReadWrite`፣ `AppendOnly`፣ `ReadOnly`።
- `TierPolicy`፡ የ `Copy` ስርጭት እና መጻጠር መርህ፤ `HOT_ONLY` ዜሮ-ክፍያ ፊት-ለ-ፊት ነው፤ `is_hot_only` እና `allows_write` `const fn` ናቸው፤ `Cold` ወይም `ReadOnly` ሁሉም መጻጠር ይገድባሉ።

### የቁልፍ ክፍል

- `KeyBound`፡ ሶስት ጫፍ ዓይነቶች — `Unbounded`፣ `Included`፣ `Excluded`።
- `KeyRange`፡ ጥቅል-ክፍት ክፍል `[begin, end)`፤ `new`፣ `checked`፣ `all`፣ `prefix_range`፣ `contains`፣ `is_empty` እና `fingerprint` ይሰጣል።
- `strinc`፡ የፊት ቀጥታ ተክታዊ፤ ባዶ ፊት ወይም ሙሉ `0xFF` ፊት `None` ይመልሳል።

### ቅጽል እና keyspace

- `Tso`፡ በ TiKV PD የሚመደው 64 ቢት ቀጣይ-ተጨማሪ ጊዜ ምቤሪ ትንቢት (46 ቢት ከላይ ያለ ተግባራዊ ሚሊሰከንድ + 18 ቢት ከታች ያለ ሎጂካል ቆጣሪ)፤ `compose`፣ `physical_ms`፣ `logical`፣ `to_be_bytes` / `from_be_bytes` ይሰጣል።
- `KeyspaceId`፡ የ TiKV API v2 24 ቢት ክላስተር ቁልፍ መካከለኛ ID ማረጋገጫ (ከላይ ወሰን `MAX_KEYSPACE_ID = 0x00FF_FFFF`)፤ `api_v2_prefix` 4 ባይት `[b'x', b2, b1, b0]` ይሰጣል፤ `api_v2_upper_bound` ተቋርጦ ከላይ ወሰን ይመልሳል፣ ጨላሹ ቁልፍ መካከለኛ `[b'y']` ይመልሳል ለ TiKV ባዶ-ያልሆነ `end_key` ህግ እንዲማከራ።
- `KeyPrefix`፡ በስታክ ውስጥ የተገባ የፊዚካል ቁልፍ ፊት (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`)፤ `from_keyspace`፣ `from_slice`፣ `pack` / `strip`፣ `pack_range` እና `range` ይሰጣል።
- `RootScope`፡ የ TiKV ክላስተር ደረጃ የመሠረት ማጭራት ሥርጭት፣ `Default` (`"anydb"`)፣ `Named` (በ `named` ይገነባል፤ ባዶ መሆን እና `'/'` ማያካትት እንደሆነ ይፈራል) እና `Id(KeyspaceId)` ያካትታል።

### ቁጥራዊ እና አይነቶች

- `PgNumeric`፡ ገደብ ያለው ዴሲማል እና `NaN`፣ `Infinity`፣ `-Infinity`፤ ቅደም ተከት በ PostgreSQL ይከተላል፤ ማብራሪያ፣ ቅጽል እና ፍርቂ-ከ-ዜሮ-ግድብ ማጠገልገል ይደግፋል።
- `SqlType`፡ PostgreSQL 19 የውስጥ ዓይነቶች፣ ዘወትር ያላቸው እና ሰፊ ማስፋጫ ዓይነቶች (`i8`፣ `u8`፣ `u16`፣ `u32`፣ `u64`፣ `i128`፣ `u128`፣ `vector`)፣ እንዲሁም የ MariaDB እና Oracle `year`፣ `set64`፣ `binary_float`፣ `binary_double`፣ `raw`፣ `blob`፣ `clob`፤ `oid` / `from_oid` ሁለቱንም አቅጣጫዎች ያቀይራል፣ ማስፋጫ ዓይነቶች ተጨማሪ ማዕቀጫ/ተገላቢጦሽ አረግ OID ንግግር ያካትታሉ።
- `OidMap`፡ የ PostgreSQL ባህላዊ OID እና ቋሚ ማስፋጫ ክፍል `EXT_BASE`።

### የመረጃ ሞዴል

- `Datum<'a>`፡ በተለቃቀፉ ጽሑፍ፣ ባይት ተሰብስብ እና ቁጥሮች ዜሮ-ኮፒ ፈታን ያረካል፤ በተጨማሪም `Date` (ከ Unix መነሻ ጊዜ በቀናት)፣ `Time` / `TimeTz` (በማይክሮሰከንድ)፣ `Interval`፣ `Vector`፣ `Oid` እና `Jsonb` ያካትታል።
- `OwnedDatum`፡ ጽሑፍን፣ ባይት ተሰብስብን እና ቬክተሮችን ይቆጣጠራል፤ እንደ `Datum` እንደገና ሊተለቀቅ ይችላል።
- የ PostgreSQL `interval` ዓይነት በወር፣ ቀን እና ማይክሮሰከንድ ሦስት ክፍሎች ይገለጻል፣ እዚህ ወር እና ቀን ከጊዜ ጠቅላይ የተገኙ ጊዜ መጠኖች ናቸው እንጂ ቋሚ ርቀት ያላቸው ቁጥሮች አይደሉም።
- በ `SmallVec` ውስጥ በቀጥታ 16 እሴቶችን የሚያካትት አስተካካይ መዋቅር።
- ቋሚ-ለሞች ክፍል ባፈር፣ ነጭ ቪት ማፐ እና ለንቁ አስተካካይ ምርጫ `SelVec` ያካትታል፤ `SelVec` ሁሉንም ምረጥ እና ቪት ማስክን ይደግፋል።

### የጊዜ ገደብ

- አምስት ጊዜ-ገደብ ምድራት — መግለጫ፣ ግብረ-ህይደት፣ በግብረ-ህይደት ውስጥ አቋርጦ፣ ማጣፊያ ጠብቆ እና የሲሸን አቋርጦ። `sqlstate` እና `message` ከ PostgreSQL 19 SQLSTATE እና መግለጫ ቃል ጋር ይዛመዳሉ፤ `is_fatal` `ERROR` ከ `FATAL` ለማለል ያገለግላል።
- በድርጅት፣ በዴታቤዝ ወይም በሮል ደረጃ የተጣረዉ ጠቅላላ ዋጋ። `strict_multi_org` ለባለብዙ ድርጅት ምህዋር ትክክለኛውን ዋጋ ይሰጣል፤ `0` ይህ ደረጃ ገደብ የሌለውን ያሳያል። `validate_child` ከአባት ደረጃ ላይ የተላላማ ልጅ ዋጋን ይውሰዳል፤ `validate_explicit_set` ከወሰን ውጭ ያሉ ቁጥሮችን እና አባት ደረጃ ከዜሮ ያለፈ በሳለ በቀጥታ የታዘዉ `0`ን ይውሰዳል (እንዳባታል `RESET`ን ይጠቀሙ)፤ `clamp_to` በሠራሪ ጊዜ ጊዜ በአባት ደረጃ ገደብ ገዢ የሆኑ ዋጋዎችን ያጣይባል።
- በሲሸን የተጠየቀው ጊዜ-ገደብ ዋጋ፤ `0` አልተጠየቀም የሚለውን ያሳያል፣ እና ከዜሮ ያለፈ ማንኛውንም ጠቅላላ ዋጋ ማለፍ አይችልም።
- `resolve` በሲሸን፣ በድርጅት፣ በዴታቤዝ እና በሮል አራት ደረጃዎች ውስጥ ከዜሮ ያለፈውን በጣም ትንሹን ዋጋ ይመርጣል፤ `lock_ttl_cap_ms` በመጨረሻዎቹ ሦስት ደረጃዎች ብቻ ይወሰናል፣ በፕሮሰስ ደረጃ ጠቅላላ ዋጋ የለም።
- `resolve_conn_limit`፡ በድርጅት፣ በዴታቤዝ እና በሮል ደረጃዎች ውስጥ ትክክለኛውን ትንሹን የግንኙነት ቁጥር ጠቅላላ ዋጋ ይመርጣል፤ `0` ወይም ነጻ ዋጋ ገደብ የለም ወይም ከላይ ያለው ደረጃ ይቀበላል ማለት ነው። ሦስቱም ደረጃዎች ገደብ አላስገቡ ሲሆን `0` ይመልሳል።
- መግለጫ፣ ግብረ-ህይደት እና ማጣፊያ ሦስት ክፍሎች የ `Instant` ጊዜ-ገደብ ያካትታል፣ `effective_deadline`፣ `remaining_ms`፣ `remaining_dur` እና `expired_kind` ይሰጣል። እኩልነት ሲፈጠር ማጣፊያ ጊዜ-ገደብ ቅድሚያ አለው፤ የግብረ-ህይደት ጊዜ-ገደብ በመጀመሪያ ይነሳል፣ ምክንያቱም ደረጃው `FATAL` ስለሆነ።

### ስህተቶች እና መሳሪያዎች

- የተከፋፈሉ ስሌታዎች። `sqlstate` ከ PostgreSQL SQLSTATE ጋር ይዛመዳል፣ `is_retryable` ማሳደግ የሚችሉ ግጭቶችን ይመልክታል፣ `to_pg_diag` ይህን ወደ የአውታረ መረብ ግሂት ማቋኘያ ይቀይረዋል።
- የ PostgreSQL v3 `ErrorResponse` ውስጥ ያሉትን `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` ባህሪያት ይመሰልማል፤ `with_detail`፣ `with_hint`፣ `with_position`፣ `with_object` እና የተለመዱ ስሌታ ሁኔታዎችን ያገኙ አዴግታዎችን ይሰጣል።
- `pg_err`፡ በ `tool/pgErrSync.js` ከ PostgreSQL 19 የተፈጠሩ 269 SQLSTATE ቋሚዎች እና 3,603 የስሌታ መልእክት መሠረቶች፤ `lookup_errmsg_sqlstate` በቃል ክፍል ገጸት ማመጣጠን በመጠቀም መልእክትን ያገኛል እና SQLSTATEን ይመልሳል።
- `Result<T>`፡ `Error`ን ሁልጊዜ የሚጠቀም ውጤት ሌላ ስም።
- `crc32`፣ `now_us`፡ የመለያ ግምት እና በማይክሮሰከንድ ደረጃ ጥልቀት ያላት ሰፊ-ቁልፍ ሰዓት።
