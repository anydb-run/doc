# anydb_sysview

Виртуални системски директоријуми PostgreSQL-а 19: у реалном времену синтетизују `pg_catalog` и `information_schema` — без снимања на диск, без дуплирања, без чекања на синхронизацију.

Она решава проблем надувавања системских табела у сценаријима са више организација: милион табела не ствара милион редова у физичком каталогу, а објекти које клијент види увек одговарају тренутном каталогу.

## Скенирање

`VirtualSysTableScan` излази редове у стриму, блок по блок. При итерирању потрошња меморије остаје константна; предикати `oid = X`, `attrelid = X` или `(relnamespace, relname)` анализирају се као једно појединачно потраживање `SYS_META_OID`, без преласка преко целог простора имена.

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

`RoleScope` у `SessionAuth` одређује физички домет видљивости: улоге на нивоу базе читају само тренутну базу, организациони администратори читају целу организацију, а суперкорисници кластера приступају више организација. Изолација између организација не зависи од SQL `WHERE`.

Статички речници генеришу се у фази компајлирања: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` и др.; упити не алоцирају меморију на хипу.

## Покривање директоријума

- Основни директоријуми обухватају еволуцију колона у PG-у 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` који одражава заставицу безбедности редова табеле, `pg_attribute.attgenerated`, као и имплицитне `tableoid` и `xmin`.
- OID-ови секвенци, ограничења, подразумеваних вредности, политика и тригера генеришу се из исте табеле алоцирања на нивоу снимка, у фиксном редоследу: FNV-1a почетна вредност уз линеарно пробијање; прво се чувају већ сачувани OID-ови, тако да више објеката никада не добија исти број.
- `pg_roles`, `pg_user`, `pg_authid` и `pg_db_role_setting` синтетизују се из каталога организационих улога: ограничења веза, рок важења и ознаке дозвола преузимају се из метаподатака улога, док се временска ограничења базе и улоге пројектују у засебне редове поставки; када извор не обезбеди метаподатке улоге, враћа се улога саме сесије.
- `pg_database.datconnlimit` одражава ограничење броја веза базе; `0` (наслеђено/неограничено) пресликава се у `-1`.
- Прегледи за праћење покривају контролну таблу и стабло објеката у pgAdmin-у 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` и др. `rolbypassrls` одражава стварну вредност атрибута `BYPASSRLS` улоге; за суперкориснике враћа се `true`.
- Потпуни `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` и др.
- `pg_trigger` генерише интерне редове тригера из спољашњих кључева; `pg_policy`/`pg_policies` пројектује наредбе политика, режим опуштеног или ограниченог спровођења и листу улога, при чему се `pg_policies.schemaname` разрешава на основу шеме којој табела припада; `information_schema.triggers` и `information_schema.sequences` синтетизују се у реалном времену из директоријума табела и секвенци.

## Прегледи за наплату

`pg_stat_org_usage` (9001) до `pg_billing_current` (9005) представљају самочитајуће виртуелне приказе који не захтевају складиштење по организацији.

`storage_byte_sec` користи `u128` и одложени пренос: празне базе не пишу празне канте, а при читању се тренутна логичка величина помножава бројем протеклих секунди. `pg_stat_org_usage` обједињује све видљиве базе исте организације у један ред; `storage_gb_month` и `storage_gib_month` у `pg_billing_current` такође се израчунавају на основу пренетих секунди-бајтова.

## Системске функције

`SysFuncEval` оцењује `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, функције дозвола и описа и друге. Описи тригера, правила и партиција преузимају се по OID-у преко опционалних метода `MetaSource`, док претрага индекса и ограничења обухвата домет видљивости сесије (организациони администратори и суперкорисници кластера могу да претражују више база); у случају недостачка враћа се грешка да није пронађено. `pg_get_viewdef` прихвата и OID приказа; `pg_database_size` претражује тренутно видљиву базу и укључује бајтове индекса. Промене које изврши `set_config` видљиве су у оквиру исте сесије.
