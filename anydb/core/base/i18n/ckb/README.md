# anydb_base

جۆرە بنەڕەتییە هاوبەشەکان لە هەموو چینەکانی anydb: ناسنامەکانی org و object، بیتەکانی مافە دەسەڵاتدارانەکان، مەوداکانی کلیل، مۆرەکانی وەشان، ژمارەکانی PostgreSQL، `Datum`ی بێ‌کۆپی، مایکڕۆ-بەچە ستوونییەکان، و هەڵە یەکگرتووەکان.

تەنها بە `anydb_int` پشت دەبەستێت و هیچ I/Oـێک ئەنجام نادات. چینە سەرەوەکان بۆ وەسفکردنی جیاکردنەوەی org، سنوورەکانی keyspace، جۆرەکانی wire، و سیمانتیکی شکست بەکاری دەهێنن.

`OwnedDatum`، `SqlDecimal` و جۆرەکانی timestamp بە شێوەی هاوکات لەلایەن SQL engine، کۆدکردنی ڕیزی `core/tuple` و ڕێڕەوی decodeـی `kv/tikv` بەکار دێن. بۆیە وابەستەییەکانی decimal و کاتی بەرز-وردی لە ئاستی crate هاوبەش دەمێننەوە و بە featureـی هەر SQL dialectـێک دابەش ناکرێن.

## بەکارهێنان

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Org 0 بۆ catalogـی سیستەم ڕزەرڤ کراوە؛ orgـە بازرگانییەکان دەبێت نەسفر بن.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // ماوەی نیوە-کراوە [prefix, strinc(prefix))؛ prefixـێکی تەواو 0xFF تا کۆتایی keyspace درێژ دەبێتەوە.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric پشتگیری لە NaN و بێکۆتاییی ئەرێنی/نەرێنی دەکات.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // مایکڕۆ-بەچە ستوونییەکان ستوونی پانی-جێگیر هەڵدەگرن و bitmapـێکی جیا بۆ تۆمارکردنی null بەکار دەهێنن.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## ڕووکار

### ناسنامە و مافەکان

- `OrgId`: ناسنامەی orgـی `u64`؛ `SYS` بریتییە لە 0 و بۆ catalogـی سیستەم ڕزەرڤ کراوە. `check_user` orgـی سیستەم ڕەت دەکاتەوە.
- `DatabaseId`، `SchemaId`، `TableId`، `ScopeId`، `ColId`، `IndexId`، `RoleId`، `Oid`: ناسنامەکانی namespaceـی چوار-ئاستی و objectـەکانی catalog (`ScopeId` جیاکردنەوەی سەرەتایی بۆ templateـە هاوبەشەکانی Mode A دابین دەکات؛ `ColId` هەروەها وەک Fory Tag ID کار دەکات).
- `RoleScope`: فراوانیی بەڕێوەبردنی roleـێک — `ClusterSuperuser`، `OrgAdmin`، `DatabaseScoped`. ئەمە تەنها پێناسەیەکە لە سەرانسەری repository؛ `to_u8` / `from_u8` بۆ encoding و decodingـی metadata دابین کراون.
- `StorageEpoch`: نەوەی storage. `advance` بۆ truncationـی O(1) و جیاکردنەوەی taskـە کۆنەکان بەکار دێت.
- `PrivFlag`: بیتەکانی ماف بۆ `USAGE`، `CREATE`، `CONNECT`، `SELECT`، `INSERT`، `UPDATE`، `DELETE`، `TRUNCATE`، `REFERENCES`، `TRIGGER` و `MAINTAIN`، لەگەڵ پشتگیریی کارەکانی bitwise و کۆمەڵەی `ALL`.

### چینەکانی storage

- `StorageTier`: `Hot`, `Hybrid`, `Cold`؛ ڕێڕەوی گەرم بە شێوەی بنەڕەتی `Hot`ە.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: چیناندن و سیاسەتی نووسین بۆ `Copy`؛ `HOT_ONLY` بنەڕەتی بێ‌خەرجیی زیادەیە؛ `is_hot_only` و `allows_write` هەردووکیان `const fn`ن؛ `Cold` یان `ReadOnly` هەردووکیان نووسین ڕەت دەکەنەوە.

### مەوداکانی کلیل

- `KeyBound`: سێ جۆری کۆتایی — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: ماوەی نیوەکراوەی `[begin, end)`؛ `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` و `fingerprint` دابین دەکات.
- `strinc`: دواترین پێشگرە؛ بۆ پێشگەرێکی بەتاڵ یان پێشگەرێکی تەواو لە `0xFF`، `None` دەگەڕێنێتەوە.

### وەشان و بۆشایی کلیل

- `Tso`: Timestamp Oracleێکی 64-بیتیی یەک‌ئاراستەیە کە لەلایەن TiKV PDەوە تەرخان دەکرێت (46 بیتی بەرزی میلی‌چرکەی فیزیکی + 18 بیتی نزمی ژمێرەری لۆجیکی)؛ `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` دابین دەکات.
- `KeyspaceId`: ناسنامەی 24-بیتیی بۆشایی کلیلەکانی کڵاستەر بۆ TiKV API v2 پشتڕاست دەکاتەوە (سنووری سەرەوە `MAX_KEYSPACE_ID = 0x00FF_FFFF`)؛ `api_v2_prefix` 4 بایتی `[b'x', b2, b1, b0]` دەردەدات؛ `api_v2_upper_bound` سنووری سەرەوەی جیاکەرەوە دەدات و بۆ دوا بۆشایی کلیل، کە لەگەڵ یاسای `end_key`ی نابهتاڵی TiKV دەگونجێت، `[b'y']` دەگەڕێنێتەوە.
- `KeyPrefix`: پێشگری کلیلە فیزیکییەکە لە ستێکێکی ناوخۆیی (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`)؛ `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` و `range` دابین دەکات.
- `RootScope`: مەودای جیاکاریی ڕەگی ئاستی کڵاستەری TiKVە؛ `Default` (`"anydb"`)، `Named` (بە `named` دروست دەکرێت؛ پشتڕاست دەکرێتەوە کە نابهتاڵ بێت و `'/'` تێدا نەبێت) و `Id(KeyspaceId)` لەخۆ دەگرێت.

### ژمارە و جۆرەکان

- `PgNumeric`: ژمارە دەورییە سنووردارەکان لەگەڵ `NaN`, `Infinity`, `-Infinity`؛ ڕیزبەندییەکەشی پەیڕەوی PostgreSQL دەکات؛ پشتگیری لە شیکردنەوە، فۆرماتکردن و خڕکردنەوە بە شێوازی نیوە-لە-صفرەوە دەکات.
- `SqlType`: جۆرە بنەڕەتییەکانی PostgreSQL 19، جۆرە فراوانکراوە بێ‌نیشان و پانەکان (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`)، هەروەها `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`ی MariaDB و Oracle؛ `oid` / `from_oid` دووئاراستەین، و جۆرە فراوانکراوەکان هەروەها نەخشەکانی پەیوەندیی ئارایەیی OID بۆ پێشەوە/پاشەوە هەڵدەگرن.
- `OidMap`: OIDی ڕەسەنی PostgreSQL و مەودای جێگیرکراوی فراوانکردنەوە `EXT_BASE`.

### مۆدێلی داتا

- `Datum<'a>`: دەق، زنجیرەی بایت و ژمارەکان بۆ شیکردنەوەی بێ‌کۆپیی قەرز دەگرێت؛ هەروەها `Date` (ڕۆژ لە سەرەتای Unixەوە)، `Time` / `TimeTz` (میکرۆچرکە)، `Interval`, `Vector`, `Oid` و `Jsonb` لەخۆ دەگرێت.
- `OwnedDatum`: خاوەندارێتی دەق، زنجیرەی بایت و ڤێکتەرەکان دەکات و دەتوانرێت وەک `Datum` دووبارە قەرز بدرێتەوە.
- نوێنەرایەتیی سێ‌پێکهاتەیی `interval`ـی PostgreSQL بە مانگ، ڕۆژ و میکرۆچرکە، کە تێیدا مانگ و ڕۆژ بڕی بنەماکالەندەریین، نەک ماوەی جێگیر.
- ڕیزێک کە 16 بەها لەناو `SmallVec`ـێکدا ڕاستەوخۆ هەڵدەگرێت.
- بفرێری ستوونی بە پانیی جێگیر، بیت‌مەپێی null و `SelVec` بۆ هەڵبژاردنی ڕیزە چالاکەکان؛ `SelVec` پشتگیری لە هەڵبژاردنی هەمووان و ماسک‌بیت دەکات.

### کاتی چاوەڕوانی

- پێنج پۆلی کاتی چاوەڕوانی—دەستور، مامەڵە، بێ‌کاری لەناو مامەڵە، چاوەڕوانیی قوفڵ و بێ‌کاری دانیشتن. `sqlstate` و `message` لەگەڵ SQLSTATE و دەقی سەرەتاییی PostgreSQL 19 هاوتاکردراون؛ `is_fatal` جیاوازی لەنێوان `ERROR` و `FATAL` دەکات.
- سنوورێکی توند کە لە ئاستی ڕێکخراو، داتابەیس یان ڕۆڵ جێبەجێ دەکرێت. `strict_multi_org` بەهای بنەڕەتی بۆ جیاکردنەوەی چەند ڕێکخراو دابین دەکات؛ `0` واتە هیچ سنوورێک لەو ئاستەدا نییە. `validate_child` ڕێکخستنێکی ئاستی منداڵ ڕەت دەکاتەوە کە لە دایکی لاوازتر بێت؛ `validate_explicit_set` هەم بەهای دەرەوەی مەودا و هەم `0`ـی ڕوون‌کراوە ڕەت دەکاتەوە کاتێک دایکەکە ناصفرە (لەبری ئەوە `RESET` بەکاربهێنە بۆ میراتگرتن)؛ `clamp_to` ڕێکخستنە هەبووەکان لە کاتی جێبەجێکردندا بە سنووری دایک توندتر دەکات.
- بەهای کاتی چاوەڕوانی داواکراو لەلایەن دانیشتنەکەوە؛ `0` واتە داوا نەکراوە و ناتوانێت هیچ سنوورێکی ناصفر پشتگوێ بخات.
- `resolve` بچووکترین بەهای ناصفر لە چوار ئاستی داواکاریی دانیشتن، ڕێکخراو، داتابەیس و ڕۆڵ هەڵدەبژێرێت؛ `lock_ttl_cap_ms` تەنها لەلایەن سێ ئاستی دواوە دیاری دەکرێت و هیچ سنوورێکی گشتیی ئاستی پرۆسە نییە.
- `resolve_conn_limit`: بچووکترین سنووری کاریگەری پەیوەندی لەنێوان ئاستەکانی ڕێکخراو، داتابەیس و ڕۆڵ هەڵدەبژێرێت؛ `0` یان بەهای نەرێنی واتە هیچ سنوورێک نییە یان لەو ئاستەدا میرات دەگیرێت. ئەگەر هیچ‌کام لە سێ ئاستەکە سنوور دیاری نەکات، `0` دەگەڕێنێتەوە.
- سێ کۆمەڵە کاتی کۆتایی `Instant` بۆ دەستورەکان، مامەڵەکان و قوفڵەکان، کە `effective_deadline`، `remaining_ms`، `remaining_dur` و `expired_kind` ئاشکرا دەکات. لە کاتی یەکسانی، کاتی چاوەڕوانیی قوفڵ پێشەنگییە؛ کاتی چاوەڕوانیی مامەڵە یەکەم ئاشکرا دەکرێت، چونکە `FATAL`ـن.

### هەڵەکان و ئامرازە یارمەتیدەرانەکان

- هەڵە پۆلێن‌کراوەکان. `sqlstate` لەگەڵ SQLSTATEـی PostgreSQL هاوتاکردراوە، `is_retryable` ناکۆکییە دووبارەهەوڵدراوەکان نیشان دەکات، و `to_pg_diag` دەیانگۆڕێت بۆ ڕاپۆرتێکی دیاریکراوی تۆڕ.
- مەیدانەکانی `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d`ـی `ErrorResponse`ـی PostgreSQL v3 هاوتاکردن؛ `with_detail`، `with_hint`، `with_position`، `with_object` و دروستکەرەکان بۆ حاڵەتە باوەکانی هەڵە دابین دەکات.
- `pg_err`: 269 ثاوتی SQLSTATE و 3,603 قەالبی پەیامی هەڵە لە PostgreSQL 19 بە `tool/pgErrSync.js` دروستکراون؛ `lookup_errmsg_sqlstate` پەیامەکان بە پچڕە ڕستەییەکان دەگونجێنێت و SQLSTATE دەگەڕێنێتەوە.
- `Result<T>`: ئەلیاسێکی ئەنجام کە هەمیشە `Error` بەکار دەهێنێت.
- `crc32`, `now_us`: چەکسەمی تۆمار دەکەن و کاتژمێرێکی وردی دروێن بە دۆزینەوەی میکرۆچرۆندەق.
