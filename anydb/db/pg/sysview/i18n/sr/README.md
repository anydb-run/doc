# anydb_sysview

Виртуални системски директоријуми PostgreSQL-а 19: у реалном времену синтетизују `pg_catalog` и `information_schema` — без снимања на диск, без дуплирања, без чекања на синхронизацију.

Реши проблем раста системских табела у сценаријима са више корисничких простора: милион табела не генерише милион физичких редова директоријума, а објекти које клијент види увек одговарају тренутном директоријуму.

## Скенирање

`VirtualSysTableScan` излази редове у стриму, блок по блок. При итерирању потрошња меморије остаје константна; предикати `oid = X`, `attrelid = X` или `(relnamespace, relname)` анализирају се као једно појединачно потраживање `SYS_META_OID`, без преласка преко целог простора имена.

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

`RoleScope` у `SessionAuth` одређује физички домет видљивости: улоге на нивоу базе могу само да читају тренутну базу, администратори корисничког простора читају цео кориснички простор, а кластерски суперкорисници могу да прелазе између корисничких простора. Изолација између корисничких простора не ослања се на SQL `WHERE`.

Статички речници генеришу се у фази компајлирања: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` и др.; упити не алоцирају меморију на хипу.

## Покривање директоријума

- Основни директоријуми обухватају еволуцију колона у PG-у 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` који одражава заставицу безбедности редова табеле, `pg_attribute.attgenerated`, као и имплицитне `tableoid` и `xmin`.
- OID-ови секвенци, ограничења, подразумеваних вредности, политика и тригера генеришу се из исте табеле алоцирања на нивоу снимка, у фиксном редоследу: FNV-1a почетна вредност уз линеарно пробијање; прво се чувају већ сачувани OID-ови, тако да више објеката никада не добија исти број.
- `pg_roles`, `pg_user`, `pg_authid` и `pg_db_role_setting` синтетизују се из директоријума улога корисничког простора: ограничење броја веза, рок важења и ознаке дозвола преузимају се из метаподатака улога; временски рокови базе и улога пројектују се засебно као редови поставки; када извор не обезбеди метаподатке улога, враћа се сопствена улога сесије.
- `pg_database.datconnlimit` одражава ограничење броја веза базе; `0` (наслеђено/неограничено) пресликава се у `-1`.
- Прегледи за праћење покривају контролну таблу и стабло објеката у pgAdmin-у 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` и др. `rolbypassrls` одражава стварну вредност атрибута `BYPASSRLS` улоге; за суперкориснике враћа се `true`.
- Потпуни `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` и др.
- `pg_trigger` генерише интерне редове тригера из спољашњих кључева; `pg_policy`/`pg_policies` пројектује наредбе политика, режим опуштеног или ограниченог спровођења и листу улога, при чему се `pg_policies.schemaname` разрешава на основу шеме којој табела припада; `information_schema.triggers` и `information_schema.sequences` синтетизују се у реалном времену из директоријума табела и секвенци.

## Прегледи за наплату

`pg_stat_tenant_usage` (9001) до `pg_billing_current` (9005) представљају виртуелне прегледе само за читање, са нултом складишном потрошњом по корисничком простору.

`storage_byte_sec` користи `u128` и одложено преносе: неактивне базе не пишу празне интервале, а при читању се тренутна логичка величина множе бројем прошлих секунди. `pg_stat_tenant_usage` обједињује све видљиве базе истог корисничког простора у један ред; `storage_gb_month` и `storage_gib_month` у `pg_billing_current` такође се израчунавају на основу пренетих бајт-секунди.

## Системске функције

`SysFuncEval` оцењује `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, функције за проверу дозвола и описе и др. Описи тригера, правила и партиција потражују се по OID-у преко опционалних метода `MetaSource`; претраге индекса и ограничења обухватају домет видљивости сесије (администратори корисничког простора и кластерски суперкорисници могу да прелазе границе база), а у случају недостаска враћа се грешка „није пронађено". `pg_get_viewdef` прихвата и OID приказа; `pg_database_size` тражи у тренутно видљивој бази и укључује бајтове индекса. Промене које изврши `set_config` видљиве су унутар исте сесије.
