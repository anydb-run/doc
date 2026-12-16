# anydb

`anydb` ແມ່ນ crate ເອນຈິນແບບ embedded ສຳລັບ anydb: ມັນຈັດສ້າງ "ໜຶ່ງ core ຂອງ Infra/CDC/GC + N core ຂອງ SQL worker" ໃນ process ດຽວກັນ, ໂດຍເອີ້ນໃຊ້ catalog, executor ແລະ TiKV client ໂດຍກົງ, ໂດຍບໍ່ຜ່ານການ encode/decode ຂອງ PostgreSQL Wire.

ມັນແກ້ໄຂບັນຫາສອງປະເພດ:

- ແອັບພລິເຄຊັນ ຫຼື ການທົດສອບຈຳເປັນຕ້ອງເຮັດວຽກກັບເອນຈິນ SQL ແບບ multi-org ແທ້ໆໃນ process ດຽວກັນ ໂດຍບໍ່ມີ overhead ຈາກເຄືອຂ່າຍ ຫຼື ໂປຣໂຕຄອນ;
- ເດໂມນ `anydbd` ຕ້ອງການ substrate ຂອງ runtime ທີ່ນຳໃຊ້ຊ້ຳໄດ້: ການເລືອກ core, ການ bind, ການ broadcast ການ invalidation ຂ້າມ core, ການລວມສະຫຼຸບການຄິດໄລ່ຄ່າບໍລິການ ແລະ ການ shutdown ແບບສະຫງົບ ລ້ວນແຕ່ຖືກຈັດການສູນກາງຢູ່ທີ່ນີ້.

## ເລີ່ມຕົ້ນໄວ

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // ເພີ່ມ 1 core ຂອງ Infra, ລວມ 3 cores
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ມີຊ່ອງສຳລັບ instance ໜຶ່ງຊ່ອງຕໍ່ thread. ການສ້າງຊ້ຳຈະສົ່ງຄືນ `Error::DuplicateInstance`; ສາມາດສ້າງ instance ໃໝ່ໄດ້ຫຼັງຈາກ instance ທຳອິດຖືກ drop ແລ້ວ.

## ປະເພດ Core

- `AnyDbInstance`: ເປັນເຈົ້າຂອງ core ຂອງ Infra ແລະ `worker_core_cnt` ຂອງ worker cores; ຮັບຜິດຊອບການເລືອກ core, ການ broadcast ການ invalidation ຂອງ CDC ຕາມລຳດັບ, ການຄິດໄລ່ຄ່າບໍລິການ ແລະ ຄິວຄວບຄຸມ.
- `SessionHandle`: ເປັນ handle SQL ແບບ embedded ທີ່ `!Send` ແລະ ຍຶດຕິດກັບ reactor ປັດຈຸບັນ. ຄຳສັ່ງຕ່າງໆຖືກ execute ຜ່ານ `anydb_parser -> anydb_plan -> anydb_exec`; ຕາຕະລາງສຳເນົາຖືກສ້າງຂຶ້ນໂດຍ `anydb_sysview` ແລະ `EXPLAIN` ຖືກ render ໂດຍ `anydb_gen`. ຮອງຮັບ multi-table JOIN, `WHERE`, ການລວມສະຫຼຸບ, ຟັງຊັນ window, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, ການທຳທຳມະດາຢ່າງຊັດເຈນ ແລະ ພາລາມິເຕີຂອງໂປຣໂຕຄອນຂະຫຍາຍ.
- `PgOrgAuth`: ການແກ້ໄຂການລອກອິນ ແລະ ການຍິນຍອມການເຊື່ອມຕໍ່ອີງຕາມ `OrgPlane`, ການ route ຕາມລຳດັບ TLS SNI, ພາລາມິເຕີ `org`, `user@org` ແລະ org ເປັນຫຼັກ, ພ້ອມທັງບັງຄັບຂໍ້ຈຳກັດການເຊື່ອມຕໍ່ໃນລະດັບ org/database/role ຜ່ານ `SYS_CONN_LEASE`.
- `EmbedSqlSession`: ປະຕິບັດ `SqlSessionSpi`, ເຮັດໃຫ້ `pg/server` ສາມາດຄວບຄຸມມັນໂດຍກົງຜ່ານການເຊື່ອມຕໍ່ PG Wire.
- `EmbedReplBackend`: ປະຕິບັດ `ReplBackend` ຈາກ `pg/repl`; slots ແລະ snapshot watermark ໃຊ້ການທຳທຳມະດາ Percolator ແບບ optimistic ສຳລັບການ compare-and-put ແບບ atomic, ໂດຍມີ change stream ມາຈາກ CDC ຂອງ keyspace ດຽວກັນ.
- `UsageFlushMsg`: ຊິ້ນສ່ວນການຄິດໄລ່ຄ່າບໍລິການແບບ `Copy` ທີ່ສົ່ງຈາກ worker cores ໄປຫາ core ຂອງ Infra ຜ່ານ `hio::chan`.

## ການປິດເປີດຄຸນສົມບັດ

ຄຸນສົມບັດ `pg` ຈະເປີດໃຊ້ຂະບວນການດຳເນີນການ SQL ແບບຄົບຊຸດ, Tier-2, ການຄົ້ນຫາເນື້ອຫາເຕັມຮູບແບບ ແລະ ຄວາມສາມາດໃນການແບ່ງພາກ, ໂດຍດຶງເອົາ dependencies ເຊັ່ນ `sql/*`, `anydb_fts` ແລະ `anydb_partition` ເຂົ້າມາ; ສ່ວນ `mariadb`, `oracle` ແລະ `valkey` ໃນປັດຈຸບັນຈະລົງທະບຽນພຽງແຕ່ descriptor `EngineModuleSpi` ຂອງຕົນເອງ ໂດຍບໍ່ດຶງເອົາ SQL stack ເຂົ້າມາ.

ເມື່ອຕ້ອງການພຽງແຕ່ engine ທີ່ບໍ່ແມ່ນ PostgreSQL, ໃຫ້ໃຊ້ `--no-default-features --features valkey` (ຫຼື `mariadb`, `oracle`): ເມື່ອນັ້ນຊັ້ນ embedded ຈະເປີດໃຫ້ເບິ່ງພຽງແຕ່ການກຳນົດຄ່າ, descriptor ຂອງ module, metrics ໃນຂະນະດຳເນີນການ ແລະ ສ່ວນແບ່ງຄ່າບໍລິການ, ໃນຂະນະທີ່ SQL types ເຊັ່ນ `AnyDbInstance` ແລະ `EmbedSqlSession` ຈະຖືກກັກບັງອອກຈາກການ compile.

## ການກຳນົດຄ່າ

`AnyDbConfig` ກວມເອົາ keyspace, ການເລືອກ core, work_mem, ການປັບ TiKV 9, ການບີບອັດ gRPC, cache AutoID, TLS, ການ flush ຄ່າບໍລິການ ແລະ ຈຸດຕົວຢ່າງຂອງ cold-tier. ເມື່ອ `pd_endpoint_li` ເປັນຄ່າຫວ່າງ, ຈະໃຊ້ mock cluster ແບບ deterministic ໃນຂະບວນການດຽວກັນ; ເມື່ອບໍ່ຫວ່າງ, ມັນຈະເຊື່ອມຕໍ່ກັບ PD, ແກ້ໄຂ ຫຼື ສ້າງ keyspace, ຊອກຫາ stores ແລະ ສ້າງ TiKV client ແບບຈິງ.

`tls_mode_explicit` ຈະບັນທຶກວ່າໂໝດດັ່ງກ່າວຖືກກຳນົດໂດຍຜູ້ດຳເນີນການຢ່າງຊັດເຈນຫຼືບໍ່: ມີພຽງໂໝດທີ່ອະນຸມານໄດ້ເທົ່ານັ້ນທີ່ຈະຖືກຍົກລະດັບເປັນ `allow` ເມື່ອມີ certificate ຢູ່, ໃນຂະນະທີ່ `disabled` ທີ່ກຳນົດໂດຍຊັດເຈນຈະຍັງຄົງບໍ່ປ່ຽນແປງ. `auto_create_keyspace` ຄວບຄຸມວ່າຈະສ້າງ keyspace ເມື່ອມັນບໍ່ມີຢູ່ຫຼືບໍ່.

ຂໍ້ຈຳກັດຂອງ key:

- `default_org_timeout` ເປັນພຽງແຕ່ແບບຢ່າງໃນຂະນະສ້າງສຳລັບ `CREATE ORG`; ຄ່າເລີ່ມຕົ້ນ `0` ໝາຍຄວາມວ່າບໍ່ມີຂໍ້ຈຳກັດ. ບໍ່ມີການກຳນົດຂີດຈຳກັດສູງສຸດຂອງ timeout ແບບ global ໃນຂະນະດຳເນີນການ.
- Session timeout ຖືກກຳນົດໂດຍເອົາຄ່າຕ່ຳສຸດທີ່ບໍ່ແມ່ນສູນຈາກລະດັບ org, database, role ແລະ session; `SET ... = 0` ຫຼື ຄ່າທີ່ສູງເກີນໄປບໍ່ສາມາດທັບຊ້ອນຂໍ້ຈຳກັດຂອງລະດັບເທິງທີ່ບໍ່ແມ່ນສູນໄດ້.
- ຄ່າເລີ່ມຕົ້ນຂອງ `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` ມີຄ່າເລີ່ມຕົ້ນເປັນ `None`.

## ຫຼັກການດຳເນີນການຂອງ statement

- `SimpleQuery` ໜຶ່ງອາດມີຫຼາຍຄຳສັ່ງ: `execute_simple` ຈະດຳເນີນການແຕ່ລະຄຳສັ່ງເທື່ອລະອັນຕາມຈຸດແບ່ງທີ່ parser ກຳນົດ, ສົ່ງຄືນຜົນລັບຂອງແຕ່ລະຄຳສັ່ງ, ແລະ ຢຸດທັນທີເມື່ອເກີດຄວາມລົ້ມເຫຼວຄັ້ງທຳອິດ. ຄວາມລົ້ມເຫຼວພາຍໃນ transaction ທີ່ກຳນົດໄວ້ຢ່າງຊັດເຈນຈະ rollback transaction ປັດຈຸບັນ ແລະ ເຂົ້າສູ່ສະຖານະ `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` ຈະຮັກສາລະດັບເລິກຂອງ savepoint ໃນ transaction ປັດຈຸບັນໄວ້; ການໃຊ້ຄຳສັ່ງເຫຼົ່ານີ້ນອກ transaction ຈະສົ່ງຄືນ `25P01`. `BEGIN ISOLATION LEVEL ...` ຈະເລີ່ມ transaction ດ້ວຍລະດັບ isolation ຕາມທີ່ຮ້ອງຂໍ; ການ write-skew ໃນ serializable transaction ຈະຖືກປະຕິເສດໃນຂັ້ນຕອນ commit ໂດຍການກວດກາ predicate ແລະ ສົ່ງຄືນ `40001`.
- Portal ທີ່ຄ້າງຢູ່ຈະສ້າງຂໍ້ມູນທັງໝົດໃຫ້ເປັນຈິງ ແລະ ແກັບໄວ້ໃນ cache ໃນຄັ້ງທຳອິດທີ່ `Execute`; ການເອີ້ນ `Execute` ໃນຄັ້ງຕໍ່ໆໄປຈະພຽງແຕ່ຕັດຂໍ້ມູນຕາມ offset ແລະ ຈະບໍ່ດຳເນີນ DML ໃໝ່. ການກວດກາ timeout ຈະເຮັດກ່ອນຂັ້ນຕອນ binding.
- CTE ທີ່ດັດແປງຂໍ້ມູນຈະດຳເນີນ `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` ກ່ອນ, ສ້າງຂໍ້ມູນທີ່ສົ່ງຄືນໃຫ້ເປັນຈິງເປັນຄວາມສຳພັນ `VALUES`, ແລ້ວຈຶ່ງດຳເນີນຄຳສັ່ງຫຼັກ; CTE ທີ່ດັດແປງແຕ່ບໍ່ມີ `RETURNING` ຈະບໍ່ຮອງຮັບ. ພາຍໃຕ້ implicit transaction, ຄຳສັ່ງທັງໝົດຈະ commit ໃນ transaction ດຽວກັນ.
- SQL cursor ຈະຖືກສ້າງໃຫ້ເປັນຈິງພາຍໃນ transaction ໂດຍໃຊ້ `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` ຮອງຮັບ `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD`, ແລະ `BACKWARD`. `CLOSE` ຈະປິດ cursor ໜຶ່ງອັນ ຫຼື ປິດ cursor ທັງໝົດ. Cursor ທີ່ບໍ່ໄດ້ຖືກ hold ຈະຖືກປິດເມື່ອ commit ຫຼື rollback. `WITH HOLD` ຈະສົ່ງຄືນ `0A000`.
- ຕອບສະໜອງເວລາຂອງຄຳສັ່ງ ເຊັ່ນ `now()` ແລະ `current_timestamp` ຈະຮັກສາຄວາມສອດຄ່ອງກັນໃນທຸກ row ແລະ ທຸກນິພົດພາຍໃນຄຳສັ່ງດຽວກັນ.
- DML ທີ່ບໍ່ມີ `RETURNING` ຍັງຄົງສ້າງ `INSERT 0 N`, `UPDATE N`, ແລະ `DELETE N` ໂດຍອີງໃສ່ຈຳນວນ row ທີ່ໄດ້ຮັບຜົນກະທົບແທ້ຈິງ.
- `ON CONFLICT DO UPDATE` ຈະແທນທີ່ພຽງແຕ່ຊ່ອງ `SET` ຈາກ row ທີ່ຂັດກັນ. ທັງຊ່ອງ `EXCLUDED` ແລະ ຊ່ອງຂອງ target-table ສາມາດນຳໃຊ້ໃນນິພົດໄດ້. ເມື່ອ `anydb.on_conflict_defer_autoid` ຖືກເປີດໃຊ້, ການຂັດກັນຂອງ primary-key ແລະ unique-index ຈະຖືກກວດພົບກ່ອນທີ່ຈະມອບ AutoID. ຄວາມລົ້ມເຫຼວຂອງການຂຽນຈະ rollback ການມອບ AutoID ຄັ້ງຫຼ້າສຸດ. ການເກີດຄວາມຂັດກັນດຽວກັນຄັ້ງທີສອງພາຍໃນຄຳສັ່ງດຽວກັນຈະສົ່ງຄືນ `21000`. `DO UPDATE`, `DO SELECT`, ແລະ `MERGE` ແຕ່ລະອັນຈະມີຂໍ້ຄວາມຂໍ້ຜິດພາດແບບ PostgreSQL ເປັນຂອງຕົນເອງ.

## ຄວາມສາມາດ Tier-2

`SessionHandle` ດຳເນີນການກັບຊຸດຄຳສັ່ງ extension ກ່ອນຂັ້ນຕອນ planner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL`, ແລະ `SELECT func()` ທີ່ບໍ່ມີປ່ຽນແປງ ຖືກວາງແຜນການປັບແກ້ ແລະ ສ້າງການດຳເນີນການ ໂດຍ `anydb_plpgsql`. ນາຍເຈົ້າປັດຈຸບັນດຳເນີນການພຽງແຕ່ ກະບຽ້ງຄວບຄຸມການແຍກສາຍ, ການຕັ້ງຄ່າ, `RAISE`, ແລະ ສູດຄິດໄລ່. SQL ທີ່ຊຸກຝຸງໃນຕົວທ່າງຂອງ function ຈະກັຄ່ຄ່ `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` ບັນທຶກຄັ້ງຂໍ້ມູນລາຍລະອຽດສຳລັບ `anydb_trigger`. ກ່ອນ ແລະ ຫຼັງ `INSERT`/`UPDATE`/`DELETE`, trigger ວິທີ statement-level `BEFORE`/`AFTER` ຈະເຮັດໃຫ້ເກີດຂຶ້ນ ເທື່ອດຽວຕໍ່ເຫດການ. ພຣໂຕໂຄລຂອງ simple ແລະ extended query ເບື້ອງດຽວກັນໃຊ້ເສັ້ນທາງ trigger ດຽວກັນ. Trigger ວິທີ row-level ແລະ transition-table ຍັງຕ້ອງການ row pipeline ຂອງ executor.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` ສ້າງໂຟ໌ເດີ `anydb_partition`. `partition_for(table, key)` ກັບຄ່າ partition ຟີຊິກທີ່ກົງກັນ.
- `to_tsvector(...) @@ to_tsquery(...)` ຖືກຄິດໄລ່ໂດຍກົງ ໂດຍ `anydb_fts`. ປ່ຽນແປງຖືກແຍກຕາມຄະຕິໃນຂັ້ນສູງສຸດ. ຄະຕິພາຍໃນຕົວທ່າງຖືກແຍກອອກ. `LISTEN`/`UNLISTEN`/`NOTIFY` ຖືກສົ່ງຜ່ານຕາຕະລາງ session listening ຂອງ engine. `take_notification_li()` ຊອກໄດ້ ແລະ ສົ່ງ notifications. `NOTIFY` ຖືກສົ່ງພຽງແຕ່ໃນເວລາ commit transaction. ຈຸດທີ່ຍັງຄົງຄ້າງຢູ່ຈະຖືກໂຊກໃນເວລາ rollback ຫຼື statement ເຫຼວ. `rls_visible(table, cmd, ...)` ກຳນົດຄວາມເຫັນຂອງ row ໂດຍໃຊ້ `RlsPolicy`/`RlsPlan`.

## ໂຄງສ້າງ Topology ແລະ ການປິດລົມ

`new()` ເລືອກ core ໂດຍ `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. ເມື່ອ `pin_cpu_li` ບໍ່ວ່າງ, `Placement::PinList` ຈະຖືກໃຊ້. ຖ້າ CPU binding ຖືກປະຕິເສດໃນ restricted container, core ທີ່ເລືອກໄວ້ຈະຖືກຮັກສາໄວ້ ແລະ ເຕືອນໄພໂດຍກົງໂຕດຽວຈະຖືກບັນທຶກ.

`run_topology()` ໃຊ້ `hio::run_each` ເພື່ອເລີ່ມ threads bound ທີ່ແທ້ຈິງ `N + 1`. ທຸກ thread ພາຍໃນຈະເອີ້ນ `pin_verify`. Infra core ສະໜາມ `CoreState` ຈາກ worker cores ທຸກຕົວ, ແມ່ນ endpoints ຈາກ `ChangeWatcher` ໄປຫາ worker cores ທີ່ກົງກັນ, ສ້າງ billing slices ແລະ ກັບໄປ GC safe points ເທດດີງ cluster. ທຸກ worker core ສ້າງ engine ຂອງຕົນເອງ ແລະ ດຳເນີນການ work loop ທີ່ caller ໃຫ້ມາ.

ເນື້ອໃນ Infra core ເປັນເຈົ້າຂອງ pipeline CDC ຂອງ catalog ທີ່ມີລຳດັບ, ການປະສານງານ GC ແລະ ການສຳເຮັດການຖາເງິນແບບສະເພາະຕົວ. Worker cores ບໍ່ແບ່ງປັນສະຖານະທາງທຸລະກິດທີ່ສາມາດຂຽນໄດ້. `CdcPipeline` ປ່ຽນຂໍ້ມູນທີ່ຢືນຢັນແລ້ວໃຫ້ເປັນບັນທຶກ `InvalidationKey` ທີ່ກະທັດຮັດ. `ChangeWatcher` ສົ່ງບັນທຶກເຫຼົ່ານັ້ນຕາມລຳດັບ commit ໄປຫາຜູ້ຈັດການ invalidation ຂອງ catalog, org, AutoID ແລະ partition ໃນ worker core ແຕ່ລະໂຕ. ເມື່ອ ring queue ຂອງ worker core ເຕັມ, ການອັບເດດຈະຖືກລວບລວມເປັນການ invalidation ເຕັມຮູບແບບດຽວ ແລະ ສົ່ງຕໍ່ຫຼັງຈາກກັບຄືນ, ໂດຍບໍ່ມີການສູນເສຍໂດຍບໍ່ມີການແຈ້ງ. ການສ້າງແບບ single-threaded ທີ່ຝັງຢູ່ ແລະ `run_topology` ໃຊ້ endpoints ຂອງ `ChangeWatcher` ໂຕດຽວກັນ.

Slot ແບບ singleton ແມ່ນ atomic flag ລະດັບ process. ການສ້າງ instance ຄັ້ງທີສອງໃນ process ເດືອນກັນ ຈະຢືນຢັນກັບ `Error::DuplicateInstance`. Flag ຈະຖືກປ່ອຍຫຼັງຈາກ instance ທຳອິດຖືກ drop. `shutdown()` ຈະຢຸດການຮັບວຽກ ແລະ ປ່ອຍ flag. ບໍ່ມີ handle ທີ່ຄ້າງຄົງເຫຼືອ.
