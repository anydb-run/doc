# anydb

`anydb` ເປັນ crate ຂອງເອັນຈິນແບບ embedded ຂອງ anydb: ທຳການຈັດຕັ້ງ "ໂຄຣ Infra/CDC/GC 1 ໂຄຣ + ໂຄຣ SQL ສຳລັບເຮັດວຽກ N ໂຄຣ" ໃນໂປຣເຊສດຽວກັນ, ເອີ້ນໃຊ້ catalog, ເອັນຈິນຈັດການ ແລະ TiKV client ໂດຍກົງ, ຂ້າມຂັ້ນຕອນ encode/decode ຂອງ PostgreSQL Wire.

ມັນແກ້ໄຂບັນຫາສອງປະເພດ:

- ແອັບພລິເຄຊັນ ຫຼື ການທົດສອບຕ້ອງການຂັບເຄື່ອນເອັນຈິນ SQL ແບບ multi-tenant ແທ້ຈິງໃນໂປຣເຊສດຽວກັນ, ໂດຍບໍ່ນຳເຂົ້າ overhead ຈາກເຄືອຂ່າຍ ແລະ ໂປຣໂຕຄອນ;
- daemon ໂປຣເຊສ `anydbd` ຕ້ອງການພື້ນຖານ runtime ແບບນຳໃຊ້ຊ້ຳໄດ້: ການເລືອກໂຄຣ, bind, broadcast ການລົ້ມເຫຼວຂ້າມໂຄຣ, ລວບລວມຂໍ້ມູນຄິດໄລ່ ແລະ ການປິດໂຕຢ່າງສະຫງົບ ລ້ວນຖືກກະຕຸ້ນໄວ້ທີ່ບ່ອນນີ້.

## ເລີ່ມຕົ້ນໄວ

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // ເພີ່ມໂຄຣ Infra ອີກ 1 ໂຄຣ, ລວມ 3 ໂຄຣ
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ມີພຽງຊ່ອງສຳລັບອິນສະແຕນຊ໌ 1 ຊ່ອງໃນ thread ປັດຈຸບັນ. ການສ້າງຊ້ຳຈະສົ່ງຄືນ `Error::DuplicateInstance`; ຫຼັງຈາກອິນສະແຕນຊ໌ທຳອິດຖືກ decompose ແລ້ວ ຈຶ່ງສາມາດສ້າງໃໝ່ໄດ້.

## ແບບພື້ນຖານຫຼັກ

- `AnyDbInstance`: ມີໂຄຣ Infra ແລະ ໂຄຣສຳລັບເຮັດວຽກຈຳນວນ `worker_core_cnt` ໂຄຣ; ຮັບຜິດຊອບການເລືອກໂຄຣ, broadcast ການລົ້ມເຫຼວຂອງ CDC ແບບມີລຳດັບ, ການຄິດໄລ່ ແລະ ຄູຄວບຄຸມ.
- `SessionHandle`: ເປັນ handle ຂອງ SQL ແບບ embedded ທີ່ `!Send`, ຖືກ bind ເຂົ້າກັບ reactor ປັດຈຸບັນ. ຄຳສັ່ງຈະຖືກຈັດການຜ່ານ `anydb_parser -> anydb_plan -> anydb_exec`; ແຖວທາງລອກຖືກສ້າງໂດຍ `anydb_sysview`, ສ່ວນ `EXPLAIN` ຖືກ render ໂດຍ `anydb_gen`; ຮອງຮັບ JOIN ຫຼາຍແຖວ, `WHERE`, ການ aggregate, ຟັງຊັນ window, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, ທຣັງເຊັກຊັນແບບເປີດເຜີຍ ແລະ ພາລາມິເຕີຂອງໂປຣໂຕຄອນຂະຫຍາຍ.
- `PgTenantAuth`: ການວິເຄາະການລອກອິນ ແລະ ການອະນຸມາດການເຊື່ອມຕໍ່ອີງໃສ່ `TenantPlane`; ຈະ route ຕາມລຳດັບ TLS SNI, ພາລາມິເຕີ `tenant`, `user@tenant`, ເທນແນນໝາຍ, ແລະ ບຳເນີນຂອບເຂດຈຳນວນການເຊື່ອມຕໍ່ໃນສາມລະດັບ ເທນແນນ/ຖານຂໍ້ມູນ/ບົດບາດ ຜ່ານ `SYS_CONN_LEASE`.
- `EmbedSqlSession`: ປະຕິບັດ `SqlSessionSpi`, ເພື່ອໃຫ້ `pg/server` ສາມາດຂັບເຄື່ອນໂດຍກົງຜ່ານການເຊື່ອມຕໍ່ PG Wire.
- `EmbedReplBackend`: ປະຕິບັດ `ReplBackend` ຂອງ `pg/repl`; ຊ່ອງ ແລະ ລະດັບຈຸດ snapshot ຖືກຈັດການດ້ວຍ compare-and-put ແບບ atomic ຜ່ານທຣັງເຊັກຊັນ Percolator ແບບ optimistic, stream ການປ່ຽນແປງມາຈາກ CDC ຂອງ keyspace ດຽວກັນ.
- `UsageFlushMsg`: ເປັນ slice ສຳລັບການຄິດໄລ່ຄ່າແບບ `Copy`, ຖືກສົ່ງຈາກໂຄຣສຳລັບເຮັດວຽກໄປຫາໂຄຣ Infra ຜ່ານ `hio::chan`.

## ການຄວບຄຸມ feature

feature `pg` ຈະເປີດໃຊ້ chain ການຈັດການ SQL ແບບຄົບຖ້ວນ, Tier-2, ການຄົ້ນຫາຂໍ້ຄວາມທັງໝົດ ແລະ ຄວາມສາມາດໃນການແບ່ງ partition, ພ້ອມທັງດຶງ dependency ຄື `sql/*`, `anydb_fts`, `anydb_partition` ເຂົ້າມາ; ສ່ວນ `mariadb`, `oracle`, `valkey` ໃນປັດຈຸບັນພຽງແຕ່ລົງທະບຽນ descriptor `EngineModuleSpi` ຂອງຕົນເອງ, ບໍ່ໄດ້ນຳເຂົ້າ SQL stack.

ຖ້າຕ້ອງການພຽງແຕ່ເອັນຈິນທີ່ບໍ່ແມ່ນ PostgreSQL, ສາມາດໃຊ້ `--no-default-features --features valkey` (ຫຼື `mariadb`, `oracle`): ຊັ້ນ embedded ຈະເປີດໃຫ້ເຂົ້າເຖິງພຽງການຕັ້ງຄ່າ, ການອະທິບາຍໂມດູນ, ແມັດຂອງ runtime ແລະ slice ສຳລັບການຄິດໄລ່; ແບບ SQL ຄື `AnyDbInstance`, `EmbedSqlSession` ແລະ ອື່ນໆ ຈະບໍ່ຖືກ compile ເຂົ້າມາ.

## ການຕັ້ງຄ່າ

`AnyDbConfig` ກວມເອົາ keyspace, ການເລືອກໂຄຣ, work_mem, ການປັບຄ່າ TiKV 9, ການບີບອັດ gRPC, ເຊົ່າ AutoID, TLS, flush ຂໍ້ມູນຄິດໄລ່ ແລະ ຈຸດຕັ້ງຄ່າ cold layer. ຖ້າ `pd_endpoint_li` ເປັນຄ່າຫວ່າງ, ຈະໃຊ້ mock cluster ແບບ deterministic ໃນໂປຣເຊສ; ຖ້າບໍ່ຫວ່າງ, ຈະເຊື່ອມຕໍ່ກັບ PD, ວິເຄາະ ຫຼື ສ້າງ keyspace, ຄົ້ນພົບ store ແລະ ສ້າງ TiKV client ແທ້ຈິງ.

`tls_mode_explicit` ຈະບັນທຶກວ່າໂໝດຖືກລະບຸໂດຍຜູ້ດຳເນີນການຢ່າງເປີດເຜີຍຫຼືບໍ່: ມີພຽງໂໝດທີ່ສະຫຼຸບໄດ້ເທົ່ານັ້ນທີ່ຈະຖືກຍົກລະດັບເປັນ `allow` ເມື່ອ certificate ຄົບຖ້ວນ; ສ່ວນ `disabled` ທີ່ລະບຸໂດຍຜູ້ໃຊ້ຈະຖືກຮັກສາໄວ້. `auto_create_keyspace` ຄວບຄຸມວ່າຈະສ້າງ keyspace ເມື່ອມັນບໍ່ມີຢູ່ຫຼືບໍ່.

ຂໍ້ຈຳກັດສຳຄັນ:

- `default_tenant_timeout` ເປັນພຽງແບບຈຳລອງໃນຊ່ວງສ້າງຂອງ `CREATE TENANT`; ຄ່າໝາຍ `0` ສະແດງວ່າບໍ່ມີຂໍ້ຈຳກັດ; ໃນຊ່ວງ runtime ຈະບໍ່ມີຂອບເຂດເວລາສຳລັບທົ່ວລະບົບແບບ hard limit.
- ເວລາ timeout ຂອງ session ຈະເອົາຄ່າຕ່ຳສຸດທີ່ບໍ່ແມ່ນ 0 ຈາກສີ່ລະດັບຄື ເທນແນນ, ຖານຂໍ້ມູນ, ບົດບາດ ແລະ session; ການຕັ້ງ `SET ... = 0` ຫຼື ຄ່າທີ່ໃຫຍ່ເກີນໄປກໍບໍ່ສາມາດຜ່ານຂອບເຂດທີ່ບໍ່ແມ່ນ 0 ຂອງຊັ້ນເທິງໄດ້.
- `autoid` ມີຄ່າໝາຍເປັນ `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` ມີຄ່າໝາຍເປັນ `None`.

## ເຊມານຕິກຂອງການຈັດການຄຳສັ່ງ

- `SimpleQuery` ໜຶ່ງສາມາດມີຫຼາຍຄຳສັ່ງ: `execute_simple` ຈະຈັດການເທື່ອລະຄຳສັ່ງຕາມຂອບເຂດທີ່ parser ກຳນົດ, ສົ່ງຄືນຜົນຂອງແຕ່ລະຄຳສັ່ງ ແລະ ຢຸດທີ່ຄຳສັ່ງທຳອິດທີ່ລົ້ມເຫຼວ. ການລົ້ມເຫຼວໃນທຣັງເຊັກຊັນແບບເປີດເຜີຍຈະ rollback ທຣັງເຊັກຊັນປັດຈຸບັນ ແລະ ເຂົ້າສູ່ສະຖານະ `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` ຈະຮັກສາຄວາມເລິກຂອງຈຸດບັນທຶກໄວ້ພາຍໃນທຣັງເຊັກຊັນປັດຈຸບັນ; ຖ້າໃຊ້ນອກທຣັງເຊັກຊັນຈະສົ່ງຄືນ `25P01`; `BEGIN ISOLATION LEVEL ...` ຈະເປີດທຣັງເຊັກຊັນຕາມລະດັບ isolation ທີ່ຮ້ອງຂໍ, ສ່ວນ write skew ຂອງທຣັງເຊັກຊັນແບບ serializable ຈະຖືກປະຕິເສດຕອນ commit ຜ່ານການກວດສອບ predicate ແລະ ສົ່ງຄືນ `40001`.
- Portal ທີ່ຖືກ suspend ຈະສ້າງທຸກແຖວໃຫ້ເປັນຮູບປະທຳ ແລະ ເກັບໄວ້ໃນ cache ເມື່ອ `Execute` ເທື່ອທຳອິດ; ການ `Execute` ໃນຄັ້ງຕໍ່ໄປຈະເລືອກພຽງ slice ຕາມ offset ແລະ ຈະບໍ່ replay DML. ການກວດເບິ່ງ timeout ຈະເກີດຂຶ້ນກ່ອນການ bind.
- CTE ແບບປ່ຽນແປງຂໍ້ມູນຈະຈັດການ `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` ກ່ອນ, ໂດຍສ້າງແຖວທີ່ສົ່ງຄືນໃຫ້ເປັນ relationship ແບບ `VALUES` ກ່ອນຈະຈັດການຄຳສັ່ງຫຼັກ; ບໍ່ຮອງຮັບ CTE ແບບປ່ຽນແປງທີ່ບໍ່ມີ `RETURNING`. ໃນທຣັງເຊັກຊັນແບບ implicit, ຄຳສັ່ງທັງໝົດຈະຖືກ commit ໃນທຣັງເຊັກຊັນດຽວກັນ.
- cursor ຂອງ SQL ຖືກສ້າງເປັນຮູບປະທຳພາຍໃນ transaction ດ້ວຍ `DECLARE ... CURSOR FOR`; `FETCH`/`MOVE` ຮອງຮັບ `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` ແລະ `BACKWARD`; `CLOSE` ໃຊ້ປິດ cursor ແຕ່ລະໂຕ ຫຼື ທັງໝົດ; ເມື່ອ commit ຫຼື rollback, cursor ທີ່ບໍ່ຖືກຖືໄວ້ຈະຖືກປິດ, ສ່ວນ `WITH HOLD` ຈະສົ່ງຄືນ `0A000`.
- ເວລາຂອງຄຳສັ່ງເຊັ່ນ `now()` ແລະ `current_timestamp` ຈະຄົງທີ່ຢ່າງເປັນເອກະພາບລະຫວ່າງທຸກແຖວ ແລະ ທຸກນິພົດພາຍໃນຄຳສັ່ງດຽວກັນ.
- DML ທີ່ບໍ່ມີ `RETURNING` ຍັງຄົງສ້າງ `INSERT 0 N`, `UPDATE N`, `DELETE N` ຕາມຈຳນວນແຖວທີ່ໄດ້ຮັບຜົນກະທົບແທ້ຈິງ.
- `ON CONFLICT DO UPDATE` ເລີ່ມຈາກແຖວທີ່ຂັດແຍ່ງ ແລະ ຂຸ້ນທັບພຽງແຕ່ຄໍລຳ `SET`; `EXCLUDED` ແລະ ຄໍລຳຂອງແຖວເປົ້າໝາຍສາມາດຖືກນຳໃຊ້ຮ່ວມກັນໃນນິພົດໄດ້; ເມື່ອເປີດ `anydb.on_conflict_defer_autoid`, ຈະກວດຫາການຂັດແຍ່ງຂອງ primary key ແລະ unique index ກ່ອນ, ແລ້ວຈຶ່ງຈັດສັນ AutoID; ຖ້າການຂຽນລົ້ມເຫຼືອ, ຈະຍ້ອນກັບການຈັດສັນຄັ້ງສຸດທ້າຍ. ຖ້າເຈອບເປົ້າໝາຍທີ່ຂັດແຍ່ງດຽວກັນເປັນຄັ້ງທີສອງພາຍໃນຄຳສັ່ງດຽວກັນ, ຈະສົ່ງຄືນ `21000`; `DO UPDATE`, `DO SELECT` ແລະ `MERGE` ຈະພາກພ້ອມຂໍ້ຄວາມແຈ້ງເຕືອນຕາມຂໍ້ຄວາມຕົ້ນສະບັບຂອງ PostgreSQL ຕາມລະດັບ.

## ຄວາມສາມາດ Tier-2

`SessionHandle` ຈະປະມວນຜົນຊຸດຂອງຄຳສັ່ງຂະຫຍາຍກ່ອນຜ່ານ planner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` ແລະ `SELECT func()` ທີ່ບໍ່ມີພາຣາມິເຕີ ຈະຖືກ compile ແລະ execute ໂດຍ `anydb_plpgsql`. ໂຮສ໌ປັດຈຸບັນຈະ execute ພຽງແຕ່ control flow, ການ assign ຄ່າ, `RAISE` ແລະ ນິພົດ; SQL ທີ່ຝັງຢູ່ພາຍໃນຮ່າງຂອງ function ຈະສົ່ງຄືນ `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` ຈະລົງທະບຽນ descriptor ຂອງ `anydb_trigger`; ກ່ອນ ແລະ ຫຼັງ `INSERT`/`UPDATE`/`DELETE`, trigger ລະດັບຄຳສັ່ງ `BEFORE`/`AFTER` ຈະກະຕຸ້ນໜຶ່ງຄັ້ງຕາມແຕ່ລະເຫດການ; ສັນຍານ query ແບບງ່າຍ ແລະ ແບບຂະຫຍາຍຈະໃຊ້ເສັ້ນທາງ trigger ໂຕດຽວກັນ, ສ່ວນ trigger ລະດັບແຖວ ແລະ transition table ຍັງຄົງຕ້ອງໃຊ້ row pipeline ຂອງ executor.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` ຈະສ້າງໄດເຣັກໂຕ `anydb_partition`; `partition_for(table, key)` ຈະສົ່ງຄືນ physical partition ທີ່ກົງກັນ.
- `to_tsvector(...) @@ to_tsquery(...)` ຈະຖືກຄຳນວນໂດຍກົງດ້ວຍ `anydb_fts`; ພາຣາມິເຕີຈະຖືກແຍກຕາມຈຸລະພາກຢູ່ຊັ້ນນອກສຸດ, ສ່ວນຈຸລະພາກພາຍໃນສະຕຣິງຈະບໍ່ຖືກແຍກ; `LISTEN`/`UNLISTEN`/`NOTIFY` ຈະຖືກຈັດສົ່ງຜ່ານຕາຕະລາງຮັບຟັງຂອງ session ພາຍໃນ engine, ແລະ `take_notification_li()` ຈະດຶງເອົາໄປສົ່ງ. `NOTIFY` ຈະສົ່ງພຽງແຕ່ເມື່ອ commit transaction; ຖ້າ rollback ຫຼື ຄຳສັ່ງລົ້ມເຫຼືອ, ຂໍ້ຄວາມທີ່ຄັງໄວ້ຈະຖືກທຳລາຍ. `rls_visible(table, cmd, ...)` ໃຊ້ `RlsPolicy`/`RlsPlan` ເພື່ອກວດສອບວ່າແຖວສາມາດເບິ່ງເຫັນໄດ້ຫຼືບໍ່.

## ໂທໂປໂລຊີ ແລະ ການປິດໂຕ

`new()` ເລືອກ core ຜ່ານ `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; ເມື່ອ `pin_cpu_li` ບໍ່ເປັນຄ່າ null, ຈະໃຊ້ `Placement::PinList`. ເມື່ອ container ທີ່ຖືກຈຳກັດປະຕິເສດການ bind CPU, ຈະຍັງຄົງຮັກສາ core ທີ່ເລືອກໄວ້ ແລະ ບັນທຶກການແຈ້ງເຕືອນຢ່າງຊັດເຈນໜຶ່ງຄັ້ງ.

`run_topology()` ໃຊ້ `hio::run_each` ເພື່ອເລີ່ມ thread ທີ່ bind ແທ້ຈິງຈຳນວນ `N + 1`: ພາຍໃນແຕ່ລະ thread ຈະ call `pin_verify`; Infra core ຈະເກັບກຳ `CoreState` ຈາກ worker core ທຸກໂຕ, ສົ່ງ receive endpoint ທີ່ແຍກອອກຈາກ `ChangeWatcher` ໃຫ້ worker core ທີ່ກ່ຽວຂ້ອງ, ກົດດັນ billing slice ໃຫ້ແໜ້ນ, ແລະ ດຳເນີນຈຸດປອດໄພ GC ໃນ cluster ແທ້ຈິງ. worker core ແຕ່

ດຕະຖານ Infra ທຳນາຍເອກະລັກກະໂດດ CDC ຂອງ catalog ທີ່ຈັດລຳດັບ, ການປະສານ GC ແລະ ການກັດຂັນບັນຊີ; ດຕະກະຜ່ວງບໍ່ແບບເຊື່ອມແຜນສະຖານະທຸລະກິດທີ່ສາມາດຂຽນໄດ້. `CdcPipeline` ປ່ອຍການປ່ຽນແປງທີ່ຕັ້ງແຕ້ມແລ້ວໃຫ້ເປັນ `InvalidationKey` ທີ່ແໜ້ນ, `ChangeWatcher` ໃສ້ຕາມລຳດັບການຕັ້ງແຕ້ມໄປຫາເຄື່ອງປະຈຸການບໍ່ມີຜົນຂອງ catalog, ຜູ້ບໍລິການ, AutoID ແລະ ເສັ້ນຍ່ອຍຂອງແຕ່ລະດຕະກະຜ່ວງ; ເມື່ອວັນນາຈຸດວົງມົນຂອງດຕະກະຜ່ວງເຕັມ, ກະໂກງເປັນການບໍ່ມີຜົນທັງໝົດດັ້ງເດີມ, ໃສ້ໃໝ່ຫຼັງຈາກຟື້ນຕົວ, ບໍ່ຂາດຕາຂໍ້ມູນໂດຍບໍ່ມີການແຈ້ງ. ການຈັດວາງ single-thread ຕັ້ງແຍະເຂົ້າ ແລະ `run_topology` ໃຊ້ຈຸດສຸດ `ChangeWatcher` ຊຸດດຽວກັນ.

ຕຳແໜ່ງ singleton ແມ່ນຕົວເກັງມຸມລະດັບຂັ້ນຕອນ: ຕົວທຳນາຍທີ 2 ໃນຂັ້ນຕອນດຽວກັນຍ້ອນ `Error::DuplicateInstance`, ແກະຫຼັງຈາກທີ່ຕົວທຳນາຍທຳອິດຖືກທຳລາຍ. `shutdown()` ຫາມການຮັບວຽກ ແລະ ແກະຕົວເກັງມຸມດັ່ງກ່າວ; ບໍ່ເກີດຈຸດຟັງເຫຼືອ.
