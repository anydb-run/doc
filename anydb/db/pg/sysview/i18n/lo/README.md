# anydb_sysview

ໄດເຣັກໂຕຣີລະບົບເຊີງສົມມຸດຂອງ PostgreSQL 19: ສ້າງ `pg_catalog` ແລະ `information_schema` ເປັນເວລາຈິງ, ບໍ່ບັນທຶກລົງດິດ, ບໍ່ເກັບສຳເນົາ, ບໍ່ລໍຖ້າການສິງຄ໌.

ມັນແກ້ໄຂບັນຫາເທເບິລລະບົບຂະຫຍາຍຕົວໃນສະພາບແວດລ້ອມຫຼາຍເທນເນັງ: ເທເບິລ 1 ລ້ານຈະບໍ່ສ້າງແຖວດິຕະໂກຣີຟີຊິກ 1 ລ້ານ, ເອກະລັກທີ່ລູກຄ້າເຫັນຈະສອດຄ່ອງກັບດິຕະໂກຣີປັດຈຸບັນສະເໝີ.

## ການສະແກນ

`VirtualSysTableScan` ສົ່ງອອກແຖວເປັນຊູສຕຣີມຕາມບລັອກ. ໃນຂະນະເຢນູເມຣດ, ປະລິມານແມັມມີຄົງທີ່; ເງື່ອນໄຂ `oid = X`, `attrelid = X` ຫຼື `(relnamespace, relname)` ຈະຖືກວິເຄາະເປັນການສຳຫຼວດ `SYS_META_OID` ໜຶ່ງຄັ້ງ, ບໍ່ມີການທ່ອງທັງໝົດໄນເຊມເຊບ.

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

`RoleScope` ຂອງ `SessionAuth` ກຳນົດຂອບເຂດການເບິ່ງເຫັນດາວ: ບົດບາດລະດັບຖານຂໍ້ມູນອ່ານພຽງຖານຂໍ້ມູນປັດຈຸບັນ, ຜູ້ບໍລິຫານເທນເນັງອ່ານທັງເທນເນັງ, ຜູ້ໃຊ້ສູງສຸດຂອງຄລັສເຕີຂ້າມເທນເນັງ. ການແຍກຂ້າມເທນເນັງບໍ່ອາໄສ `WHERE` ຂອງ SQL.

ດິຕະໂກຣີແປກແຖວເດັດຖືກສ້າງຂຶ້ນໃນຂັ້ນຕອນແກ້ໄຂ: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` ແລະ ອື່ນໆ, ການສຳຫຼວດບໍ່ຈັດສັນແມັມມີ heap.

## ການທັບຊ້ອນດິຕະໂກຣີ

- ດິຕະໂກຣີຫຼັກລວມການພັດທະນາແຖວຂອງ PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` ສະທ້ອນສະວິດຄວາມປອດໄພແຖວຂອງເທເບິລ, `pg_attribute.attgenerated`, ພ້ອມທັງ `tableoid`, `xmin` ແບບເຊື່ອງ.
- OID ຂອງຊີກວນເຊີ, ຂໍ້ຈຳກັດ, ຄ່າເລີ່ມຕົ້ນ, ນະໂຍບາຍ ແລະ ຕີເກີເຣຣ ຖືກສ້າງຈາກເທເບິລຈັດສັນລະດັບສະແນັບຊອດດຽວກັນຕາມລຳດັບຄົງທີ່: FNV-1a ຊີດ໌ ກັບການຄົ້ນຫາແບບເຊີງເສັ້ນ, ກ່ອນອື່ນຮັກສາ OID ທີ່ເຄີຍບັນທຶກໄວ້, ເອກະລັກຫຼາຍສະເໝີບໍ່ຊ້ຳກັນ.
- `pg_roles`, `pg_user`, `pg_authid` ແລະ `pg_db_role_setting` ຖືກສ້າງຈາກດິຕະໂກຣີບົດບາດຂອງເທນເນັງ: ຂີດຈຳກັດການເຊື່ອມຕໍ່, ໄລຍະເວລາໃຊ້ງານ ແລະ ແຜັກກະດານສິດທຳ ຖືກດຶງມາຈາກເມຕາຂໍ້ມູນບົດບາດ, ຂີດຈຳກັດເວລາຂອງຖານຂໍ້ມູນ ແລະ ບົດບາດ ສະທ້ອນເປັນແຖວການຕັ້ງຄ່າແຕະລະ; ຫາກຜູ້ໃຫ້ຂໍ້ມູນບໍ່ໄດ້ໃຫ້ເມຕາຂໍ້ມູນບົດບາດ, ຈະກັບຄືນໃຊ້ບົດບາດຂອງເຊຊ໌ນນັ້ນ.
- `pg_database.datconnlimit` ສະທ້ອນຂີດຈຳກັດການເຊື່ອມຕໍ່ຂອງຖານຂໍ້ມູນ, `0` (ສືບທອດ/ບໍ່ຈຳກັດ) ສັງເກດເປັນ `-1`.
- ມຸມມອງຕິດຕາມທັບຊ້ອນແດັດບອດ ແລະ ເຣື້ອເອກະລັກຂອງ pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` ແລະ ອື່ນໆ. `rolbypassrls` ສະທ້ອນຄຸນສົມບັດ `BYPASSRLS` ທີ່ແທ້ຈິງຂອງບົດບາດ, ຜູ້ໃຊ້ສູງສຸດກັບຄືນເປັນຄ່າແທ້.
- ເຕັມຊຸດ `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` ແລະ ອື່ນໆ.
- `pg_trigger` ສ້າງແຖວຕີເກີເຣຣພາຍໃນຈາກ foreign key, `pg_policy`/`pg_policies` ສະທ້ອນຄຳສັ່ງນະໂຍບາຍ, ໂໝດຜ່ອນຜັນ ຫຼື ເຂັ້ມງວດ ແລະ ລາຍຊື່ບົດບາດ, `pg_policies.schemaname` ຖືກວິເຄາະຈາກສະເຄມາທີ່ເທເບິລນັ້ນເປັນຂອງ; `information_schema.triggers` ແລະ `information_schema.sequences` ຖືກສ້າງເປັນເວລາຈິງຈາກດິຕະໂກຣີຂອງເທເບິລ ແລະ ຊີກວນເຊີ.

## ມຸມມອງຄ່າບໍລິການ

`pg_stat_tenant_usage` (9001) ຫາ `pg_billing_current` (9005) ເປັນມຸມມອງເຊີງສົມມຸດແບບອ່ານຢ່າງດຽວ, ແຕ່ລະເທນເນັງບໍ່ໃຊ້ພື້ນທີ່ເກັບ.

`storage_byte_sec` ໃຊ້ `u128` ແລະ ການຖ່າຍໂອນຄ່າຄ້າງ: ຖານຂໍ້ມູນທີ່ບໍ່ມີການໃຊ້ງານບໍ່ຂຽນລົງໃນບັກເປົ່າ, ເວລາອ່ານໃຊ້ຂະໜາດໂລຈິກປັດຈຸບັນຄູນກັບຈຳນວນວິນາທີທີ່ຜ່ານໄປ. `pg_stat_tenant_usage` ລວບລວມຖານຂໍ້ມູນທັງໝົດທີ່ເບິ່ງເຫັນໄດ້ຂອງເທນເນັງດຽວກັນເປັນ 1 ແຖວ; `storage_gb_month`, `storage_gib_month` ຂອງ `pg_billing_current` ກໍຄືກັນ, ຄຳນວນຈາກບາຍຕໍ່ວິນາທີຫຼັງການຖ່າຍໂອນ.

## ຟັງຊັນລະບົບ

`SysFuncEval` ຄຳນວນ `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, ຟັງຊັນກ່ຽວກັບສິດທຳ ແລະ ຄຳອະທິບາຍ ແລະ ອື່ນໆ. ຕີເກີເຣຣ, ລູລ ແລະ ພາກສ່ວນຖືກສຳຫຼວດດ້ວຍ OID ຜ່ານເມທັດທີ່ເລືອກໄດ້ຂອງ `MetaSource`, ການຄົ້ນຫາດັດຊະນີ ແລະ ຂໍ້ຈຳກັດທັບຊ້ອນຂອບເຂດການເບິ່ງເຫັນຂອງເຊຊ໌ນ (ຜູ້ບໍລິຫານເທນເນັງ ແລະ ຜູ້ໃຊ້ສູງສຸດຂອງຄລັສເຕີສາມາດສຳຫຼວດຂ້າມຖານຂໍ້ມູນ), ຫາກບໍ່ພົບຈະສົ່ງຄືນຂໍ້ຜິດພາດ "ບໍ່ພົບ". `pg_get_viewdef` ຍັງຮັບ OID ຂອງ view; `pg_database_size` ຄົ້ນຫາໃນຖານຂໍ້ມູນທີ່ເບິ່ງເຫັນໄດ້ປັດຈຸບັນ, ແລະ ລວມແບຍຂອງດັດຊະນີເຂົ້າໄປນຳ. ການປ່ຽນແປງຂອງ `set_config` ຈະເບິ່ງເຫັນໄດ້ໃນເຊຊ໌ນດຽວກັນ.
