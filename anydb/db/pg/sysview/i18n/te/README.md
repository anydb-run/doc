# anydb_sysview

PostgreSQL 19 యొక్క వర్చువల్ సిస్టమ్ డైరెక్టరీ: `pg_catalog` మరియు `information_schema`లను రియల్-టైమ్‌లో సింథసైజ్ చేస్తుంది; డిస్క్‌పై నిల్వ చేయదు, కాపీ చేయదు, సింక్ అయ్యే వరకు ఎదురుచూయదు.

ఇది మల్టీ-టెనెంట్ సందర్భాల్లో సిస్టమ్ టేబుల్‌లు విస్తరించే సమస్యను పరిష్కరిస్తుంది: పది లక్షల టేబుల్‌లు ఉన్నా పది లక్షల భౌతిక డైరెక్టరీ రికార్డులు ఏర్పడవు; క్లయింట్‌కు కనిపించే ఆబ్జెక్ట్‌లు ఎల్లప్పుడూ ప్రస్తుత డైరెక్టరీతో అనుగుణంగా ఉంటాయి.

## స్కానింగ్

`VirtualSysTableScan` బ్లాక్‌ల ప్రవాహంలో రికార్డులను అవుట్‌పుట్ చేస్తుంది. ఎన్యుమరేట్ చేసేటప్పుడు మెమరీ స్థిరంగా ఉంటుంది; `oid = X`, `attrelid = X` లేదా `(relnamespace, relname)` వంటి ప్రెడికేట్‌లు ఒకేసారి `SYS_META_OID` పాయింట్ లుకప్‌గా పార్స్ అవుతాయి; మొత్తం నేమ్‌స్పేస్‌ను ట్రావర్స్ చేయవు.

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

`SessionAuth`లోని `RoleScope` భౌతికంగా కనిపించే పరిధిని నిర్ణయిస్తుంది: డేటాబేస్-స్థాయి రోల్‌లు ప్రస్తుత డేటాబేస్‌ను మాత్రమే చదవగలవు; టెనెంట్ యాడ్మినిస్ట్రేటర్‌లు మొత్తం టెనెంట్‌ను చదవగలరు; క్లస్టర్ సూపర్‌యూజర్‌లు టెనెంట్‌ల మధ్య ప్రాప్యత పొందుతారు. టెనెంట్‌ల మధ్య ప్రత్యేకీకరణ SQL `WHERE`పై ఆధారపడదు.

స్టాటిక్ డిక్షనరీలు కంపైల్ సమయంలో రూపొందించబడతాయి: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` మొదలైనవి; క్వెరీలు హీప్ మెమరీని కేటాయించవు.

## డైరెక్టరీ కవరేజ్

- కోర్ డైరెక్టరీలు PG 17/18/19లోని కాలమ్ పరిణామాన్ని కలిగి ఉంటాయి: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, టేబుల్ రో-సెక్యూరిటీ స్విచ్‌ను ప్రతిబింబించే `pg_class.relrowsecurity`, `pg_attribute.attgenerated`, అలాగే అంతర్లీన `tableoid`, `xmin`.
- సీక్వెన్స్‌లు, కన్స్ట్రెయింట్‌లు, డీఫాల్ట్‌లు, పాలసీలు మరియు ట్రిగ్గర్‌ల OIDలు ఒకే స్నాప్‌షాట్-స్థాయి కేటాయింపు టేబుల్‌లో నిర్దిష్ట క్రమంలో రూపొందించబడతాయి: FNV-1a సీడ్‌తో లీనియర్ ప్రోబింగ్ ఉపయోగించి, ముందుగా ఇప్పటికే నిల్వ చేసిన OIDలను కాపాడుతారు; అందువల్ల అనేక ఆబ్జెక్ట్‌లకు ఎన్నటికీ ఒకే OID పునరావృతం కాదు.
- `pg_roles`, `pg_user`, `pg_authid` మరియు `pg_db_role_setting`లు టెనెంట్ రోల్ డైరెక్టరీ నుంచి సింథసైజ్ చేయబడతాయి: కనెక్షన్ పరిమితులు, ముగింపు సమయం మరియు అనుమతి ఫ్లాగ్‌లు రోల్ మెటాడేటా నుంచి తీసుకోబడతాయి; డేటాబేస్ మరియు రోల్ టైమ్‌అవుట్ పరిమితులు విడివిడిగా సెట్టింగ్ రికార్డులుగా ప్రక్షేపించబడతాయి; మూలం రోల్ మెటాడేటాను అందించకపోతే సెషన్‌లోని స్వయం రోల్‌కు వెనక్కి మారుతుంది.
- `pg_database.datconnlimit` డేటాబేస్ కనెక్షన్ పరిమితిని ప్రతిబింబిస్తుంది; `0` (వారసత్వం/పరిమితి లేకుండా) `-1`గా మ్యాప్ అవుతుంది.
- మానిటరింగ్ వ్యూస్ pgAdmin 4 డ్యాష్‌బోర్డ్ మరియు ఆబ్జెక్ట్ ట్రీలను కవర్ చేస్తాయి: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` మొదలైనవి. `rolbypassrls` రోల్‌కు చెందిన వాస్తవ `BYPASSRLS` గుణాంకాన్ని ప్రతిబింబిస్తుంది; సూపర్‌యూజర్‌లకు ఇది `true`గా వెనక్కి మారుతుంది.
- సంపూర్ణ `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` మొదలైనవి.
- `pg_trigger` ఫారిన్ కీల నుంచి అంతర్గత ట్రిగ్గర్ రికార్డులను రూపొందిస్తుంది; `pg_policy`/`pg_policies` పాలసీ కమాండ్‌లు, లూజ్ లేదా రెస్ట్రిక్టెడ్ మోడ్‌లు మరియు రోల్ జాబితాలను ప్రక్షేపిస్తాయి; `pg_policies.schemaname` టేబుల్ చెందిన స్కీమా నుంచి పార్స్ చేయబడుతుంది; `information_schema.triggers` మరియు `information_schema.sequences` టేబుల్ మరియు సీక్వెన్స్ డైరెక్టరీల నుంచి రియల్-టైమ్‌లో సింథసైజ్ చేయబడతాయి.

## బిల్లింగ్ వ్యూస్

`pg_stat_tenant_usage` (9001) నుంచి `pg_billing_current` (9005) వరకు ఉన్నవి రీడ్-ఓన్లీ వర్చువల్ వ్యూస్; ప్రతి టెనెంట్‌కు సున్నా స్టోరేజ్ అవసరం.

`storage_byte_sec` `u128` మరియు లేటెంట్ క్యారీఓవర్‌ను ఉపయోగిస్తుంది: ఖాళీ డేటాబేస్‌లు ఖాళీ బకెట్‌లను రాయవు; చదివేటప్పుడు ప్రస్తుత లాజికల్ పరిమాణాన్ని గడిచిన సెకన్ల సంఖ్యతో గుణిస్తుంది. `pg_stat_tenant_usage` ఒకే టెనెంట్‌లోని అన్ని కనిపించే డేటాబేస్‌లను ఒకే రికార్డుగా సమగ్రపరుస్తుంది; `pg_billing_current`లోని `storage_gb_month`, `storage_gib_month` కూడా క్యారీఓవర్ అయిన బైట్-సెకన్ల ఆధారంగా లెక్కించబడతాయి.

## సిస్టమ్ ఫంక్షన్‌లు

`SysFuncEval` `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` మరియు అనుమతులు, వివరణల ఫంక్షన్‌లను ఎవల్యుయేట్ చేస్తుంది. ట్రిగ్గర్‌లు, రూల్‌లు మరియు పార్టిషన్ డిస్క్రిప్టర్‌లను `MetaSource` యొక్క ఐచ్ఛిక పద్ధతుల ద్వారా OID ఆధారంగా క్వెరీ చేస్తుంది; ఇండెక్స్ మరియు కన్స్ట్రెయింట్ వెతకలు సెషన్‌కు కనిపించే పరిధిని కవర్ చేస్తాయి (టెనెంట్ యాడ్మినిస్ట్రేటర్‌లు మరియు క్లస్టర్ సూపర్‌యూజర్‌లు డేటాబేస్‌ల మధ్య వెతకగలరు); లభించకపోతే 'లభించలేదు' తప్పును తిరిగిస్తుంది. `pg_get_viewdef` వ్యూ OIDను కూడా స్వీకరిస్తుంది; `pg_database_size` ప్రస్తుతం కనిపించే డేటాబేస్‌లో వెతకడంతో పాటు ఇండెక్స్ బైట్‌లను కూడా లెక్కలోకి తీసుకుంటుంది. `set_config` చేసిన మార్పులు అదే సెషన్‌లో కనిపిస్తాయి.
