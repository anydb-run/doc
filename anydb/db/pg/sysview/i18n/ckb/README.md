# anydb_sysview

دایرێکتۆری سیستەمی مەجازیی PostgreSQL 19: `pg_catalog` و `information_schema` لە ڕاستەوخۆدا دایەستراو دەکات، لەسەر دیسک نەدەنێت، نەکۆپیا دەکات، نەچاوەڕێی هاوکاتکردن دەکات.

کێشەی گەشەکردنەوەی خشتە سیستەمییەکان لە دیمەنی چەندخاوەنیدا چارەسەر دەکات: یەک ملیۆن خشتە، یەک ملیۆن ڕیزی دایرێکتۆری فیزیکی دروست ناکات؛ ئەو شتانەی کڕیار دەیبینێت هەمیشە لەگەڵ دایرێکتۆری ئێستا یەکدەگرنەوە.

## پشکنین

`VirtualSysTableScan` ڕیزەکان بە بلۆک و بە جەریان دەردەخات. لە کاتی ژماردندا بیرگە جێگیر دەمێنێتەوە؛ پێوەرەکانی `oid = X`، `attrelid = X` یان `(relnamespace, relname)` وەک پشکنینێکی تاکانەی `SYS_META_OID` شیکردنەوە دەکرێن، تەواوی ناوبانگەکە نەپشکنرێت.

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

`RoleScope` لە `SessionAuth` مەودای بینینی فیزیکی دیاری دەکات: ڕۆڵی ئاستی بنکەدراوە تەنها بنکەدراوەی ئێستا دەخوێنێتەوە، بەڕێوەبەری خاوەن هەموو خاوەنەکە دەخوێنێتەوە، بەکارهێنەری سەرەوەی کڵاستەر لە نێوان خاوەنەکاندا دەڕوات. جیاکردنەوەی نێوان خاوەنەکان پشت بە `WHERE`ی SQL نابەستێت.

فەرهەنگی جێگیر لە کاتی کۆدکردندا دروست دەکرێت: `pg_type`، `pg_proc`، `pg_operator`، `pg_am`، `pg_cast`، `pg_language`، `pg_collation`، `pg_tablespace` و هتد؛ پشکنینەکان هیچ بیرگەیەکی heap تەرخان ناکەن.

## داپۆشینی دایرێکتۆری

- دایرێکتۆری ناوەندی گەشەکردنی ستوونەکانی PG 17/18/19 لەخۆ دەگرێت: `pg_constraint.contype = 'n'`، `conenforced`، `conperiod`، `pg_database.datlocale`، `pg_class.relallfrozen`، `pg_class.relrowsecurity` کە دۆخی سوودگرتنی ڕیزی خشتە پیشان دەدات، `pg_attribute.attgenerated`، هەروەها `tableoid` و `xmin`ی نهێنی.
- OIDی زنجیرەکان، سنووردارکردنەکان، بەهای پێشوەختەکان، سیاسەتەکان و هاندەرەکان لەلایەن هەمان خشتەی ئاستی snapshot و بە ڕیزبەندیی جێگیرەوە تەرخان دەکرێت: فێدی FNV-1a لەگەڵ پشکنینی هێڵی، سەرەتا ئەو OIDە هەڵگیراوانە پارێزراو دەمێننەوە، چەند شتێک هەرگیز ژمارەی یەکسان بەدەست ناهێنن.
- `pg_roles`، `pg_user`، `pg_authid` و `pg_db_role_setting` لە دایرێکتۆری ڕۆڵەکانی خاوەنەوە دایەستراو دەکرێن: سنووری پەیوەندی، ماوەی دروستی و ئاماژەکانی مۆڵەت لە مێتادای ڕۆڵەوە وەردەگرن، سنووری کاتی بنکەدراوە و ڕۆڵ بەجیا وەک ڕیزی ڕێکخستن پیشان دەدرێن؛ ئەگەر سەرچاوە مێتادای ڕۆڵ نەبەخشێت، گەڕانەوە بۆ ڕۆڵی خودی دانوستاندن دەکات.
- `pg_database.datconnlimit` سنووری پەیوەندیی بنکەدراوە پیشان دەدات، `0` (میراتگیر/بێسنوور) بە `-1` دەگۆڕدرێت.
- دیمەنە چاودێرییەکان داشبۆرد و دارە شتەکانی pgAdmin 4 داپۆشن: `pg_stat_activity`، `pg_stat_gssapi`، `pg_stat_ssl`، `pg_stat_database`، `pg_stat_all_tables`، `pg_statio_all_*`، `pg_statio_all_sequences`، `pg_stat_replication`، `pg_stat_subscription`، `pg_stat_subscription_stats` و هتد. `rolbypassrls` خاسیەتی ڕاستەقینەی `BYPASSRLS`ی ڕۆڵ پیشان دەدات، بۆ بەکارهێنەری سەرەوە گەڕانەوە بە ڕاست دەکات.
- تەواوی `information_schema`: `tables`، `columns`، `views`، `schemata`، `table_constraints`، `key_column_usage`، `routines`، `parameters`، `triggers`، `sequences` و هتد.
- `pg_trigger` لە کلیلە دەرەکییەکانەوە ڕیزی هاندەری ناوخۆ دروست دەکات، `pg_policy`/`pg_policies` فەرمانی سیاسەت، دۆخی نەرم یان توند و لیستی ڕۆڵەکان پیشان دەدات، `pg_policies.schemaname` لە مۆدێلی سەربە خشتەکەوە شیکردنەوە دەکرێت؛ `information_schema.triggers` و `information_schema.sequences` لە دایرێکتۆری خشتە و زنجیرەکان بە شێوەی ڕاستەوخۆ دایەستراو دەکرێن.

## دیمەنەکانی حیسابکردن

`pg_stat_tenant_usage` (9001) تا `pg_billing_current` (9005) دیمەنی مەجازیی تەنها-خوێندنەوەن، بۆ هەر خاوەنێک هەڵگرتنێکیان نییە.

`storage_byte_sec` لە `u128` و گواستنەوەی دواخراو بەکار دەهێنێت: بنکەدراوە بێ‌کار هیچ بۆکێکی بەتاڵ نانووسێت؛ لە کاتی خوێندنەوەدا قەبارەی لۆجیکی ئێستا بە ژمارەی چرکەکانی تێپەڕبوو ضرب دەکرێت. `pg_stat_tenant_usage` هەموو بنکەدراوە بینراوەکانی هەمان خاوەن لە یەک ڕیزدا کۆ دەکاتەوە؛ `storage_gb_month` و `storage_gib_month` لە `pg_billing_current` هەمان شێوە لەسەر بنەمای byte-secondە گواسترانەوەکان حیساب دەکرێن.

## فانکشنە سیستەمییەکان

`SysFuncEval` فانکشنەکانی `version()`، `current_database()`، `current_setting()`، `set_config()`، `format_type()`، `pg_get_expr()`، `pg_get_viewdef()`، `pg_get_triggerdef()`، `pg_get_ruledef()`، `pg_get_partkeydef()`، `pg_get_partbounddef()`، `pg_size_pretty()`، فانکشنەکانی مۆڵەت و وەسف و هتد هەڵدەسەنگێنێت. وەسفی هاندەر، ڕێساکان و دابەشکەرەکان بە ڕێگەی مێتۆدی هەڵبژاردەی `MetaSource` و بە OID دەپشکنرێن، گەڕانی ئیندێکس و سنووردارکردن مەودای بینینی دانوستاندن داپۆشێن (بەڕێوەبەری خاوەن و بەکارهێنەری سەرەوەی کڵاستەر دەتوانن بە بنکەدراوە جیاوازەکانەوە بڕۆن)، ئەگەر نەدۆزرێتەوە هەڵەی «نەدۆزرایەوە» دەگەڕێتەوە. `pg_get_viewdef` هەروەها OIDی بینین وەردەگرێت؛ `pg_database_size` لە بنکەدراوەی بینراوی ئێستادا دەگەڕێت و بایتەکانی ئیندێکسیش لە حیسابدا دەگرێت. گۆڕانکارییەکانی `set_config` لە هەمان دانوستاندندا بینراو دەبن.
