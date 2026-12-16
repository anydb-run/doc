# anydb_base

جۆرە بنەڕەتییە هاوبەشکراوەکان لە هەموو چینەکانی anydb: ناسنامەکانی org و object، بیتەکانی مافی دەسەڵات، مەوداکانی کلیل، مۆری وەشان، ژمارەکانی PostgreSQL، `Datum`ی بێ-کۆپی، مایکرو-بەچە ستوونییەکان و هەڵە یەکگرتووەکان.

تەنها پشت بە `anydb_int` دەبەستێت و هیچ I/O-ێک ئەنجام نادات. چینە سەرەوەکان بۆ وەسفکردنی جیاکاریی org، سنوورەکانی keyspace، جۆرەکانی وایەر و سیمانتیکی شکست بەکاری دەهێنن.

`OwnedDatum`، `SqlDecimal` و جۆرەکانی timestamp بە هاوکاتی لەلایەن SQL engine، کۆدکردنی ڕیزی `core/tuple` و ڕێڕەوی decodeی `kv/tikv` بەکار دێن. بۆیە وابەستەییەکانی decimal و کاتی بەرز-وردی لە ئاستی crateدا هاوبەش دەمێننەوە و بەپێی هەر dialectێکی SQL بە feature دابەش ناکرێن.

## بەکارهێنان

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Org 0 بۆ catalogی سیستەم ڕزەرڤ کراوە؛ orgە بازرگانییەکان دەبێت ناصفر بن.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // ماوەی نیوە-کراوەی [prefix, strinc(prefix))؛ prefixێکی تەواو 0xFF تا کۆتایی keyspace درێژ دەبێتەوە.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // ژمارەی PostgreSQL پشتگیری لە NaN و بێکۆتاییی ئەرێنی/نەرێنی دەکات.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // مایکرو-بەچە ستوونییەکان ستوونی پانی-جێگیر هەڵدەگرن و bitmapێکی جیا بۆ تۆمارکردنی null بەکار دەهێنن.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## ڕووکار

### ناسنامە و مافەکان

- `OrgId`: ناسنامەی orgی `u64`؛ `SYS` بریتییە لە 0 و بۆ catalogی سیستەم ڕزەرڤ کراوە. `check_user` orgی سیستەم ڕەت دەکاتەوە.
- `DatabaseId`، `SchemaId`، `TableId`، `ScopeId`، `ColId`، `IndexId`، `RoleId`، `Oid`: ناسنامەکانی namespaceی چوار-ئاستی و objectی catalog (`ScopeId` isolationی سەرەتایی بۆ templateە هاوبەشەکانی Mode A دابین دەکات؛ `ColId` هەروەها وەک Fory Tag ID کار دەکات).
- `RoleScope`: فراوانیی بەڕێوەبردنی role — `ClusterSuperuser`، `OrgAdmin`، `DatabaseScoped`. ئەمە تەنها پێناسەیەکە لە سەرانسەری repositoryدا؛ `to_u8` / `from_u8` بۆ encoding و decodingی metadata دابین کراون.
- `StorageEpoch`: نەوەی storage. `advance` بۆ truncationی O(1) و جیاکردنەوەی taskە کۆنەکان بەکار دێت.
- `PrivFlag`: بیتەکانی مافی دەسەڵات بۆ `USAGE`، `CREATE`، `CONNECT`، `SELECT`، `INSERT`، `UPDATE`، `DELETE`، `TRUNCATE`، `REFERENCES`، `TRIGGER` و `MAINTAIN`، لەگەڵ پشتگیریی operationە bitwiseەکان و کۆمەڵەی `ALL`.

### چینەبەندیی storage

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; rêya germ bi awayê bingehîn `Hot` e.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: qatkirin û polîtîkaya nivîsandinê ji bo `Copy`; `HOT_ONLY` bingeha bê-bar e; `is_hot_only` û `allows_write` `const fn` in; `Cold` an `ReadOnly` her du jî nivîsandinê red dikin.

### Navberên mifteyan

- `KeyBound`: sê cureyên dawiyan — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: navbereke nîv-vekirî `[begin, end)`; `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` û `fingerprint` peyda dike.
- `strinc`: şopdarê yekser ê pêşgirêkê; ji bo pêşgirêke vala an pêşgirêke hemû-`0xFF` `None` vedigerîne.

### Guhertoy û fezaya mifteyan

- `Tso`: Oracle-ek demjimêrî ya 64-bitî û yekalî ku ji aliyê TiKV PD ve tê veqetandin (46 bitên jorîn ên mîlîçirkeya fizîkî + 18 bitên jêrîn ên hejmarê mantiqî); `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` peyda dike.
- `KeyspaceId`: nasnameya fezaya mifteyan a 24-bitî ya klasterê ji bo TiKV API v2 piştrast dike (sînorê jorîn `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` 4 baytên `[b'x', b2, b1, b0]` derdixe; `api_v2_upper_bound` sînorê jorîn ê taybet dide, û ji bo fezaya mifteyan a dawî ku bi qaîdeya `end_key` ya nevala ya TiKV re lihev tê, `[b'y']` vedigerîne.
- `KeyPrefix`: pêşgirêka mifteya fizîkî di steka navxweyî de (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` û `range` peyda dike.
- `RootScope`: qada veqetandina kokê ya asta klasterê ya TiKV, ku `Default` (`"anydb"`), `Named` (bi `named` tê avakirin; nevala ye û bê `'/'` e, tê piştrastkirin) û `Id(KeyspaceId)` dihewîne.

### Hejmar û cureyên hejmarî

- `PgNumeric`: hejmarên desîmal ên sînordar, herwiha `NaN`, `Infinity`, `-Infinity`; rêzkirin li gorî PostgreSQL e; şîrkirin, formatkirin û dorxistina nîv-ji-sifirê piştgirî dike.
- `SqlType`: cureyên navxweyî yên PostgreSQL 19, cureyên bêîşaret û berfireh ên berfirehkirî (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), herwiha `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` yên MariaDB û Oracle; `oid` / `from_oid` herdualî ne, û cureyên berfirehkirî herwiha nexşeyên berbi-pêş/berbi-paş yên OID-ya rêzikan hildigirin.
- `OidMap`: OID-ya navxweyî ya PostgreSQL û navbera sabît a berfirehkirinê `EXT_BASE`.

### Modela daneyan

- `Datum<'a>`: ji bo şîroveya bê-koopî metn, rêzikên bayt û nirxên hejmarî deyn digire; herwiha `Date` (roj ji destpêka Unix ve), `Time` / `TimeTz` (mîkroçirke), `Interval`, `Vector`, `Oid` û `Jsonb` dihewîne.
- `OwnedDatum`: metn, rêzikên bayt û rêzikan xwedî dike, û dikare wekî `Datum` ji nû ve were deynkirin.
- `PgInterval`: Pêşkêşkirina sê-parçeyî ya `interval`a PostgreSQLê bi mehan, rojan û mîkrosekundan, ku mehan û roj pîvanên takvîmî ne, ne wekî demên sabît.
- `RowSlice<'a>`: Rêzek ku 16 nirxan di nav `SmallVec`ekê de rasterast dihewîne.
- `BatchChunk`: Bûfereke stûnê ya firehiya sabît, bitmapa valahiyê, û `SelVec` ji bo hilbijartina rêzên çalak; `SelVec` piştgirî dide hilbijartina hemûyan û maskeya bitan.

### Dema bendê

- `TimeoutKind`: Pênc kategoriyên dema bendê—daxuyanî, tranzaksiyon, bêçalakî di nav tranzaksiyonê de, bendeya kilîdê, û bêçalakîya rûniştinê. `sqlstate` û `message` bi SQLSTATE û nivîsa peyama orîjînal a PostgreSQL 19 re têkildar in; `is_fatal` di navbera `ERROR` û `FATAL` de cudahiyê dike.
- `TimeoutCeiling`: Sînoreke hişk ku li asta rêxistinê, daneyan, an rolan tê sepandin. `strict_multi_org` nirxa bingehîn ji bo veqetandina çend rêxistanan peyda dike; `0` tê wê wateyê ku di wê astê de tu sînor tune ye. `validate_child` mîhengên asta zarokê yên ji yên dêûbavê siviktir red dike; `validate_explicit_set` hem nirxên derveyî rêjeyê hem jî `0`a eşkere red dike dema ku dêûbav ne-sifir e (ji bo mîrasgirtinê `RESET` bi kar bînin); `clamp_to` mîhengên heyî di dema xebitandinê de li gorî sînorê dêûbavê tengtir dike.
- `TimeoutCfg`: Nirxa dema bendê ya ku rûniştinê daxwaz kiriye; `0` tê wê wateyê ku nehatiye daxwazkirin û nikare sînoreke ne-sifir derbas bike.
- `EffectiveTimeout`: `resolve` nirxa herî biçûk a ne-sifir di nav çar astên daxwaza rûniştinê, rêxistin, daneyan, û rolan de hilbijêre; `lock_ttl_cap_ms` tenê ji wan sê astên dawî tê diyarkirin, bêyî sînoreke giştî ya asta pêvajoyê.
- `resolve_conn_limit`: Sînorê herî biçûk ê girêdanê yê bandorker di navbera astên rêxistinê, daneyan, û rolan de hilbijêre; `0` an nirxeke neyînî tê wê wateyê ku di wê astê de sînor tune ye an jî tê mîrasgirtin. Heke tu yek ji van sê astan sînor nedaye, `0` vedigere.
- `TimeoutBudget`: Sê komên demên dawî yên `Instant` ji bo daxuyaniyan, tranzaksiyonan, û kilîdan; `effective_deadline`, `remaining_ms`, `remaining_dur`, û `expired_kind` pêşkêş dike. Di rewşa wekheviyê de, dema bendeya kilîdê pêşî tê girtin; dema bendeya tranzaksiyonê pêşî tê nîşandan ji ber ku ew `FATAL` e.

### Çewtiyên û Amûran

- `Error`: Çewtiyên kategorîzekirî. `sqlstate` bi SQLSTATE ya PostgreSQL re têkildar e, `is_retryable` nakokiyên ku dikarin ji nû ve bên ceribandin nîşan dike, û `to_pg_diag` wan vediguherîne teşhîskareke li ser torê.
- `PgDiag`: Qadên `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` ên `ErrorResponse`a PostgreSQL v3 vediguherîne; `with_detail`, `with_hint`, `with_position`, `with_object`, û avakerên ji bo rewşên gelemperî yên çewtiyan peyda dike.
- `pg_err`: 269 sabîtên SQLSTATE û 3,603 şablonên peyamên xeletiyê ku ji PostgreSQL 19 bi `tool/pgErrSync.js` hatine çêkirin; `lookup_errmsg_sqlstate` peyaman li gorî perçeyên helbestî digercûne û SQLSTATE vedigere.
- `Result<T>`: Aliaseke encamê ku her tim `Error` bi kar tîne.
- `crc32`, `now_us`: Tomar kirina checksum û saetekî bi hûrgulîya nizm a mîkroçirkeyan.
