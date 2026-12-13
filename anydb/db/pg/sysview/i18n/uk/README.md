# anydb_sysview

Віртуальний системний каталог PostgreSQL 19: у реальному часі синтезує `pg_catalog` та `information_schema`, без запису на диск, копіювання чи очікування синхронізації.

Він розв’язує проблему роздування системних таблиць у багатокористувацьких сценаріях: мільйон таблиць не породжує мільйона рядків фізичного каталогу, а об’єкти, які бачить клієнт, завжди відповідають поточному каталогу.

## Сканування

`VirtualSysTableScan` виводить рядки потоково, блоками. Під час перелічування споживання пам’яті залишається сталим; предикати `oid = X`, `attrelid = X` або `(relnamespace, relname)` розбираються як одноразовий точковий запит за `SYS_META_OID` і не передбачають обходу всього простору імен.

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

`RoleScope` у `SessionAuth` визначає фізичну область видимості: ролі на рівні бази даних мають доступ лише до поточної бази, адміністратори орендарів — до всього орендаря, а суперкористувачі кластера — між орендарями. Ізоляція між орендарями не залежить від умови `WHERE` у SQL.

Статичні словники генеруються на етапі компіляції: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` тощо; запити не виділяють пам’ять у кучі.

## Покриття каталогів

- Основні каталоги охоплюють еволюцію стовпців у PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity`, що відображає ввімкнення безпеки на рівні рядків таблиці, `pg_attribute.attgenerated`, а також неявні `tableoid` і `xmin`.
- OID послідовностей, обмежень, значень за замовчуванням, політик і тригерів генеруються з однієї таблиці на рівні знімка в фіксованому порядку: FNV-1a з початковим значенням і лінійним зондуванням, спочатку зберігаються вже зарезервовані OID, тому OID кількох об’єктів ніколи не повторюються.
- `pg_roles`, `pg_user`, `pg_authid` та `pg_db_role_setting` синтезуються з каталогу ролей орендаря: межі підключень, терміни дії та прапори прав беруться з метаданих ролей, а межі таймаутів для бази даних і ролі проєктуються окремо як рядки налаштувань; якщо вихідні метадані ролей не надано, використовуються дані самої сесії.
- `pg_database.datconnlimit` відображає межу підключень для бази даних; значення `0` (спадкування/без обмеження) відображається як `-1`.
- Види моніторингу охоплюють панель приладів і дерево об’єктів pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` тощо. `rolbypassrls` відображає справжній атрибут `BYPASSRLS` ролі; для суперкористувачів повертається `true`.
- Повний набір `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` тощо.
- `pg_trigger` створює внутрішні рядки тригерів на основі зовнішніх ключів; `pg_policy`/`pg_policies` проєктують команди політик, режим пом’якшення або обмеження та списки ролей, а `pg_policies.schemaname` визначається за схемою, якій належить таблиця; `information_schema.triggers` і `information_schema.sequences` синтезуються в реальному часі з каталогів таблиць і послідовностей.

## Види для обліку витрат

`pg_stat_tenant_usage` (9001) — `pg_billing_current` (9005) є лише віртуальними видами для читання, що не займають пам’яті на орендаря.

`storage_byte_sec` використовує `u128` і відкладене перенесення: порожні контейнери для неактивних баз даних не записуються, а під час зчитування поточний логічний розмір множиться на кількість секунд, що минули. `pg_stat_tenant_usage` об’єднує всі видимі бази даних одного орендаря в один рядок; показники `storage_gb_month` і `storage_gib_month` у `pg_billing_current` також обчислюються на основі перенесених байт-секунд.

## Системні функції

`SysFuncEval` обчислює `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, функції перевірки прав і опису тощо. Описи тригерів, правил і частин шукаються за OID через необов’язкові методи `MetaSource`; пошук індексів і обмежень охоплює видимий для сесії контекст (адміністратори орендарів і суперкористувачі кластера можуть здійснювати міжбазовий пошук), а за відсутності даних повертається помилка «не знайдено». `pg_get_viewdef` також приймає OID представлення; `pg_database_size` шукає дані в поточній видимій базі даних і враховує байти індексів. Зміни, внесені `set_config`, стають видимими в межах тієї самої сесії.
