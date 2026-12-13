# anydb_sysview

Виртуальный системный каталог PostgreSQL 19: в реальном времени формирует `pg_catalog` и `information_schema` без записи на диск, копирования и ожидания синхронизации.

Решает проблему раздувания системных таблиц в многоарендных средах: миллион таблиц не порождает миллион строк в физическом каталоге, а объекты, видимые клиенту, всегда соответствуют текущему каталогу.

## Сканирование

`VirtualSysTableScan` выводит строки потоково по блокам. При перечислении объём памяти остаётся постоянным; предикаты `oid = X`, `attrelid = X` или `(relnamespace, relname)` преобразуются в однократный точечный запрос `SYS_META_OID` без обхода всего пространства имён.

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

`RoleScope` в `SessionAuth` определяет физическую область видимости: роли на уровне базы данных видят только текущую базу, администраторы арен — всю арену, а суперпользователи кластера — все арены. Изоляция между аренами не зависит от SQL-условия `WHERE`.

Статические словари генерируются на этапе компиляции: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` и другие; при запросах память в куче не выделяется.

## Покрытие каталогов

- Основные каталоги включают эволюцию столбцов в PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (отражающий переключатель безопасности строк для таблицы), `pg_attribute.attgenerated`, а также неявные `tableoid` и `xmin`.
- OID последовательностей, ограничений, значений по умолчанию, политик и триггеров генерируются из единой таблицы выделения на уровне снимка в фиксированном порядке: начальное значение FNV-1a плюс линейная адресация; сначала сохраняются уже зарезервированные OID, поэтому несколько объектов никогда не получают одинаковый номер.
- `pg_roles`, `pg_user`, `pg_authid` и `pg_db_role_setting` формируются на основе каталога ролей арены: ограничения на подключения, сроки действия и флаги прав берутся из метаданных роли; таймауты базы данных и роли проецируются в отдельные строки настроек. Если метаданные роли не предоставлены, используется собственная роль сессии.
- `pg_database.datconnlimit` отражает ограничение на подключения к базе данных; значение `0` (наследование/без ограничения) преобразуется в `-1`.
- Представления мониторинга покрывают панель управления и дерево объектов pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` и другие. `rolbypassrls` отражает фактический атрибут `BYPASSRLS` роли; для суперпользователей возвращается `true`.
- Полный набор `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` и другие.
- `pg_trigger` формирует строки внутренних триггеров на основе внешних ключей; `pg_policy`/`pg_policies` проецируют команды политик, режимы «нестрогий» или «ограниченный» и списки ролей, причём `pg_policies.schemaname` определяется по схеме, которой принадлежит таблица. `information_schema.triggers` и `information_schema.sequences` формируются в реальном времени на основе каталогов таблиц и последовательностей.

## Представления для учёта затрат

`pg_stat_tenant_usage` (9001)–`pg_billing_current` (9005) — это только для чтения виртуальные представления, не занимающие хранилища на арену.

`storage_byte_sec` использует `u128` и отложенный перенос: базы данных в режиме ожидания не записывают пустые блоки, а при чтении текущий логический размер умножается на прошедшее количество секунд. `pg_stat_tenant_usage` объединяет все видимые базы одной арены в одну строку; значения `storage_gb_month` и `storage_gib_month` в `pg_billing_current` также вычисляются на основе перенесённых байт-секунд.

## Системные функции

`SysFuncEval` вычисляет `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, а также функции получения прав и описаний. Дескрипторы триггеров, правил и партиций запрашиваются по OID через необязательные методы `MetaSource`; поиск индексов и ограничений охватывает видимую в сессии область (администраторы арен и суперпользователи кластера могут обращаться к базам других арен). При отсутствии данных возвращается ошибка «не найдено». `pg_get_viewdef` также принимает OID представления; `pg_database_size` ищет данные в текущей видимой базе и включает байты индексов. Изменения, внесённые `set_config`, становятся видны в той же сессии.
