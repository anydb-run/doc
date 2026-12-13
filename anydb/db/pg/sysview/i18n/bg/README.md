# anydb_sysview

Виртуалната системна директория на PostgreSQL 19: в реално време обединява `pg_catalog` и `information_schema` — без записване на диск, без копиране, без изчакване на синхронизация.

Тя решава проблема с раздуването на системните таблици в сценарии с множество наематели: един милион таблици не поражда един милион реда във физическата директория, а обектите, които клиентът вижда, винаги съответстват на текущата директория.

## Сканиране

`VirtualSysTableScan` извежда редовете като потоци по блокове. Паметта остава постоянна по време на изброяването; предикатите `oid = X`, `attrelid = X` или `(relnamespace, relname)` се интерпретират като едно точково търсене по `SYS_META_OID` и не се обхожда цялото пространство на имената.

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

`RoleScope` на `SessionAuth` определя физическата видимост: ролите на ниво база данни виждат само текущата база, администраторите на наематели виждат целия наемател, а суперпотребителите на клъстера виждат обекти между наематели. Изолацията между наематели не зависи от SQL `WHERE`.

Статичните речници се генерират по време на компилиране: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` и др.; при заявките не се аллокира кучешка памет.

## Покриване на директорията

- Основната директория включва еволюцията на колоните в PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (отразява превключвателя за сигурност на редовете), `pg_attribute.attgenerated`, както и невидимите `tableoid` и `xmin`.
- OID-овете на секвенциите, ограниченията, стойностите по подразбиране, стратегиите и тригерите се генерират от една и съща таблица за разпределяне на ниво моментна снимка по фиксиран ред: семе FNV-1a и линейно пробване; първо се запазват вече съхранените OID, така че множество обекти никога да не получават един и същ номер.
- `pg_roles`, `pg_user`, `pg_authid` и `pg_db_role_setting` се формират от директорията на ролите на наемателя: ограниченията за връзките, периодът на валидност и флаговете за разрешения се вземат от метаданните на ролите, а горните граници за изчакване на базата данни и ролите се проектират съответно като редове с настройки; когато източникът не предоставя метаданни за ролята, се използва ролята на самата сесия.
- `pg_database.datconnlimit` отразява максималния брой връзки за базата данни; `0` (наследяване/без ограничение) се преобразува в `-1`.
- Изгледите за мониторинг покриват таблото за управление и дървото на обектите в pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` и др. `rolbypassrls` отразява реалния атрибут `BYPASSRLS` на ролята; при суперпотребителите стойността по подразбиране е вярна.
- Пълен набор от `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` и др.
- `pg_trigger` генерира редове за вътрешни тригери въз основа на чуждестранни ключове; `pg_policy`/`pg_policies` проектират командите на стратегиите, режима на гъвкавост или ограничение и списъка с роли, а `pg_policies.schemaname` се разрешава от схемата, към която принадлежи таблицата; `information_schema.triggers` и `information_schema.sequences` се формират в реално време от директорията на таблиците и секвенциите.

## Изгледи за таксуване

`pg_stat_tenant_usage` (9001) до `pg_billing_current` (9005) са виртуални изгледи само за четене, с нулево съхранение на наемател.

`storage_byte_sec` използва `u128` и отложено прехвърляне: бездейните бази данни не записват празни блокове, а при четене текущият логически размер се умножава по изминалите секунди. `pg_stat_tenant_usage` обединява всички видими бази данни от един и същ наемател в един ред; `storage_gb_month` и `storage_gib_month` в `pg_billing_current` също се изчисляват въз основа на прехвърлените байт-секунди.

## Системни функции

`SysFuncEval` оценява `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, функциите за разрешения и описания и др. Дескрипторите на тригери, правила и дялове се търсят по OID чрез опционалните методи на `MetaSource`; търсенето на индекси и ограничения обхваща видимата област на сесията (администраторите на наематели и суперпотребителите на клъстера могат да търсят между бази данни), а при липса се връща грешка за не намиране. `pg_get_viewdef` приема и OID на изгледа; `pg_database_size` търси в текущата видима база данни и включва байтовете на индексите. Промените, направени от `set_config`, са видими в рамките на същата сесия.
