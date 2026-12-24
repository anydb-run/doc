# anydb_sysview

Директорияи виртуалии системавии PostgreSQL 19: `pg_catalog` ва `information_schema`-ро дар вақти воқеӣ мегардонад, ба диск намерезанд, нусхабардорӣ намекунанд ва барои ҳамоҳангсозӣ интизор намебаранд.

Ин масъалаи васеъ шудани ҷадвалҳои системавиро дар муҳити созмонҳои бисёр ҳал мекунад: як миллион ҷадвал як миллион сатри физикии каталогро ба вуҷуд намеорад ва объектҳое, ки муштарӣ мебинад, ҳамеша бо каталоги кунунӣ мувофиқанд.

## Сканирование

`VirtualSysTableScan` сатрҳоро ба таври ҷараёнӣ ва блок ба блок бароварда медиҳад. Ҳангоми рӯйхатгирии объектҳо ҳаҷми хотира доимӣ мемонад; шартҳои `oid = X`, `attrelid = X` ё `(relnamespace, relname)` ба як ҷустуҷӯи нуқтавии `SYS_META_OID` табдил дода мешаванд ва тамоми фазои номбариро намераванд.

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

`RoleScope`-и `SessionAuth` доираи намоёнии физикиро муайян мекунад: нақшҳои сатҳи пойгоҳ танҳо ба пойгоҳи кунунӣ дастрасии хонданӣ доранд, маъмури созмон тамоми созмонро мехонад ва корбари суперии кластер байни созмонҳо кор мекунад. Ҷудокунии байни созмонҳо ба `WHERE`-и SQL вобаста нест.

Фарҳанги статикӣ дар марҳилаи тарҷума тавлид мешавад: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` ва ғайра; ҷустуҷӯҳо дар хотираи heap ҷой ҷудо намекунанд.

## Ғафсгардии директория

- Директорияи асосӣ таҳаввули сутунҳои PG 17/18/19-ро дар бар мегирад: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` ки ҳолати амнияти сатрии ҷадвалро инъикос мекунад, `pg_attribute.attgenerated`, инчунин `tableoid` ва `xmin`-и ноаён.
- OID-ҳои пайдарпайҳо, маҳдудиятҳо, арзишҳои пешфарз, сиёсатҳо ва триггерҳо аз ҷониби як ҷадвали тақсимоти сатҳи snapshot бо тартиби собит тавлид мешаванд: тухми FNV-1a бо тафтиши хаттӣ, аввал OID-ҳои захирашударо нигоҳ медорад ва объектҳои бисёр ҳеҷ гоҳ OID-и такрорӣ намегиранд.
- `pg_roles`, `pg_user`, `pg_authid` ва `pg_db_role_setting` аз каталоги нақшҳои созмонӣ синтез мешаванд: ҳадди ниҳоии пайвастшавӣ, муҳлати эътибор ва аломатҳои иҷозат аз метадатаи нақш гирифта мешаванд; ҳадди ниҳоии муҳлати пойгоҳи маълумот ва нақш мутаносибан ҳамчун сатрҳои танзимот инъикос мешаванд; агар метадатаи нақш аз манбаъ пешниҳод нашавад, ба нақши худи сессия бармегарданд.
- `pg_database.datconnlimit` ҳадди пайвастшавии маҷмааро инъикос мекунад; `0` (меросӣ/бе маҳдудият) ба `-1` мувофиқат мекунад.
- Нигоҳҳои назоратӣ тахтаи асосӣ ва дарахти объектҳои pgAdmin 4-ро фаро мегиранд: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` ва ғайра. `rolbypassrls` хусусияти воқеии `BYPASSRLS`-и нақшро инъикос мекунад; барои суперкорбарҳо он ба ҳақиқат бармегардад.
- Маҷмӯи пурраи `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` ва ғайра.
- `pg_trigger` аз калиди хориҷӣ сатрҳои триггери дохилӣ месозад; `pg_policy`/`pg_policies` фармонҳои сиёсат, режими сабук ё маҳдуд ва рӯйхати нақшҳоро инъикос мекунанд, `pg_policies.schemaname` бо муайян кардани мадори мансубияти ҷадвал ҳосил мешавад; `information_schema.triggers` ва `information_schema.sequences` аз директорияҳои ҷадвал ва пайдарпайӣ дар вақти воқеӣ месозанд.

## Нигоҳҳои ҳисоббарорӣ

`pg_stat_org_usage` (9001) то `pg_billing_current` (9005) дидгоҳҳои маҷозии танҳо хонданӣ мебошанд, барои ҳар созмон сифр ҷойи нигоҳдорӣ.

`storage_byte_sec` аз `u128` ва гузаронидани таъхирӣ истифода мебарад: пойгоҳҳои холӣ давраҳои холиро наменависанд, ҳангоми хондан андозаи мантиқии кунунӣ ба шумораи сонияҳои гузашта зарб зада мешавад. `pg_stat_org_usage` ҳамаи пойгоҳҳои намоёни як созмонро дар як сатр ҷамъ мекунад; `storage_gb_month` ва `storage_gib_month`-и `pg_billing_current` низ бар асоси сония-байтҳои пас аз гузаронидан ҳисоб карда мешаванд.

## Функсияҳои системӣ

`SysFuncEval` функсияҳои `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, функсияҳои иҷозатҳо ва тавсифҳоро ва ғ. арзёбӣ мекунад. Дескрипторҳои триггерҳо, қоидаҳо ва қисмҳо тавассути усулҳои ихтиёрии `MetaSource` бо OID пурсида мешаванд; ҷустуҷӯи индексҳо ва маҳдудиятҳо доираи намоёни сессияро фаро мегирад (маъмури созмон ва корбари суперии кластер метавонанд байни пойгоҳҳо гузаранд), дар сурати набудан хатои «ёфта нашуд» бармегардонида мешавад. `pg_get_viewdef` ҳамчунин OID-и дидгоҳро қабул мекунад; `pg_database_size` дар пойгоҳи кунунии намоён ҷустуҷӯ мекунад ва байтҳои индексро низ ба ҳисоб мегирад. Тағйироти `set_config` дар ҳамон сессия намоён мешаванд.
