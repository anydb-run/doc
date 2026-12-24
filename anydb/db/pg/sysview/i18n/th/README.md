# anydb_sysview

ไดเรกทอรีระบบเสมือนของ PostgreSQL 19：สังเคราะห์ `pg_catalog` และ `information_schema` แบบเรียลไทม์ โดยไม่ลงดิสก์ ไม่คัดลอก และไม่รอการซิงโครไนซ์

มันช่วยแก้ปัญหาการขยายตัวของตารางระบบในสภาวะหลายองค์กร: ตารางหนึ่งล้านตารางจะไม่สร้างไดเรกทอรีเชิงกายภาพหนึ่งล้านแถว และอ็อบเจกต์ที่ไคลเอนต์เห็นจะสอดคล้องกับไดเรกทอรีปัจจุบันเสมอ

## การสแกน

`VirtualSysTableScan` ส่งออกแถวแบบสตรีมตามบล็อก ขณะวนซ้ำหน่วยความจำจะคงที่；โพรดิเคต `oid = X`, `attrelid = X` หรือ `(relnamespace, relname)` จะถูกแปลงเป็นการค้นหาแบบจุด `SYS_META_OID` เพียงครั้งเดียว โดยไม่ท่องทั้งเนมสเปซ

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

`RoleScope` ของ `SessionAuth` เป็นตัวกำหนดขอบเขตการมองเห็นเชิงกายภาพ: บทบาทระดับฐานข้อมูลอ่านได้เฉพาะฐานข้อมูลปัจจุบัน ผู้ดูแลระบบองค์กรอ่านได้ทั้งองค์กร และผู้ใช้ระดับซูเปอร์ยูสเซอร์ของคลัสเตอร์ข้ามองค์กรได้ การแยกข้อมูลข้ามองค์กรไม่ได้ขึ้นอยู่กับ `WHERE` ใน SQL

พจนานุกรมสถิตถูกสร้างขึ้นในขั้นตอนคอมไพล์：`pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` และอื่นๆ การค้นหาจะไม่มีการจัดสรรหน่วยความจำแบบฮีป

## การครอบคลุมไดเรกทอรี

- ไดเรกทอรีหลักประกอบด้วยการพัฒนาคอลัมน์ของ PG 17/18/19：`pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` ซึ่งสะท้อนสวิตช์ความปลอดภัยระดับแถวของตาราง, `pg_attribute.attgenerated` รวมถึง `tableoid` และ `xmin` แบบแฝง
- OID ของลำดับ ข้อจำกัด ค่าเริ่มต้น นโยบาย และทริกเกอร์ จะถูกจัดสรรจากตารางจัดสรรระดับสแนปชอตเดียวกันตามลำดับคงที่：ใช้ค่าเริ่มต้น FNV-1a ร่วมกับการค้นหาเชิงเส้น โดยสงวน OID ที่จัดเก็บไว้ก่อน และอ็อบเจกต์หลายรายการจะไม่มี OID ซ้ำกัน
- `pg_roles`, `pg_user`, `pg_authid` และ `pg_db_role_setting` ถูกสร้างขึ้นจากไดเรกทอรีบทบาทขององค์กร: ขีดจำกัดการเชื่อมต่อ ระยะเวลาที่มีผล และแฟล็กสิทธิ์จะดึงมาจากเมทาดาตาของบทบาท ส่วนขีดจำกัดเวลาหมดอายุของฐานข้อมูลและบทบาทจะถูกฉายเป็นแถวการตั้งค่าตามลำดับ หากแหล่งที่มาไม่ได้ให้เมทาดาตาของบทบาท จะกลับไปใช้บทบาทของเซสชันนั้นๆ แทน
- `pg_database.datconnlimit` สะท้อนขีดจำกัดการเชื่อมต่อของฐานข้อมูล โดย `0`（สืบทอด/ไม่จำกัด）จะแมปเป็น `-1`
- มุมมองสำหรับตรวจสอบครอบคลุมแดชบอร์ดและโครงสร้างต้นไม้อ็อบเจกต์ของ pgAdmin 4：`pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` และอื่นๆ `rolbypassrls` สะท้อนคุณสมบัติ `BYPASSRLS` ที่แท้จริงของบทบาท โดยซูเปอร์ยูสเซอร์จะกลับเป็นค่าจริง
- `information_schema` ครบชุด：`tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` และอื่นๆ
- `pg_trigger` สร้างแถวทริกเกอร์ภายในจากฟอร์เรนคีย์ `pg_policy`/`pg_policies` ฉายคำสั่งนโยบาย โหมดแบบผ่อนปรนหรือจำกัด และรายการบทบาท โดย `pg_policies.schemaname` จะถูกวิเคราะห์จากสกีมาที่ตารางสังกัดอยู่；`information_schema.triggers` และ `information_schema.sequences` ถูกสังเคราะห์แบบเรียลไทม์จากไดเรกทอรีตารางและลำดับ

## มุมมองสำหรับคิดค่าบริการ

`pg_stat_org_usage` (9001) ถึง `pg_billing_current` (9005) เป็นวิวเสมือนแบบอ่านอย่างเดียว ไม่ใช้พื้นที่จัดเก็บข้อมูลต่อองค์กร

`storage_byte_sec` ใช้ `u128` และการโอนย้ายค่าแบบล่าช้า: ฐานข้อมูลที่ว่างอยู่จะไม่เขียนลงในถังว่าง ขณะอ่านจะใช้ขนาดเชิงตรรกะปัจจุบันคูณด้วยจำนวนวินาทีที่ผ่านไป `pg_stat_org_usage` จะรวบรวมฐานข้อมูลทั้งหมดที่มองเห็นได้ในองค์กรเดียวกันให้อยู่ในแถวเดียว ส่วน `storage_gb_month` และ `storage_gib_month` ของ `pg_billing_current` ก็คำนวณจากค่าไบต์-วินาทีหลังการโอนย้ายเช่นเดียวกัน

## ฟังก์ชันระบบ

`SysFuncEval` ประเมิน `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` รวมถึงฟังก์ชันด้านสิทธิ์และคำอธิบาย ตัวจุดชนวน กฎ และตัวอธิบายพาร์ติชันจะถูกค้นหาตาม OID ผ่านเมธอดทางเลือกของ `MetaSource` ส่วนการค้นหาดัชนีและข้อจำกัดจะครอบคลุมขอบเขตที่มองเห็นได้ของเซสชัน (ผู้ดูแลระบบองค์กรและผู้ใช้ระดับซูเปอร์ยูสเซอร์ของคลัสเตอร์สามารถข้ามฐานข้อมูลได้) หากไม่พบจะคืนค่าข้อผิดพลาดว่าไม่พบข้อมูล `pg_get_viewdef` ยังรับ OID ของวิวได้ด้วย `pg_database_size` จะค้นหาในฐานข้อมูลที่มองเห็นได้ในปัจจุบันและนับรวมขนาดไบต์ของดัชนีเข้าไปด้วย การเปลี่ยนแปลงจาก `set_config` จะมองเห็นได้ภายในเซสชันเดียวกัน
