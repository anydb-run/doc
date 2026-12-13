# anydb_sysview

PostgreSQL 19નું વર્ચ્યુઅલ સિસ્ટમ ડિરેક્ટરી: `pg_catalog` અને `information_schema`ને રિયલ-ટાઇમમાં સંશ્લેષિત કરે છે; ડિસ્ક પર લખતું નથી, નકલ કરતું નથી અને સિંકની રાહ જોતું નથી.

આ બહુ-ટેનન્ટ પરિદૃશ્યોમાં સિસ્ટમ ટેબલના વધતા જતા કદની સમસ્યા ઉકેલે છે: દસ લાખ ટેબલ હોય તો પણ દસ લાખ ભૌતિક ડિરેક્ટરી પ્રવિષ્ટિઓ બનતી નથી, અને ક્લાઇન્ટને દેખાતી ઑબ્જેક્ટ્સ હંમેશાં વર્તમાન ડિરેક્ટરી સાથે સુસંગત રહે છે.

## સ્કેનિંગ

`VirtualSysTableScan` બ્લોકના પ્રવાહમાં હરોળો આઉટપુટ કરે છે. એન્યુમરેશન દરમિયાન મેમરી સ્થિર રહે છે; `oid = X`, `attrelid = X` અથવા `(relnamespace, relname)` જેવા પ્રેડિકેટ્સને એક વખતના `SYS_META_OID` પોઇન્ટ લૂકઅપ તરીકે વિશ્લેષિત કરવામાં આવે છે, જેથી સમગ્ર નેમ્સ્પેસ ટ્રાવર્સ થતું નથી.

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

`SessionAuth`નો `RoleScope` ભૌતિક દૃશ્યમાનતાની સીમા નક્કી કરે છે: ડેટાબેસ-સ્તરના રોલ્સ માત્ર વર્તમાન ડેટાબેસ જ વાંચી શકે છે, ટેનન્ટ એડમિનિસ્ટ્રેટર્સ સમગ્ર ટેનન્ટ વાંચી શકે છે અને ક્લસ્ટર સુપરયુઝર્સ ટેનન્ટ-વ્યાપી પહોંચ ધરાવે છે. ટેનન્ટ-વ્યાપી અલગાવ SQLના `WHERE` પર નિર્ભર નથી.

સ્થિર ડિક્શનરી કમ્પાઇલ સમયે બનાવવામાં આવે છે: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` વગેરે; ક્વેરીઓ હીપ મેમરી ફાળવતી નથી.

## ડિરેક્ટરી ઓવરરાઇટ

- મુખ્ય ડિરેક્ટરીમાં PG 17/18/19ના કૉલમ વિકાસનો સમાવેશ થાય છે: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (ટેબલના રો-સિક્યુરિટી સ્વિચને પ્રતિબિંબિત કરે છે), `pg_attribute.attgenerated`, તેમજ અંતર્નિહિત `tableoid` અને `xmin`.
- સીક્વન્સ, કન્સ્ટ્રેન્ટ, ડિફૉલ્ટ, પૉલિસી અને ટ્રિગરના OID સમાન સ્નેપશૉટ-સ્તરની ફાળવણી તાલિકામાંથી નિશ્ચિત ક્રમમાં બનાવવામાં આવે છે: FNV-1a સીડ સાથે લિનિયર પ્રોબિંગ; પહેલાં સંગ્રહિત OID સુરક્ષિત રાખવામાં આવે છે, તેથી અનેક ઑબ્જેક્ટ્સના OID ક્યારેય પુનરાવર્તિત થતા નથી.
- `pg_roles`, `pg_user`, `pg_authid` અને `pg_db_role_setting` ટેનન્ટ રોલ ડિરેક્ટરીમાંથી સંશ્લેષિત કરવામાં આવે છે: કનેક્શન સીમા, મુદ્ત અને પરવાનગીના ફ્લેગ રોલ મેટાડેટામાંથી લેવામાં આવે છે; ડેટાબેસ અને રોલની ટાઇમઆઉટ સીમા અલગથી સેટિંગ હરોળો તરીકે પ્રક્ષેપિત થાય છે. જો સ્રોતમાં રોલ મેટાડેટા ઉપલબ્ધ ન હોય, તો સેશનના પોતાના રોલ પર પાછા ફરવામાં આવે છે.
- `pg_database.datconnlimit` ડેટાબેસની કનેક્શન સીમા દર્શાવે છે; `0` (વારસાગત/અમર્યાદિત)ને `-1`માં મેપ કરવામાં આવે છે.
- મોનિટરિંગ વ્યૂઝ pgAdmin 4ના ડૅશબોર્ડ અને ઑબ્જેક્ટ ટ્રીને ઓવરરાઇટ કરે છે: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` વગેરે. `rolbypassrls` રોલના વાસ્તવિક `BYPASSRLS` ગુણધર્મને પ્રતિબિંબિત કરે છે; સુપરયુઝર્સ માટે તેનું મૂલ્ય `true` પર પાછા ફરે છે.
- `information_schema`નું સંપૂર્ણ સેટ: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` વગેરે.
- `pg_trigger` ફૉરેન કીમાંથી આંતરિક ટ્રિગર હરોળો બનાવે છે; `pg_policy`/`pg_policies` પૉલિસી કમાન્ડ, શિથિલ અથવા પ્રતિબંધાત્મક મોડ અને રોલની યાદી પ્રક્ષેપિત કરે છે, જ્યારે `pg_policies.schemaname` ટેબલના સ્કીમામાંથી વિશ્લેષિત થાય છે; `information_schema.triggers` અને `information_schema.sequences` ટેબલ તથા સીક્વન્સ ડિરેક્ટરીમાંથી રિયલ-ટાઇમમાં સંશ્લેષિત થાય છે.

## બિલિંગ વ્યૂઝ

`pg_stat_tenant_usage` (9001)થી `pg_billing_current` (9005) સુધીના વ્યૂઝ માત્ર-વાંચવા યોગ્ય વર્ચ્યુઅલ વ્યૂઝ છે અને દરેક ટેનન્ટ માટે શૂન્ય સ્ટોરેજ વપરાશ કરે છે.

`storage_byte_sec` `u128` અને મુલતવી રાખેલા કન્વર્ઝનનો ઉપયોગ કરે છે: નિષ્ક્રિય ડેટાબેસ ખાલી બકેટ લખતા નથી; વાંચવાની વખતે વર્તમાન લૉજિકલ કદને વીતેલા સેકન્ડની સંખ્યાથી ગુણવામાં આવે છે. `pg_stat_tenant_usage` સમાન ટેનન્ટના તમામ દૃશ્યમાન ડેટાબેસને એક જ હરોળમાં સંકલિત કરે છે; `pg_billing_current`ના `storage_gb_month` અને `storage_gib_month` પણ કન્વર્ઝન પછીના બાઇટ-સેકન્ડ પર આધારિત હોય છે.

## સિસ્ટમ ફંક્શન

`SysFuncEval` `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` તથા પરવાનગી અને વર્ણન સંબંધિત ફંક્શનોનું મૂલ્યાંકન કરે છે. ટ્રિગર, રૂલ અને પાર્ટિશન ડિસ્ક્રિપ્ટર્સને `MetaSource`ની વૈકલ્પિક પદ્ધતિઓ દ્વારા OID અનુસાર ક્વેરી કરવામાં આવે છે; ઇન્ડેક્સ અને કન્સ્ટ્રેન્ટ શોધ સેશનની દૃશ્યમાન સીમાને આવરી લે છે (ટેનન્ટ એડમિનિસ્ટ્રેટર્સ અને ક્લસ્ટર સુપરયુઝર્સ ડેટાબેસ-વ્યાપી શોધ કરી શકે છે), અને માહિતી ગુમાસી હોય તો "મળ્યું નહીં" ત્રુટિ પાછી મોકલવામાં આવે છે. `pg_get_viewdef` વ્યૂનો OID પણ સ્વીકારે છે; `pg_database_size` વર્તમાન દૃશ્યમાન ડેટાબેસમાં શોધ કરે છે અને ઇન્ડેક્સના બાઇટ્સનો પણ સમાવેશ કરે છે. `set_config`માં કરાયેલા ફેરફારો સમાન સેશનમાં દૃશ્યમાન થાય છે.
