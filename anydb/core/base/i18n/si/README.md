# anydb_base

anydb සෑම ස්තරයක්ම පොදුවේ භාවිතා කරන මූලික වර්ග: ටෙනන්ට් සහ වස්තු හැඳුනුම්, අවසර බිටු, යතුරු පරාස, සංස්කරණ ටික්, PostgreSQL සංඛ්‍යා, ශුන්‍ය-පිටපත් `Datum`, තීරුමය මයික්‍රෝ-බැච් සහ ඒකාබද්ධ දෝෂ.

එය `anydb_int` මත පමණක් රඳා පවතින අතර IO සිදු නොකරයි. ඉහළ ස්තර ටෙනන්ට් පෘථකකරණය, යතුරු අවකාශ සීමා, ඔන්ලයින් වර්ග සහ අසාර්ථකතා තර්මනය විස්තර කිරීමට එය භාවිතා කරයි.

`OwnedDatum`, `SqlDecimal` සහ කාලසඟය වර්ග SQL එන්ජිම, `core/tuple` පේළි කේතනය සහ `kv/tikv` විකේතන මාර්ගය යන සියල්ලම විසින් භාවිතා කෙරේ. එබැවින් ඉහළ නිරවද්‍යතාවක් සහිත දශම සහ කාල රඳා ක්‍රේට් මට්ටමෙන් බෙදාගනු ලබන අතර, SQL උපභාෂාව අනුව විශේෂාංග වෙන් නොකෙරේ.

## භාවිතය

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // 0 වන ටෙනන්ට් පද්ධති නිවහන සඳහා වෙන් කර ඇත; ව්‍යාපාරික ටෙනන්ට් ශුන්‍ය නොවිය යුතුය.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // අර්ධ-විවෘත පරාසය [prefix, strinc(prefix)) වේ; සම්පූර්ණ 0xFF පූර්වපදයක් යතුරු අවකාශයේ අවසානය දක්වා විහිදේ.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric විසින් NaN සහ ධන/ඍණ අනන්ත සඳහා සහාය දක්වයි.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // තීරුමය මයික්‍රෝ-බැච් ස්ථිර-පළල් තීරු සුරකින අතර, හිස් අගයන් සටහන් කිරීමට ස්වාධීන බිටු ඡායාරූප භාවිතා කරයි.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## අතුරුමුහුණත

### හැඳුනුම් සහ අවසර

- `TenantId`: `u64` ටෙනන්ට් හැඳුනුමක්; `SYS` යනු 0 වන අතර පද්ධති නිවහන සඳහා වෙන් කර ඇත; `check_user` පද්ධති ටෙනන්ට් ප්‍රතික්ෂේප කරයි.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: ස්තර හතරේ නම්කරණ අවකාශ සහ නිවහන් වස්තු හැඳුනුම් (`ScopeId` Mode A හි බෙදාගත් ආකෘති පූර්වපද පෘථකකරණය සඳහා භාවිත වන අතර, `ColId` Fory Tag ID ලෙස ද භාවිත වේ).
- `RoleScope`: භූමිකා පරිපාලන පුළුල්කම; `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`, සම්පූර්ණ ගබඩාව තුළ අනන්‍යව අර්ථ දක්වා ඇති අතර, `to_u8` / `from_u8` මෙටාදත්ත කේතනය සහ විකේතනය සඳහා සපයයි.
- `StorageEpoch`: ගබඩා පරම්පරාව; `advance` O(1) කෙටිකිරීම සහ පැරණි කාර්යයන් පෘථක කිරීම සඳහා භාවිත වේ.
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN` අවසර බිටු; බිටු ගණිතය සහ `ALL` සංයෝජනය සඳහා සහාය දක්වයි.

### ගබඩා ස්තරීකරණය

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; උණුසුම් මාර්ගයට පෙරනිමියෙන් `Hot` යෙදේ.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy` හි ස්තරීකරණ සහ ලේඛන ප්‍රතිපත්ති; `HOT_ONLY` ශුන්‍ය-වියදම් පෙරනිමි අගය වන අතර, `is_hot_only` සහ `allows_write` `const fn` වේ; `Cold` හෝ `ReadOnly` යන දෙකම ලේඛන ප්‍රතික්ෂේප කරයි.

### යතුරු පරාස

- `KeyBound`: `Unbounded`, `Included`, `Excluded` යන අන්ත තුන.
- `KeyRange`: අර්ධ-විවෘත පරාසයක් වන `[begin, end)`; `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` සහ `fingerprint` සපයයි.
- `strinc`: පූර්වපදයේ සමීපතම පසුපසු ආචාරී; හිස් පූර්වපදයක් හෝ සම්පූර්ණ `0xFF` පූර්වපදයක් නම් `None` ආපසු දෙයි.

### සංස්කරණ සහ යතුරු අවකාශ

- `Tso`: TiKV PD විසින් වෙන් කරන ලද 64-බිටු ඒකාකාර Timestamp Oracle (ඉහළ 46 බිටු භෞතික මිලිතත්පර + පහළ 18 බිටු තාර්කික ගණකය); `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` සපයයි.
- `KeyspaceId`: TiKV API v2 හි 24-bit ක්ලස්ටර් keyspace ID සත්‍යාපනය කරයි (උපරිමය `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` බයට් 4ක `[b'x', b2, b1, b0]` නිකුත් කරයි; `api_v2_upper_bound` විශේෂිත ඉහළ සීමාව සපයන අතර, අවසාන keyspace සඳහා `[b'y']` නිකුත් කර TiKV හි හිස් නොවන `end_key` නීතියට ගැළපේ.
- `KeyPrefix`: අන්තර්නිහිත තැන්පත්කරණයේ භෞතික යතුරු පූර්වපදය (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` සහ `range` සපයයි.
- `RootScope`: TiKV ක්ලස්ටර් මට්ටමේ මූල පෘථකකරණ ක්ෂේත්‍රය; `Default` (`"anydb"`), `Named` (`named` මඟින් නිර්මාණය කර හිස් නොවන අතර `'/'` අඩංගු නොවන බව සත්‍යාපනය කරයි) සහ `Id(KeyspaceId)` ඇතුළත් වේ.

### සංඛ්‍යා සහ වර්ග

- `PgNumeric`: සීමිත දශම සංඛ්‍යා සහ `NaN`, `Infinity`, `-Infinity`; පෙළඹවීම PostgreSQL අනුගමනය කරයි; විශ්ලේෂණය, ආකෘතිකරණය සහ ශුන්‍යයෙන් ඈත් අර්ධ-වටපිටාව සඳහා සහාය දක්වයි.
- `SqlType`: PostgreSQL 19 හි අභ්‍යන්තර වර්ග, අසංලකිත සහ ඉහළ-පළල් විස්තාරණ වර්ග (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), එමෙන්ම MariaDB සහ Oracle හි `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` ද්විමාර්ගී සිතියම්කරණය සපයන අතර, විස්තාරණ වර්ග සඳහා ඇරේ OID හි ඉදිරි සහ ප්‍රතිලෝම සිතියම් ද සපයයි.
- `OidMap`: PostgreSQL මුල් OID සහ ස්ථිර විස්තාරණ පරාසය `EXT_BASE`.

### දත්ත ආකෘතිය

- `Datum<'a>`: පාඨ, බයට්-පෙළ සහ සංඛ්‍යා ණයට ගනු ලබන අතර ශුන්‍ය-පිටපත් විකේතනය සපයයි; තවද `Date` (Unix යුගයේ දින), `Time` / `TimeTz` (මයික්‍රොතත්පර), `Interval`, `Vector`, `Oid` සහ `Jsonb` ඇතුළත් වේ.
- `OwnedDatum`: පාඨ, බයට්-පෙළ සහ වෙක්ටර් හිමිකරගන්නා අතර, ඒවා `Datum` ලෙස නැවත ණයට දිය හැකිය.
- `PgInterval`: PostgreSQL `interval` හි මාස, දින සහ මයික්‍රොතත්පර යන කොටස් තුනෙන් යුතු නිරූපණය; මාස සහ දින ස්ථිර කාල ප්‍රමාණ නොව කාලාංශික ප්‍රමාණ වේ.
- `RowSlice<'a>`: `SmallVec` තුළ අගයන් 16ක් අන්තර්ගත කරන පේළියක්.
- `BatchChunk`: නියත පළල සහිත තීරු බෆරයක්, ශූන්‍ය අගයන් සඳහා බිටු මැප් එකක් සහ `SelVec` සක්‍රිය පේළි තේරීමක්; `SelVec` සම්පූර්ණ තේරීම සහ බිටු මාස්ක් දෙකම සහාය කරයි.

### කාලසීමා ඉක්මවීම්

- `TimeoutKind`: ප්‍රකාශන, ගනුදෙනු, ගනුදෙනුව තුළ නිෂ්ක්‍රියතාව, තාලු බලාසිටීම සහ සැසි නිෂ්ක්‍රියතාව යන කාලසීමා ඉක්මවීම් වර්ග පහක්; `sqlstate` සහ `message` PostgreSQL 19 හි SQLSTATE සහ මුල් පෙළට අනුරූප වන අතර, `is_fatal` විසින් `ERROR` සහ `FATAL` වෙන් කරයි.
- `TimeoutCeiling`: ටෙනන්ට්, දත්ත සමුදා හෝ භූමිකාව යන ඕනෑම ස්ථරයක යෙදවිය හැකි දැඩි උපරිම සීමාවක්; `strict_multi_tenant` බහු-ටෙනන්ට් වෙන්කරවීම සඳහා ඩිෆෝල්ට් අගය සපයයි; `0` යනු එම ස්ථරයට සීමාවක් නොමැති බව දක්වයි. `validate_child` මව් ස්ථරයට වඩා සැහැල්ලු ළමා ස්ථර සැකසුම් ප්‍රතික්ෂේප කරයි; `validate_explicit_set` මව් ස්ථරය ශූන්‍ය නොවන විට සීමාව ඉක්මවන අගයන් සහ පැහැදිලිව දක්වන ලද `0` දෙකම ප්‍රතික්ෂේප කරයි (`RESET` මඟින් උරුම කිරීමට වෙනස් කරයි); `clamp_to` ක්‍රියාකාරී වේලාවේදී මව් ස්ථරයට අනුව දැනට පවතින සැකසුම් සීමා කරයි.
- `TimeoutCfg`: සැසිය ඉල්ලා සිටින කාලසීමා අගයන්; `0` යනු ඉල්ලීමක් නොමැති බව දක්වන අතර, කිසිදු ශූන්‍ය නොවන උපරිම සීමාවක් ඉක්මවා යා නොහැක.
- `EffectiveTimeout`: `resolve` විසින් සැසි ඉල්ලීම සහ ටෙනන්ට්, දත්ත සමුදා හා භූමිකා යන ස්ථර හතරෙන් අවම ශූන්‍ය නොවන අගය ගනී; `lock_ttl_cap_ms` පසුගිය ස්ථර තුනෙන් පමණක් තීරණය වන අතර, ක්‍රියාවලි මට්ටමේ සමස්ත උපරිම සීමාවක් නොමැත.
- `resolve_conn_limit`: ටෙනන්ට්, දත්ත සමුදා සහ භ�
- `TimeoutBudget`：ක්‍රියාව, ගනුදෙනුව සහ අගුළුව යන කාණ්ඩ තුනට අදාළ `Instant` අවසාන කාල සීමා; `effective_deadline`, `remaining_ms`, `remaining_dur` සහ `expired_kind` සපයයි; සමාන වූ විට අගුළුවට ප්‍රමුඛතාව ලැබේ, ගනුදෙනු කාලය ඉක්මවීම `FATAL` හේතුවෙන් ප්‍රමුඛව වාර්තා කෙරේ.

### දෝෂ සහ මෙවලම්

- `Error`：දෝෂ වර්ගීකරණය; `sqlstate` PostgreSQL SQLSTATE වෙත සච්ඡේදනය කරයි, `is_retryable` නැවත උත්සාහ කළ හැකි ගැටුම් හඳුනා ගනී, `to_pg_diag` ඔන්ලයින් අනාවරණය බවට පරිවර්තනය කරයි.
- `PgDiag`：PostgreSQL v3 `ErrorResponse` හි `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` ක්ෂේත්‍ර සච්ඡේදනය කරයි; `with_detail`, `with_hint`, `with_position`, `with_object` සහ ඉහළ සංඝාත වාරිතාවයේ දෝෂ නිර්මාපකයන් සපයයි.
- `pg_err`：`tool/pgErrSync.js` මගින් PostgreSQL 19 සිට ජනනය කරන SQLSTATE නියත 269ක් සහ දෝෂ රටා 3603ක්; `lookup_errmsg_sqlstate` ඒකාකාරික ක්ෂේද්‍ර අනුව පණිවිඩ සංවෘත කර SQLSTATE ආපසු ලබා දේ.
- `Result<T>`：`Error` භාවිතා කරන ප්‍රතිඵල විකල්ව නාමය.
- `crc32`, `now_us`：පටිගත පරීක්ෂණය සහ මයික්‍රොතත්පර මට්ටමේ ස්ථූල වේලාගත ඔරලෝසුව.
