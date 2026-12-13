# anydb_pg_repl

සම්මත PostgreSQL 19 සහ TiKV අතර ද්විමාර්ගී තාර්කික පිටපත්කරණය.

පිටවන දිශාව TiKV CDC වර්ගය `pgoutput` v1–v4 බවට පරිවර්තනය කරයි; වෙනස් නොකළ PostgreSQL 19 උපාංශික පදනමකට `anydb` මත කෙළින්ම `CREATE SUBSCRIPTION` ක්‍රියාත්මක කළ හැක.

ඇතුළුවන දිශාව සම්මත ප්‍රධාන පදනමෙන් දත්ත පරිභෝජනය කරමින්, වෙනස් නොවූ TOAST තීරු ආරක්ෂා කරයි; සෑම ලේඛනයකටම ලකුණු තබා, පිටවන CDC විසින් එම ලේඛන ප්‍රධාන පදනමට නැවත යැවීම වැළැක්වේ.

## පිටවන දිශාව

`LsnTsoCodec` විසින් TiKV භාරදීමේ කාල මුද්දරයක් PostgreSQL ස්ථාන තුනකට සම්බන්ධ කරයි:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

මෙම සම්බන්ධීකරණය TSO හි පහළ බිටු 59 තුළ සම්පූර්ණ ක්‍රමවේගයක් සකසයි. ආරම්භයේදී `assert_commit_ts` භාවිතයෙන් කාලපරාසයෙන් පිටත කාල මුද්දර ප්‍රතික්ෂේප කරයි.

`PrimaryKeepalive.wal_end` අගය `(min_unflushed_commit_ts - 1) << 1` ඉක්මවන්නේ නැත; හෘදස්පන්දන සංදේශ විසින් තවමත් උපාංශික පදනමට ළඟා නොවූ ගනුදෙනු තහවුරු නොකරයි.

`ReplHandlerSpi` විසින් `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` සහ `START_REPLICATION ... LOGICAL` සැකසුම් සැකසේ. `systemid` වශයෙන් `hash64(pd_cluster_id, keyspace_id)` ගන්නා අතර PD හඳුනාගැනීම් තොරතුරු අනාවරණය නොකරයි.

`START_REPLICATION` හි `streaming`, `two_phase` සහ `messages` විකල්ප කිසිව් වෙනස් නොකර `StreamSetup` තුළට ඇතුළු කර ප්‍රවාහයට නිකුත් කරයි. `streaming` සඳහා `proto_version` අවම වශයෙන් 2 විය යුතුය; `two_phase` සඳහා අවම වශයෙන් 3 විය යුතු අතර ස්ලොට් නිර්මාණය කරන විට `two_phase` සක්‍රිය විය යුතුය. එසේ නොවුවහොත් ප්‍රොටෝකෝල දෝෂයක් ආපසු ලැබේ.

ස්ලොට් තත්ත්වය `SYS_REPL_SLOT` තුළ ලේඛනය කරන අතර, කුලී කාලයේ epoch එක නිරන්තරයෙන් වැඩි වේ. ලබාගැනීම, තහවුරු කිරීම සහ නිදහස් කිරීම සියල්ල කියවා ඇති පේළි මත compare-and-put ලේඛන වේ; වර්කර් දෙකකට එකම epoch එකක් එකවර දිනාගත නොහැක. පැරණි වර්කරයට `LeaseFenced` ලැබෙන අතර, එය තහවුරු කළ ස්ථානය ආවරණය නොකරයි. සෑම `StandbyStatusUpdate` එකකදීම `confirmed_commit_ts - 1` භාවිතයෙන් PD හි `SetGCBarrier` ක්‍රියාවලිය කැඳවා GC Barrier එකක් ස්ථාපනය කරයි; එය keyspace පූර්වපදය සහිත `anydb_ks{id}_slot_{id}` ලෙස හඳුන්වයි.

`SYS_REPL_SNAPSHOT` විසින් ක්ලස්ටර් මට්ටමෙන් `SNAPSHOT 'export' | 'use' | 'nothing'` පිළිබඳ සටහන් සුරකින අතර, ඕනෑම කෝරයක `tablesync` වර්කරයකට එකම `snapshot_ts` එක කියවාගත හැක. ස්නැප්ෂොට් එක්ස්පෝට් කරන විට PD සේවාවේ ආරක්ෂිත ලක්ෂ්‍යයක්ද ලියාපදිංචි කරයි; එමඟින් මුල් `COPY` ක්‍රියාවලිය සම්පූර්ණ වීමට පෙර දත්ත GC විසින් ඉවත් කිරීම වැළැක්වේ.

## ෆ්‍රේම්

`ResolvedHeap` දත්ත ප්‍රවාහය සහ `SYS_META_OBJ` / `SYS_DDL_JOB` සිදුවීම් `(commit_ts, start_ts)` අනුව එක් ක්‍රමවේගීය පේළියක් බවට ඒකාබද්ධ කරයි.

- A මෝස්තරයේ `TRUNCATE` ක්‍රියාව ස්වයං භාරදීමේ කාල මුද්දරයෙන් `Truncate ('T')` සංදේශයක් යවයි; එයට වාක්‍යයේ `CASCADE` සහ `RESTART IDENTITY` විකල්ප බිටු ඇතුළත් කරයි. අවසන් වූ පැරණි පරිධිය ලියාපදිංචි කර, `old_scope_id` හි ප්‍රමාදිත ඉවත් කිරීමේ යතුරු අවහිර කරයි.
- විස්තාරණ වර්ග (`i8..u128`, `vector`) ඒවායේ පළමු `Relation ('R')` පේළියට යොමු කිරීමට පෙර `Type ('Y')` සංදේශයක් යවයි.
- `Relation` විසින් `0x01` ප්‍රධාන යතුරු සංඥාව පමණක් සකසයි; `NOT NULL` සහ ඩිෆෝල්ට් අගයන් උපාංශික පදනමේ නිරුපණය මඟින් සපයයි.
- සීතල අඩුපාඩුවක් ඇති `OldValue` එක `commit_ts - 1` වෙත පසුපසට සෙවීමක් කරයි; එවිටත් නොමැති නම් දෝෂයක් ලබා දෙන අතර, යාවත්කාලීන කිරීමක් කිසිදා ඇතුළත් කිරීමක් ලෙස සලකන්නේ නැත.
- v4 අත්හිටුවීම් සටහන්වල බයිට් 24ක `abort_lsn` / `abort_time` ඇතුළත් වේ.
- ගනුදෙනු පේළි අනුව නිෂ්පාදනය කරන අතර, සෑම පේළියක් අතර යවන කඳුළු පිටුගා දමයි. එක් ප්‍රවාහයක් වැඩිම වශයෙන් MiB 64ක් (`ReplConfig::max_buffer_len`) ක්ෂණිකව ගබඩා කරයි.

## ඇතුළුවන දිශාව

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

`SslMode` විසින් `disable`, `allow`, `prefer`, `require`, `verify-ca` සහ `verify-full` පිළිගනී.

`PgReplSubscriber` විසින් `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, මුල් `COPY` සහ `START_REPLICATION ... (origin 'none', proto_version '4')` ක්‍රමානුකූලව ක්‍රියාත්මක කරයි. `applied_lsn` අගය අවසන් ලෙස තැබූ භාරදීමේ ස්ථානය ලබා දෙන අතර, කැඳවුම්කරු එය ස්ථිරව ගබඩා කර නැවත සම්බන්ධ වීමෙන් පසු `resume_from` හරහා යැවිය හැක.

`InboundState` විසින් ලැබෙන සංදේශ `InboundSink` තුළට යොදයි. `Origin` විසින් නවතම උඩුහැරි සම්භවයේ ස්ථානය සටහන් කර පරිභෝජනය කරයි; `Message` පරිභෝජනය කළද තත්ත්වය වෙනස් නොකරයි. `BeginPrepare` විසින් ද්විපියවර ගනුදෙනුවක් ආරම්භ කර, `Prepare` විසින් එය `InboundSink::prepare` වෙත භාර දෙයි. `'u'` තීරුවක් හමු වූ විට පළමුව TiKV හි වත්මන් පේළිය කියවා, ඉන්පසු මුල් අගය නැවත ලියයි; කිසිදා `NULL` ලෙස ලියන්නේ නැත.

තැබීමේ හුක් එකට `session_replication_role = replica` ද එකවර ලැබේ. එවිට එන්ජිම සෑම ගනුදෙනුවකටම `REPL_INBOUND_SOURCE = 1` ලකුණු තබයි; පිටවන `filter_loop` සමඟ එක්ව ද්විමාර්ගී ශුන්‍ය-පරිචක්‍ර පද්ධතියක් සකසයි.

## පසුබිම් සීමා

`ReplBackend` යනු තනි ගබඩා ගිවිසුමයි. සැකසුම් මට්ටම keyspace පාරිභෝගිකයන්, නිරුපණ කැෂ් සහ PD පාරිභෝගිකයන් භාවිතයෙන් එය ක්‍රියාත්මක කරයි; `pg/repl` පද්ධතිය `pg/server` යටතේ පිහිටි අතර `pg/spi` මත පමණක් රඳා පවතී.

`PgReplService` විසින් `ReplHandlerSpi` ක්‍රියාත්මක කරයි. සම්බන්ධතාව තවමත් සේවාපැත්තේ තබාගන්නා අතර, එය PostgreSQL 19 `tablesync` අවශ්‍යතා අනුව SQL සහ පිටපත්කරණ නියෝග මිශ්‍රව මාර්ගගත කරයි.

## සීමා

- භෞතික පිටපත්කරණ නියෝග (`BASE_BACKUP`, `UPLOAD_MANIFEST`) ප්‍රතික්ෂේප කරන්න.
- `REPLICA IDENTITY NOTHING` සක්‍රිය කර ඇති වගන්තිවල `DELETE` ක්‍රියාව ප්‍රතික්ෂේප වේ: `pgoutput` විසින් යතුරු ටපලයක් සපයා නොහැක.
- `prefer` පළමුව TLS භාවිතා කරයි; සේවාදායකය විසින් TLS උප්‍රාප්ත කිරීම ප්‍රතික්ෂේප කළ විට පමණක් අසුරක්ෂිත පෙළට ආපසු හැරේ; `allow` පළමුව අසුරක්ෂිත පෙළ භාවිතා කරයි; සේවාදායකය විසින් අසුරක්ෂිත පෙළ ප්‍රතික්ෂේප කළ විට TLS භාවිතයෙන් නැවත උත්සාහ කරයි. සත්‍යාපනය අසාර්ථක වූ විට නැවත උත්සාහ නොකෙරේ.
- එන්ජිම සහ පසුපැත්ත වෙන් කර ඇත; TiKV ඇඩැප්ටරය සහ PostgreSQL 19 කොන්ටේනරය අතර අන්තයෙන් අන්තයට පරීක්ෂණය ඉදිරිපත් කිරීම සහ ඒකාබද්ධන මට්ටමට අයත් වේ.
