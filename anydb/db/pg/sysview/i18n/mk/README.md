# anydb_sysview

Виртуелниот системски каталог во PostgreSQL 19: ги синтетизира `pg_catalog` и `information_schema` во реално време – без зачувување на диск, без копирање, без чекање на синхронизација.

Тој го решава проблемот со раздувување на системските табели во мултинајмантски сценарија: милион табели не создаваат милион физички редови во каталогот, а објектите што клиентот ги гледа секогаш се усогласени со тековниот каталог.

## Скенирање

`VirtualSysTableScan` ги испорачува редовите по блокови во тек. При еnumerација меморијата останува константна; предикатите `oid = X`, `attrelid = X` или `(relnamespace, relname)` се разрешуваат во едно точечно барање `SYS_META_OID`, без да се пребарува целиот простор на имиња.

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

`RoleScope` во `SessionAuth` го определува физичкиот опсег на видливост: улогите на ниво на база читаат само од тековната база, администраторот на најмантот чита цел најмант, суперкорисникот на кластерот се движи меѓу најмантите. Изолацијата меѓу најмантите не зависи од SQL `WHERE`.

Статичките речници се генерираат во фаза на компајлирање: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` и сл.; прашањата не алоцираат меморија на купот.

## Покривање на каталогот

- Јадерниот каталог ги опфаќа еволуциите на колони во PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` што го одразува прекинувачот за безбедност на редовите на табелата, `pg_attribute.attgenerated`, како и имплицитните `tableoid` и `xmin`.
- OID-овите на секвенци, ограничувања, стандардни вредности, политики и тригери се генерираат од иста табела на доделување на ниво на снимка, по фиксен редослед: FNV-1a семејство со линеарно пробавање; прво се зачувуваат веќе зачуваните OID-ови, па повеќе објекти никогаш немаат повторен број.
- `pg_roles`, `pg_user`, `pg_authid` и `pg_db_role_setting` се синтетизираат од каталогот на најмантски улоги: ограничувањето на врски, рокот на важност и знаците за дозволи се преземаат од метадатата на улогата, а временските ограничувања за базата и улогата се проектираат како посебни редови за поставување; кога изворот не обезбедува метадата за улога, се враќа сопствената улога на сесијата.
- `pg_database.datconnlimit` го одразува ограничувањето на врските за базата; `0` (наследи/без ограничување) се пресликува во `-1`.
- Прегледите за следење го покриваат контролното таво и дрвото на објекти во pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` и сл. `rolbypassrls` ја одразува вистинската `BYPASSRLS` својство на улогата; за суперкорисници се враќа вистинска.
- Комплетен `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` и сл.
- `pg_trigger` генерира внатрешни тригерски редови од странски клучеви; `pg_policy`/`pg_policies` ги проектираат наредбите на политиката, режимот на опуштен или ограничен спроведување и списокот на улоги; `pg_policies.schemaname` се разрешува од шемата на која ѝ припаѓа табелата; `information_schema.triggers` и `information_schema.sequences` се синтетизираат во реално време од каталозите за табели и секвенци.

## Прегледи за фактурирање

Од `pg_stat_tenant_usage` (9001) до `pg_billing_current` (9005) се виртуелни прегледи само за читање, со нула складирање по најмант.

`storage_byte_sec` користи `u128` и одложено пренесување: неактивни бази не запишуваат празни кофи, а при читање тековната логичка големина се множи со минатите секунди. `pg_stat_tenant_usage` ги спојува сите видливи бази од истиот најмант во еден ред; `storage_gb_month` и `storage_gib_month` во `pg_billing_current` исто така се пресметуваат врз пренесените бајт-секунди.

## Системски функции

`SysFuncEval` ги оценува `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, функциите за дозволи и описи и сл. Описите за тригери, правила и партиции се бараат преку опционалните методи на `MetaSource` по OID; пребарувањето на индекси и ограничувања го опфаќа видливиот опсег на сесијата (администраторот на најмантот и суперкорисникот на кластерот можат да пребаруваат меѓу бази), а кога не постои се враќа грешка „не е пронајдено". `pg_get_viewdef` прима и OID на поглед; `pg_database_size` бара во тековната видлива база и ги вклучува бајтовите на индексите. Промените од `set_config` се видливи во иста сесија.
