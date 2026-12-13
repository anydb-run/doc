# anydb_sysview

ឯកសារប្រព័ន្ធភាពជាក់ស្តែងរបស់ PostgreSQL 19៖ សង់ផល `pg_catalog` និង `information_schema` តាមពេលវេលាជាក់ស្តែង ដោយមិនកត់ទុកលើថាស មិនចម្លង និងមិនរង់ចាំការសម្របសម្រួល។

វាដោះស្រាយបញ្ហាផ្លាតផ្ចេញរបស់តារាងប្រព័ន្ធក្នុងស្ថានភាពប្រើប្រាស់រួមជាច្រើន៖ តារាងមួយលានមិនបង្កើតឯកសារផ្លូវការមួយលានទេ ហើយវត្ថុដែលអតិថិជនមើលឃើញតែងតែត្រូវគ្នានឹងឯកសារបច្ចុប្បន្ន។

## ការស្កេន

`VirtualSysTableScan` បញ្ចេញជួរតាមលំហូរជាប្លុក។ ក្នុងពេលរាប់ អង្គចងចាំនៅថេរ; លក្ខខណ្ឌ `oid = X`、`attrelid = X` ឬ `(relnamespace, relname)` ត្រូវបានវិភាគទៅជាការស្វែងរកត្រង់ `SYS_META_OID` មួយដង ដោយមិនចាំបាច់ឆ្លងកាត់បណ្តាញឈ្មោះទាំងមូល។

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

`RoleScope` របស់ `SessionAuth` កំណត់ដែនអាចមើលឃើញតាមផ្លូវការ៖ តួនាទីកម្រិតមូលដ្ឋានទិន្នន័យអាចមើលបានតែមូលដ្ឋានទិន្នន័យបច្ចុប្បន្ន អ្នកគ្រប់គ្រងក្រុមអាចមើលបានទាំងក្រុម ហើយអ្នកប្រើកំពូលក្រុមអាចឆ្លងកាត់ក្រុម។ ការបំបែកឆ្លងក្រុមមិនពឹងផ្អែកលើ SQL `WHERE` ទេ។

ពាក្យសព្ទថេរត្រូវបានបង្កើតនៅពេលកុំព្យូទ័រ៖ `pg_type`、`pg_proc`、`pg_operator`、`pg_am`、`pg_cast`、`pg_language`、`pg_collation`、`pg_tablespace` ជាដើម ហើយការស្វែងរកមិនចំណាយអង្គចងចាំ heap ទេ។

## ការគ្របដណ្ដប់ឯកសារ

- ឯកសារស្នូលរួមមានការវិវត្តជំហាននៃជួរ PG 17/18/19៖ `pg_constraint.contype = 'n'`、`conenforced`、`conperiod`、`pg_database.datlocale`、`pg_class.relallfrozen`、`pg_class.relrowsecurity` ដែលឆ្លុះបញ្ចាំងបិទបញ្ចូលសុវត្ថិភាពជួររបស់តារាង、`pg_attribute.attgenerated` ព្រមទាំង `tableoid`、`xmin` ដែលលាក់ខ្លួន។
- OID របស់លំដាប់ កំហិត តម្លៃស្តង់ដារ គោលនយោបាយ និងត្រីហ្គឺរត្រូវបានបង្កើតដោយតារាងកំណត់កម្រិតស្នាប់តែមួយតាមលំដាប់ថេរ៖ ប្រើគ្រាប់ FNV-1a រួមនឹងការស្វែងរកតាមបន្ទាត់ ដោយរក្សាទុក OID ដែលបានផ្ទុករួចសិន ហើយវត្ថុជាច្រើនមិនធ្លាប់មានលេខដូចគ្នា។
- `pg_roles`、`pg_user`、`pg_authid` និង `pg_db_role_setting` ត្រូវបានសង់ពីឯកសារតួនាទីក្រុម៖ ដែនកំណត់ការតភ្ជាប់ រយៈពេលសុពលភាព និងសញ្ញាសម្គាល់សិទ្ធិយកពីទិន្នន័យមេតាតួនាទី ហើយដែនកំណត់ពេលវេលារំលងរបស់មូលដ្ឋានទិន្នន័យ និងតួនាទីត្រូវបានបញ្ចាំងជាជួរការកំណត់; ប្រសិនបើប្រភពមិនផ្តល់ទិន្នន័យមេតាតួនាទីទេ វាត្រឡប់ទៅប្រើតួនាទីរបស់ស្ថានីយផ្ទាល់វិញ។
- `pg_database.datconnlimit` ឆ្លុះបញ្ចាំងដែនកំណត់ការតភ្ជាប់របស់មូលដ្ឋានទិន្នន័យ ហើយ `0`（ស្របតាម/មិនកំណត់）ត្រូវបានផ្លាស់ទៅជា `-1`។
- ទិដ្ឋភាពតាមដានគ្របដណ្ដប់តារាងបញ្ជាក់ និងដើមវត្ថុរបស់ pgAdmin 4៖ `pg_stat_activity`、`pg_stat_gssapi`、`pg_stat_ssl`、`pg_stat_database`、`pg_stat_all_tables`、`pg_statio_all_*`、`pg_statio_all_sequences`、`pg_stat_replication`、`pg_stat_subscription`、`pg_stat_subscription_stats` ជាដើម។ `rolbypassrls` ឆ្លុះបញ្ចាំងលក្ខណៈ `BYPASSRLS` ពិតរបស់តួនាទី ហើយអ្នកប្រើកំពូលត្រឡប់ទៅជាពិតវិញ។
- `information_schema` ពេញលេញ៖ `tables`、`columns`、`views`、`schemata`、`table_constraints`、`key_column_usage`、`routines`、`parameters`、`triggers`、`sequences` ជាដើម។
- `pg_trigger` បង្កើតជួរត្រីហ្គឺរផ្ទៃក្នុងពីគន្លងក្រៅ, `pg_policy`/`pg_policies` បញ្ចាំងពាក្យបញ្ជាគោលនយោបាយ របៀបល្អបន្ធូរឬរឹតត្បិត និងបញ្ជីតួនាទី ហើយ `pg_policies.schemaname` ត្រូវបានវិភាគពីបណ្តាញដែលតារាងស្ថិតក្រោម; `information_schema.triggers` និង `information_schema.sequences` ត្រូវបានសង់តាមពេលវេលាជាក់ស្តែងពីឯកសារតារាង និងលំដាប់។

## ទិដ្ឋភាពគិតថ្លៃ

`pg_stat_tenant_usage`（9001）ដល់ `pg_billing_current`（9005）គឺជាទិដ្ឋភាពស្រមោលអានតែប៉ុណ្ណោះ ហើយមិនត្រូវការទំហំផ្ទុកសម្រាប់ក្រុមនីមួយៗទេ។

`storage_byte_sec` ប្រើ `u128` និងការបញ្ជូនយឺតៗ៖ មូលដ្ឋានទិន្នន័យដែលមិនប្រើប្រាស់មិនសរសេរទៅក្នុងបាវ៉ែតទទេទេ ហើយពេលអាន វាគុណទំហំឡូជីកាលបច្ចុប្បន្ននឹងចំនួនវិនាទីដែលបានកន្លងផុត។ `pg_stat_tenant_usage` បូកបញ្ចូលមូលដ្ឋានទិន្នន័យដែលអាចមើលឃើញទាំងអស់ក្នុងក្រុមតែមួយទៅជាជួរតែមួយ; `storage_gb_month` និង `storage_gib_month` របស់ `pg_billing_current` ក៏គណនាផ្អែកលើបៃត់វិនាទីដែលបានបញ្ជូនដែរ។

## អនុគមន៍ប្រព័ន្ធ

`SysFuncEval` វាយតម្លៃ `version()`、`current_database()`、`current_setting()`、`set_config()`、`format_type()`、`pg_get_expr()`、`pg_get_viewdef()`、`pg_get_triggerdef()`、`pg_get_ruledef()`、`pg_get_partkeydef()`、`pg_get_partbounddef()`、`pg_size_pretty()` អនុគមន៍សិទ្ធិ និងពិពណ៌នាជាដើម។ ពិពណ៌នាត្រីហ្គឺរ ច្បាប់ និងផ្នែកត្រូវបានស្វែងរកតាម OID តាមរយៈវិធីសាស្ត្រជម្រើសរបស់ `MetaSource` ហើយការស្វែងរកសន្ទស្សន៍ និងកំហិតគ្របដណ្ដប់ដែនអាចមើលឃើញរបស់ស្ថានីយ（អ្នកគ្រប់គ្រងក្រុម និងអ្នកប្រើកំពូលក្រុមអាចឆ្លងកាត់មូលដ្ឋានទិន្នន័យ）; ប្រសិនបើខ្វះ វាបញ្ចេញកំហុសមិនរកឃើញ។ `pg_get_viewdef` ក៏ទទួល OID របស់ទិដ្ឋភាពផងដែរ; `pg_database_size` ស្វែងរកក្នុងមូលដ្ឋានទិន្នន័យដែលអាចមើលឃើញបច្ចុប្បន្ន ហើយរាប់បញ្ចូលបៃត់សន្ទស្សន៍ផងដែរ។ ការកែប្រែរបស់ `set_config` អាចមើលឃើញក្នុងស្ថានីយដដែល។
