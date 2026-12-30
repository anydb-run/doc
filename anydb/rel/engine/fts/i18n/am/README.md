# anydb_fts

የ anydb ሦስት የሁለተኛ ደረጃ ችሎታዎች፦ የሙሉ ጽሑፍ ፍለጋ፣ የመስመር ደረጃ ደህንነት እና የክላስተር ክስተት ማሳወቂያ።

ሦስቱ ሥር ሥርዓቶች እርስ በርሳቸው ገለልተኛ ናቸው፣ ሁሉም በነጠላ-ኮር ባለቤትነት ዲዛይን ላይ ይመሰራሉ፦ ሴሽኖች፣ የመደብ ማከማቻዎች እና የማከማቻ ሃንድሎች በቀስተ ነገሮች መካከል አይካፈሉም፤ ኮሮች መካከል ደግሞ መልእክቶች በ `hio_mesh` ብቻ ይተላለፋሉ።

## የሙሉ ጽሑፍ ፍለጋ

`TsVector` ቃላትን፣ ቦታዎቻቸውን እና ክብደታቸውን በሉክሲኮግራፊክ ቅደም ተከተል ይቀብላል፤ `TsQuery` ደግሞ `&`፣ `|`፣ `!` እና `<->` ቦታዊ ሐረጎችን ይደግፋል።

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

የእንግሊዝኛ ኮንፊገሬሽን የተሰረዙ ቃላትን ይጥላል፣ ግን የቦታ ቆጣጠራ እንደተለመደው ይቀጥላል፤ ስለዚህ በተሰረዙ ቃላት መካከል ያለው የሐረግ ርቀት ከ PostgreSQL ጋር ይስማማል። ምደባው ASCII ወደ አነስተኛ ፊደል ለውጥ ብቻ ይደርጋል፤ ባለብዙ-ባይት ፊደላት ግን እንደዋናቸው ባይቶች ይቆያሉ።

ተገልብጧዊ ኢንዴክሱ አንድን ሙሉ የposting list ወደ አንድ ቁልፍ አያስገባም። ሁሉም መስመሮች `t{phys}_i{idx}{scope}` ቅድመ ቅጥያን ይካፈላሉ፤ `ShardedGin::with_prefix` ደግሞ ከSQL ውጭ ያሉ ሞተሮች `v{org}{db}V{ver}` የሎጂክ ቅድመ ቅጥያን እንዲጠቀሙ ያስችላል፦

- `\x00 || ቃል || \x01 || u48 ሽፋን`፦ የተጨመቀ ሽፋን፤ እሴቱ `roaring::RoaringBitmap` ሲሆን፣ እያንዳንዱ ሽፋን ቢበዛ `2^16` የዶክመንት ማዛወሪያዎችን ይይዛል።
- `\x02 || doc_id`፦ ከዶክመንት ወደ ሃንድል የሚያሳይ ቀላል መስመር፤ `\x03 || ዓይነት || ሃንድል`፦ ከሃንድል ወደ የዶክመንት ቁጥር የሚያሳይ መስመር።
- `\x04 || ቃል || \x01 || doc_id`፦ በመስመር ላይ ጽሑፍ ለመጨመር የሚያገለግል `+1` / `-1` መጨመሪያ።
- `\x06 || doc_id`፦ ሙሉ `tsvector`፤ ሐረግ ወይም የማስተካከያ ትክክለኛ ማረጋገጫ ሲኖር ብቻ ይነበባል።
- `\x07 || doc_id`፦ የBM25 ስታቲስቲክስ መስመር፤ የዶክመንትን ርዝመት እና የእያንዳንዱን ቃል ድግግሞሽ ይመዝግባል፤ ስለዚህ ለማስተካከያ ሙሉውን ቬክተር እንደገና መንበብ አያስፈልግም።

የዶክመንት ቁጥሮች በ `anydb_autoid` የ `GinDoc` ቅደም ተከተል ይመደባሉ፤ መልሶ መጀመር፣ መሰረዝ እና ማጨድም ቁጥሮቹን ወደ ኋላ አያደርጉም።

የቡልያን ማግለያ መጀመሪያ ጥያቄውን ወደ ሳፊክስ ፕሮግራም ይቀርጻል፣ ከዚያም በተደጋጋሚ ያስከትላል፤ ለእያንዳንዱ ኖድ የተሸፈነ future አይፈጥርም። `Not` የዶክመንት መስመሮችን በስትሪም የተቃራኒ ስካን ይፈትሻል፤ ከዚህ በፊት ሁሉንም ዶክመንቶች በቁም ነገር አያዘጋጅም። የ `And` አሉታዊ አባላት በቀጥታ ከቀደሙት ውጤቶች ይቀነሳሉ። የሐረግ ተቃራኒ እና በክብደት የተደረገ ተቃራኒ ግን በቦታ ወይም በክብደት ትክክለኛ ማረጋገጫ ያስፈልጋቸዋል፤ ስለዚህ ሙሉ የሚቀርብ ስብስብ ይቆያል፣ የመመለሻ ማረጋገጫም ይጠቀማል። የመመለሻ ማረጋገጫው በ `SCAN_PAGE` ተከፋፍሎ ቬክተሮችን እና ሃንድሎችን ይነበባል፤ ስለዚህ ሰፊ ጥያቄዎች ሁሉንም ቬክተሮች በአንድ ጊዜ በማከማቻ ውስጥ አይይዙም።

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

በምርት አካባቢ `TiKvGinStore` `GinStore`ን ከአሁኑ `SqlTxn` ጋር ያሳሰብታል፤ እያንዳንዱ የማንበብ ወይም የማስገባት ዘዴ መጀመሪያ የጥሪውን `TimeoutBudget` ይፈትሻል እና ይተገብረዋል፤ የጊዜ ገደቡ ከጠፋ በቡድን ጥያቄዎችን ከመላኩ በፊት `Error::Timeout` ይመልሳል። የ `GinStore` የቀረ አፈጻጸም ለአትክልት እና ለሙከራ ሊጠቀም ይችላል።

## የመስመር ደረጃ ደህንነት

`RlsPolicy` ከ `pg_policy` አንድ መስመር ጋር ይዛመዳል። `RlsPlanner::compile` አንድን `RlsRequest` ወደ `using`፣ `check`፣ የደህንነት መከላከያ እና የመደብ ማከማቻ ቁልፍ ይቀርጻል።

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

የሚዛመዱ ሕጎች ከ PostgreSQL ጋር ይስማማሉ፦ `PERMISSIVE` ፖሊሲዎች መጀመሪያ `OR` ያደርጋሉ፣ `RESTRICTIVE` ፖሊሲዎች ደግሞ `AND` ያደርጋሉ፤ በሁለቱ ቡድኖች መካከልም `AND` ይሠራል። ምንም የሚመለከት `PERMISSIVE` ፖሊሲ ከሌለ በነባሪ ይከለክላል። የፖሊሲው `role_li` ባዶ ከሆነ `PUBLIC` ማለት ነው።

`WITH CHECK` `INSERT`፣ `UPDATE`፣ `INSERT ... ON CONFLICT DO UPDATE`፣ `MERGE` እና `COPY FROM`ን ይሸፍናል። የማዘመን ትዕዛዝ `WITH CHECK`ን ካልጻፈ ወደ `USING` ይመለሳል። ማረጋገጫው ካልተሳካ `Error::RlsViolation` ይመለሳል፣ SQLSTATE ደግሞ `42501` ነው። የስህተት ሪፖርቱ `USING` ብቻ የተሳተፈውን ወይም ለ `SELECT` ብቻ የተጠቀመውን ፖሊሲ ሳይሆን፣ በእውነት `WITH CHECK` አገላለጽን የገደለውን የመጀመሪያ ፖሊሲ ያሳያል።

`LEAKPROOF` መከላከያው የፖሊሲውን ሁኔታ ወደ ሁለት ክፍሎች ይከፍላል፦

- `barrier.pushdown` leakproof አገላለጾችን ብቻ ይይዛል፤ በደህና ወደ ማከማቻ ወይም ኢንዴክስ ሊወርድ ይችላል፤
- `barrier.local` የቀሩትን አገላለጾች ይይዛል፤ በመከላከያው ላይ መገምገም አለበት።

ተጠቃሚ የሰጠው non-leakproof ሁኔታ ከፖሊሲው ሁኔታ በፊት ምንም ጊዜ አይፈጸምም፤ `1 / (secret - 10)` በፖሊሲው የተደበቁትን መስመሮች አይታይም። `AND` በየአባሉ ይከፈላል፤ በ `OR` ውስጥ አንድ non-leakproof ቅርንጫፍ ካለ መላው `OR` በአካባቢው ይቆያል።


የመደብ ማከማቻ ቁልፍ `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` የታይነት ደህንነት ዐውድ ከተተረጎመ በኋላ የሚገኘውን ተግባራዊ ሚና፣ እንዲሁም በሁኔታው ውስጥ የተረጋጋውን የሞዴል A ስፋት ይጠብቃል። `SECURITY DEFINER` ታይነቶች በባለቤት ሚና ላይ ተመርኩዘው ፖሊሲዎችን ይዛመዳሉ፤ እንዲሁም `SecurityMode::definer` በኩል የባለቤቱን `bypass_rls`/`is_owner` ምልክቶች በግልጽ ይዘው ያልፋሉ። ስለዚህ `BYPASSRLS` ወይም የጠረጴዛው ባለቤት ማንነት ያላቸው ጥሪዎችም የዚህን ፋንክሽን ፈቃዶች ማሳደግ አይችሉም፤ `SECURITY INVOKER` ደግሞ የጥሪውን የራሱ ምልክቶች ይጠቀማል።

`INSERT ... ON CONFLICT DO UPDATE` እና `MERGE` በአንድ ትዕዛዝ ውስጥ በርካታ ቅርንጫፎችን ሊከተሉ ይችላሉ። `RlsPlan::branch_check_li` እና `branch_using_li` ለእያንዳንዱ እርምጃ የተለየ ሁኔታ ይቆጠራሉ፤ `enforce_branch` እና `visible_branch` በእውነት የተፈጸሙትን ቅርንጫፎች ብቻ ይፈትሻሉ፤ `enforce` ግን የሁሉንም ቅርንጫፎች ጥንቃቄያዊ `AND` ይጠብቃል።

`FilterPlan::barrier` የፖሊሲውን ሁኔታ ከተጠቃሚው ሁኔታ ጋር ከተዋሃደ በኋላም መከላከያ እንደሚያስፈልግ ያሳያል። ፖሊሲዎቹ ሁሉ leakproof ቢሆኑም፣ የተጠቃሚው ሁኔታ leakproof ካልሆነ ይህ ምልክት እንደገና እውነት ይሆናል።

## የክላስተር ማሳወቂያ

`NotifyBuffer` በትሬዝን ውስጥ `NOTIFY`ን ለጊዜው ይቀብላል፦

- የጭነቱ ከፍተኛ ወሰን 8000 ባይቶች፣ የቻናል ስሙ ከፍተኛ ወሰን 63 ባይቶች፤
- በአንድ ትሬዝን ውስጥ `(ቻናል, ጭነት)` ይደራረባል፤
- `SAVEPOINT` የመዝጊያውን ጥልቀት ይመዝግባል፤ `RELEASE` የውስጥ ንብረቱን ማሳወቂያዎች ወደ ወለዱ ደረጃ ይዋሃዳል፤ `ROLLBACK TO` ግን የውስጥ ንብረቱን ብቻ ይጥላል፤
- `commit_buffer` የህይወት ማሳወቂያን በተመሳሳይ ትራንዝክሽን ውስጥ ያለው `MutationOverlay` ወደጽፋል፣ ጠራሚው `COMMIT` ሲጠራ ብቻ ነው።

`SYS_NOTIFY_LOG` ቁልፍ እንደሚከተለው ነው፦

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

ሁሉም ስካኖች እና GC ከ `(org_id, database_id)` ቅድመ-ቅጥያ ጀምረው ይጀምራሉ፤ በድርጅቶች መካከል አይታዩም። የጊዜ ባኬቶች በ TSO ፊዚካዊ ሚሊሰከንድ መሠረት በየ60 ሰከንዱ ይከፈላሉ፤ GC ሙሉ ባኬቶችን ብቻ ይሰርዛል፣ የአሁኑን ባኬት ግን አይነካም።

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` በሚገነባበት ጊዜ የመጀመሪያውን `now_tso` ይቀበላል፤ ከዚህ የጊዜ መለኪያ ጀምሮ ይመዘገባል፣ ከዚህ በፊት ያለውን ታሪክ ደግሞ አይጫወተውም። `poll` በየጊዜው ከዚህ የውሃ ደረጃ እንደገና ይመረመራል፣ በቋሚ ቁልፎችንም በመጠቀም ድግምት ያስወግዳል፦ ቁልፎቹ በ `start_ts` ይመደባሉ፣ ትራንዝክሽኖች ግን በማስገባት ቅደም-ተከተል ይታያሉ። የቁልፍ ቅደም-ተከተልን ለውሃ ደረጃ ከተጠቀሙ፣ በኋላ የተላኩ ረዘም-ያሉ ትራንዝክሽኖች ለዘላለም ይተዋሉ። የድግምት ስብስቡ የዚህን ትክክለኛነት ለመጠበቅ የሚከፈል ዋጋ ነው፤ `advance_since_ts` የውሃ ደረጃውን ወደ GC ደህንነት-የተረጋገጠ የማስገባት ወሰን ያራምዳል፣ ከዚያ በታች ያሉትን ሁሉም ቁልፎችም ያጽዳል፤ በዚህም ረዘም-የሚቀጥል ምዝገባ ውስጥ የስብስቡ መጠን ወሰን-ያለው ሆኖ ይቆያል።

`poll` የ `'A'` ፍሬም ወደ ዒላማው የስሌት ሰንጠረዥ ያስገባል፣ ከዚያም በ `WakeMatrix` ውስጥ ያለውን `CoreWakeGate` በመጠቀም ተዛማጁን Worker Core ያነቃል፤ በሥራ ላይ ያለ ኮር የስርዓት ጥሪ አያመነጭም፣ በእርግጥ የሚነቃው በመተኛት ጠርዝ ላይ ብቻ ነው። `drain_core_frame_li` የአንድን ኮር ሁሉም ለልኬት-የተዘጋጁ ፍሬሞችን ወደ Infra Core ይሰጣል፤ Infra Core ደግሞ በ mesh ይላካቸዋል። በመጨረሻ `SessionNotifyQueue` በWorker Core ራሱ ይይዛል፣ `ready_for_query`ንም ጠርቶ ይለቀቀዋል።

የእያንዳንዱ ስሌት ፍሬሞች በ `ReadyForQuery('I')` ጠርዝ ላይ ብቻ ይለቀቃሉ። በ `T` ወይም `E` ጠርዝ ላይ ግን በካሽ ውስጥ ይቆያሉ፤ ስለዚህ ማሳወቂያዎች በብዙ-መስኮች `DataRow` መካከል አይገቡም።

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## የአጠቃቀም ገደቦች

- አንድ ኢንዴክስ፣ አንድ የቻናል ምዝገባ ስብስብ በአንድ ኮር ይታደራሉ፤ ጽሑፈኞች ሜሞሪን አይካፈሉም፣ በኮሮች መካከል ደግሞ በ `hio_mesh` ይላካሉ።
- በሰነድ ውስጥ ያሉ ቦታዎች `u16`ን ይጠቀማሉ፤ አንድ ሰነድ 16383 የቃላት ቦታዎችን ሊወክል ይችላል።
- ቃላትን ሲከፋፍል የASCIIን ትልልቅና ትናንሽ ፊደላት ብቻ ያዋህዳል፤ ቃል-ከፋዩ ሥርዓተ-ቃል አይሠራም፣ የ `english` አወቃቀርም የማስወገጃ ቃላትን ብቻ ያጣላል።
- የቦታ ፍሬዝ የስሪት መጥፎዎች ታጋሪ ወይም የፍሬዝ ሰንሰለት መሆን አለባቸው፤ ቡዎሊያን ሲብ-ገለፃ ከ `<->` ጋር ሲካተቱ የቦታ ክልል ማዋሣት አይቻልም።
- `NotifyHub` በ Hub ደረጃ ማይ ፍርጅ ይገባል፤ በክል ብቃዝ ክፍተት ዘገምተኛ የተፈረመ ተግባራት እንዳይጠፉ ያረጋግጣል፤ የቀጣይ ዕይታ ማስፋሻ በራሱ የቁልፍ ቅደም ትኛ አይደለም።
- `drain_core_frame_li` የድር ቀጠል ምቆረት ነጥብ ነው፤ ፍሬዝ ከ Hub ገጣፈ ቀርቶ በ mesh አማካኝነት ስገዝ ያሸጋግጣለውን Worker ላይ ይደርሳል።
- GC በሙሉ ጊዜ ፓልቲት ይሰራል፤ ከሚከተለው ፓልቲት አስቀድሞ አይረጋጭም።

## ፈተና

`engine/fts/tests/` የሚከተለውን ይሸፍናል፦

- የመከፋፈያ ብዙ የሚገኙ ቃላት ጋፋትና ዝማኔ ተፈጥሯ። ፈተናው ከመከፋፈያ ድንበር በፊት የፋይል ቁጥሮችን ይጀምራል፤ ራስ-ሰር ተፈጥሮ፣ በእጅ በማጥፋት ገለልተኛና ከመተፈጠሩ በፊትና በኋላ የተገኙት ትክክለኛነት ያረጋግጣል፤
- ፍሬዝ `<->` እና ርቀት `<N>`፣ ትስማይ ወይም ጥገና፤
- RLS ፀጥና/ቅዝቃዜ ጋፋቶች፣ ከፍተኛ ገደባ፣ `WITH CHECK` ለ `42501`፣ ON CONFLICT/`MERGE` ቅርብ ማረጋገጫ፣ `LEAKPROOF` ቅጥያ፣ ሞዴል A ሁለት-ክፍልና የቅጥያ ቅልጥ፤
- ማስታወቂያ ብቃዝ፣ `SAVEPOINT` ተመላሽ፣ ቁልፍ/ተመላሽ ዕይታ ማስፋሻ፣ ድርጅትና የዲተቤዝ ገደባ፣ ማስጀመሪያ ታሪክ አይተመልስም፣ ዘገምተኛ የተፈረመ ተግባራት፣ የድር ቀጠል ፍሬዝ ምቆረት፣ የተጠበቀ ቀጠል ማምጣት፣ `ReadyForQuery('I')` ፍሬዝ ድንበር።
