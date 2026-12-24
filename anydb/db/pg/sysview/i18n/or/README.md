# anydb_sysview

PostgreSQL 19ର ଭର୍ଚୁଆଲ୍ ସିଷ୍ଟମ୍ ଡିରେକ୍ଟୋରି: `pg_catalog` ଏବଂ `information_schema`କୁ ରିଅଲ୍-ଟାଇମ୍‌ରେ ସଂଶ୍ଳେଷିତ କରେ — ଡିସ୍କରେ ସେଭ୍ ହୁଏନାହିଁ, କପି ହୁଏନାହିଁ, ସିଙ୍କ୍ ଅପେକ୍ଷା କରେନାହିଁ।

ଏହା ବହୁ-ସଂଗଠନ ପରିଦୃଶ୍ୟରେ ସିଷ୍ଟମ୍ ଟେବୁଲ୍ ଫୁଲିବା ସମସ୍ୟା ଦୂର କରେ: ଦଶ ଲକ୍ଷ ଟେବୁଲ୍ ରହିଲେ ମଧ୍ୟ ଦଶ ଲକ୍ଷ ଫିଜିକାଲ୍ ଡିରେକ୍ଟୋରି ଧାଡ଼ି ସୃଷ୍ଟି ହୁଏନାହିଁ; କ୍ଲାଏଣ୍ଟ୍‌କୁ ଦେଖାଯାଉଥିବା ଅବଜେକ୍ଟ୍ ସର୍ବଦା ବର୍ତ୍ତମାନର ଡିରେକ୍ଟୋରି ସହ ସମାନ୍ତରାଳ।

## ସ୍କାନ୍

`VirtualSysTableScan` ବ୍ଲକ୍‌ ଅନୁଯାୟୀ ଧାଡ଼ିକୁ ଶ୍ରେଣୀଭୁକ୍ତ ଭାବେ ଆଉଟ୍‌ପୁଟ୍ କରେ। ଏନ୍ୟୁମେରେସନ୍ ସମୟରେ ମେମୋରି ସ୍ଥିର ରହେ; ପ୍ରେଡିକେଟ୍ `oid = X`, `attrelid = X` କିମ୍ବା `(relnamespace, relname)` ଏକଥର `SYS_META_OID` ପଏଣ୍ଟ୍ ଖୋଜାରେ ବିଶ୍ଳେଷିତ ହୁଏ, ସମଗ୍ର ନେମ୍‌ସ୍ପେସ୍ ଟ୍ରାଭର୍ସ ହୁଏନାହିଁ।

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

`SessionAuth`ର `RoleScope` ଫିଜିକାଲ୍ ଦୃଶ୍ୟମାନତା ସୀମା ନିର୍ଦ୍ଧାରଣ କରେ: ଡାଟାବେସ୍-ସ୍ତରୀୟ ଭୂମିକା କେବଳ ବର୍ତ୍ତମାନ ଡାଟାବେସ୍ ପଢ଼ିପାରେ, ସଂଗଠନ ପ୍ରଶାସକ ସମଗ୍ର ସଂଗଠନ ପଢ଼ିପାରେ, କ୍ଲଷ୍ଟର୍ ସୁପରୟୁଜର୍ ସଂଗଠନ ପ୍ରତି ଅଭିଗମ କରିପାରେ। ସଂଗଠନ-ଅନ୍ତର୍ଗତ ଇସୋଲେସନ୍ SQL `WHERE` ଉପରେ ନିର୍ଭର କରେନାହିଁ।

ଷ୍ଟାଟିକ୍ ଡିକ୍ସନାରି କମ୍ପାଇଲ୍-ଟାଇମ୍‌ରେ ସୃଷ୍ଟି ହୁଏ: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` ଇତ୍ୟାଦି; କ୍ୱେରି ସମୟରେ ହିପ୍ ମେମୋରି ଆଲୋକିତ ହୁଏନାହିଁ।

## ଡିରେକ୍ଟୋରି ଆବରଣ

- ମୂଳ ଡିରେକ୍ଟୋରିରେ PG 17/18/19ର କଲମ୍ ବିକାଶ ସାମିଲ୍ ଅଛି: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (ଯାହା ଟେବୁଲ୍‌ର ଧାଡ଼ି-ସୁରକ୍ଷା ସ୍ୱିଚ୍‌କୁ ପ୍ରତିଫଳିତ କରେ), `pg_attribute.attgenerated`, ଏବଂ ଅନ୍ତର୍ନିହିତ `tableoid`, `xmin`।
- ସିକ୍ୱେନ୍ସ, କନ୍‌ଷ୍ଟ୍ରେନ୍ଟ୍, ଡିଫଲ୍ଟ୍, ପଲିସି ଓ ଟ୍ରିଗର୍‌ର OID ସମାନ ସ୍ନାପ୍‌ଶଟ୍-ସ୍ତରୀୟ ଆଲୋକଣ ଟେବୁଲ୍‌ରୁ ନିର୍ଦ୍ଧାରିତ କ୍ରମରେ ସୃଷ୍ଟି ହୁଏ: FNV-1a ସିଡ୍ ସହ ଲିନିୟର୍ ପ୍ରୋବିଂ; ପୂର୍ବରୁ ସଂରକ୍ଷିତ OID ପ୍ରଥମେ ସଂରକ୍ଷିତ ହୁଏ, ତେଣୁ ଏକାଧିକ ଅବଜେକ୍ଟ୍‌ର OID କେବେ ମଧ୍ୟ ପୁନରାବୃତ୍ତି ହୁଏନାହିଁ।
- `pg_roles`, `pg_user`, `pg_authid` ଏବଂ `pg_db_role_setting` ସଂଗଠନ ଭୂମିକା ଡିରେକ୍ଟୋରିରୁ ସଂଶ୍ଳେଷିତ ହୁଏ: ସଂଯୋଗ ସୀମା, ବୈଧତା ସମୟ ଓ ଅନୁମତି ଫ୍ଲାଗ୍ ଭୂମିକା ମେଟାଡାଟାରୁ ନିଆଯାଏ; ଡାଟାବେସ୍ ଓ ଭୂମିକାର ଟାଇମ୍‌ଆଉଟ୍ ସୀମାକୁ କ୍ରମେ ସେଟିଂ ଧାଡ଼ି ଭାବେ ପ୍ରକ୍ଷେପିତ କରାଯାଏ; ଯଦି ଉତ୍ସରୁ ଭୂମିକା ମେଟାଡାଟା ଯୋଗାଯାଏନାହିଁ, ତେବେ ସେସନ୍‌ର ନିଜ ଭୂମିକାକୁ ବ୍ୟବହାର କରାଯାଏ।
- `pg_database.datconnlimit` ଡାଟାବେସ୍ ସଂଯୋଗ ସୀମାକୁ ପ୍ରତିଫଳିତ କରେ; `0` (ଉତ୍ତରାଧିକାର/ଅସୀମିତ) `−1`ରେ ମ୍ୟାପ୍ ହୁଏ।
- ମନିଟରିଂ ଭ୍ୟୁଗୁଡ଼ିକ pgAdmin 4 ଡ୍ୟାଶ୍‌ବୋର୍ଡ ଓ ଅବଜେକ୍ଟ୍ ଟ୍ରିକୁ ଆବରଣ କରେ: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` ଇତ୍ୟାଦି। `rolbypassrls` ଭୂମିକାର ପ୍ରକୃତ `BYPASSRLS` ଗୁଣଧର୍ମକୁ ପ୍ରତିଫଳିତ କରେ; ସୁପରୟୁଜର୍ ପାଇଁ ଏହା `true` ହୁଏ।
- ସମ୍ପୂର୍ଣ୍ଣ `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` ଇତ୍ୟାଦି।
- `pg_trigger` ବିଦେଶୀ କୀ ଆଧାରରେ ଆଭ୍ୟନ୍ତରୀଣ ଟ୍ରିଗର୍ ଧାଡ଼ି ସୃଷ୍ଟି କରେ; `pg_policy`/`pg_policies` ପଲିସି କମାଣ୍ଡ, ଲୁଜ୍ କିମ୍ବା ରିଷ୍ଟ୍ରିକ୍ଟେଡ୍ ମୋଡ୍ ଏବଂ ଭୂମିକା ତାଲିକାକୁ ପ୍ରକ୍ଷେପିତ କରେ, `pg_policies.schemaname` ଟେବୁଲ୍‌ର ସ୍ୱାମୀତ୍ୱ ଥିବା ସ୍କିମାରୁ ବିଶ୍ଳେଷିତ ହୁଏ; `information_schema.triggers` ଏବଂ `information_schema.sequences` ଟେବୁଲ୍ ଓ ସିକ୍ୱେନ୍ସ ଡିରେକ୍ଟୋରିରୁ ରିଅଲ୍-ଟାଇମ୍‌ରେ ସଂଶ୍ଳେଷିତ ହୁଏ।

## ବିଲିଂ ଭ୍ୟୁ

`pg_stat_org_usage` (9001)ରୁ `pg_billing_current` (9005) ପର୍ଯ୍ୟନ୍ତ ସବୁ ରିଡ୍-ଓନଲି ଭର୍ଚୁଆଲ୍ ଭ୍ୟୁ; ପ୍ରତ୍ୟେକ ସଂଗଠନ ପାଇଁ ଷ୍ଟୋରେଜ୍ ଶୂନ୍ୟ।

`storage_byte_sec` `u128` ଏବଂ ବିଳମ୍ବିତ କାର୍ଯ୍ୟାନ୍ତରଣ ବ୍ୟବହାର କରେ: ନିଷ୍କ୍ରିୟ ଡାଟାବେସ୍ ଖାଲି ବକେଟ୍ ଲେଖେନାହିଁ; ପଢ଼ିବା ସମୟରେ ବର୍ତ୍ତମାନର ଲଜିକାଲ୍ ଆକାରକୁ ବିତୀତ ସେକେଣ୍ଡ ସଂଖ୍ୟାରେ ଗୁଣ କରାଯାଏ। `pg_stat_org_usage` ସମାନ ସଂଗଠନର ସମସ୍ତ ଦୃଶ୍ୟମାନ ଡାଟାବେସ୍‌କୁ ଏକ ଧାଡ଼ିରେ ସଂକଳନ କରେ; `pg_billing_current`ର `storage_gb_month` ଏବଂ `storage_gib_month` ମଧ୍ୟ କାର୍ଯ୍ୟାନ୍ତରଣ ପରବର୍ତ୍ତୀ ବାଇଟ୍-ସେକେଣ୍ଡ ଆଧାରରେ ଗଣନା କରାଯାଏ।

## ସିଷ୍ଟମ୍ ଫଙ୍କସନ୍

`SysFuncEval` `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, ଅନୁମତି ଓ ବର୍ଣ୍ଣନା ଫଙ୍କସନ୍ ଇତ୍ୟାଦି ମୂଲ୍ୟାୟନ କରେ। ଟ୍ରିଗର୍, ରୁଲ୍ ଓ ପାର୍ଟିସନ୍ ଡିସ୍କ୍ରିପ୍ଟର୍‌ଗୁଡ଼ିକୁ `MetaSource`ର ବୈକଳ୍ପିକ ମେଥଡ୍ ମାଧ୍ୟମରେ OID ଆଧାରରେ ଖୋଜାଯାଏ; ଇଣ୍ଡେକ୍ସ ଓ କନ୍‌ଷ୍ଟ୍ରେନ୍ଟ୍ ଖୋଜା ସେସନ୍‌ର ଦୃଶ୍ୟମାନ ସ୍କୋପ୍‌କୁ ଆବରଣ କରେ (ସଂଗଠନ ପ୍ରଶାସକ ଓ କ୍ଲଷ୍ଟର୍ ସୁପରୟୁଜର୍ ଡାଟାବେସ୍-ଅନ୍ତର୍ଗତ ଅଭିଗମ କରିପାରନ୍ତି); ଯଦି ଡାଟା ନାହିଁ, ତେବେ 'ନ ମିଳିଲା' ତ୍ରୁଟି ଫେରାଯାଏ। `pg_get_viewdef` ଦୃଶ୍ୟ OID ମଧ୍ୟ ଗ୍ରହଣ କରେ; `pg_database_size` ବର୍ତ୍ତମାନ ଦୃଶ୍ୟମାନ ଡାଟାବେସ୍‌ରେ ଖୋଜେ ଏବଂ ଇଣ୍ଡେକ୍ସ ବାଇଟ୍ ମଧ୍ୟ ଗଣନା କରେ। `set_config`ର ପରିବର୍ତ୍ତନ ସମାନ ସେସନ୍‌ରେ ଦୃଶ୍ୟମାନ ହୁଏ।
