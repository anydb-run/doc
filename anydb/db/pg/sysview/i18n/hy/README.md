# anydb_sysview

PostgreSQL 19-ի ուժայն համակարգային հայտացուցիչներ՝ իրական ժամանակում `pg_catalog`-ի և `information_schema`-ի համալարում, առանց սկավառակի գրաքն, առանց բազմապատկման, առանց համաժամանակման սպասելու։

Նա լուծում է բազմատենանտային սցենարներում համակարգային աղյուսակների շարժման խնդիրը։ Մեկ միլիոն աղյուսակ չի ստեղծի մեկ միլիոն ֆիզիկական հայտացուցիչի տող, հաճախորդի տեսած օբյեկտները միշտ համապատասխանում են ընթացիկ հայտացուցիչին։

## Քննություն

`VirtualSysTableScan`-ը բլոկ-բլոկ հոսով եզրեցուրում է տողերը։ Կատալոգային մարզման ժամանակ հիշողությունը կայուն է։ Ծանրոշողը՝ `oid = X`, `attrelid = X` կամ `(relnamespace, relname)`, լուծվում է որպես մեկ `SYS_META_OID` կետային հարցում, առանց ամբողջ անունների տարածքի անցնելու։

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

`SessionAuth`-ի `RoleScope`-ը որոշում է ֆիզիկական տեսանելիության տիրույթը՝ թղթատան մակարդակի դերը կարդում է միայն ընթացիկ թղթատունը, տենանտի վարողը՝ ամբողջ տենանտը, հանձնաժողովի վերնապետը՝ խաչվոր տենանտ։ Խաչվոր տենանտ առանձնացումը չի կախված SQL `WHERE`-ից։

Ստատիկ բառարանները ստեղծվում են ծաղցման ժամանակ՝ `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` և այլն. հարցումները չեն հատկացնում շարժական հիշողություն։

## Հայտացուցիչների ծածկույթ

- Կորիզային հայտացուցիչները ներառում են PG 17/18/19 սյուների էվոլուցիան՝ `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity`, որոնք հայտնաբերում են աղյուսակի տողային անվտանգության կոմուտատորը, `pg_attribute.attgenerated`, ինչպես նաև թաքնված `tableoid`, `xmin`։
- Շարքերի, սահմանափակումների, նախնական արժեքների, ռազմավարների և տրիգերների OID-ները ձևավորվում են նույն սնապշոթային հատկացման աղյուսակից թվային հաջորդականությամբ՝ FNV-1a սիմենտը ավելացված գծային քննությամբ, նախպահպանված է գոյություն ունեցող OID, շատ օբյեկտներ չեն կրկնվում համարներով։
- `pg_roles`՝ `pg_user`՝ `pg_authid` և `pg_db_role_setting` սինթեզվում են բեռնակիր-դերերի կատալոգից. Կապի սահմանափակումը, գործիկության ժամկետն ու իրավունքների դրոշները վերցվում են դերի մետաձանույթից, իսկ տվյալների բազայի և դերի սպասման սահմանափակումները համապատասխանաբար նկարագրվում են որպես կարգավորման տողեր. եթե աղբյուրը դերի մետաձանույթ չապահովում, ապա փոխարինվում է ներկա նիստի իր դերով։
- `pg_database.datconnlimit` ցույց է տալիս տվյալների բազայի կապի սահմանափակումը, `0` (մտցված/անսահման) արտահայտվում է որպես `-1`։
- Մշակամատուցման տեսարանները ընդգրկում են pgAdmin 4-ի դաշբորդը և օբյեկտների աղյուսը. `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` և այլն։ `rolbypassrls` արտացայտում է դերի իրական `BYPASSRLS` հատկանիշը, սուպեր-օգտատիրոջ դեպքում փոխարինվում է ճշմարտացի արժեքով։
- Լիակատար `information_schema`. `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` և այլն։
- `pg_trigger`-ը արտադրում է ներքին տրիգերի տողեր հատուկ բանալիներից, `pg_policy`/`pg_policies`-ը նկարագրում է քաղաքականության հրամանները, թույլատրական կամ սահմանափակող ռեժիմը և դերերի ցուցակը, `pg_policies.schemaname`-ը մեկնաբանվում է աղյուսի պատկանող սխեմայից. `information_schema.triggers`-ը և `information_schema.sequences`-ը սինթեզվում են իրական ժամանակում աղյուսների և հաջորդականությունների կատալոգներից։

## Հաշվառության տեսարաններ

`pg_stat_tenant_usage` (9001)-ից `pg_billing_current` (9005) միջակայքում ստեղծվում են միայն ընթերցման համար նախատեսված զանգվածային տեսարաններ, յուրաքանչյուր բեռնակիր համար զրոյական պահեստավորում։

`storage_byte_sec`-ը օգտագործում է `u128` և հետաձգված շարժում. անգործ արվեստանոցները չեն գրում դատարկ ամաններ, ընթերցման ժամանակ ընթացիկ տրամաբանական չափը բազմապատկվում է անցած վայրկյանների թվով։ `pg_stat_tenant_usage`-ը նույն բեռնակրի բոլոր նայելի արվեստանոցները խմբավորում է մեկ տողի մեջ, `pg_billing_current`-ի `storage_gb_month` և `storage_gib_month` նույնպես հաշվվում են շարժված բայթ-վայրկյանների հիման վրա։

## Համակարգային ֆունկցիաներ

`SysFuncEval`-ը գնահատում է `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, իրավունքների և նկարագրական ֆունկցիաները։ Գրգիռները, կանոններն ու բաժնումների նկարագրիչները հարցվում են `MetaSource`-ի ընտրական մեթոդներով OID-ով, ինդեքսների և սահմանափակումների որոնումը ընդգրկում է նիստի նայելի շրջանակը (բեռնակիր-վարչակարողներն ու քլաստերի սուպեր-օգտատերերը կարող են փոխանցվել արվեստանոցների միջև), չգտնվելիս վերադարձվում է չգտնված սխալ։ `pg_get_viewdef`-ը նաև ընդունում է տեսարանի OID, `pg_database_size`-ը որոնում է ընթացիկ նայելի արվեստանոցում և ներառում է ինդեքսի բայթերը։ `set_config`-ի փոփոխությունները նույն նիստում են տեսանելի։
