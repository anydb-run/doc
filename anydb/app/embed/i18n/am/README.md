# anydb

`anydb` የanydb የተዋሃደ ኢንጂን crate ነው፤ በፕሮሰስ ውስጥ "አንድ Infra/CDC/GC ዋና ኮር + N የSQL ሥራ ኮሮች"ን ያገናዛል፣ የመመዘኛውን፣ የአፈጻጸም አካሉን እና የTiKV ክላይንትን በቀጥታ ይጠቀማል፤ የPostgreSQL Wire ኢንኮዲንግ/ዲኮዲንግ ደግሞ ያልፋል።

ሁለት ዓይነት ችግሮችን ይፈታል፦

- አፕሊኬሽኖች ወይም ሙከራዎች በተመሳሳይ ፕሮሰስ ውስጥ እውነተኛ የባለብዙ ተከራይ SQL ኢንጂንን ለመሥራት ይፈልጋሉ፣ የመረብ ወይም ፕሮቶኮል ተጨማሪ ወጪንም ሳይሸክሙ፤
- `anydbd` ዳሞን ሊደጋገም የሚችል የሥራ ጊዜ መሠረት ያስፈልገዋል፤ የዋና ኮር ምርጫ፣ ባይንዲንግ፣ በኮሮች መካከል የአሳፈሪነት ማስተላለፍ፣ የክፍያ አጠቃላይ ማዕከል እና ለስላሳ ማጥፋት ሁሉ በዚህ ውስጥ ይከናወናሉ።

## ፈጣን መጀመሪያ

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // አንድ Infra ዋና ኮር በመጨመር በአጠቃላይ 3 ኮሮች ይሁኑ
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ለእያንዳንዱ ትሬድ አንድ የኢንስታንስ ቦታ ብቻ አለው። እንደገና መፍጠር `Error::DuplicateInstance`ን ይመልሳል፤ የመጀመሪያው ኢንስታንስ ከተለቀቀ በኋላ ብቻ እንደገና መፍጠር ይቻላል።

## የኮር ዓይነቶች

- `AnyDbInstance`፦ Infra ዋና ኮር እና `worker_core_cnt` የሥራ ኮሮች አሉት፤ የዋና ኮር ምርጫ፣ የተደራጀ CDC አሳፈሪነት ማስተላለፍ፣ ክፍያ እና የቁጥጥር ተራዎችን ይመራል።
- `SessionHandle`፦ ከአሁኑ Reactor ጋር የተያያዘ `!Send` የተዋሃደ SQL ሃንድል ነው። መግለጫዎች በ`anydb_parser -> anydb_plan -> anydb_exec` ይከናወናሉ፤ ምናባዊ ሰንጠረዦች በ`anydb_sysview` ይሠራሉ፣ `EXPLAIN` ደግሞ በ`anydb_gen` ይቀርጻል። የባለብዙ ሰንጠረዥ JOIN፣ `WHERE`፣ አጠቃላይ ስሌት፣ የመስኮት ፋንክሽኖች፣ `ORDER BY`፣ `MERGE`፣ `COPY ... TO`፣ `UPDATE`፣ `DELETE`፣ `ON CONFLICT`፣ ግልጽ ትራንዚክሽኖች እና የተስፋፉ ፕሮቶኮል መለኪያዎችን ይደግፋል።
- `PgOrgAuth`፦ በ`OrgPlane` ላይ የተመሠረተ የመግቢያ ትንተና እና የግንኙነት ምቻ ነው፤ በTLS SNI፣ `org` መለኪያ፣ `user@org` እና በነባሪ ተከራይ ቅደም ተከተል ይመራል፣ እንዲሁም በ`SYS_CONN_LEASE` በኩል በተከራይ/መረዝ/ባለሥልጣን ደረጃ የግንኙነት ገደቦችን በግዴታ ያስፈጽማል።
- `EmbedSqlSession`፦ `SqlSessionSpi`ን በመተግበር፣ `pg/server` በቀጥታ በPG Wire ግንኙነት ሊነዳ ያስችላል።
- `EmbedReplBackend`፦ በ`pg/repl` ውስጥ ያለውን `ReplBackend` ይተግብራል፤ ቦታዎች እና የስካን ጠባሳ መስመሮች በአክብሮት ላይ የተመሠረተ Percolator ትራንዚክሽን በመጠቀም አቶሚክ የንጽጽር ልውውጥ (CAS) ያከናውናሉ፤ የለውጥ ፍሰቱም ከተመሳሳይ የቁልፍ ስፔስ CDC ይመነጫል።
- `UsageFlushMsg`፦ የሥራ ኮሮች በ`hio::chan` ወደ Infra ዋና ኮር የላኩት የ`Copy` ክፍያ ቁርጥራጭ ነው።

## የባህሪ ማብሪያዎች

`pg` ባህሪ ሙሉ የSQL አፈጻጸም ሰንሰለትን፣ Tier-2ን፣ የቃላት ፍለጋን እና የክፍለ ክፍል ባህሪዎችን ማብራት ይችላል፤ እንዲሁም `sql/*`፣ `anydb_fts` እና `anydb_partition` ያሉ ጥገኝነቶችን ያስገባል፤ `mariadb`፣ `oracle` እና `valkey` ግን በአሁኑ ጊዜ የየራሳቸውን `EngineModuleSpi` መግለጫዎች ብቻ ይመዘግባሉ፣ የSQL ስታክን አያስገቡም።

PostgreSQL ያልሆነ ኢንጂን ብቻ ሲያስፈልግ፣ `--no-default-features --features valkey` (ወይም `mariadb`፣ `oracle`)ን ይጠቀሙ፤ በዚህ ጊዜ የተዋሃደው ንብርብር ኮንፊገሬሽንን፣ የሞዱል መግለጫዎችን፣ የሥራ ጊዜ መለኪያዎችን እና የክፍያ ቁርጥራጮችን ብቻ ያጋልጣል፤ `AnyDbInstance` እና `EmbedSqlSession` ያሉ የSQL ዓይነቶች ግን አይኮምፓይልም።

## ኮንፊገሬሽን

`AnyDbConfig` የቁልፍ ስፔስን፣ የዋና ኮር ምርጫን፣ የሥራ ማህደረ ትውስታን፣ የTiKV 9 ማሻሻያን፣ የgRPC ጭምብልን፣ የAutoID ማከማቻን፣ TLSን፣ የክፍያ ማጽዳትን እና የቀዝቃዛ ማከማቻ ቦታ ማስቀመጫን ያካትታል። `pd_endpoint_li` ባዶ ሲሆን፣ በፕሮሰስ ውስጥ ያለ ዲተርሚኒስቲክ የተመሰለ ክላስተር ይጠቀማል፤ ባዶ ካልሆነ ግን ከPD ይገናኛል፣ የቁልፍ ስፔስን ይተነትናል ወይም ይፈጥራል፣ የማከማቻ ኖዶችን ይፈልጋል እና እውነተኛ የTiKV ክላይንትን ይመሥራል።

`tls_mode_explicit` ይህን ሁነታ ኦፕሬተሩ በግልጽ ለመወሰን ሞክሮ መሆኑን ለመመዝገብ ይጠቀማል፤ ምስክር ወረቀቶች ሲኖሩ፣ ከመገመት የተገኘው ሁነታ ብቻ ወደ `allow` ይገፋል፤ በግልጽ የተወሰነው `disabled` ግን ያለመቀየር ይቆያል። `auto_create_keyspace` የቁልፍ ስፔስ ሲጎድል በራሱ እንዲፈጠር ወይም እንዳይፈጠር ለመቆጣጠር ይጠቀማል።

የቁልፍ ገደቦች፦

- `default_org_timeout` በ`CREATE ORG` ጊዜ ለመፍጠር እንደ ማሳያ ብቻ ያገለግላል፤ የነባሪው `0` ምንም ገደብ እንደሌለ ያመለክታል። በሥራ ጊዜ ላይ የግድገዳ የአጠቃላይ ጊዜ ገደብ የለም።
- የሥራ ጊዜ ጊዜ ማለፍ በድርጅት፣ በመረዝ፣ በባለሥልጣን እና በሥራ ጊዜ ደረጃዎች ውስጥ ከሚኖሩ ዜሮ ያልሆኑ እሴቶች መካከል ያለውን ዝቅተኛውን እሴት ይወስናል፤ `SET ... = 0` ወይም ከመጠን በላይ ትልቅ እሴት ዜሮ ያልሆነውን የላይኛውን ደረጃ ገደብ ሊለውጥ አይችልም።
- `autoid` የነባሪ እሴቶች፦ `max_entry = 65536`፣ `ttl_ms = 60000`፣ `min_step = 8`፣ `max_step = 32768`፣ `max_step_i32 = 4096`።
- `cold_store` በነባሪ `None` ነው።

## የቃል አፈጻጸም ሥነ-ምግባር

- `SimpleQuery` ብዙ መግለጫዎችን ሊይዝ ይችላል፦ `execute_simple` እነዚህን መግለጫዎች በፓርሰሩ በሚሰጣቸው ወሰኖች መሠረት አንድ በአንድ ያፈጻጽማል፣ የእያንዳንዱን መግለጫ ውጤት ይመልሳል፣ በመጀመሪያው ስኬት ያልሆነ ሁኔታ ደግሞ ይቆማል። በግልጽ ትራንዚክሽን ውስጥ የሆነ ስኬት ያልሆነ ሁኔታ የአሁኑን ትራንዚክሽን ይመልሳል እና ወደ `Failed` ሁነታ ያስገባል። `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` በአሁኑ ትራንዚክሽን ውስጥ የማስቀመጫ ውስጥ ጥልቀትን ይጠብቃሉ፤ ከትራንዚክሽን ውጭ ሲጠቀሙባቸው `25P01`ን ይመልሳሉ። `BEGIN ISOLATION LEVEL ...` በሚጠየቀው የተነጣጠረነት ደረጃ ትራንዚክሽንን ይጀምራል፤ በተከታታይ ሊሆኑ የሚችሉ ትራንዚክሽኖች ውስጥ የሚከሰቱ የጽሑፍ ልዩነቶች በማቅረብ ጊዜ በፕሪዲኬት ምርመራ ይገደባሉ፣ `40001`ንም ይመልሳሉ።
- ለመታየት የቀሩ ፖርታሎች በመጀመሪያው `Execute` ጊዜ ሁሉንም ረድፎች በተጨባጭ ይፈጥራሉ እና ይቀምጣሉ፤ ቀጣዮቹ `Execute` ጥሪዎች ውጤቱን በኦፍሴት ብቻ ይቁረጣሉ፣ DMLን እንደገና አያስፈጽሙም። የጊዜ ማለፍ ምርመራ ከባይንዲንግ በፊት ይከናወናል።
- የውሂብ ለውጥ CTEዎች መጀመሪያ `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`ን ያፈጻጽማሉ፣ የሚመለሱትን ረድፎችም እንደ `VALUES` ግንኙነት በተጨባጭ ይፈጥራሉ፤ ከዚያም ዋናውን መግለጫ ያፈጻጽማሉ፤ `RETURNING` ያልያዙ የለውጥ CTEዎች አይደገፉም። በግልጽ ያልሆነ ትራንዚክሽን ውስጥ መላው መግለጫ በአንድ ትራንዚክሽን ውስጥ ይረጋጋል።
- የSQL ኩርሰሮች በትራንዜክሽን ውስጥ በ`DECLARE ... CURSOR FOR` ይቀመጣሉ። `FETCH`/`MOVE` `NEXT`፣ `PRIOR`፣ `FIRST`፣ `LAST`፣ `ALL`፣ `FORWARD` እና `BACKWARD`ን ይደግፋሉ። `CLOSE` አንድን ኩርሰር ወይም ሁሉንም ኩርሰሮች ይዘጋል። የማይይዙ ኩርሰሮች በኮሚት ወይም በሮልባክ ጊዜ ይዘጋሉ። `WITH HOLD` `0A000`ን ይመልሳል።
- የቃል ጊዜ ማኅተሞች (እንደ `now()` እና `current_timestamp`) በተመሳሳይ ቃል ውስጥ ያሉ ሁሉም መስመሮች እና አገላለጾች መካከል ተመሳሳይነታቸውን ይጠብቃሉ።
- `RETURNING` ያልቻለ DML እንኳ በተግባር የተጎዱት የመስመር ብዛት መሠረት `INSERT 0 N`፣ `UPDATE N` እና `DELETE N`ን ይፈጥራል።
- `ON CONFLICT DO UPDATE` በ`SET` ክፍሉ ውስጥ ያሉትን ኮሎሞች በተጋፋው መስመር እሴቶች ብቻ ይተካል። `EXCLUDED` እና የዒላማው ሰንጠረዥ ኮሎሞች ሁለቱም በአገላለጽ ስሌት ውስጥ ሊሳተፉ ይችላሉ። `anydb.on_conflict_defer_autoid` ሲነቃ፣ መጀመሪያ የዋና ቁልፍ እና የተዋሃደ ኢንዴክስ ግጭቶች ይመረመራሉ፣ ከዚያም AutoID ይመደባል። የጽሑፍ ስህተት የቀደመውን AutoID ማመደብ ይመልሳል። በአንድ ትእዛዝ ውስጥ ለተመሳሳይ የግጭት ዒላማ ሁለተኛ ጊዜ ሲደርስ `21000`ን ይመልሳል። `DO UPDATE`፣ `DO SELECT` እና `MERGE` እያንዳንዳቸው የPostgreSQLን የመጀመሪያ ደረጃ የስህተት መልእክት ይይዛሉ።

## ሁለተኛ ደረጃ ችሎታዎች

`SessionHandle` ከአቀራሪው በፊት የተዘረዘሩ ቃላትን ይቆጣጠራል፦

- `DO $$ ... $$`፣ `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`፣ `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`፣ `CALL` እና ምንጊያ ያልቻለው `SELECT func()` በ`anydb_plpgsql` ይተረጎማሉ እና ይከናወናሉ። የአሁኑ አስጎብኝ የቁጥጥር ፍሰትን፣ ማደዯትን፣ `RAISE`ን እና አገላለጾችን ብቻ ይከናውናል። በፈንክሽን ሰውነት ውስጥ የተዋሃደ SQL `0A000`ን ይመልሳል።
- `CREATE TRIGGER`/`DROP TRIGGER` ለ`anydb_trigger` መግለጫዎችን ይመዘግባሉ። ከ`INSERT`/`UPDATE`/`DELETE` በፊት እና በኋላ፣ በቃል ደረጃ `BEFORE`/`AFTER` ትሪገሮች በእያንዳንዱ ክስተት ጊዜ አንድ ጊዜ ይነሳሉ። ቀላል የጥያቄ ፕሮቶኮል እና የተዘረዘረ የጥያቄ ፕሮቶኮል ተመሳሳይ የትሪገር መንገዶችን ይጋራሉ። የመስመር ደረጃ ትሪገሮች እና የማለፊያ ሰንጠረዥ ትሪገሮች አሁንም የአፈጻጸም አሰራሩን የመስመር ፒፕላይን ድጋፍ ይፈልጋሉ።
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` የ`anydb_partition` መሪ ይፈጥራል። `partition_for(table, key)` የሚስማማውን አካላዊ ክፍል ይመልሳል።
- `to_tsvector(...) @@ to_tsquery(...)` በ`anydb_fts` በቀጥታ ይገመገማል። ምንጊያዎቹ በከፍተኛው ደረጃ በኮማ ይከፈላሉ፣ በስትሪንግ ውስጥ ያሉ ኮማዎች ግን አይከፈሉም። `LISTEN`/`UNLISTEN`/`NOTIFY` በኢንጂኑ የስሽን ምስማሪያ ሰንጠረዥ ይበተናሉ። `take_notification_li()` መልእክቶችን ይወስዳል እና ይላካል። `NOTIFY` በትራንዜክሽን ኮሚት ጊዜ ብቻ ይላካል። በሮልባክ ወይም በቃል ስህተት ጊዜ ለመስራት የቀሩት ነገሮች ይወገዳሉ። `rls_visible(table, cmd, ...)` የመስመር ታየትን ለመወሰን `RlsPolicy`/`RlsPlan`ን ይጠቀማል።

## ቶፖሎጂ እና መጠፋት

`new()` በ`hio::topo::select_core_li(worker_core_cnt + 1, Placement)` አማካይነት ኮሮችን ይመርጣል። `pin_cpu_li` ባይባዛ ከሆነ `Placement::PinList`ን ይጠቀማል። በተገደበ ኮንቴይነር ውስጥ የCPU ታስሮ ከተቆጠበ፣ የተመረጠውን ኮር ይጠብቃል እና ግልጽ የማስጠንቀቂያ መዝገብ ይመዘገባል።

`run_topology()` በ`hio::run_each` አማካይነት እውነተኛውን `N + 1` ታስሮ ተሰሩት ቴራዎችን ይጀምራል። እያንዳንዱ ቴራ ውስጥ `pin_verify` ይጠራል። Infra ኮር ከሁሉም የሥራ ኮሮች `CoreState`ን ይሰበስባል፣ ከ`ChangeWatcher` የተከፋፈለውን የመቀበያ ጫፍ ለተጓዳኙ የሥራ ኮር ይሰጣል፣ የክፍያ ክፍሎችን ያጠናቅቃል እና በእውነተኛው ክላስተር ላይ የGC ደህንነት ነጥቦችን ወደፊት ይገፋል። እያንዳንዱ የሥራ ኮር የራሱን ኢንጂን ይገነባል እና የጠራዩ የሥራ ዑደትን ይሠራል።

Infra ኮር የተደራጀ የመሪያ CDC ፓይፕላይንን፣ የGC ማስተባበርን እና የክፍያ ማጠናቀቅን በብቸኝነት ይይዛል። የሥራ ኮሮች እርስ በርስ ሊጻፍ የሚችል የንግድ ሁኔታ አይጋሩም። `CdcPipeline` የተረጋገጡ ለውጦችን ወደ ቀላል የ`InvalidationKey` መግለጫዎች ይቀይራል። `ChangeWatcher` መግለጫዎቹን በኮሚት ቅደም ተከተል ለየሥራ ኮሮቹ የመሪያ፣ የድርጅት፣ AutoID እና የክፍል ማሳከክያ አስተዳደሮች ይላካል። የአንድ የሥራ ኮር ዙራዊ ተራ ሲሞላ፣ ለውጦቹ በአንድ ሙሉ የማሳከክያ ማሳወቂያ ይዋሃዳሉ፣ ከመልሶ መጀመር በኋላም ይላካሉ፤ ያለማስታወቅ አይጠፉም። የተዋሃደው አንድ-ቴራ አሰላለፍ እና `run_topology` ተመሳሳይ የ`ChangeWatcher` ጫፎችን ይጋራሉ።

የአንድ-ምሳሌ ስሎት ለፕሮሰስ ደረጃ አቶሚክ ምልክት ነው። በተመሳሳይ ፕሮሰስ ውስጥ ሁለተኛውን ኢንስታንስ ለመፍጠር ሲሞከር `Error::DuplicateInstance`ን ይመልሳል። የመጀመሪያው ኢንስታንስ ሲለቀቅ ምልክቱም ይነሳል። `shutdown()` ተልዕኮዎችን መቀበልን ይቆማል እና ምንም የቀረ ሃንድል ሳይተድ ምልክቱን ይለቃል።
