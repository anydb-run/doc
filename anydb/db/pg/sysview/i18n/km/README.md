# anydb_sysview

ឯកសារប្រព័ន្ធភាពជាក់ស្តែងរបស់ PostgreSQL 19៖ សង់ផល `pg_catalog` និង `information_schema` តាមពេលវេលាជាក់ស្តែង ដោយមិនកត់ទុកលើថាស មិនចម្លង និងមិនរង់ចាំការសម្របសម្រួល។

វាដោះស្រាយបញ្ហាពង្រីករបស់តារាងប្រព័ន្ធនៅបរិបទស្ថាប័នច្រើន៖ តារាងមួយលានមិនបង្កើតជាខ្សែបញ្ជីរូបវន្តមួយលានទេ ហើយវត្ថុដែលកម្មវិធីភ្ជាប់មើលឃើញជានិច្ចត្រូវគ្នាជាមួយបញ្ជីបច្ចុប្បន្ន។

## ការស្កេន

`VirtualSysTableScan` បញ្ចេញជួរតាមលំហូរជាប្លុក។ ក្នុងពេលរាប់ អង្គចងចាំនៅថេរ; លក្ខខណ្ឌ `oid = X`、`attrelid = X` ឬ `(relnamespace, relname)` ត្រូវបានវិភាគទៅជាការស្វែងរកត្រង់ `SYS_META_OID` មួយដង ដោយមិនចាំបាច់ឆ្លងកាត់បណ្តាញឈ្មោះទាំងមូល។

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

`RoleScope` របស់ `SessionAuth` កំណត់ដែនមើលឃើញរូបវន្ត៖ តួនាទីកម្រិតមូលដ្ឋានទិន្នន័យអាចអានតែមូលដ្ឋានទិន្នន័យបច្ចុប្បន្ន អ្នកគ្រប់គ្រងស្ថាប័នអានទាំងស្ថាប័ន ហើយអ្នកប្រើកម្រិតខ្ពស់បំផុតរបស់ក្លុស្ទ័រឆ្លងស្ថាប័ន។ ការបំបែកឆ្លងស្ថាប័នមិនពឹងផ្អែកលើ SQL `WHERE`។

ពាក្យសព្ទថេរត្រូវបានបង្កើតនៅពេលកុំព្យូទ័រ៖ `pg_type`、`pg_proc`、`pg_operator`、`pg_am`、`pg_cast`、`pg_language`、`pg_collation`、`pg_tablespace` ជាដើម ហើយការស្វែងរកមិនចំណាយអង្គចងចាំ heap ទេ។

## ការគ្របដណ្ដប់ឯកសារ

- ឯកសារស្នូលរួមមានការវិវត្តជំហាននៃជួរ PG 17/18/19៖ `pg_constraint.contype = 'n'`、`conenforced`、`conperiod`、`pg_database.datlocale`、`pg_class.relallfrozen`、`pg_class.relrowsecurity` ដែលឆ្លុះបញ្ចាំងបិទបញ្ចូលសុវត្ថិភាពជួររបស់តារាង、`pg_attribute.attgenerated` ព្រមទាំង `tableoid`、`xmin` ដែលលាក់ខ្លួន។
- OID របស់លំដាប់ កំហិត តម្លៃស្តង់ដារ គោលនយោបាយ និងត្រីហ្គឺរត្រូវបានបង្កើតដោយតារាងកំណត់កម្រិតស្នាប់តែមួយតាមលំដាប់ថេរ៖ ប្រើគ្រាប់ FNV-1a រួមនឹងការស្វែងរកតាមបន្ទាត់ ដោយរក្សាទុក OID ដែលបានផ្ទុករួចសិន ហើយវត្ថុជាច្រើនមិនធ្លាប់មានលេខដូចគ្នា។
- `pg_roles`、`pg_user`、`pg_authid` ហើយ `pg_db_role_setting` ត្រូវបានបង្កើតពីបញ្ជីតួនាទីស្ថាប័ន៖ ដែនកំណត់ចំនួនភ្ជាប់ រយៈពេលសុពលភាព ហើយសញ្ញាសម្គាល់សិទ្ធិ ត្រូវបានយកពីទិន្នន័យមេតារបស់តួនាទី ខណៈដែលដែនកំណត់ពេលកំណត់របស់មូលដ្ឋានទិន្នន័យ និងតួនាទី ត្រូវបានបញ្ញើតជាខ្សែកំណត់ដាច់ដោយឡែក។ ប្រសិនបើប្រភពមិនផ្តល់ទិន្នន័យមេតាតួនាទី នឹងប្រើតួនាទីរបស់សេស្យុងផ្ទាល់ជំនួស។
- `pg_database.datconnlimit` ឆ្លុះបញ្ចាំងដែនកំណត់ការតភ្ជាប់របស់មូលដ្ឋានទិន្នន័យ ហើយ `0`（ស្របតាម/មិនកំណត់）ត្រូវបានផ្លាស់ទៅជា `-1`។
- ទិដ្ឋភាពតាមដានគ្របដណ្ដប់តារាងបញ្ជាក់ និងដើមវត្ថុរបស់ pgAdmin 4៖ `pg_stat_activity`、`pg_stat_gssapi`、`pg_stat_ssl`、`pg_stat_database`、`pg_stat_all_tables`、`pg_statio_all_*`、`pg_statio_all_sequences`、`pg_stat_replication`、`pg_stat_subscription`、`pg_stat_subscription_stats` ជាដើម។ `rolbypassrls` ឆ្លុះបញ្ចាំងលក្ខណៈ `BYPASSRLS` ពិតរបស់តួនាទី ហើយអ្នកប្រើកំពូលត្រឡប់ទៅជាពិតវិញ។
- `information_schema` ពេញលេញ៖ `tables`、`columns`、`views`、`schemata`、`table_constraints`、`key_column_usage`、`routines`、`parameters`、`triggers`、`sequences` ជាដើម។
- `pg_trigger` បង្កើតជួរត្រីហ្គឺរផ្ទៃក្នុងពីគន្លងក្រៅ, `pg_policy`/`pg_policies` បញ្ចាំងពាក្យបញ្ជាគោលនយោបាយ របៀបល្អបន្ធូរឬរឹតត្បិត និងបញ្ជីតួនាទី ហើយ `pg_policies.schemaname` ត្រូវបានវិភាគពីបណ្តាញដែលតារាងស្ថិតក្រោម; `information_schema.triggers` និង `information_schema.sequences` ត្រូវបានសង់តាមពេលវេលាជាក់ស្តែងពីឯកសារតារាង និងលំដាប់។

## ទិដ្ឋភាពគិតថ្លៃ

`pg_stat_org_usage`（9001）ដល់ `pg_billing_current`（9005）ជាទិដ្ឋភាពនិម្មិតអានតែប៉ុណ្ណោះ ស្ថាប័ននីមួយៗមិនប្រើទំហំផ្ទុកទេ។

`storage_byte_sec` ប្រើ `u128` និងការបញ្ជូនពេលវេលាយឺតៗ៖ មូលដ្ឋានទិន្នន័យទទេមិនសរសេរទៅក្នុងថង់ទទេទេ ហើយពេលអាន វាគុណទំហំតាមតក្កវិជ្ជាបច្ចុប្បន្នជាមួយចំនួនវិនាទីដែលបានកន្លងផុត។ `pg_stat_org_usage` បូកសរុបមូលដ្ឋានទិន្នន័យទាំងអស់ដែលមើលឃើញក្នុងស្ថាប័នតែមួយជាខ្សែតែមួយ។ `storage_gb_month` ហើយ `storage_gib_month` របស់ `pg_billing_current` ក៏គណនាផ្អែកលើបៃត់វិនាទីក្រោយការបញ្ជូនដែរ។

## អនុគមន៍ប្រព័ន្ធ

`SysFuncEval` វាយតម្លៃ `version()`、`current_database()`、`current_setting()`、`set_config()`、`format_type()`、`pg_get_expr()`、`pg_get_viewdef()`、`pg_get_triggerdef()`、`pg_get_ruledef()`、`pg_get_partkeydef()`、`pg_get_partbounddef()`、`pg_size_pretty()` បន្ថែមពីលើអនុគមន៍សិទ្ធិ និងពិពណ៌នា។ ត្រីហ្គឺរ ច្បាប់ និងអ្នកពិពណ៌នាបំណែង ត្រូវបានស្វែងរកតាម OID តាមរយៈវិធីសាស្ត្រជម្រើសរបស់ `MetaSource` ខណៈដែលការស្វែងរកសន្ទស្សន៍ និងការដាក់កំហិត គ្របដណ្ដប់លើដែនមើលឃើញរបស់សេស្យុង（អ្នកគ្រប់គ្រងស្ថាប័ន និងអ្នកប្រើកម្រិតខ្ពស់បំផុតរបស់ក្លុស្ទ័រអាចឆ្លងមូលដ្ឋានទិន្នន័យបាន）។ ប្រសិនបើមិនរកឃើញ នឹងត្រឡប់កំហុសមិនរកឃើញ។ `pg_get_viewdef` ក៏ទទួល OID របស់ទិដ្ឋភាពផងដែរ។ `pg_database_size` ស្វែងរកក្នុងមូលដ្ឋានទិន្នន័យដែលមើលឃើញបច្ចុប្បន្ន ហើយរាប់បញ្ចូលបៃត់សន្ទស្សន៍។ ការកែប្រែរបស់ `set_config` អាចមើលឃើញក្នុងសេស្យុងដដែល។
