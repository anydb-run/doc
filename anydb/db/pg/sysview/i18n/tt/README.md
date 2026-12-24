# anydb_sysview

PostgreSQL 19 виртуаль систем каталоглары: `pg_catalog` һәм `information_schema` чын вакытта синтезлана, дискка язылмый, күчерелми, синхронлаштыру көтелми.

Берничә оешма сценарийларында системалык таблицаларның арту проблемасын хәл итә: бер миллион таблица бер миллион физик каталог юлы тудырмый, клиент күргән объектлар һәрвакыт хәзерге каталогка туры килә.

## Сканирлау

`VirtualSysTableScan` юлларны блоклар буенча агымлы рәвештә чыгара. Итерация вакытында хәтер күләме даими кала; `oid = X`, `attrelid = X` яки `(relnamespace, relname)` предикатлары бер тапкыр `SYS_META_OID` нокталы эзләүгә таркатыла, бөтен исемлекләр киңлеген йөрми.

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

`SessionAuth`ның `RoleScope` параметры физик күренеш өлкәсен билгели: база дәрәҗәсендәге рольләр бары тик үз базаларын укый, оешма администраторлары бөтен оешманы укый, кластер суперкулланучылары оешмалар арасында эшли. Оешмалар арасындагы изоляция SQL-ның `WHERE` операторына бәйле түгел.

Статик сүзлекләр компиляция вакытында төзелә: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` һ.б.; эзләүләр калкулыкта хәтер бүлми.

## Каталогларны каплау

- Төп каталоглар PG 17/18/19 баганалар эволюциясен үз эченә ала: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` таблица юлларының иминлек ачылышын чагылдыра, шулай ук `pg_attribute.attgenerated`, яшерен `tableoid` һәм `xmin` да керә.
- Сиквенцияләр, чикләүләр, килешелгән кыйммәтләр, сәясәтләр һәм триггерларның OIDлары бер үк snapshot дәрәҗәсендәге бүлеү таблицасында билгеле тәртиптә генерацияләнә: FNV-1a башлангыч кыйммәте һәм сызыкча эзләү кулланыла; элек сакланган OIDлар башта саклана, шуңа күрә берничә объектның номерлары беркайчан да кабатланмый.
- `pg_roles`, `pg_user`, `pg_authid` һәм `pg_db_role_setting` таблицалары оешма рольләре каталогыннан синтезлана: тоташу чикләре, гамәлдә булу вакыты һәм хокук билгеләре роль метадатысыннан алына, база белән рольнең вакыт чикләре тиешенчә көйләү юлларына проекцияләнә; чыганак роль метадатысын бирмәгән очракта, сеансның үз роле кулланыла.
- `pg_database.datconnlimit` база дәрәҗәсендәге тоташу чикләрен чагылдыра; `0` (варислык/чиксез) `-1` гә туры килә.
- Мониторинг күренешләре pgAdmin 4 панельн һәм объектлар агачын каплый: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` һ.б. `rolbypassrls` рольнең чын `BYPASSRLS` үзлеген чагылдыра, суперкулланучы өчен ул чын кыйммәткә кире кайта.
- `information_schema` тулы комплекты: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` һ.б.
- `pg_trigger` чит ключлардан эчке триггер юлларын генерацияли, `pg_policy`/`pg_policies` сәясәт командаларын, йомшак яки катгый режимны һәм рольләр исемлеген проекцияли, ә `pg_policies.schemaname` таблица кергән схеманнан ачыклана; `information_schema.triggers` һәм `information_schema.sequences` таблицалар һәм сиквенцияләр каталогыннан чын вакытта синтезлана.

## Бәяләү күренешләре

`pg_stat_org_usage` (9001) дән `pg_billing_current` (9005) кадәрге күренешләр — бары тик уку өчен билгеләнгән виртуаль күренешләр, һәр оешма өчен нуль күләмдә саклана.

`storage_byte_sec` өчен `u128` кулланыла һәм күчерү тоткарлана: буш база буш контейнерларга язма ясамый, ә уку вакытында хәзерге логик күләм үткән секундлар санына тапкырлана. `pg_stat_org_usage` бер үк оешмадагы күренә торган барлык базаларны бер юлга берләштерә; `pg_billing_current` күренешенең `storage_gb_month` һәм `storage_gib_month` кыйммәтләре дә шулай ук күчерелгәннән соңгы байт-секундлар нигезендә исәпләнә.

## Систем функцияләре

`SysFuncEval` функциясе `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` функцияләрен, шулай ук хокуклар һәм тасвирламалар белән бәйле функцияләрне бәяли. Триггерлар, кагыйдәләр һәм бүленеш тасвирламалары `MetaSource` объектының опциональ ысуллары ярдәмендә OID буенча сорала; индекслар һәм чикләүләрне эзләү сеансның күренеш өлкәсен колачлый (оешма администраторлары һәм кластер суперкулланучылары базалар арасында эшли ала), объект табылмаса, «табылмады» хатасы кайтарыла. `pg_get_viewdef` шулай ук күренешнең OID-ын кабул итә; `pg_database_size` хәзерге күренә торган базада эзләү ясый һәм индекслар байтларын да исәпкә ала. `set_config` ярдәмендә кертелгән үзгәрешләр шул ук сеанста күренә.
