# anydb

`anydb` යනු anydb හි ඇතුළත් කළ එන්ජින් crate එකකි: එය ප්‍රොසෙස් එකක් ඇතුළත 「Infra/CDC/GC කොර් එකක් + N SQL වැඩ කොර්」 සකස් කර, catalog, ක්‍රියාත්මකකාරය හා TiKV ක්ලයන්ට් කෙළින්ම කැඳවා, PostgreSQL Wire කේතනය/විකේතනය පසුකර යයි.

එය ප්‍රශ්න වර්ග දෙකක් විසඳයි:

- යෙදුම් හෝ පරීක්ෂණවලට ජාල සහ ප්‍රොටෝකෝල අතිරේක වියදම් ඇති නොකර, එකම ප්‍රොසෙස් එකක් ඇතුළත සැබෑ බහු-කුලීකාරක SQL එන්ජිමක් ක්‍රියාත්මක කිරීමට අවශ්‍ය වේ;
- දැහැගැන්වුම් ප්‍රොසෙස් `anydbd` ට ප්‍රතිභායනය කළ හැකි රන්ටයිම් පදනමක් අවශ්‍ය වේ: කොර් තෝරාගැනීම, බැඳීම, කොර් අතර අසාර්ථකත්ව ප්‍රචාරණය, ගාස්තු සංස්ලේෂණය සහ සුමට වසා දැමීම සියල්ලම මෙහි එක්සත් කර ඇත.

## ඉක්මන් ආරම්භය

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // තවත් 1 Infra කොර් එකක් එක් කර, සමස්තයක් ලෙස කොර් 3ක්
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` වෙත වත්මන් ත්‍රෙඩ් එක තුළ එක ඉන්ස්ටන්ස් ස්ලොට් එකක් පමණක් ඇත. නැවත නිර්මාණය කළහොත් `Error::DuplicateInstance` ආපසු ලැබේ; පළමු ඉන්ස්ටන්ස් එක විනාශ වූ පසු නැවත නිර්මාණය කළ හැක.

## ප්‍රධාන වර්ග

- `AnyDbInstance`: Infra කොර් සහ `worker_core_cnt` වැඩ කොර් ඇති කිරීම; කොර් තෝරාගැනීම, ක්‍රමානුකූල CDC අසාර්ථකත්ව ප්‍රචාරණය, ගාස්තු සහ පාලන පෝලිම් සඳහා වගකිව යුතුය.
- `SessionHandle`: වත්මන් reactor එකට බැඳුණු `!Send` ඇතුළත් SQL හැන්ඩ්ල් එකකි. ප්‍රකාශ `anydb_parser -> anydb_plan -> anydb_exec` හරහා ක්‍රියාත්මක වන අතර, වර්ථමාන වගන්ති `anydb_sysview` මඟින් සංයෝජනය කෙරේ, `EXPLAIN` `anydb_gen` මඟින් රෙන්ඩර් කෙරේ; බහු-වගන්ති JOIN, `WHERE`, සමුච්චය, වින්ඩෝ ශ්‍රිත, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, ප්‍රකාශිත ගනුදෙනු සහ විස්තාරිත ප්‍රොටෝකෝල පරාමිති සඳහා සහාය දක්වයි.
- `PgTenantAuth`: `TenantPlane` මත පදනම් වූ ප්‍රවේශ විශ්ලේෂණය සහ සම්බන්ධතා පිළිගැනීම; TLS SNI, `tenant` පරාමිතිය, `user@tenant`, ඩිෆෝල්ට් කුලීකාරකය යන අනුපිළිවෙළට මාර්ගගත කර, `SYS_CONN_LEASE` හරහා කුලීකාරක/දත්ත සමුදා/භූමිකා යන ත්‍රී-තලයේ සම්බන්ධතා සංඛ්‍යා උපරිම සීමා ක්‍රියාත්මක කරයි.
- `EmbedSqlSession`: `SqlSessionSpi` ක්‍රියාත්මක කර, `pg/server` වෙත PG Wire සම්බන්ධතාවල කෙළින්ම ක්‍රියාත්මක වීමට සපයයි.
- `EmbedReplBackend`: `pg/repl` හි `ReplBackend` ක්‍රියාත්මක කරයි; ස්ලොට් සහ ස්නැප්ෂොට් මට්ටම් උත්සාහී Percolator ගනුදෙනු මඟින් පරමාණුක compare-and-put ක්‍රියාවලියක් හරහා කළමනාකරණය කෙරේ. වෙනස්කම් ප්‍රවාහය එකම keyspace එකේ CDC එකෙන් ලැබේ.
- `UsageFlushMsg`: `Copy` ගාස්තු කැබලිකරණයක්; `hio::chan` හරහා වැඩ කොර්වලින් Infra කොර් වෙත යවයි.

## විශේෂාංග පාලනය

`pg` විශේෂාංගය සම්පූර්ණ SQL ක්‍රියාත්මක කිරීමේ දාමය, Tier-2, පූර්ණ-පෙළ සෙවීම සහ කොටස්කරණ හැකියාවන් සක්‍රිය කර, `sql/*`, `anydb_fts`, `anydb_partition` වැනි රඳාපැවැත්මුන්ද ඇදගනී; `mariadb`, `oracle`, `valkey` වර්තමානයේ තමන්ට අදාළ `EngineModuleSpi` විස්තරකරු පමණක් ලියාපදිංචි කරන අතර SQL ස්ටැක් එක ඇතුළත් නොකරයි.

PostgreSQL නොවන එන්ජිමක් පමණක් අවශ්‍ය නම් `--no-default-features --features valkey` (හෝ `mariadb`, `oracle`) භාවිත කළ හැක: ඇතුළත් කිරීමේ තට්ටුවෙන් විනිවිද යන්නේ සැකසුම්, මොඩියුල් විස්තර, රන්ටයිම් මැනිත්ක සහ ගාස්තු කැබලිකරණය පමණි; `AnyDbInstance`, `EmbedSqlSession` වැනි SQL වර්ග පරිවර්තනයට ඇතුළත් නොවේ.

## සැකසුම්

`AnyDbConfig` මඟින් keyspace, කොර් තෝරාගැනීම, work_mem, TiKV 9 පිරිපහදු, gRPC සම්පීඩනය, AutoID කැෂ්, TLS, ගාස්තු ලිවීම සහ ශීත තට්ටු ස්ථානගතකරණය ආවරණය කරයි. `pd_endpoint_li` හිස් නම් ප්‍රොසෙස් ඇතුළත තීරණාත්මක mock ක්ලස්ටරයක් භාවිත කරයි; හිස් නොවන්නේ නම් PD වෙත සම්බන්ධ වී keyspace විශ්ලේෂණය හෝ නිර්මාණය කර, store සොයාගෙන සැබෑ TiKV ක්ලයන්ට් එකක් ස්ථාපිත කරයි.

`tls_mode_explicit` මඟින් මෝඩය පරිපාලකයා විසින් ප්‍රකාශිතව සඳහන් කර ඇත්ද යන්න සටහන් කරයි: සහතික සම්පූර්ණ වන විට අනුමාන කළ මෝඩය පමණක් `allow` දක්වා ඉහළ නංවනු ලබන අතර, ප්‍රකාශිත `disabled` වෙනස් නොවී පවතී. `auto_create_keyspace` මඟින් keyspace නොමැති විට එය නිර්මාණය කළ යුතුද යන්න පාලනය කරයි.

ප්‍රධාන සීමා:

- `default_tenant_timeout` යනු `CREATE TENANT` හි නිර්මාණ කාල සඳහා ආකෘතියක් පමණි; ඩිෆෝල්ට් `0` යනු සීමාවක් නැති බවයි; ක්‍රියාත්මක වීමේදී කිසිදු සමස්ත කාලසීමා උපරිමයක් නැත.
- සැෂන් කාලසීමා කුලීකාරක, දත්ත සමුදා, භූමිකා සහ සැෂන් යන සත්‍රී-තලයෙන් ශුන්‍ය නොවන අවම අගය ගනී. `SET ... = 0` හෝ අතිවිශාල අගයක් යොදාගත්තද ඉහළ තට්ටුවේ ශුන්‍ය නොවන උපරිමය ඉක්මවා යා නොහැක.
- `autoid` හි ඩිෆෝල්ට් අගයන් `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096` වේ.
- `cold_store` හි ඩිෆෝල්ට් අගය `None` වේ.

## ප්‍රකාශ ක්‍රියාත්මක කිරීමේ අර්ථවිද්‍යාව

- එක `SimpleQuery` එකකට ප්‍රකාශ කිහිපයක් ඇතුළත් කළ හැක: `execute_simple` විශ්ලේෂකය සපයන ප්‍රකාශ සීමාවන් අනුව එකින් එක ක්‍රියාත්මක කර, සෑම ප්‍රකාශයක ප්‍රතිදානය ආපසු ලබා දෙන අතර, පළමු අසාර්ථකත්වයේදී නවත්වයි. ප්‍රකාශිත ගනුදෙනුවක් ඇතුළත සිදුවන අසාර්ථකත්වයක් වර්තමාන ගනුදෙනුව රෝල්බැක් කර `Failed` තත්ත්වයට ගෙන යයි. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` වර්තමාන ගනුදෙනුව ඇතුළත සේව්පොයින්ට් ගැඹුර පවත්වා ගනී; ගනුදෙනුවෙන් පිටත භාවිත කළහොත් `25P01` ආපසු ලැබේ. `BEGIN ISOLATION LEVEL ...` ඉල්ලා සිටින පරිදි වෙන්කරවීමේ මට්ටමක් සහිත ගනුදෙනුවක් ආරම්භ කරයි. serializable ගනුදෙනුවල ලිවීමේ ආනතිය කොමිට් වීමේදී ප්‍රඩිකේට් පරීක්ෂාවක් මඟින් ප්‍රතික්ෂේප කර `40001` ආපසු ලබා දේ.
- අත්හිටුවා තැබූ Portal එකක් පළමු `Execute` විට සියලු පේළි ස්ථිර කර කැෂ් කරයි; ඉන්පසු `Execute` ක්‍රියා කිරීම්වලදී ඉස්තරංගය අනුව කැබලි පමණක් ලබාගන්නා අතර DML නැවත ක්‍රියාත්මක නොකරයි. කාලසීමා පරීක්ෂාව බැඳීමට පෙර සිදු කෙරේ.
- දත්ත වෙනස් කරන CTE පළමුව `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` ක්‍රියාත්මක කර, ආපසු ලැබෙන පේළි `VALUES` සම්බන්ධතාවක් ලෙස ස්ථිර කරන අතර ඉන්පසු ප්‍රධාන ප්‍රකාශය ක්‍රියාත්මක කරයි; `RETURNING` නොමැති වෙනස්කම් CTE සඳහා සහාය නැත. අනන්‍ය ගනුදෙනුවක් යටතේ සමස්ත ප්‍රකාශය එකම ගනුදෙනුවක් ඇතුළත කොමිට් කෙරේ.
- SQL කර්සර `DECLARE ... CURSOR FOR` මගින් ගනුදෙනුවක් තුළ ද්‍රව්‍යකරණය වේ; `FETCH`/`MOVE` මගින් `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` සහ `BACKWARD` සඳහා සහාය දක්වයි; `CLOSE` මගින් තනි හෝ සියලුම කර්සර වසා දමයි; commit හෝ rollback වන විට රඳවා නොගන්නා කර්සර වසා දමන අතර, `WITH HOLD` මගින් `0A000` ලබා දෙයි.
- `now()`, `current_timestamp` වැනි statement time එකම ප්‍රකාශයේ සියලු පේළි සහ ප්‍රකාශන අතර සමානව පවතී.
- `RETURNING` රහිත DML තවමත් සැබවින්ම බලපෑ පේළි ගණන අනුව `INSERT 0 N`, `UPDATE N`, `DELETE N` ජනනය කරයි.
- `ON CONFLICT DO UPDATE` මගින් ගැටුම් පේළියෙන් ආරම්භ වී `SET` තීරු පමණක් නැවත ලියයි; `EXCLUDED` සහ ඉලක්ක වගුවේ තීරු ප්‍රකාශනවල එකට සහභාගී විය හැක; `anydb.on_conflict_defer_autoid` සක්‍රීය කළ විට, ප්‍රථමයෙන් ප්‍රාථමික යතුර සහ අද්විතීය සූචියේ ගැටුම් සොයා, පසුව AutoID වෙන් කරයි; ලිවීම අසාර්ථක වුවහොත් අවසන් වෙන් කිරීම ආපසු හරවයි. එකම විධානය තුළ දෙවන වතාවට එකම ගැටුම් ඉලක්කයට හසු වුවහොත් `21000` ලබා දෙයි; `DO UPDATE`, `DO SELECT` සහ `MERGE` එක් එක්කට PostgreSQL හි මුල් පෙළෙහි ඉඟිය අඩංගු වේ.

## Tier-2 හැකියාව

`SessionHandle` මගින් planner ට පෙර විස්තාරිත ප්‍රකාශ කට්ටලයක් හසුරුවයි:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` සහ පරාමිති රහිත `SELECT func()` `anydb_plpgsql` මගින් සම්පාදනය කර ක්‍රියාත්මක කරයි. වත්මන් host එක මගින් පාලන ප්‍රවාහය, පැවරීම්, `RAISE` සහ ප්‍රකාශන පමණක් ක්‍රියාත්මක කරයි; function body තුළ කාවැද්දූ SQL මගින් `0A000` ලබා දෙයි.
- `CREATE TRIGGER` / `DROP TRIGGER` මගින් `anydb_trigger` හි විස්තරකරණ ලියාපදිංචි කරයි; `INSERT`/`UPDATE`/`DELETE` සිදුවීම අනුව එක් එක් වර ප්‍රකාශන-මට්ටමේ `BEFORE`/`AFTER` ට්‍රිගරයක් පෙර/පසුව ක්‍රියාත්මක කරයි; සරල විමසුම් සහ දීර්ඝිත විමසුම් ප්‍රොටොකෝල එකම ට්‍රිගර් මාර්ගය භාවිත කරයි, පේළි-මට්ටමේ සහ transition table ට්‍රිගර් සඳහා තවමත් executor පේළි පයිප්ලයින් අවශ්‍ය වේ.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` මගින් `anydb_partition` නාමාවලියක් සාදයි, `partition_for(table, key)` මගින් ගැළපෙන භෞතික කොටස ලබා දෙයි.
- `to_tsvector(...) @@ to_tsquery(...)` `anydb_fts` මගින් සෘජුවම ඇගයේ, පරාමිතීන් ඉහළ මට්ටමේ කොමා අනුව වෙන් වේ, තන්තු තුළ ඇති කොමා වෙන් නොවේ; `LISTEN`/`UNLISTEN`/`NOTIFY` එන්ජිම තුළ ඇති සැසි අසන්නා ලැයිස්තුව හරහා බෙදාහරියි, `take_notification_li()` මගින් බෙදාහැරීම ලබා ගනී. `NOTIFY` ගනුදෙනුව commit වන විට පමණක් බෙදාහරියි, rollback හෝ ප්‍රකාශය අසාර්ථක වීමේදී තාවකාලිකව ගබඩා කළ අයිතම ඉවතලයි. `rls_visible(table, cmd, ...)` `RlsPolicy`/`RlsPlan` භාවිතයෙන් පේළි දෘශ්‍යතාව තීරණය කරයි.

## ටොපොලොජිය සහ වසා දැමීම

`new()` මගින් `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` හරහා core තෝරයි; `pin_cpu_li` හිස් නොවන විට `Placement::PinList` භාවිත කරයි. සීමිත කන්ටේනරයක් CPU bind කිරීම ප්‍රතික්ෂේප කරන විට තෝරාගත් core රඳවා ගෙන පැහැදිලි අවවාදයක් එක් වරක් සටහන් කරයි.

`run_topology()` මගින් `hio::run_each` භාවිතයෙන් සැබෑ bound thread `N + 1` ක් ආරම්භ කරයි: සෑම thread එකක් තුළම `pin_verify` කැඳවයි, Infra core මගින් සෑම worker core එකකම `CoreState` එකතු කරයි, `ChangeWatcher` වෙන් කළ ලබන්නා endpoint එක අදාළ worker core වෙත භාර දෙයි, බිල්කරණ slices compact කරයි, සහ සැබෑ cluster මත GC ආරක්ෂිත ලක්ෂ්‍ය ඉදිරියට ගෙන යයි. worker core එකක් තමන්ගේම එන්ජිමක් ගොඩනගා අමතන්නා සපයන කාර්ය චක්‍රය ධාවනය කරයි.

Infra core මගින් අනුපිළිවෙල catalog CDC පයිප්ලයින්, GC සම්බන්ධීකරණය සහ බිල්කරණ compact කිරීම තනිවම හිමි කරගනී; worker core අතර ලියන-හැකි ව්‍යාපාරික තත්ත්වය බෙදා නොගනී. `CdcPipeline` මගින් commit කළ වෙනස්කම් සංයුක්ත `InvalidationKey` ලෙස ප්‍රක්ෂේපණය කරයි, `ChangeWatcher` මගින් commit අනුපිළිවෙලට සෑම worker core එකකම catalog, tenant, AutoID සහ partition invalidation handler වෙත බෙදාහරියි; worker core ring queue පිරී ගිය විට එක් සම්පූර්ණ invalidation එකකට ඒකාබද්ධ කර, ප්‍රකෘති වූ පසු නැවත බෙදාහරියි, නිහඬව පැකට් නොඅහිමි කරයි. Embedded single-threaded assembly සහ `run_topology` එකම `ChangeWatcher` endpoint කට්ටලය භාවිත කරයි.

Singleton slot එක process-මට්ටමේ atomic flag එකකි: එකම process එකේ දෙවන instance එක `Error::DuplicateInstance` ලබා දෙයි, පළමු instance එක destruct වූ පසු නිදහස් වේ. `shutdown()` මගින් වැඩ ලබා ගැනීම නවත්වා එම flag එක නිදහස් කරයි; ඉතිරි වූ handle නිපදවන්නේ නැත.
