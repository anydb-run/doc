# anydb_sysview

Виртуальный системный каталог PostgreSQL 19: в реальном времени формирует `pg_catalog` и `information_schema` без записи на диск, копирования и ожидания синхронизации.

Оно решает проблему разрастания системных таблиц в многоорганизационных сценариях: миллион таблиц не порождает миллион строк в физическом каталоге, а объекты, видимые клиенту, всегда согласованы с текущим каталогом.

## Сканирование

`VirtualSysTableScan` выводит строки потоково по блокам. При перечислении объём памяти остаётся постоянным; предикаты `oid = X`, `attrelid = X` или `(relnamespace, relname)` преобразуются в однократный точечный запрос `SYS_META_OID` без обхода всего пространства имён.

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

`RoleScope` в `SessionAuth` определяет физическую область видимости: роли на уровне базы данных имеют доступ только к своей базе, администраторы организации — ко всей организации, а суперпользователи кластера — ко всем организациям. Изоляция между организациями не опирается на SQL-условие `WHERE`.

Статические словари генерируются на этапе компиляции: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` и другие; при запросах память в куче не выделяется.

## Покрытие каталогов

- Основные каталоги включают эволюцию столбцов в PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (отражающий переключатель безопасности строк для таблицы), `pg_attribute.attgenerated`, а также неявные `tableoid` и `xmin`.
- OID последовательностей, ограничений, значений по умолчанию, политик и триггеров генерируются из единой таблицы выделения на уровне снимка в фиксированном порядке: начальное значение FNV-1a плюс линейная адресация; сначала сохраняются уже зарезервированные OID, поэтому несколько объектов никогда не получают одинаковый номер.
- `pg_roles`, `pg_user`, `pg_authid` и `pg_db_role_setting` синтезируются из каталога организационных ролей: лимиты подключений, сроки действия и флаги прав берутся из метаданных ролей, а тайм-ауты для баз данных и ролей проецируются в отдельные строки настроек. Если источник не предоставляет метаданные ролей, используется роль самой сессии.
- `pg_database.datconnlimit` отражает ограничение на подключения к базе данных; значение `0` (наследование/без ограничения) преобразуется в `-1`.
- Представления мониторинга покрывают панель управления и дерево объектов pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` и другие. `rolbypassrls` отражает фактический атрибут `BYPASSRLS` роли; для суперпользователей возвращается `true`.
- Полный набор `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` и другие.
- `pg_trigger` формирует строки внутренних триггеров на основе внешних ключей; `pg_policy`/`pg_policies` проецируют команды политик, режимы «нестрогий» или «ограниченный» и списки ролей, причём `pg_policies.schemaname` определяется по схеме, которой принадлежит таблица. `information_schema.triggers` и `information_schema.sequences` формируются в реальном времени на основе каталогов таблиц и последовательностей.

## Представления для учёта затрат

`pg_stat_org_usage` (9001) — `pg_billing_current` (9005) — это виртуальные представления только для чтения с нулевым потреблением хранилища на организацию.

`storage_byte_sec` использует `u128` и отложенный перенос: неактивные базы данных не записывают пустые блоки, а при чтении текущий логический размер умножается на прошедшее число секунд. `pg_stat_org_usage` агрегирует все видимые базы данных организации в одну строку; `storage_gb_month` и `storage_gib_month` в `pg_billing_current` также вычисляются на основе перенесённых байт-секунд.

## Системные функции

`SysFuncEval` вычисляет `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, а также функции, связанные с правами и описаниями. Дескрипторы триггеров, правил и партиций запрашиваются по OID через необязательные методы `MetaSource`; поиск индексов и ограничений охватывает видимую для сессии область (администраторы организаций и суперпользователи кластера могут выполнять поиск между базами данных), а при отсутствии записи возвращается ошибка «не найдено». `pg_get_viewdef` также принимает OID представления; `pg_database_size` ищет в текущей видимой базе данных и учитывает байты индексов. Изменения, внесённые `set_config`, видны в пределах той же сессии.
