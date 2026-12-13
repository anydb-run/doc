# anydb_sysview

PostgreSQL 19-ന്റെ വെർച്വൽ സിസ്റ്റം ഡയറക്ടറി: `pg_catalog`-ഉം `information_schema`-ഉം റിയൽ-ടൈമിൽ സിന്തസിസ് ചെയ്യുന്നു; ഡിസ്കിൽ എഴുതുകയോ പകർത്തുകയോ സിങ്ക് ചെയ്യുന്നതിനായി കാത്തിരിക്കുകയോ ചെയ്യുന്നില്ല.

മൾട്ടി-ടെനന്റ് സാഹചര്യങ്ങളിലെ സിസ്റ്റം ടേബിളുകളുടെ വീർപ്പ് പ്രശ്നം ഇത് പരിഹരിക്കുന്നു: ദശലക്ഷം ടേബിളുകളുണ്ടെങ്കിലും ദശലക്ഷം ഫിസിക്കൽ ഡയറക്ടറി വരികൾ സൃഷ്ടിക്കില്ല; ക്ലയന്റ് കാണുന്ന ഓബ്ജക്റ്റുകൾ എല്ലായ്പ്പോഴും നിലവിലെ ഡയറക്ടറിയുമായി പൊരുത്തപ്പെടും.

## സ്കാൻ

`VirtualSysTableScan` ബ്ലോക്കുകൾ അനുസരിച്ച് റോക്കൾ സ്ട്രീം ചെയ്ത് പുറത്തുവിടുന്നു. എന്യുമറേറ്റ് ചെയ്യുമ്പോൾ മെമ്മറി സ്ഥിരമായിരിക്കും; `oid = X`, `attrelid = X` അല്ലെങ്കിൽ `(relnamespace, relname)` എന്നിവയുള്ള പ്രെഡിക്കേറ്റുകൾ ഒരു തവണയുള്ള `SYS_META_OID` പോയിന്റ് ചെക്കായി പാർസ് ചെയ്യപ്പെടും; മുഴുവൻ നെയിംസ്പേസും ട്രാവേഴ്സ് ചെയ്യില്ല.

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

`SessionAuth`-ന്റെ `RoleScope` ആണ് ഫിസിക്കൽ വിസിബിലിറ്റി പരിധി നിർണയിക്കുന്നത്: ഡാറ്റാബേസ്-ലെവൽ റോളുകൾക്ക് നിലവിലെ ഡാറ്റാബേസിൽ മാത്രം വായനാ അവകാശമുണ്ട്; ടെനന്റ് അഡ്മിനിസ്ട്രേറ്റർമാർക്ക് മുഴുവൻ ടെനന്റും വായിക്കാം; ക്ലസ്റ്റർ സൂപ്പർയൂസർമാർക്ക് ടെനന്റുകൾക്കു പുറത്തേക്കും പ്രവേശനമുണ്ട്. ടെനന്റുകൾ തമ്മിലുള്ള ഐസൊലേഷൻ SQL `WHERE`-യെ ആശ്രയിക്കുന്നില്ല.

സ്റ്റാറ്റിക് ഡിക്ഷണറികൾ കമ്പൈൽ സമയത്ത് സൃഷ്ടിക്കപ്പെടുന്നു: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` തുടങ്ങിയവ; ക്വറികൾ ഹീപ്പ് മെമ്മറി അലോകേറ്റ് ചെയ്യുന്നില്ല.

## ഡയറക്ടറി കവറേജ്

- കോർ ഡയറക്ടറിയിൽ PG 17/18/19-ന്റെ കോളം പരിണാമങ്ങൾ ഉൾപ്പെടുന്നു: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (ടേബിളിന്റെ റോ-സെക്യൂരിറ്റി സ്വിച്ച് പ്രതിഫലിപ്പിക്കുന്നു), `pg_attribute.attgenerated`, കൂടാതെ അദൃശ്യമായ `tableoid`, `xmin` എന്നിവയും ഉൾപ്പെടുന്നു.
- സീക്വൻസുകൾ, കോൺസ്ട്രെയിന്റുകൾ, ഡിഫോൾട്ടുകൾ, പോളിസികൾ, ട്രിഗ്ഗറുകൾ എന്നിവയുടെ OID-കൾ ഒരേ സ്നാപ്‌ഷോട്ട്-ലെവൽ അലോകേഷൻ ടേബിളിൽ നിന്ന് സ്ഥിരമായ ക്രമത്തിലാണ് സൃഷ്ടിക്കുന്നത്: FNV-1a സീഡും ലീനിയർ പ്രോബിങ്ങും ഉപയോഗിക്കുന്നു; ആദ്യം നിലവിലുള്ള സ്റ്റോർഡ് OID-കൾ സംരക്ഷിക്കും, അതിനാൽ അതിൽ കൂടുതൽ ഓബ്ജക്റ്റുകൾക്കും ഒരിക്കലും ഒരേ നമ്പർ ലഭിക്കില്ല.
- `pg_roles`, `pg_user`, `pg_authid`, `pg_db_role_setting` എന്നിവ ടെനന്റ് റോൾ ഡയറക്ടറിയിൽ നിന്ന് സിന്തസിസ് ചെയ്യുന്നു: കണക്ഷൻ പരിധി, സാധുതാകാലാവധി, അവകാശ ഫ്ലാഗുകൾ എന്നിവ റോൾ മെറ്റാഡാറ്റയിൽ നിന്ന് എടുക്കുന്നു; ഡാറ്റാബേസ്- റോൾ ടൈമൗട്ട് പരിധികൾ യഥാക്രമം സെറ്റിങ് റോക്കുകളായി പ്രൊജക്റ്റ് ചെയ്യുന്നു; ഉറവിടം റോൾ മെറ്റാഡാറ്റ നൽകിയിട്ടില്ലെങ്കിൽ സെഷന്റെ സ്വന്തം റോളിലേക്ക് റീഫോൾ ചെയ്യും.
- `pg_database.datconnlimit` ഡാറ്റാബേസിന്റെ കണക്ഷൻ പരിധി പ്രതിഫലിപ്പിക്കുന്നു; `0` (ഇൻഹെറിറ്റ്/പരിധിയില്ല) എന്നത് `-1` ആയി മാപ്പ് ചെയ്യുന്നു.
- മോണിറ്ററിങ് വ്യൂകൾ pgAdmin 4 ഡാഷ്‌ബോർഡിനെയും ഓബ്ജക്റ്റ് ട്രീയെയും കവർ ചെയ്യുന്നു: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` തുടങ്ങിയവ. `rolbypassrls` റോളിന്റെ യഥാർഥ `BYPASSRLS` ഗുണം പ്രതിഫലിപ്പിക്കുന്നു; സൂപ്പർയൂസർമാർക്ക് ഇത് `true` ആയി റീഫോൾ ചെയ്യും.
- മുഴുവൻ `information_schema` സെറ്റും: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` തുടങ്ങിയവ.
- `pg_trigger` ഫോറിൻ കീകളിൽ നിന്ന് ആന്തരിക ട്രിഗ്ഗർ റോക്കുകൾ സൃഷ്ടിക്കുന്നു; `pg_policy`/`pg_policies` പോളിസി കമാൻഡുകൾ, ലൂസ് അല്ലെങ്കിൽ റെസ്ട്രിക്റ്റഡ് മോഡ്, റോൾ ലിസ്റ്റ് എന്നിവ പ്രൊജക്റ്റ് ചെയ്യുന്നു; `pg_policies.schemaname` ടേബിൾ ചേരുന്ന സ്കീമയിൽ നിന്ന് പാർസ് ചെയ്യുന്നു; `information_schema.triggers`, `information_schema.sequences` എന്നിവ ടേബിൾ, സീക്വൻസ് ഡയറക്ടറികളിൽ നിന്ന് റിയൽ-ടൈമിൽ സിന്തസിസ് ചെയ്യുന്നു.

## ബില്ലിങ് വ്യൂകൾ

`pg_stat_tenant_usage` (9001) മുതൽ `pg_billing_current` (9005) വരെയുള്ളവ വായനാ-മാത്രം വെർച്വൽ വ്യൂകളാണ്; ഓരോ ടെനന്റിനും ശൂന്യ സ്റ്റോറേജ് മാത്രം.

`storage_byte_sec` `u128`-ഉം വൈകിപ്പിച്ചുള്ള കൺവേർട്ടറ്റും ഉപയോഗിക്കുന്നു: നിഷ്ക്രിയ ഡാറ്റാബേസുകൾ ഒഴിഞ്ഞ ബക്കറ്റുകൾ എഴുതുന്നില്ല; വായിക്കുമ്പോൾ നിലവിലെ ലോജിക്കൽ വലുപ്പത്തെ കടന്നുപോയ സെക്കൻഡുകളാൽ ഗുണിക്കുന്നു. `pg_stat_tenant_usage` ഒരേ ടെനന്റിലെ കാണാവുന്ന എല്ലാ ഡാറ്റാബേസുകളെയും ഒരൊറ്റ റോക്കായി പോളി ചെയ്യുന്നു; `pg_billing_current`-ന്റെ `storage_gb_month`, `storage_gib_month` എന്നിവയും കൺവേർട്ട് ചെയ്ത ബൈറ്റ്-സെക്കന്റുകളെ അടിസ്ഥാനമാക്കിയാണ് കണക്കാക്കുന്നത്.

## സിസ്റ്റം ഫങ്ഷനുകൾ

`SysFuncEval` `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` എന്നിവയും അവകാശ-വിവരണ ഫങ്ഷനുകളും എവാല്യുവേറ്റ് ചെയ്യുന്നു. ട്രിഗ്ഗറുകൾ, റൂളുകൾ, പാർട്ടീഷൻ ഡിസ്ക്രിപ്റ്ററുകൾ എന്നിവ `MetaSource`-ന്റെ ഐച്ഛിക മെത്തഡുകൾ ഉപയോഗിച്ച് OID അനുസരിച്ച് ക്വറി ചെയ്യുന്നു; ഇൻഡെക്സ്, കോൺസ്ട്രെയിന്റ് തിരച്ചിലുകൾ സെഷന്റെ കാണാവുന്ന പരിധിയെ കവർ ചെയ്യുന്നു (ടെനന്റ് അഡ്മിനിസ്ട്രേറ്റർമാർക്കും ക്ലസ്റ്റർ സൂപ്പർയൂസർമാർക്കും ഡാറ്റാബേസുകൾക്കു പുറത്തേക്കും പ്രവേശിക്കാം); കണ്ടെത്താനാകുന്നില്ലെങ്കിൽ 'കണ്ടെത്താനായില്ല' എന്ന പിശക് തിരികെ നൽകുന്നു. `pg_get_viewdef`-ന് വ്യൂ OID-യും സ്വീകരിക്കാം; `pg_database_size` നിലവിലെ കാണാവുന്ന ഡാറ്റാബേസിൽ തിരയുകയും ഇൻഡെക്സ് ബൈറ്റുകളും ഉൾപ്പെടുത്തുകയും ചെയ്യുന്നു. `set_config`-ന്റെ മാറ്റങ്ങൾ അതേ സെഷനിൽ ദൃശ്യമാണ്.
