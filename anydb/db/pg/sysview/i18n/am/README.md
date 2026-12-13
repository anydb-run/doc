# anydb_sysview

የPostgreSQL 19 ምናባዊ የስርዓት ካታሎግ፦ `pg_catalog` እና `information_schema`ን በቀጥታ ይፈጥራል፤ ወደ ዲስክ አይጻፍም፣ አይቀዳምም፣ ለማጣጣምም አይጠብቅም።

ይህ በብዙ ተከራይ አውዶች ውስጥ የስርዓት ሰንጠረዥ ማራባትን ይፈታል፦ ሚሊዮን ሰንጠረዦች ሚሊዮን የፊዚካል ካታሎግ መስመሮችን አይፈጥሩም፤ የደንበኛው የሚያውቃቸው ነገሮች ሁልጊዜ ከአሁኑ ካታሎግ ጋር ይስማማሉ።

## ማጥራት

`VirtualSysTableScan` መስመሮችን በብሎክ ይዞ በፍሰት ይሰጣል። በማካሄድ ጊዜ ሜሞሪው ቋሚ ይሆናል፤ ፒሪካቶች `oid = X`፣ `attrelid = X` ወይም `(relnamespace, relname)` ለአንድ `SYS_META_OID` የነጥብ ፍለጋ ሲተረጉሙ፣ መላውን ኔምስፔስ አይዞሩም።

```rust
use anydb_base::{DatabaseId, RoleId, TenantId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    TenantId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "tenant_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

የ`SessionAuth` `RoleScope` የፊዚካል የሚታይ ክልልን ይወስናል፦ የዳታቤዝ ደረጃ ሚናዎች በአሁኑ ዳታቤዝ ብቻ ያንብባሉ፤ የተከራይ አስተዳዳሪዎች መላውን ተከራይ ያንብባሉ፤ የክላስተር ሱፐርዩዘሮችም በተከራይ መካከል ያልፋሉ። በተከራይ መካከል ያለው ማገንጣት በSQL `WHERE` ላይ አይመሰረትም።

ስታቲክ ዲክሽነሪዎች በኮምፓይል ጊዜ ይፈጠራሉ፦ `pg_type`፣ `pg_proc`፣ `pg_operator`፣ `pg_am`፣ `pg_cast`፣ `pg_language`፣ `pg_collation`፣ `pg_tablespace` እና ሌሎች፤ ፍለጋዎች የሂፕ ሜሞሪ አይመድቡም።

## የካታሎግ ሽፋን

- ዋናው ካታሎግ የPG 17/18/19 ኮሎም ለውጦችን ይይዛል፦ `pg_constraint.contype = 'n'`፣ `conenforced`፣ `conperiod`፣ `pg_database.datlocale`፣ `pg_class.relallfrozen`፣ `pg_class.relrowsecurity` የሰንጠረዡን የመስመር ደህንነት ማብሪያ የሚያንጸባርቀው፣ `pg_attribute.attgenerated`፣ እንዲሁም ሹማ `tableoid` እና `xmin`።
- የሲኩዌንስ፣ ገደብ፣ መነሻ እሴት፣ ፖሊሲ እና ትሬገር OIDዎች በአንድ የስካንሾን ደረጃ መመደቢያ ሰንጠረዥ በቋሚ ቅደም ተከተል ይፈጠራሉ፦ የFNV-1a ሲድ ከመስመራዊ ፍለጋ ጋር፤ ቀደም ሲል የታከሉ OIDዎችን ይጠብቃል፣ ብዙ ነገሮች ፈጽሞ ተመሳሳይ ቁጥር አይወሰዱም።
- `pg_roles`፣ `pg_user`፣ `pg_authid` እና `pg_db_role_setting` ከተከራይ ሚና ካታሎግ ይፈጠራሉ፦ የግንኙነት ገደብ፣ የቅጽበት ጊዜ እና የፍቃድ ምልክቶች ከሚና ሜታዳታ ይወሰዳሉ፤ የዳታቤዝ እና የሚና የጊዜ ማቋረጥ ገደቦች በተናጠል ለማዋቀሪያ መስመሮች ይቀነሳሉ፤ ምንጩ ሚና ሜታዳታ ካልሰጠ ደግሞ ወደ ስሪቱ የራሱ ሚና ይመለሳል።
- `pg_database.datconnlimit` የዳታቤዙን የግንኙነት ገደብ ያንጸባርቃል፤ `0`（የተወረሰ/ያለ ገደብ）ወደ `-1` ይቀየራል።
- የማከታተያ ተመልካቾች የpgAdmin 4 ዳሽቦርድን እና የነገር ዛፍን ይሽፋናሉ፦ `pg_stat_activity`፣ `pg_stat_gssapi`፣ `pg_stat_ssl`፣ `pg_stat_database`፣ `pg_stat_all_tables`፣ `pg_statio_all_*`፣ `pg_statio_all_sequences`፣ `pg_stat_replication`፣ `pg_stat_subscription`፣ `pg_stat_subscription_stats` እና ሌሎች። `rolbypassrls` የሚናውን እውነተኛ `BYPASSRLS` ባህሪ ያንጸባርቃል፤ ሱፐርዩዘር ወደ `true` ይመለሳል።
- ሙሉ `information_schema`፦ `tables`፣ `columns`፣ `views`፣ `schemata`፣ `table_constraints`፣ `key_column_usage`፣ `routines`፣ `parameters`፣ `triggers`፣ `sequences` እና ሌሎች።
- `pg_trigger` ከውጭ ቁልፎች የውስጥ ትሬገር መስመሮችን ይፈጥራል፤ `pg_policy`/`pg_policies` የፖሊሲ ትእዛዞችን፣ የለስላሳ ወይም የቁጥጥር ሁነታን እና የሚና ዝርዝሮችን ይቀነሳሉ፤ `pg_policies.schemaname` ከሰንጠረዡ የመኖሪያ ስክፌማ ይተረጎማል፤ `information_schema.triggers` እና `information_schema.sequences` ከሰንጠረዝ እና ከሲኩዌንስ ካታሎጎች በቀጥታ ይፈጠራሉ።

## የክፍያ ተመልካቾች

`pg_stat_tenant_usage`（9001）ከ`pg_billing_current`（9005）እስከሚደርሱት የሚያንብብ ብቻ ምናባዊ ተመልካቾች ናቸው፤ ለእያንዳንዱ ተከራይ ዜሮ ማከማቻ።

`storage_byte_sec` `u128`ን እና ዘግይቶ ማስተላለፍን ይጠቀማል፦ ዝም ባሉ ዳታቤዞች ባዶ ባኬቶችን አይጽፉም፤ በማንበብ ጊዜ የአሁኑን ሎጂካዊ መጠን በተካሄዱ ሰከንዶች ይባዛል። `pg_stat_tenant_usage` በአንድ ተከራይ ውስጥ ለሚታዩት ሁሉም ዳታቤዞችን ወደ አንድ መስመር ያጠቃልላል፤ የ`pg_billing_current` `storage_gb_month` እና `storage_gib_month`ም በተመሳሳይ ሁኔታ ከተጠቀሙ ባይት-ሰከንዶች ይሰላሉ።

## የስርዓት ፈንክሽኖች

`SysFuncEval` `version()`፣ `current_database()`፣ `current_setting()`፣ `set_config()`፣ `format_type()`፣ `pg_get_expr()`፣ `pg_get_viewdef()`፣ `pg_get_triggerdef()`፣ `pg_get_ruledef()`፣ `pg_get_partkeydef()`፣ `pg_get_partbounddef()`፣ `pg_size_pretty()`፣ የፍቃድ እና የመግለጫ ፈንክሽኖችን ይገመግማል። ትሬገሮች፣ ሪሎች እና ፓርቲሽን መግለጫዎች በ`MetaSource` ምርጫዊ ዘዴዎች በOID ይፈልጋሉ፤ የኢንዴክስ እና የገደብ ፍለጋዎች የስሪቱን የሚታይ ክልል ይሽፋናሉ（የተከራይ አስተዳዳሪዎች እና የክላስተር ሱፐርዩዘሮች ከዳታቤዝ ወደ ዳታቤዝ ሊያልፉ ይችላሉ）፤ ካልተገኘ "አልተገኘም" ስህተት ይመለሳል። `pg_get_viewdef` የቪዩን OIDንም ይቀበላል፤ `pg_database_size` በአሁኑ ሊታይ የሚችለው ዳታቤዝ ውስጥ ይፈልጋል፣ የኢንዴክስ ባይቶችንም ያካትታል። የ`set_config` ለውጦች በተመሳሳይ ስሪት ውስጥ ይታያሉ።
