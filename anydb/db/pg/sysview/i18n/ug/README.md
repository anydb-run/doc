# anydb_sysview

PostgreSQL 19 نىڭ ۋىرتۇئال سىستېما كاتالىگى: ۋاقىت ھەقىقەتلىك ھالەتتە `pg_catalog` بىلەن `information_schema` نى بىرلەشتۈرۈپ ھاسىل قىلىدۇ، دىسكىغا يازمايدۇ، كۆچۈرمەيدۇ، ماسلاشتۇرۇشنى كۈتمەيدۇ.

بۇ كۆپ تەشكىلاتلىق مەنزىرىلەردە سىستېما جەدۋەللىرىنىڭ كېڭىيىش مەسىلىسىنى ھەل قىلىدۇ: بىر مىليون جەدۋەل بىر مىليون فىزىكىلىق كاتالوگ قۇرۇمىنى پەيدا قىلمايدۇ، خېرىدار تەرەپ كۆرىدىغان ئوبيېكتلار ھەمىشە ھازىرقى كاتالوگ بىلەن ماس كېلىدۇ.

## سىكانىرلاش

`VirtualSysTableScan` قاتارلارنى بۆلەك بويىچە ئېقىم شەكلىدە چىقىرىدۇ. تىزىملىگەندە ئىچكى ساقلىغۇچ مىقدارى تۇراقلىق قالىدۇ؛ `oid = X`، `attrelid = X` ياكى `(relnamespace, relname)` شەكلىدىكى شەرتلەر بىر قېتىملىق `SYS_META_OID` نۇقتا ئىزدەشكە تەھلىل قىلىنىدۇ، پۈتكۈل ناملاش مەكانىنى تولۇق ئايلىنىپ چىقمايدۇ.

```rust
use anydb_base::{DatabaseId, RoleId, OrgId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    OrgId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "org_a",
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

`SessionAuth` نىڭ `RoleScope` ى فىزىكىلىق كۆرۈنۈش دائىرىسىنى بەلگىلەيدۇ: ئامبار سەۋىيەلىك رول پەقەت ھازىرقى ئامبارنى ئوقۇيدۇ، تەشكىلات باشقۇرغۇچىسى پۈتكۈل تەشكىلاتنى ئوقۇيدۇ، توپلام سۇپا ئىشلەتكۈچىسى تەشكىلاتلار ئاراسىدا ئوقۇيدۇ. تەشكىلاتلار ئارا ئايرىلىش SQL دىكى `WHERE` غا تايانمايدۇ.

تۇراقلىق سۆزلۈكلەر تەرجىمە قىلىنىش مەزگىلىدە ھاسىل قىلىنىدۇ: `pg_type`، `pg_proc`، `pg_operator`، `pg_am`، `pg_cast`، `pg_language`، `pg_collation`، `pg_tablespace` قاتارلىقلار؛ ئىزدەش جەريانىدا يىغىلما ئىچكى ساقلىغۇچ ئاجرىتىلمايدۇ.

## كاتالوگنى قاپلاش

- ئاساسىي كاتالوگ PG 17/18/19 دىكى ئىستونلارنىڭ تەرەققىياتىنى ئۆز ئىچىگە ئالىدۇ: `pg_constraint.contype = 'n'`، `conenforced`، `conperiod`، `pg_database.datlocale`، `pg_class.relallfrozen`، `pg_class.relrowsecurity` ئارقىلىق جەدۋەلنىڭ قاتار بىخەتەرلىك ھالىتى ئەكس ئەتتۈرۈلىدۇ، شۇنداقلا `pg_attribute.attgenerated`، يوشۇرۇن `tableoid` ۋە `xmin` مۇ بار.
- تەرتىپ، چەكلىمە، كۆڭۈلدىكى قىممەت، سىياسەت ۋە تىرىگگېرنىڭ OID سى بىرلا سنىپتەك بېكىتىلگەن تەرتىپ بويىچە ھاسىل قىلىنىدۇ: FNV-1a تۆۋەنچىسىگە سىزىقلىق ئىزدەش قوشۇلىدۇ؛ ئالدىن ساقلانغان OID لار ئاۋۋال ساقلىنىدۇ، شۇڭا بىر نەچچە نەرسە ئەزەلدىن ئوخشاش نومۇرغا ئېرىشەلمەيدۇ.
- `pg_roles`، `pg_user`، `pg_authid` ۋە `pg_db_role_setting` تەشكىلات رول كاتالوگىدىن بىرلەشتۈرۈپ ھاسىل قىلىنىدۇ: ئۇلىنىش چەكلىمىسى، كۈچلۈك مۇددەت ۋە ھوقۇق بەلگىلىرى رول ماتېرىياللىق سانلىق مەلۇماتلىرىدىن ئېلىنىدۇ، ئامبار ۋە رولنىڭ ۋاقىت چەكلىمىلىرى ئايرىم-ئايرىم ھالدا تەڭشەك قۇرلىرىغا سىزىلىدۇ؛ مەنبە رول ماتېرىياللىق سانلىق مەلۇماتىنى تەمىنلىمىسە، سېسسىيەنىڭ ئۆز رولىغا قايتىدۇ.
- `pg_database.datconnlimit` ئامبارنىڭ ئۇلىنىش چەكلىمىسىنى ئەكس ئەتتۈرىدۇ؛ `0` (مىراس ئېلىش/چەكلىمىسىز) `-1` گە يانداشلىنىدۇ.
- كۆزىتىش كۆرۈنۈشلىرى pgAdmin 4 نىڭ داشبوردى ۋە نەرسە دەرەخىنى قاپلايدۇ: `pg_stat_activity`، `pg_stat_gssapi`، `pg_stat_ssl`، `pg_stat_database`، `pg_stat_all_tables`، `pg_statio_all_*`، `pg_statio_all_sequences`، `pg_stat_replication`، `pg_stat_subscription`، `pg_stat_subscription_stats` قاتارلىقلار. `rolbypassrls` رولنىڭ ھەقىقىي `BYPASSRLS` خۇسۇسىيىتىنى ئەكس ئەتتۈرىدۇ؛ سۇپېر ئىشلەتكۈچىلەر ئۈچۈن راست قىممەتكە قايتىدۇ.
- پۈتكۈل `information_schema` توپلىمى: `tables`، `columns`، `views`، `schemata`، `table_constraints`، `key_column_usage`، `routines`، `parameters`، `triggers`، `sequences` قاتارلىقلار.
- `pg_trigger` تاشقى ئاچقۇچلاردىن ھاسىل قىلىنىدىغان ئىچكى تىرىگگېر قاتارلىرىنى ئۆز ئىچىگە ئالىدۇ؛ `pg_policy`/`pg_policies` سىياسەت بۇيرۇقى، يېنىك ياكى چەكلىك ھالەت ۋە رول تىزىملىكىنى يانداشتۇرىدۇ، `pg_policies.schemaname` جەدۋەل تەۋە مودادىن تەھلىل قىلىنىدۇ؛ `information_schema.triggers` ۋە `information_schema.sequences` جەدۋەل ۋە تەرتىپ كاتالىگىدىن ۋاقىت ھەقىقەتلىك ھالەتتە ھاسىل قىلىنىدۇ.

## ھەق ئېلىش كۆرۈنۈشلىرى

`pg_stat_org_usage` (9001) دىن `pg_billing_current` (9005) گىچە بولغانلار پەقەت ئوقۇشقا يارىرايدىغان ۋىرتۇئال كۆرۈنۈشلەر بولۇپ، ھەر بىر تەشكىلات ئۈچۈن نۆل ساقلىغۇچ ئىشلىتىدۇ.

`storage_byte_sec` `u128` ۋە كېچىكتۈرۈپ ھېسابلاش ئۇسۇلىنى ئىشلىتىدۇ: بوش تۇرغان ئامبارلار بوش ھۆججەتلەرنى يازمايدۇ، ئوقۇغاندا ھازىرقى لوگىكىلىق چوڭلۇقنى ئۆتكەن سېكۇنت سانىغا كۆپەيتىدۇ. `pg_stat_org_usage` ئوخشاش تەشكىلاتتىكى كۆرۈنەرلىك بارلىق ئامبارلارنى بىر قۇرغا جەمئىيلاشتۇرىدۇ؛ `pg_billing_current` نىڭ `storage_gb_month` ۋە `storage_gib_month` قىممەتلىرىمۇ شۇنىڭدەك ھېسابلاپ ئۆتكۈزۈلگەن بايت-سېكۇنتقا ئاساسەن ھېسابلىنىدۇ.

## سىستېما فۇنكسىيەلىرى

`SysFuncEval` `version()`، `current_database()`، `current_setting()`، `set_config()`، `format_type()`، `pg_get_expr()`، `pg_get_viewdef()`، `pg_get_triggerdef()`، `pg_get_ruledef()`، `pg_get_partkeydef()`، `pg_get_partbounddef()`، `pg_size_pretty()` ۋە ھوقۇق، تەسۋىر فۇنكسىيەلىرى قاتارلىقلارنى باھالايدۇ. تىرىگېر، قائىدە ۋە بۆلۈش تەسۋىرلىگۈچىلىرى `MetaSource` نىڭ تاللانما ئۇسۇللىرى ئارقىلىق OID بويىچە سۈرۈشتۈرۈلىدۇ؛ ئىندېكس ۋە چەكلىمىلەرنى ئىزدەش سېسسىيەنىڭ كۆرۈنەرلىك دائىرىسىنى قاپلايدۇ (تەشكىلات باشقۇرغۇچىلىرى ۋە توپلام سۇپا ئىشلەتكۈچىلىرى ئامبارلار ئاراسىدا ئىزدەيالايدۇ)، تاپىلمىسا «تاپىلمىدى» خاتالىقى قايتۇرۇلىدۇ. `pg_get_viewdef` شۇنداقلا كۆرۈنۈش OID سىنى قوبۇل قىلىدۇ؛ `pg_database_size` ھازىر كۆرۈنەرلىك بولغان ئامباردا ئىزدەيدۇ ۋە ئىندېكس بايتلىرىنىمۇ ھېسابلاشقا كىرگۈزىدۇ. `set_config` ئارقىلىق قىلىنغان ئۆزگەرتىشلەر شۇ سېسسىيە ئىچىدە كۆرۈنىدۇ.
