# anydb_plpgsql

ຄອມພາຍເລີ, ໂຕຕີຄວາມ ແລະ ເອນຈິນກິດຈະການຍ່ອຍສຳລັບການຈັດການຂໍ້ຜິດພາດຂອງ PL/pgSQL ໃນ PostgreSQL 19.

ມັນຈະຄອມໄປ `CREATE FUNCTION`, `CREATE PROCEDURE` ແລະ ແຜ່ນ `DO` ແບບບໍ່ມີຊື່ ໃຫ້ເປັນ IR ທີ່ມີດັດຊະນີ, ແລ້ວດຳເນີນການເທິງ ອາຄານ `hio` ທີ່ກ່ຽວຂ້ອງ; ຊ່ອງເກັບຕົວປ່ຽນຈະຖືກກຳນົດລະຫັດຕອນຄອມໄປ, ຕອນເຮັດວຽກຈະອ່ານໂດຍໃຊ້ດັດຊະນີກັບ `Vec<OwnedDatum>` ໂດຍກົງ, ບໍ່ມີການຊອກຫາດ້ວຍຊື່.

## ການນຳໃຊ້

```rust
use std::rc::Rc;

use anydb_base::OwnedDatum;
use anydb_plpgsql::{
  CallCfg, FnCache, PlSqlHost, Result, RetKind, SqlOutcome, compile_create, invoke, key_for_oid,
};

fn main() -> Result<()> {
  let src = r#"
    CREATE FUNCTION add(a int, b int) RETURNS int LANGUAGE plpgsql AS $$
    BEGIN
      RETURN a + b;
    END;
    $$;
  "#;
  let func = compile_create(src)?;
  assert_eq!(func.ret, RetKind::Scalar);

  // ແຕ່ລະຄອມມີຄາຊຶ່ຂອງຕົນເອງ; ເມື່ອພົບໃນຄາຊຶ່ແລ້ວ ຈະນຳໃຊ້ IR ທີ່ຄອມໄປໄວ້ໂດຍກົງ.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// ໂຕດຳເນີນການຈິງຈະເຊື່ອມ prepare/execute ເຂົ້າກັບທຸລະກິດ ແລະ ດາຣິເອກຂອງ TiKV.
struct MyHost;

impl PlSqlHost for MyHost {
  type Plan = u32;

  fn prepare(&mut self, _sql: &str) -> Result<u32> { Ok(0) }
  fn execute(&mut self, _plan: u32, _param_li: &[OwnedDatum]) -> Result<SqlOutcome> {
    Ok(SqlOutcome::tagged("OK"))
  }
  fn eval_expr(&mut self, _sql: &str, _param_li: &[OwnedDatum]) -> Result<OwnedDatum> {
    Ok(OwnedDatum::Null)
  }
  fn push_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn release_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn rollback_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn savepoint_depth(&self) -> u32 { 0 }
  fn commit(&mut self) -> Result<()> { Ok(()) }
  fn rollback_txn(&mut self) -> Result<()> { Ok(()) }
}
```

## ຄວາມສາມາດ

- ພາລາມິເຕີ ແລະ ຄ່າສົ່ງຄືນ: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, ຄ່າສະເກລາ, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- ການຄວບຄຸມໄຫຼ: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` ແບບไดนามິກ.
- ຂໍ້ຜິດພາດ: ເມື່ອເຂົ້າສູ່ບລັອກທີ່ມີ `EXCEPTION` ຈະເອົາຈຸດເກັບຮັກສາແບບເຊື່ອງໄວ້ແຖວລຸ່ມ; ຫຼັງຈາກຈັບຄູ່ແລ້ວ ຈະຍ້ອນກັບພຽງການຂຽນ ແລະ ແອວແບບເບັດໂຕມິສຕິກໃໝ່ໃນບລັອກນັ້ນ, ຕົວປ່ຽນທ້ອງຖິ່ນຈະຖືກຮັກສາໄວ້, ທຸລະກິດສາມາດດຳເນີນຕໍ່ໄດ້ (ບໍ່ເຂົ້າສູ່ `25P02`), ແລະ ຈະຕື່ມຂໍ້ມູນໃຫ້ `GET STACKED DIAGNOSTICS`.
- ການຄວບຄຸມທຸລະກິດ: ມີພຽງ `CALL procedure()` ແບບບໍ່ແມ່ນອະຕອມິກຢູ່ຊັ້ນເທິງສຸດເທົ່ານັ້ນທີ່ອະນຸຍາດໃຊ້ `COMMIT`/`ROLLBACK`; ທຸລະກິດແບບເປີດເຜີຍ, ຟັງຊັນທົ່ວໄປ, ໂຕກະຕຸ້ນ ແລະ ພາຍໃນບລັອກ `EXCEPTION` ຈະສົ່ງຄືນ `2D000`. ຄູ່ມື `FOR rec IN SELECT` ທີ່ຂ້າມ `COMMIT` ຈະຖືກສ້າງເປັນຊຸດຂໍ້ມູນແລ້ວເມື່ອເຂົ້າສູ່ວົງຈອນ.
- ການວິເຄາະແບບແຜ່ນໃນ `LANGUAGE sql`: `InlineEligibility` ຈະກວດສອບຄວາມແປປວນ, ການຄຳນວນຊ້ຳ, ການຈັດສອດຄ່ອງ `STRICT`, `SECURITY DEFINER`, `SET` ໃນລະດັບຟັງຊັນ ແລະ ວົງຈອນການເອີ້ນຊ້ຳ.

## ໝາຍຄວາມ

- `DECLARE ... CONSTANT` ຕ້ອງມີຄ່າເລີ່ມຕົ້ນ; ການກຳນົດຄ່າໃຫ້ຄ່າຄົງທີ່ຈະຖືກປະຕິເສດຕອນຄອມໄປ; ການຂຽນ `NULL` ເຂົ້າໃນຕົວປ່ຽນ `NOT NULL` ຈະລາຍງານ `22004`.
- `GET CURRENT DIAGNOSTICS` ຮັບພຽງ `ROW_COUNT`; `GET STACKED DIAGNOSTICS` ຮັບໄດ້ຟີລດຂໍ້ຜິດພາດ, ແລະ ຈະລາຍງານ `0Z002` ເມື່ອບໍ່ມີໂຕຈັດການທີ່ກຳລັງເຮັດວຽກ.
- `AND` / `OR` ຈະຕັດສັ້ນຕາມໂລຈິກສາມຄ່າຂອງ SQL, ດັ່ງນັ້ນ `false AND expr` ຈະບໍ່ຄຳນວນ `expr`.
- ເມື່ອເຂົ້າສູ່ບລັອກຈະມີການລີເຊັດຊ່ອງທີ່ປະກາດໄວ້ໃນບລັອກນັ້ນ; ບລັອກ `DECLARE` ທີ່ຢູ່ພາຍໃນວົງຈອນຈະເລີ່ມຕົ້ນດ້ວຍຕົວປ່ຽນເປົ່າໃໝ່ໃນທຸກໆການເຮັດຊ້ຳ.
- ເທັກ `END` ຕ້ອງກົງກັບເທັກຂອງບລັອກ ຫຼື ວົງຈອນ, ແລະ ບລັອກທີ່ຢູ່ໃນແກນຕ້ອງຈົບດ້ວຍຈຸດສັກ.
- ຟັງຊັນ `RETURNS SETOF record` ທີ່ມີພາລາມິເຕີ `OUT` ຈະໃຊ້ `RETURN NEXT;` ເພື່ອສົ່ງຄືນແຕ່ລະແຖວ; ຟັງຊັນສະເກລາທີ່ມີພາລາມິເຕີ `OUT` ຈະສົ່ງຄືນແຖວຜົນລັບອອກເມື່ອດຳເນີນການຈົນສຸດທ້າຍ.

## ການອອກແບບ

`PlSqlHost` ເປັນ trait `!Send` ທີ່ບໍ່ມີຕົ້ນທຶນເພີ່ມ, ຜູ້ເອີ້ນຈະສົ່ງຂໍ້ມູນເຂົ້າມາດ້ວຍການແຈກຢາຍແບບສະຖາບິດພາຍໃນຄອມດຽວ. ໂຕຕີຄວາມຈະສົ່ງພຽງຂໍ້ຄວາມ SQL ແລະ ພາລາມິເຕີໃຫ້ແກ່ໂຮສ, ການເອີ້ນຟັງຊັນ ແລະ ການປ່ຽນປະເພດໃນນິພົດກໍຜ່ານໂຮສເຊັ່ນກັນ, ດັ່ງນັ້ນຈຶ່ງບໍ່ຂຶ້ນກັບດາຣິເອກ ແລະ I/O ຂອງປະເພດ.

`LoweredRoutine` ເປັນຈຸດເຂົ້າທີ່ຖືກຝັງໄວ້ຂອງຜົນການຄອມໄປທີ່ຫຼຸດຂະໜາດລົງສູ່ `anydb_sql_vm`: ມັນຈະເກັບຊື່ຂອງໂຕຮູທີນ ແລະ ບລັອກເຂົ້າສູ່ຂອງ virtual machine ທີ່ແບ່ງປັນກັນ, ແລະ `run` ຈະດຳເນີນການເທິງຄອມທີ່ເອີ້ນໃຊ້ຕາມໝາຍຄວາມຂອງນິພົດ PostgreSQL. ການສະແດງຜົນຂອງການຄອມໄປສາມາດພັດທະນາຕໍ່ໄດ້, ຜູ້ເອີ້ນພຽງແຕ່ເພິ່ງພາເຊັນເນີນນີ້ແຫຼ່ຍດຽວ.

ຄວາມເລິກຂອງຈຸດເກັບຮັກສາຂອງ `EXCEPTION` ຖືກເປີດເຜີຍຜ່ານ `PlSqlHost::savepoint_depth`; `TableStore` ຈະຊັກຊ້າ `kv_flush` ແບບໂອບະມິສຕິກເມື່ອຄວາມເລິກຫຼາຍກວ່າສູນ, ເພື່ອຫຼີກລ່ຽງບໍ່ໃຫ້ຄีย์ທີ່ຂຽນລົງດິດແລ້ວຖືກຍຶ້ງອອກຈາກທ້ອງຖິ່ນ.

ຄາຊຶ່ຟັງຊັນຖືກດັດຊະນີຕາມ OID ຫຼື ຄ່າ hash ຂອງຂໍ້ຄວາມຕົ້ນສະບັບ, ໃຊ້ linked list ແບບ intrusive ເພື່ອຄຸ້ມຄອງ LRU, ເຊິ່ງການຊອກຫາ, ການຍົກລະດັບ ແລະ ການຄັດອອກລ້ວນແຕ່ໃຊ້ເວລາ `O(1)`.
