# anydb_sysview

Віртуальныя сістэмныя каталогі PostgreSQL 19: `pg_catalog` і `information_schema` фарміруюцца ў рэальным часе — без запісу на дыск, без капіравання, без чакання сінхранізацыі.

Гэта вырашае праблему раздування сістэмных табліц у шматарэнднальных сцэнарыях: мільён табліц не стварае мільёна радкоў фізічнага каталога, а аб'екты, якія бачыць кліент, заўсёды адпавядаюць бягучаму каталогу.

## Сканаванне

`VirtualSysTableScan` выдае радкі паточна па блоках. Падчас пераліку аб'ём памяці застаецца нязменным; праўды `oid = X`, `attrelid = X` або `(relnamespace, relname)` разбіраюцца як адзін кропкавы запыт па `SYS_META_OID` і не патрабуюць абыходу ўсяго прасторы імёнаў.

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

`RoleScope` у `SessionAuth` вызначае фізічную вобласць бачнасці: ролі на ўзроўні базы даных маюць доступ толькі да бягучай базы, адміністратары арэнда талера — да ўсяго арэнда талера, а суперкарыстальнікі клатэра — да некалькіх арэнда талераў. Ізаляцыя паміж арэнда талерамі не залежыць ад умоў `WHERE` у SQL.

Статычныя слоўнікі фарміруюцца на этапе кампіляцыі: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` і інш.; запыты да іх не выдзяляюць памяць у кучы.

## Перакрыццё каталогаў

- Асноўныя каталогі ўлічваюць эвалюцыю слупкоў у PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity`, які адлюстроўвае ўключэнне бяспекі на ўзроўні радкоў табліцы, `pg_attribute.attgenerated`, а таксама імпліцытныя `tableoid` і `xmin`.
- OID паслядоўнасцей, абмежаванняў, значэнняў па змаўчанні, палітык і спускальных працэдур генеруюцца з адной табліцы выдзялення на ўзроўні здымка ў фіксаваным парадку: з насеннем FNV-1a і лінейным пошукам, спачатку захоўваюцца ўжо прызначаныя OID, таму OID некалькіх аб'ектаў ніколі не супадаюць.
- `pg_roles`, `pg_user`, `pg_authid` і `pg_db_role_setting` фарміруюцца з каталога роляў арэнда талера: граніца падключэнняў, тэрмін дзеяння і сцягі правоў бярэцца з метаданых роляў, а граніцы тэрміну для базы даных і роляў праецыруюцца асобна як радкі налад; калі метаданыя роляў не пастаўлены, выкарыстоўваецца роля самой сесіі.
- `pg_database.datconnlimit` адлюстроўвае граніцу падключэнняў базы даных; значэнне `0` (перайманыя/без абмежаванняў) адлюстроўваецца як `-1`.
- Віджэты маніторынгу перакрываюць прыладную панэль і дрэва аб'ектаў pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` і інш. `rolbypassrls` адлюстроўвае сапраўдны сцяг `BYPASSRLS` роля; для суперкарыстальнікаў ён вяртае `true`.
- Поўны набор `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` і інш.
- `pg_trigger` стварае радкі ўнутраных спускальных працэдур на аснове знешніх ключоў; `pg_policy`/`pg_policies` праецыруюць каманды палітык, рэжым «мяккага» або строгага кантролю і спіс роляў, а `pg_policies.schemaname` вызначаецца па схеме, якой належыць табліца; `information_schema.triggers` і `information_schema.sequences` фарміруюцца ў рэальным часе з каталогаў табліц і паслядоўнасцей.

## Віджэты ўліку

Ад `pg_stat_tenant_usage` (9001) да `pg_billing_current` (9005) — гэта толькі для чытання віртуальныя віджэты, якія не займаюць сховішча на адзін арэнда талер.

`storage_byte_sec` выкарыстоўвае `u128` і адкладзены перанос: у свабодных баз даных пустыя бакеты не запісваюцца, а пры чытанні бягучы лагічны аб'ём множыцца на колькасць прайшоўшых секунд. `pg_stat_tenant_usage` аб'ядноўвае ўсе бачныя базы даных аднаго арэнда талера ў адзін радок; `storage_gb_month` і `storage_gib_month` у `pg_billing_current` таксама разлічваюцца на аснове перанесеных байт-секунд.

## Сістэмныя функцыі

`SysFuncEval` выконвае ацэнку `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, а таксама функцый правоў і апісанняў. Дэскрыптары спускальных працэдур, правілаў і падзеленняў запытваюцца па OID праз апцыянальныя метады `MetaSource`; пошук індексаў і абмежаванняў ахоплівае бачную для сесіі вобласць (адміністратары арэнда талераў і суперкарыстальнікі клатэра могуць ахопліваць некалькі баз даных), а пры адсутнасці вяртаецца памылка «не знойдзена». `pg_get_viewdef` таксама прымае OID віджэта; `pg_database_size` шукае ў бягучай бачнай базе даных і ўлічвае байты індексаў. Змены, зробленыя `set_config`, становяцца бачнымі ў той жа сесіі.
