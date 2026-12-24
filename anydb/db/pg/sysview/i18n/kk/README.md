# anydb_sysview

PostgreSQL 19-тің виртуалды жүйелік каталогтары: `pg_catalog` пен `information_schema` нақты уақытта жасалады, дискіге жазылмайды, көшірмейді, синхрондауды күтпейді.

Ол бірнеше ұйым сценарийлерінде жүйелік кестелердің кеңею мәселесін шешеді: миллион кесте миллион жолдан тұратын физикалық каталогты тудырмайды, ал клиент көретін нысандар әрқашан ағымдағы каталогқа сәйкес келеді.

## Сканирлеу

`VirtualSysTableScan` жолдарды блоктар бойынша ағындық шығарады. Элементтерді санау кезінде жады көлемі тұрақты; `oid = X`, `attrelid = X` немесе `(relnamespace, relname)` предикаттары бір реттік `SYS_META_OID` нүктелік іздеу ретінде талданатындықтан, бүкіл атау кеңістігі арқылы өтпейді.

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

`SessionAuth` модулінің `RoleScope` сипаттамасы физикалық көріну аясын анықтайды: дерекқор деңгейіндегі рөл тек өз дерекқорына оқуға қабілетті, ұйым әкімшісі бүкіл ұйымды оқиды, ал кластердің суперпайдаланушысы ұйымдар арасында жұмыс істейді. Ұйымдар арасындағы оқшаулау SQL-дің `WHERE` операторына тәуелді емес.

Статикалық сөздіктер компиляция кезінде жасалады: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` т.б.; сұраулар кезінде куча жады бөлінбейді.

## Каталогтарды жабу

- Негізгі каталогтарға PG 17/18/19 нұсқаларындағы бағандардың эволюциясы кіреді: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` кестенің жолдық қауіпсіздік қосқышын көрсетеді, `pg_attribute.attgenerated`, сондай-ақ жасырын `tableoid`, `xmin`.
- Реттіктердің, шектеулердің, дефолттардың, саясаттардың және триггерлердің OID-лары бірдей сәттеме деңгейіндегі бөлу кестесінен белгілі бір ретпен жасалады: FNV-1a тұқымы мен сызықтық іздеу қолданылады; алдымен бұрын сақталған OID-лар қалдырылады, бірнеше нысан ешқашан бірдей нөмір алып қалмайды.
- `pg_roles`, `pg_user`, `pg_authid` және `pg_db_role_setting` кестелері ұйым рөлдерінің каталогынан құрастырылады: қосылу шектері, жарамдылық мерзімдері және құқық белгілері рөлдердің метадеректерінен алынады, ал дерекқор мен рөлдердің уақыт шектері тиісінше баптау жолдары ретінде бейнеленеді; егер дереккөз рөлдің метадеректерін ұсынбаса, сессияның өз рөліне ауысылады.
- `pg_database.datconnlimit` дерекқорға қосылу шегін көрсетеді, `0` (мұра етіледі/шектеу жоқ) мәні `-1`-ге айналады.
- Бақылау көріністері pgAdmin 4 тақтасы мен нысандар ағашын толық қамтиды: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` т.б. `rolbypassrls` рөлдің нақты `BYPASSRLS` қасиетін көрсетеді, ал суперпайдаланушылар үшін ол `true` мәніне қайтарылады.
- `information_schema` жиынтығы толық: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` т.б.
- `pg_trigger` сыртқы кілттер негізінде ішкі триггер жолдарын жасайды; `pg_policy`/`pg_policies` саясат командаларын, бос немесе шектеулі режимді және рөлдер тізімін бейнелейді, ал `pg_policies.schemaname` кесте жататын схемадан талданады; `information_schema.triggers` пен `information_schema.sequences` кестелер мен реттіктер каталогтарынан нақты уақытта жасалады.

## Есеп айырысу көріністері

`pg_stat_org_usage` (9001) ден `pg_billing_current` (9005) дейінгілер — әр ұйым үшін нөлдік сақтау орнын қажет ететін тек оқуға арналған виртуалды көріністер.

`storage_byte_sec` модулі `u128` типін және кешіктірілген ауыстыруды қолданады: белсенді емес дерекқорлар бос блок жазбайды, ал оқу кезінде ағымдағы логикалық көлем өткен секундтар санына көбейтіледі. `pg_stat_org_usage` бір ұйымға жататын барлық көрінетін дерекқорларды бір жолға біріктіреді; `pg_billing_current` модуліндегі `storage_gb_month` және `storage_gib_month` көрсеткіштері де ауыстырудан кейінгі байт-секунд мәндері негізінде есептеледі.

## Жүйелік функциялар

`SysFuncEval` модулі `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` функцияларын, сондай-ақ құқықтар мен сипаттамаларға қатысты функцияларды бағалайды. Треггерлердің, ережелердің және бөлу сипаттамаларының деректері `MetaSource` модулінің опциялық әдістері арқылы OID бойынша сұралатын индекстер мен шектеулерді іздеу сессияның көріну аясын қамтиды (ұйым әкімшілері мен кластер суперпайдаланушылары дерекқорлар арасында істей алады); деректер табылмаса, «табылмады» қатесі қайтарылады. `pg_get_viewdef` функциясы көріністің OID мәнін де қабылдайды; `pg_database_size` функциясы ағымдағы көрінетін дерекқордан деректерді іздейді және индекстердің байттарын да есепке алады. `set_config` арқылы енгізілген өзгерістер сол сессия ішінде көрінеді.
