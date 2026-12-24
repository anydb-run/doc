# anydb_sysview

Виртуалната системна директория на PostgreSQL 19: в реално време обединява `pg_catalog` и `information_schema` — без записване на диск, без копиране, без изчакване на синхронизация.

Това решава проблема с раздуване на системните таблици в многоорганизационни сценарии: един милион таблици не предизвикват един милион физически редове в каталога, а обектите, които клиентът вижда, винаги съвпадат с текущия каталог.

## Сканиране

`VirtualSysTableScan` извежда редовете като потоци по блокове. Паметта остава постоянна по време на изброяването; предикатите `oid = X`, `attrelid = X` или `(relnamespace, relname)` се интерпретират като едно точково търсене по `SYS_META_OID` и не се обхожда цялото пространство на имената.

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

`RoleScope` на `SessionAuth` определя физическия видим обхват: ролите на ниво база данни имат само четен достъп до текущата база данни, организационният администратор има четен достъп до цялата организация, а суперпотребителят на кластера действа между организации. Изолацията между организации не разчита на SQL `WHERE`.

Статичните речници се генерират по време на компилиране: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` и др.; при заявките не се аллокира кучешка памет.

## Покриване на директорията

- Основната директория включва еволюцията на колоните в PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (отразява превключвателя за сигурност на редовете), `pg_attribute.attgenerated`, както и невидимите `tableoid` и `xmin`.
- OID-овете на секвенциите, ограниченията, стойностите по подразбиране, стратегиите и тригерите се генерират от една и съща таблица за разпределяне на ниво моментна снимка по фиксиран ред: семе FNV-1a и линейно пробване; първо се запазват вече съхранените OID, така че множество обекти никога да не получават един и същ номер.
- `pg_roles`, `pg_user`, `pg_authid` и `pg_db_role_setting` се синтезират от каталога на организационните роли: лимитът на връзките, срокът на валидност и флаговете за права се вземат от метаданните за ролята; максималните лимити за изчакване за база данни и за роли се прожектират съответно като редове в настройките; ако източникът не предоставя метаданни за ролята, като резерв се използват собствените роли на сесията.
- `pg_database.datconnlimit` отразява максималния брой връзки за базата данни; `0` (наследяване/без ограничение) се преобразува в `-1`.
- Изгледите за мониторинг покриват таблото за управление и дървото на обектите в pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` и др. `rolbypassrls` отразява реалния атрибут `BYPASSRLS` на ролята; при суперпотребителите стойността по подразбиране е вярна.
- Пълен набор от `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` и др.
- `pg_trigger` генерира редове за вътрешни тригери въз основа на чуждестранни ключове; `pg_policy`/`pg_policies` проектират командите на стратегиите, режима на гъвкавост или ограничение и списъка с роли, а `pg_policies.schemaname` се разрешава от схемата, към която принадлежи таблицата; `information_schema.triggers` и `information_schema.sequences` се формират в реално време от директорията на таблиците и секвенциите.

## Изгледи за таксуване

`pg_stat_org_usage` (9001) до `pg_billing_current` (9005) са виртуални изгледи, само за четене, с нулево съхранение за всяка организация.

`storage_byte_sec` използва `u128` и отложено разнасяне: базите данни без дейност не записват празни корита, а при четене се умножава текущият логически размер по изминалите секунди. `pg_stat_org_usage` агрегира всички видими бази данни в същата организация в един ред; `storage_gb_month` и `storage_gib_month` в `pg_billing_current` също се изчисляват върху разнесените байт-секунди.

## Системни функции

`SysFuncEval` оценява `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, функции за права и описания и др. Дефинициите за тригери, правила и партиции се извличат чрез незадължителни методи на `MetaSource` по OID; търсенето на индекси и ограничения покрива видимия обхват на сесията (организационният администратор и суперпотребителят на кластера могат да действат между бази данни), а при липса се връща грешка, че обектът не е намерен. `pg_get_viewdef` също приема OID на изгледа; `pg_database_size` се извършва в текущата видима база данни и включва байтовете на индекси. Промените от `set_config` са видими в рамките на същата сесия.
