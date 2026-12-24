# anydb_sysview

PostgreSQL 19 యొక్క వర్చువల్ సిస్టమ్ డైరెక్టరీ: `pg_catalog` మరియు `information_schema`లను రియల్-టైమ్‌లో సింథసైజ్ చేస్తుంది; డిస్క్‌పై నిల్వ చేయదు, కాపీ చేయదు, సింక్ అయ్యే వరకు ఎదురుచూయదు.

ఇది బహు-సంస్థ దృశ్యాల్లో సిస్టమ్ పట్టికల అతివిస్తరణ సమస్యను పరిష్కరిస్తుంది: పది లక్షల పట్టికలు పది లక్షల భౌతిక డైరెక్టరీ పంక్తులను సృష్టించవు; క్లయింట్‌కు కనిపించే ఆబ్జెక్ట్‌లు ఎల్లప్పుడూ ప్రస్తుత డైరెక్టరీకి అనుగుణంగా ఉంటాయి.

## స్కానింగ్

`VirtualSysTableScan` బ్లాక్‌ల ప్రవాహంలో రికార్డులను అవుట్‌పుట్ చేస్తుంది. ఎన్యుమరేట్ చేసేటప్పుడు మెమరీ స్థిరంగా ఉంటుంది; `oid = X`, `attrelid = X` లేదా `(relnamespace, relname)` వంటి ప్రెడికేట్‌లు ఒకేసారి `SYS_META_OID` పాయింట్ లుకప్‌గా పార్స్ అవుతాయి; మొత్తం నేమ్‌స్పేస్‌ను ట్రావర్స్ చేయవు.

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

`SessionAuth` యొక్క `RoleScope` భౌతిక దృశ్యగత పరిధిని నిర్ణయిస్తుంది: డేటాబేస్ స్థాయి పాత్రలు ప్రస్తుత డేటాబేస్‌ను మాత్రమే చదవగలవు, సంస్థాగత యాడ్‌మిన్లు మొత్తం సంస్థను చదవగలరు, క్లస్టర్ సూపర్‌యూజర్లు సంస్థల మధ్య ప్రాప్యత పొందుతారు. సంస్థల మధ్య వివక్ష SQL `WHERE` పై ఆధారపడదు.

స్టాటిక్ డిక్షనరీలు కంపైల్ సమయంలో రూపొందించబడతాయి: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` మొదలైనవి; క్వెరీలు హీప్ మెమరీని కేటాయించవు.

## డైరెక్టరీ కవరేజ్

- కోర్ డైరెక్టరీలు PG 17/18/19లోని కాలమ్ పరిణామాన్ని కలిగి ఉంటాయి: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, టేబుల్ రో-సెక్యూరిటీ స్విచ్‌ను ప్రతిబింబించే `pg_class.relrowsecurity`, `pg_attribute.attgenerated`, అలాగే అంతర్లీన `tableoid`, `xmin`.
- సీక్వెన్స్‌లు, కన్స్ట్రెయింట్‌లు, డీఫాల్ట్‌లు, పాలసీలు మరియు ట్రిగ్గర్‌ల OIDలు ఒకే స్నాప్‌షాట్-స్థాయి కేటాయింపు టేబుల్‌లో నిర్దిష్ట క్రమంలో రూపొందించబడతాయి: FNV-1a సీడ్‌తో లీనియర్ ప్రోబింగ్ ఉపయోగించి, ముందుగా ఇప్పటికే నిల్వ చేసిన OIDలను కాపాడుతారు; అందువల్ల అనేక ఆబ్జెక్ట్‌లకు ఎన్నటికీ ఒకే OID పునరావృతం కాదు.
- `pg_roles`, `pg_user`, `pg_authid` మరియు `pg_db_role_setting` సంస్థాగత పాత్ర డైరెక్టరీ నుంచి సంయోజించబడతాయి: కనెక్షన్ పరిమితి, వ్యవహార కాలం మరియు అనుమతి సూచికలు పాత్ర మెటాడేటా నుంచి తీసుకోబడతాయి; డేటాబేస్ మరియు పాత్ర టైమ్‌అవుట్ పరిమితులు వరుసగా సెట్టింగ్ పంక్తులుగా ప్రక్షేపించబడతాయి; మూలం పాత్ర మెటాడేటాను అందించకపోతే సెషన్‌లోని స్వయం పాత్రకు తిరిగి మారుతుంది.
- `pg_database.datconnlimit` డేటాబేస్ కనెక్షన్ పరిమితిని ప్రతిబింబిస్తుంది; `0` (వారసత్వం/పరిమితి లేకుండా) `-1`గా మ్యాప్ అవుతుంది.
- మానిటరింగ్ వ్యూస్ pgAdmin 4 డ్యాష్‌బోర్డ్ మరియు ఆబ్జెక్ట్ ట్రీలను కవర్ చేస్తాయి: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` మొదలైనవి. `rolbypassrls` రోల్‌కు చెందిన వాస్తవ `BYPASSRLS` గుణాంకాన్ని ప్రతిబింబిస్తుంది; సూపర్‌యూజర్‌లకు ఇది `true`గా వెనక్కి మారుతుంది.
- సంపూర్ణ `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` మొదలైనవి.
- `pg_trigger` ఫారిన్ కీల నుంచి అంతర్గత ట్రిగ్గర్ రికార్డులను రూపొందిస్తుంది; `pg_policy`/`pg_policies` పాలసీ కమాండ్‌లు, లూజ్ లేదా రెస్ట్రిక్టెడ్ మోడ్‌లు మరియు రోల్ జాబితాలను ప్రక్షేపిస్తాయి; `pg_policies.schemaname` టేబుల్ చెందిన స్కీమా నుంచి పార్స్ చేయబడుతుంది; `information_schema.triggers` మరియు `information_schema.sequences` టేబుల్ మరియు సీక్వెన్స్ డైరెక్టరీల నుంచి రియల్-టైమ్‌లో సింథసైజ్ చేయబడతాయి.

## బిల్లింగ్ వ్యూస్

`pg_stat_org_usage` (9001) నుంచి `pg_billing_current` (9005) వరకు అన్నీ రీడ్-ఆన్లీ వర్చువల్ వ్యూలు; ప్రతి సంస్థకు సున్నా నిల్వ.

`storage_byte_sec` `u128` మరియు వాయిదా పరివర్తనను ఉపయోగిస్తుంది: నిష్క్రియ డేటాబేస్‌లు ఖాళీ బకెట్‌లను రాయవు; చదవడంలో ప్రస్తుత తార్కిక పరిమాణాన్ని గడిచిన సెకన్ల సంఖ్యతో గుణిస్తాయి. `pg_stat_org_usage` ఒకే సంస్థలోని అన్ని దృశ్యగత డేటాబేస్‌లను ఒకే పంక్తిగా సమగ్రం చేస్తుంది; `pg_billing_current` లోని `storage_gb_month`, `storage_gib_month` కూడా పరివర్తన తర్వాతి బైట్-సెకన్ల ఆధారంగా లెక్కించబడతాయి.

## సిస్టమ్ ఫంక్షన్‌లు

`SysFuncEval` `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` మరియు అనుమతి, వివరణ ఫంక్షన్లు వంటివాటిని మూల్యాంకనం చేస్తుంది. ట్రిగ్గర్లు, రూల్‌లు మరియు పార్టిషన్ డిస్క్రిప్టర్‌లను `MetaSource` యొక్క ఐచ్ఛిక పద్ధతుల ద్వారా OID ఆధారంగా పేటించవచ్చు; ఇండెక్స్ మరియు నిబంధనల వెతకడం సెషన్‌కు దృశ్యగత పరిధిని కవర్ చేస్తుంది (సంస్థాగత యాడ్‌మిన్లు మరియు క్లస్టర్ సూపర్‌యూజర్లు డేటాబేస్‌ల మధ్య వెతకగలరు); లభించకపోతే "లభించలేదు" తప్పును తిరిగిస్తుంది. `pg_get_viewdef` వ్యూ OIDను కూడా స్వీకరిస్తుంది; `pg_database_size` ప్రస్తుతం దృశ్యగత డేటాబేస్‌లో వెతకడంతో పాటు ఇండెక్స్ బైట్‌లను కూడా లెక్కలోకి తీసుకుంటుంది. `set_config` ద్వారా చేసిన మార్పులు అదే సెషన్‌లో దృశ్యగతం.
