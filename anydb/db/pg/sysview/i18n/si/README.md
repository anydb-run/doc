# anydb_sysview

PostgreSQL 19 හි වර්ථුල පද්ධති නිරුක්තිය: `pg_catalog` සහ `information_schema` තත්කාලීනව සංයෝජනය කරයි; තැටියට ලිවීමක් නැත, පිටපත්කරණයක් නැත, සමකරණයට බලා සිටීමක් නැත.

එය බහු සංවිධාන අවස්ථාවල පද්ධති වගු පිම්බීමේ ගැටලුව විසඳයි: වගු මිලියනයක් තිබුණද භෞතික නිරුක්තියේ පේළි මිලියනයක් නිර්මාණය නොවන අතර, පාරිභෝගිකයාට පෙනෙන වස්තු සැමවිටම වර්තමාන නිරුක්තියට අනුකූල වේ.

## ස්කෑන් කිරීම

`VirtualSysTableScan` කෑන් වාරයේදී පේළි ප්‍රවාහයෙන් පිටකරයි. සංඛ්‍යානය කිරීමේදී මතකය ස්ථාවරව පවතී; `oid = X`, `attrelid = X` හෝ `(relnamespace, relname)` වැනි ප්‍රඩිකේට් `SYS_META_OID` ලක්ෂ්‍ය සෙවීමක් ලෙස විශ්ලේෂණය වන අතර, සම්පූර්ණ නාම අවකාශය සංචාරණය නොකරයි.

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

`SessionAuth` හි `RoleScope` භෞතිකව දැකිය හැකි පරාසය තීරණය කරයි: දත්ත සමුදා මට්ටමේ භූමිකාවකට වර්තමාන දත්ත සමුදාය පමණක් කියවිය හැක, සංවිධාන පරිපාලකයාට සම්පූර්ණ සංවිධානය කියවිය හැක, ක්ලස්ටර් සුපිරි පරිශීලකයාට සංවිධාන හරහා ප්‍රවේශ විය හැක. සංවිධාන අතර වෙන්කර තැබීම SQL `WHERE` මත රඳා නොපවතී.

ස්ථාවර ශබ්දකෝෂ සංකලන කාලයේදී නිර්මාණය වේ: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` ආදිය; ප්‍රශ්නයකට හීප් මතකය වෙන් නොකෙරේ.

## නිරුක්ති ආවරණය

- මූලික නිරුක්තිය PG 17/18/19 හි තීරු පරිණාමය ඇතුළත් කරයි: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (වගුවේ පේළි ආරක්ෂක ස්විචය පිළිබිඹු කරයි), `pg_attribute.attgenerated`, මෙන්ම අප්‍රකාශිත `tableoid` සහ `xmin` යනාදිය.
- අනුක්‍රම, සීමා, ඩිෆෝල්ට්, ප්‍රතිපත්ති සහ ට්‍රිගර්වල OID එකම ස්නැප්ෂොට් මට්ටමේ වෙන්කරන වගුවකින් නියත පිළිවෙළකට නිර්මාණය වේ: FNV-1a බීජය සහ රේඛීය සෝදනය භාවිත කරමින්, පෙර සුරැකුණු OID පළමුව වෙන් කරගන්නා අතර, විවිධ වස්තු කිසිදා එකම සංඛ්‍යාවක් ලබා නොගනී.
- `pg_roles`, `pg_user`, `pg_authid` සහ `pg_db_role_setting` සංවිධාන භූමිකා නිරුක්තියෙන් සංයෝජනය වේ: සම්බන්ධතා උපරිම සීමා, වලංගු කාල සීමා සහ අවසර සංඥා භූමිකා මෙටාදතාවලින් ලබාගනී; දත්ත සමුදා සහ භූමිකා සඳහා කාලසීමා උපරිමයන් පිළිවෙළින් සැකසුම් පේළි ලෙස ප්‍රක්ෂේපණය වේ; මූලාශ්‍රය භූමිකා මෙටාදතා සපයන්නේ නැත්නම්, සැසියේම භූමිකාවට ආපසු හැරේ.
- `pg_database.datconnlimit` දත්ත සමුදායේ සම්බන්ධතා උපරිම සීමාව පිළිබිඹු කරයි; `0` (වාරසාගත/සීමාවක් නැත) `-1` ලෙස සම්බන්ධ වේ.
- නිරීක්ෂණ දෘශ්‍ය pgAdmin 4 ඩැෂ්බෝර්ඩ් සහ වස්තු ගස ආවරණය කරයි: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` ආදිය. `rolbypassrls` භූමිකාවේ සැබෑ `BYPASSRLS` ගුණාංගය පිළිබිඹු කරයි; සුපිරි පරිශීලකයන් සඳහා එය `true` ලෙස ආපසු හැරේ.
- `information_schema` සම්පූර්ණ කට්ටලය: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` ආදිය.
- `pg_trigger` විදේශ ප්‍රතිබින්දු සඳහා අභ්‍යන්තර ට්‍රිගර් පේළි නිර්මාණය කරයි; `pg_policy`/`pg_policies` ප්‍රතිපත්ති නියෝග, සැහැල්ලු හෝ සීමිත මාදිලි සහ භූමිකා ලැයිස්තු ප්‍රක්ෂේපණය කරයි; `pg_policies.schemaname` වගුව අයත් වන මෝස්තරයෙන් විශ්ලේෂණය වේ; `information_schema.triggers` සහ `information_schema.sequences` වගු හා අනුක්‍රම නිරුක්තිවලින් තත්කාලීනව සංයෝජනය වේ.

## ගාස්තු දෘශ්‍ය

`pg_stat_org_usage` (9001) සිට `pg_billing_current` (9005) දක්වා කියවීමට පමණක් හැකි වර්ථුල දෘශ්‍ය වන අතර, සංවිධානයකට ගබඩා භාවිතය ශුන්‍යයි.

`storage_byte_sec` `u128` සහ ප්‍රමාදිත පරිවර්තනය භාවිත කරයි: නිෂ්ක්‍රිය දත්ත සමුදා හිස් බාල්දි ලිවීමක් නොකරන අතර, කියවීමේදී වර්තමාන තාර්කික ප්‍රමාණය ගතවූ තත්පර සංඛ්‍යාවෙන් ගුණ කරයි. `pg_stat_org_usage` එකම සංවිධානයක් යටතේ දැකිය හැකි සියලු දත්ත සමුදා එක් පේළියකට එක්රැස් කරයි; `pg_billing_current` හි `storage_gb_month` සහ `storage_gib_month` ද පරිවර්තනයෙන් පසු බයිට්-තත්පර මත පදනම්ව ගණනය වේ.

## පද්ධති ශ්‍රිත

`SysFuncEval` විසින් `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, අවසර හා විස්තර ශ්‍රිත ඇතුළු ශ්‍රිත ඇගයේ. ට්‍රිගර්, රීල් සහ විභාජන විස්තරකරුවන් `MetaSource` හි විකල්ප ක්‍රම මඟින් OID අනුව සෙවේ; දර්ශක සහ සීමා සෙවීම සැසියේ දැකිය හැකි පරාසය ආවරණය කරයි (සංවිධාන පරිපාලකයන්ට සහ ක්ලස්ටර් සුපිරි පරිශීලකයන්ට දත්ත සමුදා හරහා ප්‍රවේශ විය හැකිය); අඩු වූ විට "සොයාගත නොහැක" දෝෂයක් ආපසු දෙයි. `pg_get_viewdef` දර්ශනයක OID ද පිළිගනී; `pg_database_size` දැකිය හැකි දත්ත සමුදාය තුළ සෙවීම සහ දර්ශක බයිට් ද ගණනය කරයි. `set_config` මඟින් සිදු කරන වෙනස්කම් එකම සැසිය තුළ දැකිය හැකිය.
