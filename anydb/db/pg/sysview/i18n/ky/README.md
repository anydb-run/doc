# anydb_sysview

PostgreSQL 19 системасынын виртуалдык каталогдору: `pg_catalog` менен `information_schema` реалдуу убакытта курамып чыгарылат, дискке жазылбайт, көчүрүлбөйт, синхрондоштурууну күтпөйт.

Ал көп уюмдуу сценарийлерде системалык таблицалардын өсүп кетүү маселесин чечет: бир миллион таблица бир миллион физикалык каталог сабын пайда кылбайт, кардар көргөн объекттер дайыма учурдагы каталогго дал келет.

## Сканирлөө

`VirtualSysTableScan` саптарды блоктор боюнча агым түрүндө чыгарат. Эсептөө учурунда эс тутум туруктуу бойдон калат; `oid = X`, `attrelid = X` же `(relnamespace, relname)` предикаттары бир жолку `SYS_META_OID` чекиттик издөө катары чечмеленип, бүтүндөй аталыштар мейкиндигин аралап чыкпайт.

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

`SessionAuth` модулүнүн `RoleScope` физикалык көрүнүү чөйрөсүн аныктайт: база деңгээлиндеги рольдөр учурдагы базаны гана окушат, уюм администраторлору бүткүл уюмду окушат, кластердин супер колдонуучулары уюмдар аралык иштешет. Уюмдар аралык обочолонуу SQL `WHERE` шартына таянбайт.

Статикалык сөздүктөр компиляция учурунда түзүлөт: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` ж.б.; издөөлөр үчүн куйма эс тутуму бөлүнбөйт.

## Каталогдорду жабуу

- Негизги каталогдорго PG 17/18/19 версияларындагы саптардын өнүгүшү кирет: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` таблицадагы саптык коопсуздукту жандыруу/өчүрүү абалын, `pg_attribute.attgenerated`, ошондой эле жашыруун `tableoid` жана `xmin` көрсөтөт.
- Тизмелердин, чектөөлөрдүн, макулдашуулардын, саясаттардын жана триггерлердин OIDлөрү бир эле snapshot деңгээлиндеги бөлүштүрүү таблицасында туруктуу ирет менен түзүлөт: FNV-1a баштапкы маанисинен тартып сызыктуу издөө колдонулат; мурда сакталган OIDлөр адегенде сакталып, бир нече объект эч качан бирдей номерге ээ болбойт.
- `pg_roles`, `pg_user`, `pg_authid` жана `pg_db_role_setting` уюмдун роль каталогунан курама түрдө түзүлөт: туташуулардын жогорку чеги, жарактуулук мөөнөтү жана укук белгилери рольдүн метадатынан алынат; маалымат базасы жана рольдүн убакыт чеги тиешелүү жөндөө саптарына өз алдынча чагылдырылат; булагдан роль метадаты берилбесе, сессиянын өз рольүнө кайрылат.
- `pg_database.datconnlimit` базанын туташуулар жогорку чегин көрсөтөт; `0` (мураска алынат/чексиз) мааниси `-1` катары которулат.
- Көзөмөл көрүнүштөрү pgAdmin 4 панели менен объекттер дарагын толук камтыйт: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` ж.б. `rolbypassrls` ролдун чыныгы `BYPASSRLS` касиетин көрсөтөт, ал эми суперколдонуучулар үчүн ал `true` катары кайтарылат.
- `information_schema` толук жыйындысы: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` ж.б.
- `pg_trigger` тышкы ачкычтардан ички триггер саптарын түзөт; `pg_policy`/`pg_policies` саясат командаларын, жеңилдетилген же чектелген режимди жана ролдор тизмесин чагылдырат, ал эми `pg_policies.schemaname` таблица таандык болгон схемадан чечмеленет; `information_schema.triggers` жана `information_schema.sequences` таблицалар менен тизмелердин каталогдорунан реалдуу убакытта курамып чыгарылат.

## Эсепке алуу көрүнүштөрү

`pg_stat_org_usage` (9001)ден `pg_billing_current` (9005)ке чейинкилери — окууга гана берилген виртуалдык көрүнүштөр, ар бир уюм үчүн сактагыч ээлектиги нөл.

`storage_byte_sec` `u128` түрүн жана кечиктирилген которууну колдонот: бош база бош уячаларды жазбайт, окуу учурунда учурдагы логикалык көлөм өткөн секунддардын санына көбөйтүлөт. `pg_stat_org_usage` бир уюмдагы көрүнүүгө ачык болгон бардык базаларды бир сапка бириктирет; `pg_billing_current` көрүнүшүндөгү `storage_gb_month` жана `storage_gib_month` да которулгандан кийинки байт-секунддардын негизинде эсептелет.

## Системалык функциялар

`SysFuncEval` `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` функцияларын, ошондой эле укук жана сүрөттөмө функцияларын баалайт. Триггерлердин, эрежелердин жана бөлүштүрүү дескрипторлорунун маалыматы `MetaSource`дөгү ыктыярдуу ыкмалар аркылуу OID боюнча суралат; индекстер жана чектөөлөрдү издөө сессиянын көрүнүүгө ачык чөйрөсүн камтыйт (уюм администраторлору жана кластердин супер колдонуучулары базалар аралык иштесе болот), маалымат жок болсо табылбады катасы кайтарылат. `pg_get_viewdef` көрүнүштүн OIDин да кабыл алат; `pg_database_size` учурда көрүнүүгө ачык болгон базанын ичинен издейт жана индекстердин байттарын да кошуп эсептейт. `set_config` менен жасалган өзгөртүүлөр ошол эле сессия ичинде көрүнөт.
