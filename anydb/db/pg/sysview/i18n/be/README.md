# anydb_sysview

Віртуальныя сістэмныя каталогі PostgreSQL 19: `pg_catalog` і `information_schema` фарміруюцца ў рэальным часе — без запісу на дыск, без капіравання, без чакання сінхранізацыі.

Яно вырашае праблему разбухання сістэмных табліц у шматарганізацыйным сцэнарыі: мільён табліц не стварае мільёна радкоў у фізічным каталозе, а аб’екты, якія бачыць кліент, заўсёды супадаюць з бягучым каталогам.

## Сканаванне

`VirtualSysTableScan` выдае радкі паточна па блоках. Падчас пераліку аб'ём памяці застаецца нязменным; праўды `oid = X`, `attrelid = X` або `(relnamespace, relname)` разбіраюцца як адзін кропкавы запыт па `SYS_META_OID` і не патрабуюць абыходу ўсяго прасторы імёнаў.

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

`RoleScope` у `SessionAuth` вызначае фізічную вобласць бачнасці: ролі ўзроўню базы даных даюць толькі чытанне бягучай базы, адміністратары арганізацыі чытаюць усю арганізацыю, а суперкарыстальнікі кластара дзейнічаюць праз усе арганізацыі. Ізаляцыя паміж арганізацыямі не абапіраецца на `WHERE` у SQL.

Статычныя слоўнікі фарміруюцца на этапе кампіляцыі: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` і інш.; запыты да іх не выдзяляюць памяць у кучы.

## Перакрыццё каталогаў

- Асноўныя каталогі ўлічваюць эвалюцыю слупкоў у PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity`, які адлюстроўвае ўключэнне бяспекі на ўзроўні радкоў табліцы, `pg_attribute.attgenerated`, а таксама імпліцытныя `tableoid` і `xmin`.
- OID паслядоўнасцей, абмежаванняў, значэнняў па змаўчанні, палітык і спускальных працэдур генеруюцца з адной табліцы выдзялення на ўзроўні здымка ў фіксаваным парадку: з насеннем FNV-1a і лінейным пошукам, спачатку захоўваюцца ўжо прызначаныя OID, таму OID некалькіх аб'ектаў ніколі не супадаюць.
- `pg_roles`, `pg_user`, `pg_authid` і `pg_db_role_setting` сінтэзуюцца з каталога роляў арганізацыі: абмежаванні на падключэнні, тэрміны дзеяння і сцягі правоў бярэцца з метаданых ролі; абмежаванні па часе чакання для базы даных і ролі адпаведна праецыруюцца ў радкі налад; калі зыходны крыніца не падае метаданыя ролі, выкарыстоўваецца роля самой сесіі.
- `pg_database.datconnlimit` адлюстроўвае граніцу падключэнняў базы даных; значэнне `0` (перайманыя/без абмежаванняў) адлюстроўваецца як `-1`.
- Віджэты маніторынгу перакрываюць прыладную панэль і дрэва аб'ектаў pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` і інш. `rolbypassrls` адлюстроўвае сапраўдны сцяг `BYPASSRLS` роля; для суперкарыстальнікаў ён вяртае `true`.
- Поўны набор `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` і інш.
- `pg_trigger` стварае радкі ўнутраных спускальных працэдур на аснове знешніх ключоў; `pg_policy`/`pg_policies` праецыруюць каманды палітык, рэжым «мяккага» або строгага кантролю і спіс роляў, а `pg_policies.schemaname` вызначаецца па схеме, якой належыць табліца; `information_schema.triggers` і `information_schema.sequences` фарміруюцца ў рэальным часе з каталогаў табліц і паслядоўнасцей.

## Віджэты ўліку

`pg_stat_org_usage` (9001) — `pg_billing_current` (9005) з’яўляюцца віртуальнымі відамі толькі для чытання з нулёвым запасаннем на арганізацыю.

`storage_byte_sec` выкарыстоўвае `u128` і адкладзены перанос: неактыўныя базы даных не запісваюць пустыя бакеты, а пры чытанні бягучы лагічны памер множыцца на колькасць прайшоўшых секунд. `pg_stat_org_usage` аб’ядноўвае ўсе бачныя базы дадзеных адной арганізацыі ў адзін радок; `storage_gb_month` і `storage_gib_month` у `pg_billing_current` таксама разлічваюцца на аснове перанесеных байт-секунд.

## Сістэмныя функцыі

`SysFuncEval` ацэньвае `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, а таксама функцыі правоў і апісанняў. Дэскрыптары трыгераў, правілаў і падзеленняў запытваюцца паводле OID праз апцыянальныя метады `MetaSource`; пошук індексаў і абмежаванняў ахоплівае бачную для сесіі вобласць (адміністратары арганізацыі і суперкарыстальнікі кластара могуць дзейнічаць праз некалькі баз дадзеных), а пры адсутнасці вяртаецца памылка «не знойдзена». `pg_get_viewdef` таксама прымае OID відання; `pg_database_size` выконвае пошук у бягучай бачнай базе дадзеных і ўлічвае байты індексаў. Змены, зробленыя праз `set_config`, бачныя ў той жа сесіі.
