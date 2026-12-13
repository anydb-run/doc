# anydb_sysview

PostgreSQL 19 نىڭ ۋىرتۇئال سىستېما كاتالىگى: ۋاقىت ھەقىقەتلىك ھالەتتە `pg_catalog` بىلەن `information_schema` نى بىرلەشتۈرۈپ ھاسىل قىلىدۇ، دىسكىغا يازمايدۇ، كۆچۈرمەيدۇ، ماسلاشتۇرۇشنى كۈتمەيدۇ.

ئۇ كۆپ ئىجارەدار مەنزىرىسىدە سىستېما جەدۋەللىرىنىڭ كۆپىيىپ كېتىش مەسىلىسىنى ھەل قىلىدۇ: بىر مىليون جەدۋەل بولسىمۇ، فىزىكىلىق كاتالوگتا بىر مىليون قاتار پەيدا بولمايدۇ؛ خېرىدار كۆرىدىغان نەرسىلەر ھەمىشە ھازىرقى كاتالوققا ماس كېلىدۇ.

## سىكانىرلاش

`VirtualSysTableScan` قاتارلارنى بۆلەك بويىچە ئېقىم شەكلىدە چىقىرىدۇ. تىزىملىگەندە ئىچكى ساقلىغۇچ مىقدارى تۇراقلىق قالىدۇ؛ `oid = X`، `attrelid = X` ياكى `(relnamespace, relname)` شەكلىدىكى شەرتلەر بىر قېتىملىق `SYS_META_OID` نۇقتا ئىزدەشكە تەھلىل قىلىنىدۇ، پۈتكۈل ناملاش مەكانىنى تولۇق ئايلىنىپ چىقمايدۇ.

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

`SessionAuth` نىڭ `RoleScope` ى فىزىكىلىق كۆرۈنۈش دائىرىسىنى بەلگىلەيدۇ: ئامبار سەۋىيەسىدىكى رول پەقەت ھازىرقى ئامبارنىلا ئوقۇيدۇ، ئىجارەدار باشقۇرغۇچى پۈتكۈل ئىجارەدارنى ئوقۇيدۇ، توپلام سۇپېر ئىشلەتكۈچىسى بولسا ئىجارەدارلار ئارىلىقىدا كىرىدۇ. ئىجارەدارلار ئارىلىقىدىكى ئايرىلىش SQL دىكى `WHERE` غا تايانمايدۇ.

تۇراقلىق سۆزلۈكلەر تەرجىمە قىلىنىش مەزگىلىدە ھاسىل قىلىنىدۇ: `pg_type`، `pg_proc`، `pg_operator`، `pg_am`، `pg_cast`، `pg_language`، `pg_collation`، `pg_tablespace` قاتارلىقلار؛ ئىزدەش جەريانىدا يىغىلما ئىچكى ساقلىغۇچ ئاجرىتىلمايدۇ.

## كاتالوگنى قاپلاش

- ئاساسىي كاتالوگ PG 17/18/19 دىكى ئىستونلارنىڭ تەرەققىياتىنى ئۆز ئىچىگە ئالىدۇ: `pg_constraint.contype = 'n'`، `conenforced`، `conperiod`، `pg_database.datlocale`، `pg_class.relallfrozen`، `pg_class.relrowsecurity` ئارقىلىق جەدۋەلنىڭ قاتار بىخەتەرلىك ھالىتى ئەكس ئەتتۈرۈلىدۇ، شۇنداقلا `pg_attribute.attgenerated`، يوشۇرۇن `tableoid` ۋە `xmin` مۇ بار.
- تەرتىپ، چەكلىمە، كۆڭۈلدىكى قىممەت، سىياسەت ۋە تىرىگگېرنىڭ OID سى بىرلا سنىپتەك بېكىتىلگەن تەرتىپ بويىچە ھاسىل قىلىنىدۇ: FNV-1a تۆۋەنچىسىگە سىزىقلىق ئىزدەش قوشۇلىدۇ؛ ئالدىن ساقلانغان OID لار ئاۋۋال ساقلىنىدۇ، شۇڭا بىر نەچچە نەرسە ئەزەلدىن ئوخشاش نومۇرغا ئېرىشەلمەيدۇ.
- `pg_roles`، `pg_user`، `pg_authid` ۋە `pg_db_role_setting` ئىجارەدار رول كاتالىگىدىن ھاسىل قىلىنىدۇ: ئۇلىنىش چەكلىمىسى، كۈچلۈك مۇددەت ۋە ھوقۇق بەلگىلىرى رول ماتېرىياللىرىدىن ئېلىنىدۇ؛ ئامبار ۋە رولنىڭ ۋاقىت چەكلىمىلىرى ئايرىم-ئايرىم ھالدا تەڭشەك قاتارلىرىغا يانداشلىنىدۇ. مەنبە رول ماتېرىياللىرىنى تەمىنلىمىسە، سىياسەت ئۆزىدىكى رولغا قايتىدۇ.
- `pg_database.datconnlimit` ئامبارنىڭ ئۇلىنىش چەكلىمىسىنى ئەكس ئەتتۈرىدۇ؛ `0` (مىراس ئېلىش/چەكلىمىسىز) `-1` گە يانداشلىنىدۇ.
- كۆزىتىش كۆرۈنۈشلىرى pgAdmin 4 نىڭ داشبوردى ۋە نەرسە دەرەخىنى قاپلايدۇ: `pg_stat_activity`، `pg_stat_gssapi`، `pg_stat_ssl`، `pg_stat_database`، `pg_stat_all_tables`، `pg_statio_all_*`، `pg_statio_all_sequences`، `pg_stat_replication`، `pg_stat_subscription`، `pg_stat_subscription_stats` قاتارلىقلار. `rolbypassrls` رولنىڭ ھەقىقىي `BYPASSRLS` خۇسۇسىيىتىنى ئەكس ئەتتۈرىدۇ؛ سۇپېر ئىشلەتكۈچىلەر ئۈچۈن راست قىممەتكە قايتىدۇ.
- پۈتكۈل `information_schema` توپلىمى: `tables`، `columns`، `views`، `schemata`، `table_constraints`، `key_column_usage`، `routines`، `parameters`، `triggers`، `sequences` قاتارلىقلار.
- `pg_trigger` تاشقى ئاچقۇچلاردىن ھاسىل قىلىنىدىغان ئىچكى تىرىگگېر قاتارلىرىنى ئۆز ئىچىگە ئالىدۇ؛ `pg_policy`/`pg_policies` سىياسەت بۇيرۇقى، يېنىك ياكى چەكلىك ھالەت ۋە رول تىزىملىكىنى يانداشتۇرىدۇ، `pg_policies.schemaname` جەدۋەل تەۋە مودادىن تەھلىل قىلىنىدۇ؛ `information_schema.triggers` ۋە `information_schema.sequences` جەدۋەل ۋە تەرتىپ كاتالىگىدىن ۋاقىت ھەقىقەتلىك ھالەتتە ھاسىل قىلىنىدۇ.

## ھەق ئېلىش كۆرۈنۈشلىرى

`pg_stat_tenant_usage` (9001) دىن `pg_billing_current` (9005) گىچە بولغانلار پەقەت ئوقۇشقا بولىدىغان ۋىرتۇئال كۆرۈنۈشلەر بولۇپ، ھەر بىر ئىجارەدار ئۈچۈن ھېچقانداق ساقلىغۇچ ئىشلىتىلمەيدۇ.

`storage_byte_sec` `u128` ۋە كېچىكتۈرۈلگەن ھېسابلاشنى ئىشلىتىدۇ: بوش ئامبارلار بوش ھۆججەت بۆلىكى يازمايدۇ؛ ئوقۇغاندا ھازىرقى لوگىكىلىق چوڭلۇقنى ئۆتكەن سېكۇنت سانىغا كۆپەيتىدۇ. `pg_stat_tenant_usage` بىر ئىجارەدارغا تەۋە كۆرۈنەرلىك بارلىق ئامبارلارنى بىر قاتاردا جەمئىيلاشتۇرىدۇ؛ `pg_billing_current` نىڭ `storage_gb_month` ۋە `storage_gib_month` قىممەتلىرىمۇ شۇنداق ھېسابلاپ ئۆتكۈزۈلگەن بايت-سېكۇنتقا ئاساسلىنىدۇ.

## سىستېما فۇنكسىيەلىرى

`SysFuncEval` `version()`، `current_database()`، `current_setting()`، `set_config()`، `format_type()`، `pg_get_expr()`، `pg_get_viewdef()`، `pg_get_triggerdef()`، `pg_get_ruledef()`، `pg_get_partkeydef()`، `pg_get_partbounddef()`، `pg_size_pretty()`، ھوقۇق ۋە تەسۋىر فۇنكسىيەلىرى قاتارلىقلارنى باھالايدۇ. تىرىگگېر، قائىدە ۋە بۆلۈش تەسۋىرلىگۈچىلىرى `MetaSource` نىڭ تاللانما ئۇسۇللىرى ئارقىلىق OID بويىچە ئىزدىلىدۇ؛ ئىندېكس ۋە چەكلىمە ئىزدەش سىياسەت ئىشلەتكۈچىسىنىڭ كۆرۈنۈش دائىرىسىنى قاپلايدۇ (ئىجارەدار باشقۇرغۇچى ۋە توپلام سۇپېر ئىشلەتكۈچىسى ئامبارلار ئارىلىقىدا ئىزدەيدۇ)، تاپىلمىسا «تاپىلمىدى» خاتالىقى قايتۇرۇلىدۇ. `pg_get_viewdef` كۆرۈنۈش OID سىنىمۇ قوبۇل قىلىدۇ؛ `pg_database_size` ھازىر كۆرۈنۈۋاتقان ئامباردا ئىزدەيدۇ ۋە ئىندېكس بايتلىرىنىمۇ ھېسابلايدۇ. `set_config` ئارقىلىق قىلىنغان ئۆزگەرتىشلەر شۇ سىياسەت ئىشلەتكۈچىسىنىڭ ئۆزىدە كۆرۈنىدۇ.
