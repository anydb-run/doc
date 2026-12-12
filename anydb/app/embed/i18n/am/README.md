# anydb

`anydb` የ anydb የተዋሃደ ኢንጂን crate ነው፦ በፕሮሰስ ውስጥ «አንድ Infra/CDC/GC ኮር + N የ SQL ሥራ ኮሮች»ን ይገነባል፣ catalogን፣ አፈጻጸም አካላትን እና TiKV ክላይንቶችን በቀጥታ ይጠራል፣ የ PostgreSQL Wire ኢንኮዲንግና ዲኮዲንግን ያልፋል።

ሁለት ዓይነት ችግሮችን ይፈታል፦

- አፕሊኬሽኖች ወይም ሙከራዎች በተመሳሳይ ፕሮሰስ ውስጥ እውነተኛ የባለብዙ ተከራይ SQL ኢንጂንን ማስኬድ ያስፈልጋቸዋል፣ የአውታረ መረብና የፕሮቶኮል ተጨማሪ ወጪ ሳይጨምሩ፤
- ዲሞን ፕሮሰስ `anydbd` ዳግም ሊጠቀምበት የሚችል የሥራ ጊዜ መሠረት ያስፈልገዋል፤ የኮር ምርጫ፣ ታስሮ ማስኬድ፣ በኮሮች መካከል የመስራት ችግር ማሳወቂያ፣ የመለኪያ መደመር እና ለስላሳ ማጥፋት ሁሉ እዚህ ይከናወናሉ።

## ፈጣን ማስጀመር

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // ሌላ 1 Infra ኮር ጨምሮ በአጠቃላይ 3 ኮሮች
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` በአሁኑ ትሬድ አንድ የኢንስታንስ ቦታ ብቻ አለው። ደጋግሞ መፍጠር `Error::DuplicateInstance`ን ይመልሳል፤ የመጀመሪያው ኢንስታንስ ከተወደመ በኋላ እንደገና መፍጠር ይቻላል።

## ዋና ዋና ዓይነቶች

- `AnyDbInstance`፦ Infra ኮርን እና `worker_core_cnt` የሥራ ኮሮችን ይይዛል፤ የኮር ምርጫን፣ በቅደም ተከተል የ CDC መስራት ችግር ማሳወቂያን፣ መለኪያ እና የቁጥጥር ተራዎችን ይመራል።
- `SessionHandle`፦ `!Send` የሆነ የተዋሃደ SQL ሃንድል ሲሆን ከአሁኑ reactor ጋር ይታሰራል። ቃላት በ `anydb_parser -> anydb_plan -> anydb_exec` ይከናወናሉ፤ ምናባዊ ሰንጠረዦች በ `anydb_sysview` ይፈጠራሉ፣ `EXPLAIN` ደግሞ በ `anydb_gen` ይቀርጻል፤ የባለብዙ ሰንጠረዥ JOINን፣ `WHERE`ን፣ አጠቃላይ ስሌትን፣ የመስኮት ፋንክሽኖችን፣ `ORDER BY`ን፣ `MERGE`ን፣ `COPY ... TO`ን፣ `UPDATE`ን፣ `DELETE`ን፣ `ON CONFLICT`ን፣ ግልጽ ትሬዞችን እና የተስፋፉ ፕሮቶኮል መለኪያዎችን ይደግፋል።
- `PgTenantAuth`፦ በ `TenantPlane` ላይ የተመሠረተ የመግቢያ ትንታኔና የግንኙነት መቀበል ነው፤ በ TLS SNI፣ `tenant` መለኪያ፣ `user@tenant` እና በነባሪ ተከራይ ቅደም ተከተል ይመራል፣ እንዲሁም በ `SYS_CONN_LEASE` አማካይነት በተከራይ/ቤተ መጻሕፍት/ተራፊ ሦስት ደረጃዎች የግንኙነት ብዛት ከፍተኛ ወሰን ያስገዛል።
- `EmbedSqlSession`፦ `SqlSessionSpi`ን ይተገብራል፤ `pg/server` በ PG Wire ግንኙነት ላይ በቀጥታ እንዲያስኬደው።
- `EmbedReplBackend`፦ የ `pg/repl`ን `ReplBackend` ይተገብራል፤ ቦታዎችና የስካን ደረጃዎች በተስፋ ላይ የተመሠረተ Percolator ትሬዝ አማካይነት በአቶሚክ compare-and-put ይቀመጣሉ፤ የለውጥ ፍሰቱም ከተመሳሳይ keyspace የመጣ CDC ነው።
- `UsageFlushMsg`፦ የ `Copy` መለኪያ ቁርጥራጭ ሲሆን በ `hio::chan` አማካይነት ከሥራ ኮሮች ወደ Infra ኮሮች ይላካል።

## የባህሪ መቆለፊያዎች

`pg` ባህሪ ሙሉ የ SQL አፈጻጸም ሰንሰለትን፣ Tier-2ን፣ የቃላት ፍለጋን እና የክፍል ማከፋፈላ ችሎታዎችን ያስነሳል፤ እንዲሁም `sql/*`፣ `anydb_fts` እና `anydb_partition` ያሉ ጥገኝነቶችን ይጎትታል። `mariadb`፣ `oracle` እና `valkey` በአሁኑ ጊዜ የየራሳቸውን `EngineModuleSpi` መግለጫዎች ብቻ ይመዘግባሉ፤ SQL ስታክን አያስገቡም።

PostgreSQL ያልሆነ ኢንጂን ብቻ ከተፈለገ `--no-default-features --features valkey` (ወይም `mariadb`፣ `oracle`)ን መጠቀም ይቻላል፤ የተዋሃደው ንብርብር ኮንፊገሬሽንን፣ የሞዱል መግለጫዎችን፣ የሥራ ጊዜ መለኪያዎችን እና የመለኪያ ቁርጥራጮችን ብቻ ያጋልጣል፤ `AnyDbInstance` እና `EmbedSqlSession` ያሉ የ SQL ዓይነቶች በኮምፓይል ውስጥ አይካተቱም።

## ኮንፊገሬሽን

`AnyDbConfig` keyspaceን፣ የኮር ምርጫን፣ work_memን፣ የ TiKV 9 ማሻሻያዎችን፣ የ gRPC ጭምብል፣ የ AutoID ካሽን፣ TLSን፣ የመለኪያ ማጽዳትን እና የቀዝቃዛ ማከማቻ ቦታዎችን ይሸፍናል። `pd_endpoint_li` ባዶ ከሆነ በፕሮሰስ ውስጥ ወሳኝነት ያለው mock ክላስተር ይጠቀማል፤ ባዶ ካልሆነ ደግሞ ከ PD ይገናኛል፣ keyspaceን ይተነትና ወይም ይፈጥራል፣ storeዎችን ይፈልጋል እና እውነተኛ TiKV ክላይንት ይገነባል።

`tls_mode_explicit` ሁነታው በአሠራሪው ግልጽ ሆኖ የተሰጠ መሆኑን ይመዘግባል፤ በግምት የተወሰነው ሁነታ ብቻ ምስክር ወረቀቶቹ ሙሉ ሲሆኑ ወደ `allow` ይገነባል፣ ግልጽ የተሰጠው `disabled` ግን ሳይለወጥ ይቆያል። `auto_create_keyspace` keyspace ሲጎድል መፍጠር ይቻል ወይስ እንደማይቻል ይቆጣጠራል።

ዋና ዋና ገደቦች፦

- `default_tenant_timeout` የ `CREATE TENANT`ን የመፍጠር ጊዜ ሞዴል ብቻ ነው፤ ነባሪው `0` ማለት ገደብ የለም ማለት ነው። በሥራ ጊዜ ምንም አጠቃላይ የግድ የጊዜ ገደብ የለም።
- የሥራ ጊዜ ጊዜ ማለፍ በተከራይ፣ ቤተ መጻሕፍት፣ ተራፊ እና ሥራ ጊዜ ለአራት ደረጃዎች ውስጥ ከሚገኙት ዜሮ ያልሆኑ እሴቶች ዝቅተኛውን ይወስዳል፤ `SET ... = 0` ወይም እጅግ ትልቅ እሴትም ከላይ ያለውን ዜሮ ያልሆነ ገደብ ሊያልፍ አይችልም።
- `autoid` ነባሪ እሴቶች `max_entry = 65536`፣ `ttl_ms = 60000`፣ `min_step = 8`፣ `max_step = 32768` እና `max_step_i32 = 4096` ናቸው።
- `cold_store` ነባሪው `None` ነው።

## የቃላት አፈጻጸም ሥነ ምግባር

- አንድ `SimpleQuery` ብዙ ቃላትን ሊይዝ ይችላል፤ `execute_simple` በፓርሰሩ በተገለጹት የቃላት ወሰኖች መሠረት እያንዳንዱን ቃል በተናጠል ያፈጻጽማል፣ የእያንዳንዱን ቃል ውጤት ይመልሳል፣ እናም የመጀመሪያው ቃል ሲከሽፍ ይቆማል። በግልጽ ትሬዝ ውስጥ የሚከሰት ክስተት የአሁኑን ትሬዝ ይመልሳል እና ወደ `Failed` ሁነታ ያስገባል። `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` በአሁኑ ትሬዝ ውስጥ የመታሰሪያዎችን ጥልቀት ይጠብቃሉ፤ ከትሬዝ ውጭ ሲጠቀሙ `25P01`ን ይመልሳሉ። `BEGIN ISOLATION LEVEL ...` በተጠየቀው የመለየት ደረጃ ትሬዝን ይጀምራል፤ የ serializable ትሬዞች የጽሑፍ ማዘነባለል በማስረጃ ጊዜ በፕሪዲኬት ምርጫ ይቆረጣል ሲሆን `40001`ን ይመልሳል።
- የተንጠለጠለ Portal በመጀመሪያው `Execute` ጊዜ ሁሉንም ረድፎች በተጨባጭ ሆነው ይፈጥራል እና ይቀምሳል፤ ቀጣዩ `Execute` ግን በኦፍስት ቁጥር ብቻ ቁርጥራጮችን ይወስዳል፣ DMLንም እንደገና አያስኬድም። የጊዜ ማለፍ ምርጫ ከታስረው በፊት ይፈተሻል።
- ውህደትን የሚቀይሩ CTEዎች መጀመሪያ `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`ን ያፈጻጽማሉ፤ የሚመለሱትን ረድፎችም ወደ `VALUES` ግንኙነት በተጨባጭ ሆነው ይቀይራሉ፣ ከዚያም ዋናውን ቃል ያፈጻጽማሉ፤ `RETURNING` የሌላቸውን ውህደትን የሚቀይሩ CTEዎችን አይደግፉም። በተደበቀ ትሬዝ ውስጥ መላው ቃል በአንድ ትሬዝ ውስጥ ይረጋጋል።
- SQL ኩርሰሮች በ `DECLARE ... CURSOR FOR` በትራንዛክሽን ውስጥ ይፈጠራሉ፤ `FETCH`/`MOVE` `NEXT`፣ `PRIOR`፣ `FIRST`፣ `LAST`፣ `ALL`፣ `FORWARD` እና `BACKWARD` ይደግፋሉ፤ `CLOSE` አንድን ወይም ሁሉንም ኩርሰሮች ይዘጋል፤ በማረጋገጥ ወይም በመመለስ ጊዜ ያልተያዙ ኩርሰሮች ይዘጋሉ፣ `WITH HOLD` ደግሞ `0A000` ይመልሳል።
- `now()`፣ `current_timestamp` እና ተመሳሳይ የትእዛዝ ጊዜ በአንድ ትእዛዝ ውስጥ ያሉ ሁሉም ረድፎችና አገላለጾች መካከል ተመሳሳይ ነው።
- `RETURNING` ያልሆነው DML ግን በተግባር ተጠቀሙበታቸው ረድፎች ቁጥር መሠረት `INSERT 0 N`፣ `UPDATE N`፣ `DELETE N` ይፈጥራል።
- `ON CONFLICT DO UPDATE` ከተጋጩት ረድፎች ጀምሮ `SET` ኮሎሞችን ብቻ ይሸፍናል፤ `EXCLUDED` እና የዒላማ ሰንጠረዥ ኮሎሞች በአንድ ጊዜ በአገላለጽ ውስጥ ሊሳተፉ ይችላሉ። `anydb.on_conflict_defer_autoid` ሲነቃ፣ መጀመሪያ የዋና ቁልፍና የተዋሃደ ኢንዴክስ ግጭቶች ይመረመራሉ፣ ከዚያ AutoID ይመደባል፤ ጽሕፈት ሲከሽፍ የመጨረሻው ማመደብ ይመለሳል። በአንድ ትእዛዝ ውስጥ ተመሳሳይ የግጭት ዒላማ ሁለተኛ ጊዜ ሲገኝ `21000` ይመለሳል፤ `DO UPDATE`፣ `DO SELECT` እና `MERGE` እያንዳንዳቸው የ PostgreSQLን መጀመሪያ ዋና መግለጫ ይይዛሉ።

## Tier-2 ችሎታዎች

`SessionHandle` ከፕላነሩ በፊት አንድ ስብስብ የተስፋፉ ትእዛዞችን ያደርጋል፦

- `DO $$ ... $$`፣ `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`፣ `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`፣ `CALL` እና ምንም መለኪያ የሌላቸው `SELECT func()` በ `anydb_plpgsql` ይተረጎማሉና ይፈጸማሉ። የአሁኑ አስጎብኝ የቁጥጥር ፍሰትን፣ ማደረስን፣ `RAISE`ን እና አገላለጾችን ብቻ ይፈጽማል፤ በፈንክሽን አካል ውስጥ የተዋሃደ SQL `0A000` ይመልሳል።
- `CREATE TRIGGER` / `DROP TRIGGER` የ `anydb_trigger` መግለጫዎችን ይመዘግባሉ፤ `INSERT`/`UPDATE`/`DELETE` ከመከናወናቸው በፊትና በኋላ በእያንዳንዱ ክስተት ለአንድ የትእዛዝ ደረጃ `BEFORE`/`AFTER` ትሪገር ይነሳል፤ ቀላልና የተስፋፉ ጥያቄ ፕሮቶኮሎች ተመሳሳይ የትሪገር መንገድን ይከተላሉ፤ የረድፍ ደረጃና transition table ትሪገሮች ግን ልክ አሁንም በኤክዚኩተር የረድፍ ፓይፕላይን ይፈጽማሉ።
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` የ `anydb_partition` ሳጥን ይፈጥራል፤ `partition_for(table, key)` ደግሞ የተገኘውን አካላዊ ፓርቲሽን ይመልሳል።
- `to_tsvector(...) @@ to_tsquery(...)` በቀጥታ በ `anydb_fts` ይገመገማል፤ መለኪያዎቹ በከፍተኛው ደረጃ ላይ ካሉ ኮማዎች ይከፈላሉ፣ በስትሪንግ ውስጥ ያሉ ኮማዎች ግን አይከፈላሉም፤ `LISTEN`/`UNLISTEN`/`NOTIFY` በኢንጂን ውስጥ ባለው የሰሽን ክትትል ሰንጠረዥ ይበተናሉ፤ `take_notification_li()` ደግሞ አውጥቶ ይላካል። `NOTIFY` በትራንዛክሽን ሲያረጋገጡ ብቻ ይላካል፤ መመለስ ወይም ትእዛዝ ሲከሽፍ የተቀመጡ ነገሮች ይወገዳሉ። `rls_visible(table, cmd, ...)` የረድፍ ታይነትን ለመወሰን `RlsPolicy`/`RlsPlan` ይጠቀማል።

## ቶፖሎጂ እና ማቆም

`new()` በ `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` አማካኝነት ኮር ይመርጣል፤ `pin_cpu_li` ባይባስ ከሆነ `Placement::PinList` ይጠቀማል። ገደብ ያለው ኮንቴነር CPUን መያያዝ ሲከለክል የተመረጠውን ኮር ይጠብቃል እና አንድ ግልጽ ማስጠንቀቂያ ይመዘግባል።

`run_topology()` `hio::run_each`ን በመጠቀም በእውነት `N + 1` የተያያዙ ቴረዶችን ይጀምራል፦ እያንዳንዱ ቴረድ በውስጡ `pin_verify` ይጠራል፣ የ Infra ኮሮች የእያንዳንዱ የሥራ ኮር `CoreState` ይሰበስባሉ፣ `ChangeWatcher` ከፈለቀው የመቀበያ ጫፍን ለተጓዳኙ የሥራ ኮር ይሰጣሉ፣ የክፍያ ስሌት ክፍሎችን ያጠናክራሉ፣ እና በእውነተኛው ክላስተር ላይ የ GC ደህንነት ነጥቦችን ወደፊት ይገፋሉ። እያንዳንዱ የሥራ ኮር የኢንጂንን ይገነባል እና ጠራሪው የሰጠውን የሥራ ዑደት ያካሂዳል።

የ Infra ኮሮች የቅደም ተከተል ያለውን የ catalog CDC ፓይፕላይን፣ የ GC ማስተባበርን እና የክፍያ ስሌት ማጠናከርን በብቻቸው ይዛወራሉ፤ የሥራ ኮሮች መካከል ሊጻፍ የሚችል የንግድ ሁኔታ አይካፈሉም። `CdcPipeline` የተረጋገጡ ለውጦችን ወደ ትንሽ `InvalidationKey` ይቀይራል፤ `ChangeWatcher` ደግሞ በማረጋገጥ ቅደም ተከተል ለእያንዳንዱ የሥራ ኮር የ catalog፣ የተከኛ፣ የ AutoID እና የፓርቲሽን ማሳከክያ አሠሪዎች ይልካል። የሥራ ኮር ዙሪያዊ ተራ ሲሞላ፣ ለውጦቹ በአንድ ሙሉ ማሳከክያ ይዋሃዳሉ፤ ከተመለሱ በኋላ እንደገና ይላካሉ፣ ምንም ጥቅልም ያለምንም ማስጠንቀቂያ አይጣልም። በውስጥ የሚገጠም ባለአንድ ቴረድ አሠራር እና `run_topology` ተመሳሳይ የ `ChangeWatcher` ጫፎችን ይጠቀማሉ።

የአንድ ምሳሌ ስሎት በፕሮሰስ ደረጃ የሚሠራ አቶሚክ ምልክት ነው፤ በተመሳሳይ ፕሮሰስ ውስጥ ሁለተኛው ምሳሌ `Error::DuplicateInstance` ይመልሳል፣ የመጀመሪያው ምሳሌ ሲወድቅ ደግሞ ምልክቱ ይለቀቃል። `shutdown()` ሥራ መቀበልን ይቆማል እና ይህን ምልክት ይለቃል፤ የቀረ ምንም ሃንድል አይፈጥርም።
