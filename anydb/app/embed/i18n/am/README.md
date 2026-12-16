# anydb

`anydb` የanydb የተዋሃደ ኢንጂን ክሬት ነው፤ "አንድ Infra/CDC/GC ኮር + N SQL ሠራተኛ ኮሮች"ን በአንድ ሂደት ውስጥ ይሰባስባል፣ ካታሎጉን፣ አፈጻጸም አካሉን እና TiKV ክላይንትን በቀጥታ በመጠራት፣ የPostgreSQL Wire ኢንኮድ/ዲኮድን ይዘልፋል።

ሁለት ዓይነት ችግሮችን ይፈታል፦

- አፕሊኬሽኖች ወይም ሙከራዎች የመረብ ወይም ፕሮቶኮል ተጨማሪ ጫና ሳይፈጥሩ በተመሳሳይ ሂደት ውስጥ እውነተኛ የብዙ ድርጅት SQL ኢንጂንን ማስኬድ ያስፈልጋቸዋል፤
- `anydbd` ዴሞኑ ሊደጋገም የሚችል የሥራ ጊዜ መሠረት ያስፈልገዋል፤ የኮር ምርጫ፣ ትስስር፣ በኮሮች መካከል የማስረዳት ማስተላለፍ፣ የክፍያ አጠቃላይ ማድረግ እና ለስላሳ ማጥፋት ሁሉም እዚህ በአንድ ላይ ይከናወናሉ።

## ፈጣን ማስጀመር

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // 1 Infra ኮርን ይጨምራል፣ በአጠቃላይ 3 ኮሮች
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` በእያንዳንዱ ትሬድ ላይ አንድ የኢንስታንስ ቦታ ብቻ አለው። ሁለተኛ ጊዜ መፍጠር `Error::DuplicateInstance`ን ይመልሳል፤ ኢንስታንሱ የመጀመሪያው ከተወገደ በኋላ እንደገና ሊፈጠር ይችላል።

## የኮር ዓይነቶች

- `AnyDbInstance`፦ Infra ኮሩን እና `worker_core_cnt` የሠራተኛ ኮሮችን ይቆጣጠራል፤ የኮር ምርጫ፣ በቅደም ተከተል የCDC ማስረዳት ማስተላለፍ፣ ክፍያ እና የቁጥጥር ተራዎችን ይመራል።
- `SessionHandle`፦ ከአሁኑ ሬአክተር ጋር የተያያዘ `!Send` የተዋሃደ SQL ማስተላለፊያ ነው። መግለጫዎች በ`anydb_parser -> anydb_plan -> anydb_exec` አማካይነት ይከናወናሉ፤ ምናባዊ ሰንጠረዦች በ`anydb_sysview` ይፈጠራሉ፣ `EXPLAIN` ደግሞ በ`anydb_gen` ይቀርጻል። የብዙ ሰንጠረዥ JOIN፣ `WHERE`፣ አጠቃላይ ማድረግ፣ የመስኮት ፋንክሽኖች፣ `ORDER BY`፣ `MERGE`፣ `COPY ... TO`፣ `UPDATE`፣ `DELETE`፣ `ON CONFLICT`፣ ግልጽ ትራንዜክሽኖች እና የተስፋፉ የፕሮቶኮል መለኪያዎችን ይደግፋል።
- `PgOrgAuth`፦ በ`OrgPlane` ላይ በመመሥረት የመግቢያ መለየት እና የግንኙነት ማስገባትን ያከናወናል፤ በTLS SNI፣ `org` መለኪያ፣ `user@org` እና መነሻ ድርጅት ቅደም ተከተል ያመራል፣ እንዲሁም በ`SYS_CONN_LEASE` አማካይነት በድርጅት/ዳታቤዝ/ሚና ደረጃዎች የግንኙነት ወሰኖችን ያስገዛል።
- `EmbedSqlSession`፦ `SqlSessionSpi`ን ያተገባል፣ `pg/server` በPG Wire ግንኙነቶች በቀጥታ እንዲመራው ያስችላል።
- `EmbedReplBackend`፦ ከ`pg/repl` የሚመጣውን `ReplBackend` ያተገባል፤ ስሎቶች እና የስኔፕሻት ውሃ ምልክቶች አቶማይክ ማነጻጸርና ማስገባትን ለማከናወን ተስፋ የሚያደርጉ የPercolator ትራንዜክሽኖችን ይጠቀማሉ፣ የለውጥ ፍሰቱም ከተመሳሳዩ የኪዩስፔስ CDC ይመጣል።
- `UsageFlushMsg`፦ ከሠራተኛ ኮሮች ወደ Infra ኮር በ`hio::chan` አማካይነት የሚላክ የ`Copy` ክፍያ ክፍል ነው።

## የባህሪ መክፈቻዎች

`pg` ባህሪው የሙሉ SQL የአፈጻጸም ሰንሰለትን፣ Tier-2ን፣ የሙሉ ጽሑፍ ፍለጋን እና የክፍለኝነት ችሎታዎችን ያስችላል፤ እንደ `sql/*`፣ `anydb_fts` እና `anydb_partition` ያሉ ጥገኝነቶችንም ይጎትታል፤ `mariadb`፣ `oracle` እና `valkey` ግን በአሁኑ ጊዜ SQL ስታኩን ሳይጎትቱ የየራሳቸውን `EngineModuleSpi` መግለጫዎች ብቻ ይመዘግባሉ።

PostgreSQL ያልሆነ ኢንጂን ብቻ ሲያስፈልግ፣ `--no-default-features --features valkey` (ወይም `mariadb`፣ `oracle`) ይጠቀሙ፤ በዚህ ጊዜ የተዋሃደው ንብርብር ኮንፊገሬሽንን፣ የሞዱል መግለጫዎችን፣ የሥራ ጊዜ ልኬቶችን እና የክፍያ ክፍሎችን ብቻ ያቀርባል፤ እንደ `AnyDbInstance` እና `EmbedSqlSession` ያሉ SQL ዓይነቶች ግን ከማኅተም ውጭ ይቀራሉ።

## ኮንፊገሬሽን

`AnyDbConfig` የኪይስፔስን፣ የኮር ምርጫን፣ work_memን፣ የTiKV 9 ማስተካከያን፣ የgRPC ጭምብልን፣ የAutoID ካሽን፣ TLSን፣ የክፍያ ፍሽን እና የቀዝቃዛ-Tier ቦታዎችን ያካትታል። `pd_endpoint_li` ባዶ ሲሆን፣ በውስጥ የሚሠራ ወሳኝ ሞክ ክላስተር ይጠቀማል፤ ባዶ ካልሆነ ግን ከPD ይገናኛል፣ ኪይስፔሱን ይፈታል ወይም ይፈጥራል፣ ስቶሮችን ይፈልጋል እና እውነተኛ TiKV ክላይንት ይመሥራል።

`tls_mode_explicit` ሁነታው በኦፐሬተሩ በግልጽ የተወሰነ መሆኑን ይመዘግባል፤ ምስክር ወረቀቶች ሲኖሩ የተገመተው ሁነታ ብቻ ወደ `allow` ይገፋል፤ በግልጽ የተወሰነው `disabled` ግን ሳይለወጥ ይቀራል። `auto_create_keyspace` ኪይስፔሱ ሲጎድል መፍጠሩን ይቆጣጠራል።

የቁልፍ ገደቦች፦

- `default_org_timeout` ለ `CREATE ORG` በመፍጠር ጊዜ የሚጠቀም ቴምፕሌት ብቻ ነው፤ የነባሪው `0` ምንም ገደብ የለም ማለት ነው። በሥራ ጊዜ አጠቃላይ የጊዜ ገደብ የለም።
- የሰሽን ጊዜ ገደብ በኦርጋኒዜሽን፣ በዳታቤዝ፣ በሚደር እና በሰሽን ደረጃዎች ካሉት ዜሮ ያልሆኑ እሴቶች መካከል ያለውን ዝቅተኛውን እሴት በመውሰድ ይወሰናል፤ `SET ... = 0` ወይም ከመጠን በላይ የሆነ እሴት ከከፍተኛው ደረጃ ያለውን ዜሮ ያልሆነ ገደብ ሊለውጥ አይችልም።
- `autoid` የነባሪ እሴቶች፦ `max_entry = 65536`፣ `ttl_ms = 60000`፣ `min_step = 8`፣ `max_step = 32768`፣ `max_step_i32 = 4096`።
- `cold_store` በነባሪ `None` ነው።

## የቃል አፈጻጸም ሥነ-ምግባር

- `SimpleQuery` በርካታ መግለጫዎችን ሊያካትት ይችላል፤ `execute_simple` በፓርሰሩ የተሰጡ ወሳቶች መሰረት እያንዳንዱን መግለጫ በተከተለው ይገዛል፣ እያንዳንዱን መግለጫ ውጤትን ይመልሳል፣ እና በመጀመሪያው አግባቭ ላይ ያግዛል። በግልጽ ግብይት ውስጥ ያለ አግባቭ የአሁኑ ግብይትን ወደ ኋላ �
- በመጠባበቅ ያለ Portal በመጀመሪያው `Execute` ሁሉንም መስመሮችን ያጠቃልላል እና ይቆጥባል; የተከተሉት `Execute` ጥዋቶች በ offset ብቻ ይክፈላሉ እና DMLን አይተንትዩሉም። ማቆሚያዎች ከማያያዝ በፊት ይገምታሉ።
- መረጃን የሚቀይሩ CTEዎች መጀምሯል `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` ይከታተላሉ፣ የተመጡትን መስመሮች ወደ `VALUES` ግንኙነት ያጠቃልላሉ፣ ከዚያም ዋናውን ትንብር ይከታተላሉ; `RETURNING` ያልሆነ ማሻሻያ CTEዎች አይደግፉም። በጠቀሰ ግብይቶች ውስጥ፣ ሙሉ ትንብሩ በተመሳሳይ ግብይት ይጠበቃል።
- SQL ኩርሰሮች በግብይት ውስጥ በ `DECLARE ... CURSOR FOR` ይጠቃልላሉ። `FETCH`/`MOVE` ያግዛሉ `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` እና `BACKWARD`። `CLOSE` አንድን ኩርሰር ወይም ሁሉንም ኩርሰሮች ያዝፋል። በእጅ ላይ ያልተያዙ ኩርሰሮች በማረጋገጫ ወይም በመልሳት ይዝጋሉ። `WITH HOLD` ያመጣል `0A000`።
- በትንብር ውስጥ ባሉት ጊዜ-ቅጽሮች እንደ `now()` እና `current_timestamp` በተመሳሳይ ትንብር ውስጥ በሁሉም መስመሮች እና በሁሉም መግለጫዎች ጥምኝነት ይጠብቃል።
- ጊዜ `RETURNING` ያልሆነ DML በተጠያዘው መጠን መስመሮች መሰረት `INSERT 0 N`, `UPDATE N`, እና `DELETE N` ያመነጫል።
- `ON CONFLICT DO UPDATE` ከተፋናኝ መስመር የሆኑትን `SET` አምዶች ብቻ ይቀይራል። `EXCLUDED` እና የዓላማ-መገባባጥ አምዶች ሁለቱም በመግለጫዎች ውስጥ ሊሳተፉ ይችላሉ። `anydb.on_conflict_defer_autoid` ሲነቃ፣ የሠዓታዊ-ፊርማ እና የተፈጥሯዊ-መርማሪ ነፃፅቦች ከAutoID ክፍለኛ በፊት ይታወቃሉ። የጻጎ ስራ ጭረት የመጨረሻውን AutoID ክፍለኛ ይመልሳል። በተመሳሳይ ዋና ሂደት ውስጥ በተመሳሳይ ነፅ-ተገጣጣሚ ላይ የሁለተኛ ጊዜ ግጥሚያ `21000` ያመልሳል። `DO UPDATE`, `DO SELECT`, እና `MERGE` እያንዳንዱ የራሱ PostgreSQL-የተፈጥሮ ስህተት መልእክት ይዘዋል።

## የመጀመሪያ-2 ችሎታዎች

`SessionHandle` ከከፍተኛው ሙከራ ምስክር በፊት የመስፋፋት ትንብሮችን ውሽጥ ያቀናጥቃል:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL`, እና ፓራሜትር የሌለው `SELECT func()` በ `anydb_plpgsql` ይገለጻሉ እና ይሰራሉ። የአሁኑ ሆስት የሚሰራው ኮንትሮል ፎሎፍ፣ ንቁላቶች፣ `RAISE`፣ እና መግለጫዎች ብቻ ናቸው። በፋንክሽን አጻፈር ውስጥ የታሰረ SQL `0A000` ይመልሳል።
- `CREATE TRIGGER`/`DROP TRIGGER` ለ `anydb_trigger` መግለጫዎችን ያስገኛል። ከ `INSERT`/`UPDATE`/`DELETE` በፊት እና በኋላ፣ የገላጭ ደረጃ `BEFORE`/`AFTER` ትሪገሮች ለእያንዳንዱ ክስተት አንግሱ አንድ ጊዜ ይነቃሉ። ሳማጥ ከ ዘጋጀ ትዕዛዝ ፕሮቶኮሎች ተመሳሳይ ትሪገር መንገድን ይጋራሉ። የሮው ደረጃ እና የትራንዚሽን-ቻርት ትሪገሮች አሁንም የፋክሽነሩ ሮው ፓይፕላይን ይፈልጋሉ።
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` `anydb_partition` ዶቅፒ ይፈጣል። `partition_for(table, key)` የሚዛመድውን ፊዚካላዊ ፓርቲሽን ይመልሳል።
- `to_tsvector(...) @@ to_tsquery(...)` በ `anydb_fts` በቀጥታ ይገለጻል። ፓራሜትሮች በላይኛው ደረጃ ኮማዎች ላይ ይከፈላሉ። በጆሮዎች ውስጥ ያሉ ኮማዎች አይከፈሉም። `LISTEN`/`UNLISTEN`/`NOTIFY` በኢንጂን ስብስብ የሚጠብቅ ሰንዴት በኩሉ ይላካሉ። `take_notification_li()` ማድረሻዎችን ይገኛል እና ያስደራል። `NOTIFY` ከጋርባን ሂደት ገንዘብ ሲደረስ ብቻ ይመጣል። የመጠበቂያ ዕቅዶች በሪቮላቅ ወይም በገላጭ አግባት ይጠፋሉ። `rls_visible(table, cmd, ...)` በ `RlsPolicy`/`RlsPlan` በመጠቀም የሮው እይታ ሁኔታ ይወስናል።

## ቶፖሎጂ እና መዝጊያ

`new()` በ `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` አማካኝነት ኮር ይምረጣል። `pin_cpu_li` ባዶ ካልሆነ፣ `Placement::PinList` ይጠቀማል። የ CPU ማያያዝ በተገደበ ኮንቴነር ውስጥ ካልተቻለ፣ የተመረጠው ኮር ይቆያል እና አንድ ግልጽ ማጠራቀሻ ይመዘገባል።

`run_topology()` `hio::run_each` በመጠቀም የሚገኙትን `N + 1` ተሳስረዋል ግራት ያነሳል። እያንዳንዱ ግራት በውስጥ `pin_verify` ይጠይቃል። የ Infa ኮር ከሁሉም የሰራተኛ ኮሮች `CoreState` ይጨምራል፣ ከ `ChangeWatcher` የተከፈሉትን የመረከብ ጫፎች ለተመሳሳይ የሰራተኛ ኮሮች ይሰጣል፣ የጋርዝ መቀረጫዎችን ያጠናቅቃል፣ እና በልክ ቤታዕ ውስጥ የ GC ደህንነት ነጥቦችን ያቀጣጥራል። እያንዳንዱ የሰራተኛ ኮር ራሱን ኢንጂን ይገነባል እና የሚሰጠውን የስራ ዘዴ ይሰራል።

የኢንፍራ ኮር የታዘዘውን የካታሎግ CDC ፓይፕላይን፣ የGC ማስተባበር እና የክፍያ ማጠናቀቅን ብቻ ይዟል። የሰራተኛ ኮሮች ሊጻፍ የሚችል የንግድ ሁኔታ አይካፈሉም። `CdcPipeline` የተረጋገጡ ለውጦችን ወደ ቀላል የ`InvalidationKey` መግለጫዎች ይለውጣል። `ChangeWatcher` እነዚህን በማስገቢያ ቅደም ተከተል ወደ እያንዳንዱ የሰራተኛ ኮር የካታሎግ፣ የድርጅት፣ AutoID እና የክፍል ማስረዳት አስተዳዳሪዎች ያስተላልፋል። የሰራተኛ ኮር የዙር ሰንጠረዥ ሲሞላ፣ ማሻሻያዎች ወደ አንድ ሙሉ ማስረዳት ይዋሃዳሉ፤ ከመልሶ መጀመር በኋላም ያለ ምንም ዝም ብሎ ሳይጠፉ ይላካሉ። የተዋሃደው አንድ-ሰረዝ ማሰባሰብ እና `run_topology` ተመሳሳይ የ`ChangeWatcher` መግቢያዎችን ይካፈላሉ።

የሲንግልቶን ስሎት በሂደት ደረጃ የሚሰራ አቶሚክ መብራት ነው። በተመሳሳይ ሂደት ውስጥ ሁለተኛ ኢንስታንስ `Error::DuplicateInstance`ን ይመልሳል። መብራቱ የመጀመሪያው ኢንስታንስ ከተወገደ በኋላ ይለቀቃል። `shutdown()` ሥራን መቀበልን ይቆማል እና መብራቱን ይለቃል። ምንም የቀረ ሃንድል አይፈጠርም።
