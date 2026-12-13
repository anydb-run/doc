# anydb_pg_server

የ anydb የ PostgreSQL 19 የሰሰራ ስቴት ማሽን፦ የማረጋገጫ ምዝገባ፣ የ SQL እና የምትክ ፕሮቶኮል ማከፋፈል፣ አምስት ዓይነት ጊዜ ማብቂያዎች፣ የተንቀሳቃሽ አልባ ግንኙነቶችን ማቆየት።

## ወንድ ችግር ይፈታል

`pg/net` ባይቶችን ለመቀበልና ለመላክ እንዲሁም TLS ሃንድሸክን ብቻ ይሠራል፤ ሞተሩም SQL እና የምትክ መገናኛዎችን ብቻ ያጋልጣል። በሁለቱ መካከል ግን ሌላ የፕሮቶኮል ስቴት ማሽን ያስፈልጋል። ይህ crate ያንን ክፍተት ይሞላል፦ `StartupMessage`ን ወደ ምዝገባ ጥያቄ ይተርጉማል፣ በታክስ አማካይነት የ SCRAM-SHA-256 ማረጋገጫን ያጠናቅቃል፣ ከዚያም ቀጣዮቹን መልእክቶች በስንጠታቸው ወደ `SqlSessionSpi` ወይም `ReplHandlerSpi` ይላካቸዋል。

ሰሰራው ሁልጊዜ ግንኙነቱን የቀበለው `hio` ኮር ላይ ይቆያል። በሥራ ጊዜ በኮሮች መካከል የሚዘጋጁ መቆለፊያዎች፣ አቶሚክ ቆጠራዎች ወይም የሚካፈል የሰሰራ ሁኔታ የለም፤ የተንቀሳቃሽ አልባ ግንኙነቶችም ተልዕኮዎችንም ሆነ ታይመሮችን አይይዙም።

## አርክቴክቸር

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> የታክስ፣ ዳታቤዝ እና ሚደራጅ መቶሪያዎች
      |
      +-- SqlSessionSpi      ቀላል ጥያቄዎች፣ የተስፋፉ ጥያቄዎች፣ አፈጻጸም እና ሪቨርስ
      +-- ReplHandlerSpi     replication=database ትዕዛዞች እና የ CopyBoth ፍሰቶች
```

`Server<S, R, A>` ለሦስት SPI ጄኔሪኮችን ይዟል፦ `S` SQLን ያፈጻጽማል፣ `R` ምትክን ይቆጣጠራል፣ `A` ደግሞ የምዝገባ መቶሪያዎችን ይተርጉማል እና የግንኙነት ኳታን ያረጋግጣል። በተጨማሪም `SessionOpenSpi` ማረጋገጫው ከተሳካ በኋላ የ `S` እና `R` ኢንስታንሶችን ይፈጥራል።

`Server::stat()` በዚህ ኮር ላይ ያለውን `ServerStat` ይመልሳል፤ በውስጡ `active()` የተመዘገቡትን የሰሰራ ብዛት፣ `idle()` ደግሞ የተቀመጡትን የግንኙነት ብዛት ያመለክታል። ሁለቱም `Cell` ቆጠራዎች ሲሆኑ፣ በተመሳሳይ reactor ላይ ያለው የማስተዳደሪያ ክፍል በቀጥታ ሊያነበው ይችላል።

## ለስላሳ ማጥፋት

`stop` ከተመታ በኋላ የቀበረው ተልዕኮ ይወጣል፣ `Server::run` ደግሞ በቅደም ተከተል፦

1. በተንቀሳቃሽ አልባዎች ዝርዝር ውስጥ ያሉትን ግንኙነቶች አንድ በአንድ ወስዶ፣ `FATAL 57P01`（`terminating connection due to administrator command`）ከላከ በኋላ ይዝጋል እና ወጫፍን ይለቃል፤
2. `ServerCfg::shutdown_grace`（በነባሪ 30 ሰከንድ）ውስጥ የሚንቀሳቀሱት ሰሰራዎች ሥራቸውን እስኪያጠናቅቁ ይጠብቃል፤
3. ጊዜው ከጨረሰ በኋላ ገና የተመዘገቡትን ሰሰራዎች ለ `CancelRegistry::abort_all` ይጠራል፣ አስፈጻጸሚው እንዲሪቨርስ ያደርጋል፤
4. ሰሰራዎች በሁለት ፍሬሞች መካከል ሲጠብቁ የማቋረጫ ምልክቶችንም ይከታተላሉ፤ ስለዚህ ማጥፋት ወይም ማሰረዝ የንባብን ሊያንቀሳቅስና መጀመሪያ ሪቨርስን ሊያጠናቅቅ ይችላል። ገና የታገዱትን ሰሰራዎች ደግሞ የተልዕኮ ማያያዣዎች ይሰረዛቸዋል፤ ይህም ማጥፋት ለማይጠናቀቅ ጊዜ እንዳይጠብቅ ያረጋግጣል።

## አጠቃቀም

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// በእያንዳንዱ ኮር ላይ አንድ ጊዜ ይገነባል፤ CancelCfg ምርጫዊ ሲሆን፣ በኮሮች መካከል ለ CancelRequest ይጠቅማል።
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_tenant: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // listenerን ጠሪው በ net አወቃቀር ይያያዛል፤ examples እና የውህደት ሙከራዎችን ይመልከቱ።
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` የ `Disabled`ን አወቃቀር "ያለ ምስክር ወረቀት፣ `SSLRequest` ወደ `N` የሚመልስ" ያደርገዋል፤ የ `Require`ን መግደምም እስከ የመነሻ ፓኬጅ ደረጃ ይዘገያል፣ በዚህም ለደንበኛው በቀጥታ ግንኙነቱን ከመቁረጥ ይልቅ `28000`ን ለመመለስ ያስችላል።

## መነሻ እና ምዝገባ

`StartupMessage` የ `user`፣ `database`፣ `options`፣ `tenant` እና `replication=database`ን ይደግፋል。

ዋናው ስሪት 3 መሆን አለበት፤ ሁለተኛው ስሪት ከ 3.2 በላይ ከሆነ ወደ 3.2 ይወርዳል፣ ከዚያም መጀመሪያ `NegotiateProtocolVersion`ን ይልካል። በ `_pq_.` የሚጀምሩ ያልታወቁ የመነሻ መለኪያዎችም በዚሁ መልእክት ይመለሳሉ፤ ደንበኛውም በዚህ መሠረት የትኞቹ የፕሮቶኮል ማስፋፊያዎች ተቀባይነት እንዳላገኙ ይወስናል።

የታክስ ምንጮች በቅድሚያ ቅደም ተከተል ይተረጎማሉ፦

1. በ TLS SNI ውስጥ ያለው `<tenant>.domain`፤
2. `options -c tenant=...` ወይም `-c anydb.tenant=...`፤
3. የተዋሃደ የሚደራጅ ስም `<role>@<tenant>`፤
4. ለአንድ ታክስ ወይም ለተዋሃደ ውህደት በአወቃቀሩ የተወሰነው ነባሪ ታክስ።

`EngineAuthSpi` በ `(tenant_id, name)` መሠረት የታክስን የተነጠለ ሚደራጅ፣ ዳታቤዝ እና የጊዜ ማብቂያ ወሰኖችን ይመልሳል፤ ከዚያም `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)`ን ያረጋግጣል፣ ኳታው ከተቀረበ ደግሞ `53300`ን ይመልሳል。

ማረጋገጫው ሁልጊዜ SCRAM-SHA-256ን ይጠቀማል፣ የማረጋገጫ ንዑስ-ዋናውም ከሚደራጁ `TenantRole.credential` ይመጣል። የሚደራጁ `rolvaliduntil`（`TenantRole.valid_until_us`）ከጊዜ አልፎ የተቀረበ ከሆነ እንዲሁ በ `28P01` ይገደባል፤ ደንበኛውም በዚህ መሠረት የስዋል ስህተትን ከምስክር ወረቀት ጊዜ ማብቂያ ሊለይ አይችልም። ስኬት ከተገኘ በኋላ በ PG 19 ቅደም ተከተል `server_version=19.0`፣ `server_version_num=190000`፣ ኢንኮዲንግ፣ `DateStyle`፣ `TimeZone`፣ `integer_datetimes`፣ `standard_conforming_strings` እና `is_superuser` ይላካሉ፤ ከዚያም `BackendKeyData` እና የመጀመሪያው `ReadyForQuery` ይላካሉ。

`SessionIdentity` በማረጋገጫ ጊዜ አንድ ጊዜ ብቻ ይጻፋል፣ ከዚያም `Rc<SessionIdentity>` በመሆን በሚንቀሳቀሉ ሰሰራዎች እና በተቀመጡ ግንኙነቶች መካከል ይካፈላል፤ በውስጡ ያለው የዳታቤዝ ስም ገለልተኛ ስም ሲሆን፣ በመመዝገቢያው ውስጥ ካለው `pg_database.datname` ጋር ይስማማል።

## የጥያቄ ፕሮቶኮል

ቀላል ጥያቄዎች በከፍተኛው ደረጃ ላይ ባሉት ነጥብ-ኮማዎች ይከፈላሉ፤ ከፋሊንግ `anydb_parser` ሊክሰር ይጠቀማል፣ ስለዚህ በቃናዎች፣ በዶላር ማጣቀሻዎች፣ በአስተያየቶች እና በተሸፈኑ ስትሪንጎች ውስጥ ያሉ ነጥብ-ኮማዎች በስህተት አይከፈሉም። አንዱ ቃል ከተሳሳተ ቀጣዮቹን ቃላት ማፈጸም ይቆማል።

የተስፋፉ ጥያቄዎች `Parse`፣ `Bind`፣ `Describe`፣ `Execute`፣ `Close`፣ `Flush` እና `Sync`ን ይደግፋሉ。 ስህተት ከተፈጸመ `Sync` ድረስ የሚመጡትን መልእክቶች ይዘልላሉ፤ `Execute` የ `max_row`ን ወሰን ከደረሰ ደግሞ `PortalSuspended`ን ይመልሳል。

`SET TRANSACTION SNAPSHOT '<id>'` ከትራንዚክሽን ብሎክ ውጭ ከሆነ `25001`ን ይመልሳል፤ በትራንዚክሽን ውስጥ ከሆነ ግን ሙሉውን ክላስተር ስኔት ለማያያዝ ወደ አስፈጻጸሚው ይላካል።

## የምትክ ማከፋፈል

`replication=database` ማያያዝ ሙሉ በሙሉ ወደ የማባዣ ንብርብር አይተላለፍም። እያንዳንዱ ቀላል የጥያቄ ክፍል መጀመሪያ የማባዣ ትእዛዝ መሆኑን ይገመገማል፦ `IDENTIFY_SYSTEM`፣ `CREATE_REPLICATION_SLOT`፣ `START_REPLICATION` እና ሌሎች ወደ `ReplHandlerSpi` ይገባሉ፤ ሌሎቹ ግን SQL ሆነው ይቀራሉ። አንድ ማያያዝ በተከታታይ `BEGIN`፣ `COPY ... TO STDOUT` እና `START_REPLICATION`ን ሊያስፈጽም ይችላል፤ ይህም PG 19 የ `CreateSubscription` እና tablesyncን ይደግፋል።

`START_REPLICATION` የሚመልሰው ፍሰት በ `CopyBothResponse`፣ `CopyData`፣ `CopyDone` እና `CommandComplete` ይመዘገባል፤ በተመሳሳይም ከታዛዥ ወገን የሚመጣውን `StandbyStatusUpdate` ያንብባል።

## የጊዜ ገደብ

አምስቱም GUCዎች በ `EffectiveTimeout::resolve(session, tenant, database, role)` ይሰላሉ፤ እያንዳንዱ ንብርብር ከዜሮ የተለየውን ዝቅተኛውን እሴት ይወስዳል። `0` ማለት ይህ ንብርብር አልተወሰነም ሲሆን፣ የላይኛውን ንብርብር ገደብ ሊያጠፋ አይችልም፤ በአጠቃላይ የሚሠራ ጠንካራ የላይኛው ገደብ የለም።

| GUC | SQLSTATE | ደረጃ |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR፣ በእውነተኛ የመቆለፊያ ምታት ጊዜ ብቻ ይቆጠራል፤ ከstatement ጋር በአንድ ጊዜ ሲያልቅ ቅድሚያ ይሰጠዋል |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

የጊዜ ገደብ፣ ማሰረዝ እና መቋረጥ ሁሉ መጀመሪያ `AbortToken`ን ያነሳሳሉ፤ ከዚያም `abort_and_rollback()`ን በመጠራት የግድነት መቆለፊያዎችን እና ያልተረጋገጡን ትራንዞክሽኖች ይለቃሉ።

የታክስ አጋጅ፣ የዳታቤዝ እና የሚደር ገደቦች በመግቢያ ጊዜ ወደ ሊለወጥ የማይችለው `SessionIdentity` ይጻፋሉ፤ እያንዳንዱ `SET` ከተደረገ በኋላ እነዚህን ገደቦች መሠረት በማድረግ እንደገና ይሰላሉ። የተረጋገጠ ማያያዝ በኋላ የቀነሱትን የመረጃ መዋቅር ገደብ ለማወቅ እንደገና መግባት አለበት።

ሴሽኑ እንዲሁም `anydb.on_conflict_defer_autoid`ን (በነባሪ `on`) ያጋልጣል፤ ይህም በ `SET`፣ `SHOW` እና `RESET` በቀጥታ ይመለሳል።

## ዝም ባሉ ማያያዞች

ሴሽን `ReadyForQuery('I')` ላይ ሲሆን እና የማንበብና የማስገባት ቡፈሮች ባዶ ሲሆኑ ይደርቃል፦

- socket እና ቀለል ያለው `PgIdleSession` በ `anydb_net::IdleConnPool` ውስጥ ይቀመጣሉ፤ ይህ መዋቅር ከ112 ባይቶች አይበልጥም፤ የማረጋገጫ መረጃው `Rc<SessionIdentity>` በመጠቀም ይካፈላል፣ የማንነት መረጃውንም አይቀዳደርም፤
- የታቀመ ማያያዝ የአፈጻጸም ተግባር፣ ታይመር ወይም የንቃት ማሰረዝ መዝገብ አይይዝም፤ በ `IdleCancel` ውስጥ የማሰረዝ ምንጭን እና ቋሚ ርዝመት ያለውን ቁልፍ ብቻ ይይዛል፤
- `GucDelta` እና `PrepTable` በ `Box` በፍላጎት ይይዛሉ፤ በጥልቅ ማረፊያ ጊዜ ወደ `DehydratedOverlay` ይሰረዛሉ፣ በመልሶ ማስጀመር ጊዜም እንደገና ይመዘገባሉ፤
- በየሰከንዱ አንድ ጊዜ ረቂቅ ማጥናት `idle_session_timeout`ን ይተገብራል፤ ሲገኝ ማያያዙን እንደገና ይወስዳል እና `FATAL 57P05`ን ይልካል፤
- ማያያዙ እንደገና ለማንበብ ሲችል ከዝምታ ስብስቡ ይወሰዳል፤ አፈጻጸምን እንደገና ይከፍታል፣ GUCን እና ስያሜ ያላቸውን ቀድሞ የተዘጋጁ ትእዛዞችን ይመልሳል፣ ከዚያም መልእክቶቹን ማቀናበር ይቀጥላል። የማንሳትና የመዝጊያ መንገዶቹ የማያያዝ ተቀባይን `StreamCfg` ይከተላሉ፤ ወደ ነባሪ አወቃቀር አይመለሱም።

አካላዊ socket የማቀመጫ መንገድ ስለሌለው፣ `ServerCfg.idle_park` ለእሱ በራሱ ይዘጋል፤ ሴሽኑም ንቁ ሆኖ ይቀራል።

## ማሰረዝ

ንቁ ማያያዞች በ `CancelRegistry` ውስጥ የቁልፉን ቋሚ ርዝመት ያለው MAC ይዘጋሉ። ፕሮቶኮል 3.0 የ4 ባይት ቁልፍን ሲጠቀም፣ ፕሮቶኮል 3.2 ደግሞ ከዚያ የተገኘውን የ16 ባይት ቁልፍ ይጠቀማል፤ ምርመራዎቹ ሁሉ ቋሚ ጊዜ ይወስዳሉ።

ዝም ባሉ ማያያዞች የ `CancelRegistry` አባልነት አይይዙም፤ የማሰረዝ ምንጭን እና ቋሚ ርዝመት ያለውን ቁልፍ የያዘ የታቀመ አባልነት ብቻ ይይዛሉ፦ `CancelRequest` ከደረሰ በኋላ በ `pid`፣ `conn_epoch` እና የፕሮቶኮል ስሪት መሠረት እንደገና ይገኛል እና ይነጻጸራል። ማሰረዙ በ `CancelHub` በኩል ማያያዙ የሚገኝበትን ኮር ይደርሳል፣ በምታት ላይ ያለውን statement ያነቃል፤ የታቀመው ማያያዝ በሚቀጥለው ማጥናት ጊዜ `57014`ን ሲቀበል ይዘጋል።

## የማስተላለፍ ደህንነት

- `Disabled`፦ ምንም ምስክር ወረቀት የለም፣ `SSLRequest` ወደ `N` ይመለሳል፣ ግልጽ ጽሑፍንም ይቀበላል።
- `Allow`፦ አንድ የማያያዝ ተቀባይ ግልጽ ጽሑፍንና TLSን በአንድ ጊዜ ይቀበላል፤ የPG 17ን በቀጥታ TLS የሚጠቀም `0x16` መነሻ እና የከርነል TLS ማራከብ ይደግፋል።
- `Require`፦ ግልጽ ጽሑፍን በመጀመር `28000` ይመለሳል፤ የታክስ አጋጅ `require_tls`ም `28000` ይመለሳል።

SNI በማስተላለፍ ክፍል በ `serve_conn` ጊዜ ይላካል። የ `pg/net` አሁናዊ ተቀባይ SNIን አያጋልጥም፤ በምርት ጊዜ የሚገኘው መግቢያ ነባሪውን ታክስ አጋጅ ወይም `options`/የተዋሃደ የሚደር ስም በመጠቀም መንገዱን ይወስናል፤ ለሙከራ ግን SNI በቀጥታ ተላክቶ የቅድሚያ ደረጃውን ይተካል።

## ሙከራ

የውህደት ሙከራዎች እውነተኛ የዙር TCP እና TLS ማያያዞችን ይጠቀማሉ፣ እንዲሁም ሦስቱን SPI የሚያስፈጽሙ ማስመሰያ አፈጻጸሞችን ያካትታሉ፦

- መጀመር፣ የመለኪያዎች ድንገተኛ ግፊት፣ `user@tenant`፣ `options`፣ SNI፣ SCRAM እና `28P01`፤
- ብዙ statements ላይ ስህተት ሲኖር መቆም፣ የ `ErrorResponse` ሙሉ ሜዳዎች፣ የተስፋፋ ጥያቄ `'E'` ሁኔታ እና `Sync` መልሶ ማስጀመር፣ `PortalSuspended`፤
- `replication=database` በአንድ ማያያዝ ውስጥ SQLንና የማባዣ ትእዛዞችን ይዞ ይደራጃል፤
- አምስቱ የጊዜ ገደቦች፣ የታክስ አጋጅ ገደቦች፣ ዜሮ እሴትን የማስተላለፍ ሁኔታ እና FATAL መዝጊያ፤
- `CancelRequest` የንቁ እና የታቀመ ሁለት መንገዶች፣ የስህተት ቁልፍ፣ 3.0 እና 3.2፤
- `IdleTcpSet` ማቀመጥ/ማንሳት፣ GUC እና ቀድሞ የተዘጋጁ ትእዛዞችን መልሶ ማስጀመር፣ በጥልቅ ማረፊያ ጊዜ ወደ ገጽ ማስተላለፍ፤
- TLS ማሻሻል፣ በቀጥታ TLS እና `Disabled` ወደ `N` መመለስ።

ማስኬድ፦

```text
cargo nextest run -p anydb_pg_server
```
