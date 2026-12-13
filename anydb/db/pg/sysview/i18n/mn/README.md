# anydb_sysview

PostgreSQL 19-ийн виртуал системийн каталог: `pg_catalog` болон `information_schema`-г бодит цагт нийлүүлэн бүтээдэг бөгөөд дискэнд бичих, хуулах, синхрончлол хүлээхгүй.

Энэ нь олон түрээслэгчийн орчинд системийн хүснэгт дүүрэх асуудлыг шийддэг: сая гаруй хүснэгт байсан ч сая гаруй физик каталогийн мөр үүсэхгүй, харин клиентийн харж буй объект нь үргэлж тухайн үеийн каталогтой нийцнэ.

## Сканирлах

`VirtualSysTableScan` нь мөрүүдийг блокоор урсгал байдлаар гаргана. Тоолох үед санах ойн хэмжээ тогтмол байна; `oid = X`, `attrelid = X` эсвэл `(relnamespace, relname)` гэсэн шүүлтүүрийг нэг удаагийн `SYS_META_OID` цэгийн хайлт болгон задлахаар тул нийт нэрлэлтийн огторгуйг туулж хайхгүй.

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

`SessionAuth`-ийн `RoleScope` нь физикээр харагдах хүрээг тодорхойлно: сангийн түвшний дүр зөвхөн тухайн сангаас уншиж болно, түрээслэгчийн администратор бүх түрээслэгчийг уншиж болно, харин кластерын супер хэрэглэгч түрээслэгч хооронд нэвтэрнэ. Түрээслэгч хоорондын тусгаарлалт SQL-ийн `WHERE`-ээс хамаарахгүй.

Статик словарь компиляцийн үед үүснэ: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` зэрэг; хайлтын үед хэвийн санах ойд зай зарцуулахгүй.

## Каталогийн нөхлөлт

- Гол каталогт PG 17/18/19-ийн баганын хувьслыг багтаасан: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` нь хүснэгтийн мөрийн аюулгүй байдлын төлөвийг илэрхийлнэ, `pg_attribute.attgenerated`, мөн далд `tableoid`, `xmin`.
- Дараалал, хязгаарлалт, анхдагч утга, бодлого болон триггерийн OID-уудыг нэгэн агшин түвшний хуваарилалтын хүснэгт тогтсон дарааллаар үүсгэнэ: FNV-1a үндэс дээр шугаман хайлт ашиглан өмнө нь хадгалагдсан OID-уудыг эхлээд хадгална, иймээс олон объект хэзээ ч давтагдахгүй.
- `pg_roles`, `pg_user`, `pg_authid` болон `pg_db_role_setting`-ийг түрээслэгчийн дүрийн каталогаас нийлүүлэн бүтээнэ: холболтын дээд хязгаар, хүчинтэй хугацаа болон эрхийн тэмдэглэгээг дүрийн метадатаас авна, харин сан болон дүрийн хугацаа дуусах дээд хязгаарыг тус тус тохиргооны мөр болгон тусгана; эх сурвалж дүрийн метадатаа өгөөгүй бол сессийн өөрийн дүр рүү буцаж авна.
- `pg_database.datconnlimit` нь сангийн холболтын дээд хязгаарыг илэрхийлнэ; `0` (үүлээсэн/хязгааргүй) нь `-1`-д харгалзана.
- Хяналтын үзүүлэлтүүд pgAdmin 4-ийн хянах самбар болон объектын модыг нөхөж орно: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` зэрэг. `rolbypassrls` нь дүрийн бодит `BYPASSRLS` шинж чанарыг илэрхийлнэ, харин супер хэрэглэгчийн хувьд үнэн утгаар буцаана.
- `information_schema`-ийн бүрэн багц: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` зэрэг.
- `pg_trigger` нь гадаад ключээс дотоод триггерийн мөр үүсгэнэ; `pg_policy`/`pg_policies` нь бодлогын команд, сул эсвэл хатуу горим болон дүрийн жагсаалтыг тусгана, `pg_policies.schemaname` нь хүснэгт харьяалагдах схемээс задлана; `information_schema.triggers` болон `information_schema.sequences` нь хүснэгт, дарааллын каталогаас бодит цагт нийлүүлэн бүтээгдэнэ.

## Төлбөрийн хяналтын үзүүлэлтүүд

`pg_stat_tenant_usage` (9001)-аас `pg_billing_current` (9005) хүртэлх нь зөвхөн унших виртуал үзүүлэлтүүд бөгөөд түрээслэгч бүрээр тэг хэмжээний хадгалалт эзэлнэ.

`storage_byte_sec` нь `u128` болон хойшлуулсан шилжүүлэлтийг ашиглана: идэвхгүй сан хоосон хэсэг бичихгүй, унших үед одоогийн логик хэмжээг өнгөрсөн секундээр үржүүлнэ. `pg_stat_tenant_usage` нь нэг түрээслэгчийн харагдах бүх санг нэг мөрөнд нэгтгэнэ; `pg_billing_current`-ийн `storage_gb_month`, `storage_gib_month` мөн шилжүүлэлтийн дараах байт-секундэд суурилж тооцоологдоно.

## Системийн функцүүд

`SysFuncEval` нь `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` болон эрх, тайлбарын функцүүдийг үнэлнэ. Триггер, дүрэм болон хуваалтын тайлбарлагчдыг `MetaSource`-ийн сонголтын аргуудаар OID-оор хайна; индекс болон хязгаарлалтын хайлт нь сессийн харагдах хүрээг хамарна (түрээслэгчийн администратор болон кластерын супер хэрэглэгч сан хооронд хайж болно), олдохгүй бол олдсонгүй гэсэн алдаа буцаана. `pg_get_viewdef` нь үзүүлэлтийн OID-ыг мөн хүлээн авна; `pg_database_size` нь одоогийн харагдах сангаас хайж, индексийн байтыг мөн тооцно. `set_config`-ийн өөрчлөлт тухайн сессийн дотор харагдана.
