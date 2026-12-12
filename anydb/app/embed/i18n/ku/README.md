# anydb

`anydb` کرایتی ئەنجەمی مۆتۆری anydb-یە: لەناو پرۆسەکەدا «کەرەیەکی Infra/CDC/GC + N کەری کار SQL» کۆدەکاتەوە، بە ڕاستەوخۆیەوە catalog، جێبەجێکەر و کڕیانتی TiKVی پەیوەست دەکات، و کۆد/دەکۆدی PostgreSQL Wire فڕێدەداتەوە.

دوو جۆر کێشەی ڕەسوا دەکات:

- ئەپڵیکەیشن یان تاقیکردنەوە پێویستە engine-ی ڕاستەقینەی SQLی چەند تەنانتەکی لەناو هەمان پرۆسەدا بخەنە کار، بەبێ بارگەی شبکه و پرۆتۆکۆل؛
- دایمۆنی `anydbd` پێویستی بە بنکەیەکی جێبەخشین بۆ کارکردن هەیە: هەڵبژاردنی کەرە، بایندینگ، گەیاندنی بێکارکردنی نێوانکەری، کۆکردنەوەی هەژمارکردن و وستانی نەرم هەموو لێرە کۆدەکرێنەوە.

## دەستپێکی خێرا

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // 1 کەرەی Infraی زیاتر، بە کۆمەڵ 3 کەرە
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` تەنیا یەک خانەی نموونە لەسەر تڕیادەیی ئێستای هەیە. دروستکردنی دووبارە `Error::DuplicateInstance` دەگەڕێنێتەوە، و دوای ڕاکردنی یەکەمین نموونە دەکرێتەوە دووبارە دروست بکرێت.

## جۆرە بنەڕەتییەکان

- `AnyDbInstance`: خاوەنی کەری Infra و `worker_core_cnt` کەری کارە؛ بەرپرسایە لە هەڵبژاردنی کەرە، گەیاندنی بێکارکردنی CDCی ڕیزبەند، هەژمارکردن و ڕیزی کۆنترۆڵ.
- `SessionHandle`: هەندەی SQLی ئەنجومی `!Send`ـە، بایندکراو بە ڕیئاکتەرەکەی ئێستا. ڕاوێژەکان بە `anydb_parser -> anydb_plan -> anydb_exec` جێبەجێ دەکرێن، خولە بێنەرەکان لەلایەن `anydb_sysview`ەوە کۆدەکرێنەوە، `EXPLAIN` لەلایەن `anydb_gen`ەوە ڕوون دەکرێتەوە؛ پشتگیری JOINی چەند خولەکە، `WHERE`، کۆکرنەوە، فنگکشنی پەنجەرە، `ORDER BY`، `MERGE`، `COPY ... TO`، `UPDATE`، `DELETE`، `ON CONFLICT`، ترازنسکشنی ڕوون و پارامەتری پرۆتۆکۆڵی بەرگە دەکات.
- `PgTenantAuth`: شیکردنەوەی چوونەژوورەوە و ڕێگەدان بە پەیوەندی لەسەر بنەما `TenantPlane`، بە ڕیزی TLS SNI، پارامەتری `tenant`، `user@tenant`، تەنانتی بنەڕەت؛ و بە `SYS_CONN_LEASE` لەسەر سێ قۆناخی تەنانت/بنکەداتای/ڕۆڵ سەنورەی ژمارەی پەیوەندی جێبەجێ دەکات.
- `EmbedSqlSession`: `SqlSessionSpi` جێبەجێ دەکات، بۆ ئەوەی `pg/server` لەسەر پەیوەندیی PG Wire بە ڕاستەوخۆیەوە ڕایبکات.
- `EmbedReplBackend`: `ReplBackend`ی `pg/repl` جێبەجێ دەکات؛ خانە و ئاستی snapshot بە ترازنسکشنی ئومێدکاری Percolator بە شێوەیەکی تۆکمە compare-and-put دەکرێن، و ڕووی گۆڕانکاری لە CDCی هەمان keyspaceەوە دێت.
- `UsageFlushMsg`: پلەی هەژمارکردنی `Copy`ـە، لە کەری کارەوە بۆ کەری Infra بە `hio::chan` دەنێردرێت.

## ڕەوانەکردنی تایبەتی

تایبەتی `pg` زنجیرەی جێبەجێکردنی تەواوی SQL، Tier-2، گەڕان بەدوای دەقی تەواو و توانای بەشکردن چالاک دەکات، و پێوابووەکانی `sql/*`، `anydb_fts`، `anydb_partition` وەرگرتووە؛ `mariadb`، `oracle`، `valkey` ئێستا تەنیا وەسفنامەی `EngineModuleSpi`ی خۆیان تۆمار دەکەن و ستۆکی SQL نایەنێن.

کاتێک تەنیا engineی نە-PostgreSQL پێویستە دەتوانرێت `--no-default-features --features valkey` (یان `mariadb`، `oracle`) بەکاربهێنیت: قاتی ئەنجومی تەنیا ڕێکخستن، وەسفنامەی مۆدوول، ئامارە کارکردنەکان و پلەی هەژمارکردن دەردەخات، جۆرەکانی SQL وەک `AnyDbInstance`، `EmbedSqlSession` بەشدار ناکەون لە کۆمپایلکردن.

## ڕێکخستن

`AnyDbConfig` لەسەر keyspace، هەڵبژاردنی کەرە، work_mem، تەواوکردنی 9ی TiKV، پەراوزانی gRPC، کشاوی AutoID، TLS، شووژینەوەی هەژمارکردن و شوێنپێدانی قاتی سارد ڕوودەکات. کاتێک `pd_endpoint_li` بەتاڵە کلاستەری mockی دایەکی پرۆسەکە بەکاردێت؛ کاتێک هەڵگیراوە PD پەیوەندیکردن، keyspace شیکردنەوەیان دروستکردن، store گەڕان و دروستکردنی کڕیانتی ڕاستەقینەی TiKV.

`tls_mode_explicit` تۆمار دەکات کە ئامێر بە ڕوونی لەلایەن ڕووکەرەوە دیاری کراوە: تەنیا ئامێری شیکراوەوە کاتێک گەشەکان تەواون بە `allow` بەرز دەکرێتەوە، `disabled`ی ڕوون بەبێ گۆڕان دەمێنێتەوە. `auto_create_keyspace` کۆنترۆڵ دەکات کاتێک keyspace لەناوچووبێت دروست بکرێت یان نا.

قەداوە بنەڕەتییەکان:

- `default_tenant_timeout` تەنیا شیماکەی ماوەی دروستکردن بۆ `CREATE TENANT`ـە، بنەڕەت `0` بە ڕوونی ناکرەوە؛ لە ماوەی کارکردن هیچ سەنورەیەکی سەختی تەواوی نییە.
- تەنەنەی سێشەن لەسەر چوار قاتی تەنانت، بنکەداتای، ڕۆڵ و سێشەن کەمترین ژمارەی نە-سفر وەرگیراوە، `SET ... = 0` یان ژمارەی زۆر گەورە ناتوانن سەنورەی نە-سفری قاتی سەرەوە بشکێنن.
- بنەڕەتی `autoid`: `max_entry = 65536`، `ttl_ms = 60000`، `min_step = 8`، `max_step = 32768`، `max_step_i32 = 4096`.
- بنەڕەتی `cold_store` `None`ـە.

## مانای جێبەجێکردنی ڕاوێژ

- `SimpleQuery`یەک دەکرێت چەند ڕاوێژێک پێبگرێت: `execute_simple` بەپێی سنوورە ڕاوێژییەکانی شیکەرەوە یەک بە یەک جێبەجێ دەکات، دەرچەی هەر ڕاوێژێک دەگەڕێنێتەوە و لە یەکەم دۆڕانەوە وادەگرێت. دۆڕانە لەناو ترازنسکشنی ڕووندا ترازنسکشنی ئێستا دەگەڕێنێتەوە و بۆ دۆخی `Failed` دەچێت. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` قووڵایی پاشەکەوتی لەناو ترازنسکشنی ئێستامانە دەپارێزن، بەکارهێنان لەدوای ترازنسکشن `25P01` دەگەڕێنێتەوە؛ `BEGIN ISOLATION LEVEL ...` ترازنسکشن بە ئاستی جیابوونەوەی داواکراو دەکاتەوە، تەقەڵاوبوونی نووسینی ترازنسکشنی سیریالیزە لەکاتی ژمێردندا لەلایەن پشکینی پێوەرەوە بەرەوام دەکرێت و `40001` دەگەڕێتەوە.
- Portalی چاوەڕوان لە یەکەم `Execute`ـدا هەموو ڕیزەکان مەدەنی دەکات و لە کشاوە دەگرتن؛ `Execute`ـی دواتر تەنیا بەپێی جیاوازی پلەی دەشکێنێت، DML دووبارە ناکاتەوە. تەنەنە لەپێش بایندینگەوە پشکێنراوە.
- CTEی گۆڕانکاری داتایە یەکەم `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` جێبەجێ دەکات، ڕیزە گەڕاوێنەکان وەک ڕاستی `VALUES` مەدەنی دەکات و دواتر ڕاوێژە سەرەکی جێبەجێ دەکات؛ CTEی گۆڕانکاری بەبێ `RETURNING` پشتگیری ناکرێت. لە ترازنسکشنی نادیاردا ڕاوێژە تەواو لەناو ترازنسکشنیەکی هەماندا وەرگیراوە.
- Cursorên SQL di nav transaksiyonê de bi `DECLARE ... CURSOR FOR` tên materyalkirin; `FETCH`/`MOVE` piştgirî didin `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` û `BACKWARD`; `CLOSE` cursorê takekesî an hemûyan digire; dema commit an rollback, cursorên ne-xwedî tên girtin; `WITH HOLD` `0A000` vedigere.
- Demên daxuyaniyên wekî `now()` û `current_timestamp` di nav hemû rêzan û îfadeyên heman daxuyaniyê de yekgirtî dimînin.
- DML-ya bê `RETURNING` hîn jî li gorî hejmara rastîn a rêzên bandorkirî `INSERT 0 N`, `UPDATE N` û `DELETE N` çêdike.
- `ON CONFLICT DO UPDATE` ji rêza nakokiyê dest pê dike û tenê stûnên `SET` sererast dike; `EXCLUDED` û stûnên tabloya armancê dikarin di heman demê de beşdarî îfadeyê bibin; dema `anydb.on_conflict_defer_autoid` tê çalak kirin, pêşî nakokiyên kilîta sereke û indeksên yekta tên tespîtkirin, paşê AutoID tê veqetandin; heke nivîsandin têk biçe, veqetandina dawî tê paşvebirin. Di heman fermanê de, dîtiya duyem a heman armanca nakokiyê `21000` vedigere; `DO UPDATE`, `DO SELECT` û `MERGE` her yek bi peyama orîjînal a PostgreSQL re tên pêşkêşkirin.

## Şiyana Tier-2

`SessionHandle` berî planner komek daxuyaniyên berfirehkirî pêk tîne:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` û `SELECT func()` ya bê parametre bi `anydb_plpgsql` tên kompîlkirin û pêkanîn. Hostê heyî tenê herikîna kontrolê, dayîna nirxan, `RAISE` û îfadeyan pêk tîne; SQL-ya di nav laşê fonksiyonê de veşartî `0A000` vedigere.
- `CREATE TRIGGER` / `DROP TRIGGER` deskriptorên `anydb_trigger` tomar dike; berî û piştî `INSERT`/`UPDATE`/`DELETE`, li gorî bûyerê her car carek triggerên asta daxuyaniyê yên `BEFORE`/`AFTER` tên xebitandin. Protokola daxuyaniyên hêsan û berfirehkirî heman rêya triggeran dişopînin; triggerên asta rêzê û transition table hîn jî pêdivî bi pipeline-a rêzan a executor hene.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` peldanka `anydb_partition` ava dike, û `partition_for(table, key)` partitiona fîzîkî ya têkildar vedigere.
- `to_tsvector(...) @@ to_tsquery(...)` rasterast ji aliyê `anydb_fts` ve tê nirxandin; parametre li gorî koma lûtkeyê tên parçekirin, lê koma di nav stringan de nayê veqetandin; `LISTEN`/`UNLISTEN`/`NOTIFY` bi rêya tabloya guhdarîkirina sessionê ya di hundirê engineê de tên belavkirin, û `take_notification_li()` wan derdixe û radigihîne. `NOTIFY` tenê dema commita transaksiyonê tê radigihandin; di rollback an têkçûna daxuyaniyê de, hêmanên demkî tên avêtin. `rls_visible(table, cmd, ...)` bi `RlsPolicy`/`RlsPlan` dîtinbarbûna rêzan diyar dike.

## Topolojî û rawestandin

`new()` bi `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` coreyek hilbijêre; heke `pin_cpu_li` vala nebe, `Placement::PinList` tê bikaranîn. Ger konteynera bi sînordarkirî peywandkirina CPU red bike, coreya hilbijartî tê parastin û careke hişyariya zelal tê tomarkirin.

`run_topology()` bi `hio::run_each` `N + 1` threadên rastîn ên peywankirî dest pê dike: di hundirê her threadê de `pin_verify` tê gazîkirin, coreya Infra `CoreState`-a her coreya kar berhev dike, endpointên wergirtinê yên ji `ChangeWatcher` hatine veqetandin didin coreya kar a têkildar, slice-ên hesabkirinê komprime dike û li ser klastera rastîn xalên ewlehiyê yên GC pêş dixe. Her coreya kar motorê xwe ava dike û cycle-a kar a ji aliyê gazîker ve hatî peşnxistin dimeşîne.

Coreya Infra bi awayekî exklûsîf pipeline-a rêzkirî ya catalog CDC, hevahengkirina GC û komprimkirina hesabkirinê bi rê ve dibin; di navbera coreyên kar de rewşa bazirganîya binivîsbar nayê parvekirin. `CdcPipeline` guhertinên commitkirî di `InvalidationKey`-ên kompakt de projeyî dike, û `ChangeWatcher` li gorî rêza commitê wan radigihîne processorên invalidasyona catalog, tenant, AutoID û partitionê yên her coreya kar. Dema kûçeya çerxî ya coreya kar tije bibe, ew di yek invalidasyona giştî de tên yekxistin; piştî vegerandinê ji nû ve tên radigihandin û bêdeng nayên windakirin. Montaja yek-threadî ya embedded û `run_topology` heman seta endpointên `ChangeWatcher` bi kar tînin.

Slot-a singleton nîşaneyeke atomî ya asta prosesê ye: instanceya duyemîn di heman prosesê de `Error::DuplicateInstance` vedigere, û piştî destructing-a instanceya yekem nîşane tê berdan. `shutdown()` wergirtina kar rawestîne û vê nîşaneyê berdidê; tu handle-ya mayî namîne.
