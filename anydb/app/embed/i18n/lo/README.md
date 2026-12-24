# anydb

`anydb` ແມ່ນ crate ເອັນຈິນແບບ embedded ຂອງ anydb: ມັນຈັດສ້າງ "ແກນ Infra/CDC/GC 1 ແກນ + ແກນວຽກ SQL N ແກນ" ໃນໂປຣເຊສດຽວກັນ, ໂດຍເອີ້ນໃຊ້ໄດເຣັກທໍຣີ, ເອັນຈິນຈັດການຄຳສັ່ງ ແລະ ລູກຄ້າ TiKV ໂດຍກົງ, ຂ້າມຂັ້ນຕອນການເຂົ້າລະຫັດ/ຖອດລະຫັດຂອງ PostgreSQL Wire.

ມັນແກ້ໄຂບັນຫາສອງປະເພດ:

- ແອັບພລິເຄຊັນ ຫຼື ການທົດສອບຈຳເປັນຕ້ອງດຳເນີນເອັນຈິນ SQL ຫຼາຍເຕັນແນນແບບແທ້ຈິງໃນໂປຣເຊສດຽວກັນ, ໂດຍບໍ່ຕ້ອງຮັບຜິດຊອບຄ່າໃຊ້ຈ່າຍດ້ານເຄືອຂ່າຍ ຫຼື ໂປຣໂຕຄອນ;
- ໂປຣເຊສດຳເນີນງານ `anydbd` ຕ້ອງການພື້ນຖານ runtime ທີ່ນຳໃຊ້ຊ້ຳໄດ້: ການເລືອກແກນ, ການຜູກຕິດ, ການແຈ້ງການຄວາມລົ້ມເຫຼວຂ້າມແກນ, ການລວມລວບຄ່າບໍລິການ ແລະ ການປິດໂປຣເຊສຢ່າງເປັນລະບຽບ ລ້ວນຖືກເກັບໄວ້ໃນສ່ວນນີ້.

## ການເລີ່ມຕົ້ນໄວ

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // ເພີ່ມແກນ Infra 1 ແກນ, ທັງໝົດ 3 ແກນ
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ມີຊ່ອງສຳລັບອິນສະແຕນຊ໌ພຽງໜຶ່ງຕໍ່ thread ໜຶ່ງ. ການສ້າງຊ້ຳຈະສົ່ງຄືນ `Error::DuplicateInstance`; ຈະສາມາດສ້າງໃໝ່ໄດ້ອີກກໍຕໍ່ເມື່ອອິນສະແຕນຊ໌ທຳອິດຖືກປ່ອຍແລ້ວເທົ່ານັ້ນ.

## ປະເພດ Core

- `AnyDbInstance`: ມີແກນ Infra ແລະ ແກນວຽກ `worker_core_cnt` ແກນ; ຮັບຜິດຊອບການເລືອກແກນ, ການແຈ້ງການຄວາມລົ້ມເຫຼວຂອງ CDC ແບບມີລຳດັບ, ການຄິດໄລ່ຄ່າບໍລິການ ແລະ ຄູຄວບຄຸມ.
- `SessionHandle`: ເປັນ handle SQL ແບບ embedded ຂະແໜງ `!Send` ທີ່ຜູກຕິດກັບ Reactor ປັດຈຸບັນ. ຄຳສັ່ງຈະຖືກດຳເນີນການຜ່ານ `anydb_parser -> anydb_plan -> anydb_exec`; ແຖວທາງການຈະຖືກສ້າງຂຶ້ນໂດຍ `anydb_sysview`, ສ່ວນ `EXPLAIN` ຈະຖືກ render ໂດຍ `anydb_gen`. ຮອງຮັບການ JOIN ຫຼາຍແຖວ, `WHERE`, ການລວມລວບ, ຟັງຊັນ window, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, ການທຳທຳມະຍົດແບບຊັດເຈນ ແລະ ພາລາມິເຕີໂປຣໂຕຄອນສ່ວນເພີ່ມ.
- `PgOrgAuth`: ການວິເຄາະການລອກອິນ ແລະ ການອະນຸມາດການເຊື່ອມຕໍ່ອີງໃສ່ `OrgPlane`, ໂດຍສົ່ງຕໍ່ຕາມລຳດັບ TLS SNI, ພາລາມິເຕີ `org`, `user@org` ແລະ ເຕັນແນນໂດຍປົກກະຕິ, ພ້ອມທັງບັງຄັບໃຊ້ຂໍ້ຈຳກັດການເຊື່ອມຕໍ່ໃນລະດັບເຕັນແນນ/ຖານຂໍ້ມູນ/ບົດບາດຜ່ານ `SYS_CONN_LEASE`.
- `EmbedSqlSession`: ປະຕິບັດ `SqlSessionSpi` ເພື່ອໃຫ້ `pg/server` ສາມາດເຊື່ອມຕໍ່ຜ່ານ PG Wire ເພື່ອຂັບເຄື່ອນໄດ້ໂດຍກົງ.
- `EmbedReplBackend`: ປະຕິບັດ `ReplBackend` ໃນ `pg/repl`; ການໃຊ້ slot ແລະ ເສັ້ນລະດັບ snapshot ໃຊ້ທຳມະຍົດ Percolator ແບບ optimistic ເພື່ອປະຕິບັດການປຽບທຽບແລະການຕັ້ງຄ່າແບບອະຕອມມິກ (CAS), ໂດຍໄຫຼຂໍ້ມູນການປ່ຽນແປງມາຈາກ CDC ໃນ key space ດຽວກັນ.
- `UsageFlushMsg`: ເປັນຊິ້ນຂໍ້ມູນຄ່າບໍລິການຂອງ `Copy` ທີ່ແກນວຽກສົ່ງໄປຫາແກນ Infra ຜ່ານ `hio::chan`.

## ສະວິດເປີດ/ປິດຟັງຊັນ

ຟັງຊັນ `pg` ສາມາດເປີດໃຊ້ໂຄງສ້າງການດຳເນີນການ SQL ແບບຄົບຖ້ວນ, Tier-2, ການຄົ້ນຫາຂໍ້ຄວາມ ແລະ ຟັງຊັນການແບ່ງພາກ, ພ້ອມທັງນຳເອົາ dependencies ເຊັ່ນ `sql/*`, `anydb_fts` ແລະ `anydb_partition` ເຂົ້າມາ; ສ່ວນ `mariadb`, `oracle` ແລະ `valkey` ໃນປັດຈຸບັນພຽງແຕ່ລົງທະບຽນ descriptor `EngineModuleSpi` ຂອງຕົນເອງ, ໂດຍບໍ່ນຳເອົາ SQL stack ເຂົ້າມາ.

ເມື່ອຕ້ອງການພຽງແຕ່ເອັນຈິນທີ່ບໍ່ແມ່ນ PostgreSQL, ໃຫ້ໃຊ້ `--no-default-features --features valkey` (ຫຼື `mariadb`, `oracle`): ໃນກໍລະນີນີ້, ຊັ້ນ embedded ຈະເປີດເຜີຍພຽງການຕັ້ງຄ່າ, descriptor ຂອງໂມດູນ, ແມັດຂອງ runtime ແລະ ຊິ້ນຂໍ້ມູນຄ່າບໍລິການເທົ່ານັ້ນ, ສ່ວນຊະນິດຂໍ້ມູນ SQL ເຊັ່ນ `AnyDbInstance` ແລະ `EmbedSqlSession` ຈະບໍ່ຖືກ compile ເຂົ້າມາ.

## ການກຳນົດຄ່າ

`AnyDbConfig` ກວມເອົາ key space, ການເລືອກແກນ, ໜ່ວຍຄວາມຈຳສຳລັບວຽກ, ການປັບແຕ່ງ TiKV 9, ການບີບອັດ gRPC, ການເຊື່ອມ AutoID, TLS, ການ flush ຄ່າບໍລິການ ແລະ placeholder ສຳລັບ cold store. ເມື່ອ `pd_endpoint_li` ເປັນຄ່າຫວ່າງ, ຈະໃຊ້ cluster ຈຳລອງແບບ deterministic ໃນໂປຣເຊສ; ເມື່ອບໍ່ຫວ່າງ, ຈະເຊື່ອມຕໍ່ກັບ PD, ວິເຄາະ ຫຼື ສ້າງ key space, ຄົ້ນພົບໂນດຈັດເກັບຂໍ້ມູນ ແລະ ສ້າງລູກຄ້າ TiKV ແບບຈິງ.

`tls_mode_explicit` ໃຊ້ບັນທຶກວ່າໂໝດນີ້ຖືກກຳນົດຢ່າງຊັດເຈນໂດຍຜູ້ດຳເນີນງານຫຼືບໍ່: ເມື່ອມີ certificate, ມີພຽງໂໝດທີ່ອະນຸມານໄດ້ເທົ່ານັ້ນທີ່ຈະຖືກຍົກລະດັບເປັນ `allow`, ສ່ວນ `disabled` ທີ່ກຳນົດໄວ້ຢ່າງຊັດເຈນຈະຍັງຄົງເກັບໄວ້. `auto_create_keyspace` ໃຊ້ຄວບຄຸມວ່າຈະສ້າງ key space ໂດຍອັດຕະໂນມັດເມື່ອມັນບໍ່ມີຢູ່ຫຼືບໍ່.

ຂໍ້ຈຳກັດຂອງ key:

- `default_org_timeout` ໃຊ້ເປັນແບບຈຳລອງພຽງຊ່ວງສ້າງ `CREATE ORG` ເທົ່ານັ້ນ; ຄ່າປົກກະຕິ `0` ໝາຍຄວາມວ່າບໍ່ມີຂໍ້ຈຳກັດ. ໃນ runtime ບໍ່ມີຂອບເຂດເວລາສູງສຸດແບບບັງຄັບໃຊ້ໃນລະດັບ global.
- ເວລາໝົດຂອງ session ຖືກກຳນົດໂດຍຄ່າຕ່ຳສຸດທີ່ບໍ່ແມ່ນສູນຈາກທຸກລະດັບ ເຊິ່ງກໍຄື ອົງການ, ຖານຂໍ້ມູນ, ບົດບາດ ແລະ session; ການໃຊ້ `SET ... = 0` ຫຼື ຄ່າທີ່ໃຫຍ່ເກີນໄປບໍ່ສາມາດທັບຊ້ອນຂອບເຂດລະດັບເທິງທີ່ບໍ່ແມ່ນສູນໄດ້.
- ຄ່າປົກກະຕິຂອງ `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` ມີຄ່າປົກກະຕິເປັນ `None`.

## ຫຼັກການດຳເນີນການຂອງ statement

- `SimpleQuery` ສາມາດມີຫຼາຍຄຳສັ່ງ: `execute_simple` ຈະດຳເນີນການຄຳສັ່ງເຫຼົ່ານີ້ເທື່ອລະຄຳສັ່ງຕາມຂອບເຂດທີ່ parser ໃຫ້, ສົ່ງຄືນຜົນຂອງແຕ່ລະຄຳສັ່ງ ແລະ ຢຸດເມື່ອມີຄຳສັ່ງທຳອິດລົ້ມເຫຼວ. ການລົ້ມເຫຼວພາຍໃຕ້ການທຳທຳມະຍົດແບບຊັດເຈນຈະ rollback ການທຳທຳມະຍົດປັດຈຸບັນ ແລະ ເຂົ້າສູ່ສະຖານະ `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` ຈະຄຸ້ມຄອງຄວາມເລິກຂອງ savepoint ໃນການທຳທຳມະຍົດປັດຈຸບັນ; ການໃຊ້ພວກມັນນອກການທຳທຳມະຍົດຈະສົ່ງຄືນ `25P01`. `BEGIN ISOLATION LEVEL ...` ຈະເປີດການທຳທຳມະຍົດດ້ວຍລະດັບການແຍກທີ່ຮ້ອງຂໍ; ການແກ້ໄຂ write skew ໃນການທຳທຳມະຍົດແບບ serializable ຈະຖືກປະຕິເສດໃນຂັ້ນຕອນ commit ຜ່ານການກວດສອບ predicate ແລະ ສົ່ງຄືນ `40001`.
- Portal ທີ່ຍັງບໍ່ໄດ້ຈັດການຈະຖືກສ້າງເປັນຮູບປະທຳ ແລະ ເກັບໄວ້ໃນ cache ທັງໝົດເມື່ອ `Execute` ເທື່ອທຳອິດ; ການເອີ້ນ `Execute` ໃນຄັ້ງຕໍ່ໄປຈະພຽງແຕ່ຕັດຜົນຕາມ offset, ໂດຍບໍ່ replay DML. ການກວດສອບເວລາໝົດຈະຖືກກວດກາກ່ອນການຜູກຕິດ.
- CTE ແບບປ່ຽນແປງຂໍ້ມູນຈະດຳເນີນການ `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` ກ່ອນ, ເພື່ອສ້າງແຖວທີ່ສົ່ງຄືນເປັນຄວາມສຳພັນ `VALUES`, ແລ້ວຈຶ່ງດຳເນີນຄຳສັ່ງຫຼັກ; CTE ແບບປ່ຽນແປງທີ່ບໍ່ມີ `RETURNING` ບໍ່ຮອງຮັບ. ໃນການທຳທຳມະຍົດແບບ implicit, ຄຳສັ່ງທັງໝົດຈະຖືກ commit ໃນການທຳທຳມະຍົດດຽວກັນ.
- Cursor ຂອງ SQL ຖືກສ້າງໃຫ້ເປັນຮູບປະທຳພາຍໃນ transaction ຜ່ານ `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` ຮອງຮັບ `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` ແລະ `BACKWARD`. `CLOSE` ຈະປິດ cursor ໜຶ່ງເສັ້ນ ຫຼື ທັງໝົດ. Cursor ແບບ non-holding ຈະຖືກປິດເມື່ອ commit ຫຼື rollback. `WITH HOLD` ຈະສົ່ງຄືນ `0A000`.
- Timestamp ຂອງ statement (ເຊັ່ນ `now()` ແລະ `current_timestamp`) ຈະຮັກສາຄວາມສອດຄ່ອງກັນໃນທຸກ row ແລະ expression ພາຍໃນ statement ດຽວກັນ.
- DML ທີ່ບໍ່ມີ `RETURNING` ຍັງຄົງຈະສ້າງ `INSERT 0 N`, `UPDATE N` ແລະ `DELETE N` ຕາມຈຳນວນ row ທີ່ໄດ້ຮັບຜົນກະທົບແທ້ຈິງ.
- `ON CONFLICT DO UPDATE` ຈະໃຊ້ແຕ່ຄ່າຂອງ row ທີ່ຂັດແຍ່ງເພື່ອປົກຄຸມ column ໃນ `SET` clause. ທັງ `EXCLUDED` ແລະ column ຂອງ target table ສາມາດນຳໃຊ້ໃນການຄຳນວນ expression ໄດ້. ເມື່ອເປີດໃຊ້ `anydb.on_conflict_defer_autoid`, ຈະກວດຫາການຂັດແຍ່ງຂອງ primary key ແລະ unique index ກ່ອນ, ແລ້ວຈຶ່ງຈັດສັນ AutoID. ຖ້າການຂຽນລົ້ມເຫຼືອ, ການຈັດສັນ AutoID ຄັ້ງຫຼ້າສຸດຈະຖືກ rollback. ການຮອງເປົ້າໝາຍການຂັດແຍ່ງດຽວກັນຄັ້ງທີສອງໃນ command ດຽວກັນຈະສົ່ງຄືນ `21000`. `DO UPDATE`, `DO SELECT` ແລະ `MERGE` ແຕ່ລະອັນຈະມີຂໍ້ຄວາມຂໍ້ຜິດພາດແບບ native ຂອງ PostgreSQL.

## ຄວາມສາມາດລະດັບສອງ

`SessionHandle` ຈະປະມວນຜົນຊຸດຂອງ extended statement ກ່ອນຜູ້ວາງແຜນ:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` ແລະ `SELECT func()` ທີ່ບໍ່ມີພາຣາມິເຕີຈະຖືກ compile ແລະ execute ໂດຍ `anydb_plpgsql`. ຕົວ host ປັດຈຸບັນຈະ execute ພຽງແຕ່ control flow, ການ assign, `RAISE` ແລະ expression ເທົ່ານັ້ນ. SQL ທີ່ຝັງຢູ່ໃນ function body ຈະສົ່ງຄືນ `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` ຈະ register descriptor ໃຫ້ກັບ `anydb_trigger`. ກ່ອນ ແລະ ຫຼັງ `INSERT`/`UPDATE`/`DELETE`, trigger ແບບ statement-level `BEFORE`/`AFTER` ຈະຖືກ trigger ໜຶ່ງຄັ້ງໃນແຕ່ລະ event. ໂປຣໂຕຄອນການສອບຖາມແບບງ່າຍ ແລະ ໂປຣໂຕຄອນການສອບຖາມແບບຂະຫຍາຍຈະແບ່ງປັນ path ຂອງ trigger ໂດຍຮ່ວມກັນ. Trigger ແບບ row-level ແລະ trigger ແບບ transition table ຍັງຄົງຕ້ອງການການສະໜັບສະໜູນ row pipeline ຈາກ executor.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` ຈະສ້າງ directory ເທົ່າກັບ `anydb_partition`. `partition_for(table, key)` ຈະສົ່ງຄືນ physical partition ທີ່ກົງກັນ.
- `to_tsvector(...) @@ to_tsquery(...)` ຈະຖືກ evaluate ໂດຍກົງໂດຍ `anydb_fts`. ພາຣາມິເຕີຈະຖືກແຍກດ້ວຍ comma ທີ່ລະດັບ top-level, ສ່ວນ comma ທີ່ຢູ່ພາຍໃນ string ຈະບໍ່ຖືກແຍກ. `LISTEN`/`UNLISTEN`/`NOTIFY` ຈະຖືກຈັດສົ່ງຜ່ານ session listener table ຂອງ engine. `take_notification_li()` ຈະດຶງ ແລະ ສົ່ງ notification. `NOTIFY` ຈະສົ່ງກໍ່ຕໍ່ເມື່ອ transaction ຖືກ commit ເທົ່ານັ້ນ. ເມື່ອ rollback ຫຼື statement ລົ້ມເຫຼືອ, item ທີ່ຄົງຄ້າງຈະຖືກ discard. `rls_visible(table, cmd, ...)` ຈະໃຊ້ `RlsPolicy`/`RlsPlan` ເພື່ອຕັດສິນ row visibility.

## ໂທໂພໂລຊີ ແລະ ການປິດ

`new()` ຈະເລືອກ core ຜ່ານ `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. ເມື່ອ `pin_cpu_li` ບໍ່ເປັນ null, ຈະໃຊ້ `Placement::PinList`. ຖ້າ CPU binding ຖືກປະຕິເສດໃນ constrained container, core ທີ່ເລືອກໄວ້ຈະຖືກຮັກສາໄວ້ ແລະ ຈະມີການບັນທຶກ warning log ທີ່ຊັດເຈນ.

`run_topology()` ຈະໃຊ້ `hio::run_each` ເພື່ອເລີ່ມ thread ທີ່ bind ຈຳນວນ `N + 1` ເສັ້ນແທ້ຈິງ. ພາຍໃນແຕ່ລະ thread ຈະ call `pin_verify`. Infra core ຈະເກັບກຳ `CoreState` ຈາກທຸກ work core, ສົ່ງ receiving endpoint ທີ່ແຍກອອກຈາກ `ChangeWatcher` ໃຫ້ກັບ work core ທີ່ກ່ຽວຂ້ອງ, ຈົບການ slice ດ້ານ billing ແລະ ດັນ GC safe point ໃນ real cluster. Work core ແຕ່ລະໂຕຈະ build engine ຂອງຕົນເອງ ແລະ ດຳເນີນ work loop ທີ່ caller ໃຫ້ມາ.

Infra core ຈະຄອບຄອງ ordered catalog CDC pipeline, ການປະສານງານ GC ແລະ ການຕົກລົງດ້ານ billing ໂດຍສະເພາະ. Work core ຕ່າງໆຈະບໍ່ແບ່ງປັນ business state ທີ່ສາມາດຂຽນໄດ້. `CdcPipeline` ຈະ project ການປ່ຽນແປງທີ່ໄດ້ commit ໃຫ້ເປັນ `InvalidationKey` entry ແບບ compact. `ChangeWatcher` ຈະຈັດສົ່ງ entry ໄປຍັງ invalidation handler ຂອງ catalog, organization, AutoID ແລະ partition ຂອງ work core ແຕ່ລະໂຕຕາມລຳດັບການ commit. ເມື່ອ ring buffer ຂອງ work core ໂຕໜຶ່ງເຕັມ, update ຈະຖືກລວບລວມເປັນ full invalidation notification ໜຶ່ງຄັ້ງ ແລະ ຈະຖືກສົ່ງຫຼັງຈາກກັບຄືນມາ, ຈະບໍ່ມີການຫາຍໄປຢ່າງງຽບໆ. Embedded single-thread assembly ຈະແບ່ງປັນ `ChangeWatcher` endpoint ໂດຍຮ່ວມກັບ `run_topology`.

Singleton slot ເປັນ flag ແບບ atomic ລະດັບ process. ຖ້າສ້າງ instance ທີ່ສອງໃນ process ດຽວກັນ, ຈະສົ່ງຄືນ `Error::DuplicateInstance`. ຫຼັງຈາກ instance ທຳອິດຖືກ release ແລ້ວ, flag ດັ່ງກ່າວກໍຈະຖືກ release. `shutdown()` ຈະຢຸດຮັບ task ແລະ release flag ດັ່ງກ່າວ, ໂດຍຈະບໍ່ເຫຼືອ handle ຄ້າງເຮື້ອ.
