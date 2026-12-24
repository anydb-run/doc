# anydb_sysview

PostgreSQL 19નું વર્ચ્યુઅલ સિસ્ટમ ડિરેક્ટરી: `pg_catalog` અને `information_schema`ને રિયલ-ટાઇમમાં સંશ્લેષિત કરે છે; ડિસ્ક પર લખતું નથી, નકલ કરતું નથી અને સિંકની રાહ જોતું નથી.

તે અનેક સંગઠનોના પરિદ્ર્શમાં સિસ્ટમ ટેબલના વિસ્તરણની સમસ્યા ઉકેલે છે: દસ લાખ ટેબલ છતાં પણ ભૌતિક ડિરેક્ટરીમાં દસ લાખ હરોળો બનતી નથી, અને ક્લાઇન્ટ દ્વારા દેખાતી ઑબ્જેક્ટ્સ હંમેશાં વર્તમાન ડિરેક્ટરી સાથે સુસંગત રહે છે.

## સ્કેનિંગ

`VirtualSysTableScan` બ્લોકના પ્રવાહમાં હરોળો આઉટપુટ કરે છે. એન્યુમરેશન દરમિયાન મેમરી સ્થિર રહે છે; `oid = X`, `attrelid = X` અથવા `(relnamespace, relname)` જેવા પ્રેડિકેટ્સને એક વખતના `SYS_META_OID` પોઇન્ટ લૂકઅપ તરીકે વિશ્લેષિત કરવામાં આવે છે, જેથી સમગ્ર નેમ્સ્પેસ ટ્રાવર્સ થતું નથી.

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

`SessionAuth` નો `RoleScope` ભૌતિક દૃશ્યમાનતાની સીમા નક્કી કરે છે: ડેટાબેઝ-સ્તરની ભૂમિકા માત્ર વર્તમાન ડેટાબેઝને વાંચી શકે છે, સંગઠન વ્યવસ્થાપક આખા સંગઠનને વાંચી શકે છે, અને ક્લસ્ટર સુપરયુઝર સંગઠનો વચ્ચે પહોંચી શકે છે. સંગઠનો વચ્ચેનું અલગીકરણ SQL `WHERE` પર નિર્ભર નથી.

સ્થિર ડિક્શનરી કમ્પાઇલ સમયે બનાવવામાં આવે છે: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` વગેરે; ક્વેરીઓ હીપ મેમરી ફાળવતી નથી.

## ડિરેક્ટરી ઓવરરાઇટ

- મુખ્ય ડિરેક્ટરીમાં PG 17/18/19ના કૉલમ વિકાસનો સમાવેશ થાય છે: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (ટેબલના રો-સિક્યુરિટી સ્વિચને પ્રતિબિંબિત કરે છે), `pg_attribute.attgenerated`, તેમજ અંતર્નિહિત `tableoid` અને `xmin`.
- સીક્વન્સ, કન્સ્ટ્રેન્ટ, ડિફૉલ્ટ, પૉલિસી અને ટ્રિગરના OID સમાન સ્નેપશૉટ-સ્તરની ફાળવણી તાલિકામાંથી નિશ્ચિત ક્રમમાં બનાવવામાં આવે છે: FNV-1a સીડ સાથે લિનિયર પ્રોબિંગ; પહેલાં સંગ્રહિત OID સુરક્ષિત રાખવામાં આવે છે, તેથી અનેક ઑબ્જેક્ટ્સના OID ક્યારેય પુનરાવર્તિત થતા નથી.
- `pg_roles`, `pg_user`, `pg_authid` અને `pg_db_role_setting` સંગઠન ભૂમિકા ડિરેક્ટરીમાંથી સંયોજિત થાય છે: કનેક્શન મહત્તમ મર્યાદા, મુદત અને અધિકાર-ફ્લેગ્સ ભૂમિકાના મેટાડેટામાંથી લેવામાં આવે છે, ડેટાબેઝ અને ભૂમિકાની ટાઇમઆઉટ મર્યાદાઓ અલગ-અલગ સેટિંગ હરોળોમાં પ્રક્ષેપિત થાય છે; જો સ્રોત ભૂમિકાનું મેટાડેટા પૂરું પાડતું ન હોય, તો સેશનની પોતાની ભૂમિકા પર પાછું ફેરવાવામાં આવે છે.
- `pg_database.datconnlimit` ડેટાબેસની કનેક્શન સીમા દર્શાવે છે; `0` (વારસાગત/અમર્યાદિત)ને `-1`માં મેપ કરવામાં આવે છે.
- મોનિટરિંગ વ્યૂઝ pgAdmin 4ના ડૅશબોર્ડ અને ઑબ્જેક્ટ ટ્રીને ઓવરરાઇટ કરે છે: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` વગેરે. `rolbypassrls` રોલના વાસ્તવિક `BYPASSRLS` ગુણધર્મને પ્રતિબિંબિત કરે છે; સુપરયુઝર્સ માટે તેનું મૂલ્ય `true` પર પાછા ફરે છે.
- `information_schema`નું સંપૂર્ણ સેટ: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` વગેરે.
- `pg_trigger` ફૉરેન કીમાંથી આંતરિક ટ્રિગર હરોળો બનાવે છે; `pg_policy`/`pg_policies` પૉલિસી કમાન્ડ, શિથિલ અથવા પ્રતિબંધાત્મક મોડ અને રોલની યાદી પ્રક્ષેપિત કરે છે, જ્યારે `pg_policies.schemaname` ટેબલના સ્કીમામાંથી વિશ્લેષિત થાય છે; `information_schema.triggers` અને `information_schema.sequences` ટેબલ તથા સીક્વન્સ ડિરેક્ટરીમાંથી રિયલ-ટાઇમમાં સંશ્લેષિત થાય છે.

## બિલિંગ વ્યૂઝ

`pg_stat_org_usage`（9001）થી `pg_billing_current`（9005）સુધીના વ્યૂઝ વાંચવા-માત્રના વર્ચ્યુઅલ વ્યૂ છે, દરેક સંગઠન માટે શૂન્ય સ્ટોરેજ.

`storage_byte_sec` માં `u128` અને વિલંબિત સંક્રમણનો ઉપયોગ થાય છે: નિષ્ક્રિય ડેટાબેઝ ખાલી બકેટ લખતા નથી, વાંચતી વખતે વર્તમાન તાર્કિક કદને વીતેલા સેકન્ડની સંખ્યાથી ગુણવામાં આવે છે. `pg_stat_org_usage` એક જ સંગઠનના તમામ દૃશ્યમાન ડેટાબેઝને એક હરોળમાં એકત્રિત કરે છે; `pg_billing_current` ના `storage_gb_month` અને `storage_gib_month` પણ સંક્રમણ પછીના બાઇટ-સેકન્ડના આધારે ગણવામાં આવે છે.

## સિસ્ટમ ફંક્શન

`SysFuncEval` માં `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, અધિકાર- અને વર્ણન-ફંક્શનનો સહિતના મૂલ્યાંકન થાય છે. ટ્રિગર, રૂલ અને પાર્ટિશન વર્ણનકર્તાઓ `MetaSource` ના વૈકલ્પિક પદ્ધતિઓ દ્વારા OID પ્રમાણે પૂછપરછ કરવામાં આવે છે; ઇન્ડેક્સ અને બંધનોની શોધ સેશનની દૃશ્યમાન ક્રિયાક્ષેત્રને આવરી લે છે (સંગઠન વ્યવસ્થાપકો અને ક્લસ્ટર સુપરયુઝરો ડેટાબેઝ-વ્યાપી શોધ કરી શકે છે), મળી ન આવે ત્યારે 'મળ્યું નહીં' એવી ભૂલ પરત કરવામાં આવે છે. `pg_get_viewdef` વ્યૂનું OID પણ સ્વીકારે છે; `pg_database_size` વર્તમાન દૃશ્યમાન ડેટાબેઝમાં શોધ કરે છે અને ઇન્ડેક્સના બાઇટને પણ સામેલ કરે છે. `set_config` દ્વારા કરાયેલો ફેરફાર સમાન સેશનમાં દૃશ્યમાન રહે છે.
