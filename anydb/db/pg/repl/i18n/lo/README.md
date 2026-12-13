# anydb_pg_repl

ການສຳເນົາແບບເຫດຜົນສອງທິດທາງລະຫວ່າງ PostgreSQL 19 ແບບມາດຕະຖານ ແລະ TiKV.

ໃນທິດທາງອອກ, TiKV CDC ຖືກປ່ຽນເປັນ `pgoutput` v1–v4; ຂະແໜງ PostgreSQL 19 ທີ່ບໍ່ມີການປ່ຽນແປງສາມາດດຳເນີນ `CREATE SUBSCRIPTION` ເທິງ `anydb` ໄດ້ໂດຍກົງ.

ໃນທິດທາງເຂົ້າ, ລະບົບຈະຮັບຂໍ້ມູນຈາກຂະແໜງຫຼັກມາດຕະຖານ, ຮັກສາຖານ TOAST ທີ່ບໍ່ປ່ຽນແປງໄວ້ ແລະ ແທັກໃຫ້ແຕ່ລະການຂຽນ ເພື່ອຫຼີກລ່ຽງບໍ່ໃຫ້ CDC ທິດທາງອອກສົ່ງການຂຽນນັ້ນກັບຄືນສູ່ຂະແໜງຫຼັກ.

## ທິດທາງອອກ

`LsnTsoCodec` ຈະແປງແທັມສະຕາມການສົ່ງເສີງຂອງ TiKV ເປັນສາມຕຳແໜ່ງ PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

ການແປງນີ້ສ້າງລຳດັບຄົບຖ້ວນເທິງ 59 ບິດຕ່ອນລຸ່ມຂອງ TSO. ເມື່ອເລີ່ມເຮັດວຽກ, `assert_commit_ts` ຈະປະຕິເສດແທັມສະຕາມທີ່ຢູ່ນອກຊ່ວງ.

`PrimaryKeepalive.wal_end` ຈະບໍ່ເກີນ `(min_unflushed_commit_ts - 1) << 1`; ການສົ່ງສັນຍານໃຈຈະບໍ່ຢືນຢັນທຳນຽມທີ່ຍັງບໍ່ທັນສົ່ງໄປຮອດຂະແໜງ.

`ReplHandlerSpi` ຈະຈັດການກັບ `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` ແລະ `START_REPLICATION ... LOGICAL`. `systemid` ເອົາມາຈາກ `hash64(pd_cluster_id, keyspace_id)` ແລະ ບໍ່ເປີດເຜີຍຕົວລະບຸ PD.

ຕົວເລືອກ `streaming`, `two_phase` ແລະ `messages` ຂອງ `START_REPLICATION` ຈະຖືກສົ່ງໄປເປັນຕາມເດີມສູ່ `StreamSetup` ແລະ ສະໄຕຣມສົ່ງອອກ. `streaming` ຕ້ອງການ `proto_version` ຢ່າງໜ້ອຍ 2; `two_phase` ຕ້ອງການຢ່າງໜ້ອຍ 3 ແລະ ສະໂຕຕ້ອງເປີດໃຊ້ `two_phase` ໃນເວລາສ້າງ, ຖ້າບໍ່ດັ່ງນັ້ນຈະສົ່ງຄືນຂໍ້ຜິດພາດດ້ານໂປຣໂຕຄອນ.

ສະຖານະຂອງສ໌ອດຖືກຂຽນລົງໃນ `SYS_REPL_SLOT`, epoch ຂອງສັນຍາເຊົ່າເພີ່ມຂຶ້ນແບບເງົາຕາມລຳດັບ. ການຮັບ, ການຢືນຢັນ ແລະ ການປ່ອຍສັນຍາເຊົ່າລ້ວນແຕ່ເປັນການຂຽນແບບ compare-and-put ເທິງແຖວທີ່ອ່ານແລ້ວ; ວໍເຄີສອງໂຕບໍ່ສາມາດຊະນະ epoch ໜຶ່ງດຽວກັນພ້ອມໄດ້. ວໍເຄີເກົ່າຈະໄດ້ຮັບ `LeaseFenced` ແລະ ຈະບໍ່ຂຽນທັບຕຳແໜ່ງທີ່ຢືນຢັນແລ້ວ. ໃນທຸກໆ `StandbyStatusUpdate`, ລະບົບຈະເອີ້ນ PD `SetGCBarrier` ດ້ວຍ `confirmed_commit_ts - 1` ເພື່ອຕິດຕັ້ງ GC Barrier, ຕົວຈຳລອງເປັນ `anydb_ks{id}_slot_{id}` ທີ່ມີຄຳນຳໜ້າ keyspace.

`SYS_REPL_SNAPSHOT` ບັນທຶກ `SNAPSHOT 'export' | 'use' | 'nothing'` ໃນລະດັບຄລັສເຕີ; ວໍເຄີ `tablesync` ໃນຄອບພິວເຕີໃດກໍສາມາດອ່ານ `snapshot_ts` ໜຶ່ງດຽວກັນໄດ້. ເມື່ອສົ່ງອອກຊາບຊອດ ຍັງຈະລົງທະບຽນຈຸດປອດໄພຂອງບໍລິການ PD ເພື່ອປ້ອງກັນບໍ່ໃຫ້ຂໍ້ມູນຖືກ GC ລຶບກ່ອນການ `COPY` ໃນຂັ້ນຕອນເລີ່ມຕົ້ນສຳເລັດ.

## ເຟຣມ

`ResolvedHeap` ລວມສະໄຕຣມຂໍ້ມູນ ແລະ ເຫດການ `SYS_META_OBJ` / `SYS_DDL_JOB` ເປັນລຳດັບດຽວຕາມ `(commit_ts, start_ts)`.

- ໃນໂໝດ A, `TRUNCATE` ຈະສົ່ງ `Truncate ('T')` ຢູ່ທີ່ແທັມສະຕາມການສົ່ງເສີງຂອງຕົນເອງ, ພ້ອມກັບບິດຕ໌ຕົວເລືອກ `CASCADE` ແລະ `RESTART IDENTITY` ຂອງຄຳສັ່ງ, ລົງທະບຽນຂອບເຂດເກົ່າທີ່ຖືກຍົກເລີກ ແລະ ປິດການລຶບແບບຊັກຊ້າຂອງ `old_scope_id`.
- ປະເພດຂະຫຍາຍ (`i8..u128`, `vector`) ຈະສົ່ງ `Type ('Y')` ກ່ອນ `Relation ('R')` ໂຕທຳອິດທີ່ອ້າງອີງເຖິງມັນ.
- `Relation` ຕັ້ງຄ່າແຕ່ໝາຍເຖິງຄີຫຼັກ `0x01` ເທົ່ານັ້ນ; `NOT NULL` ແລະ ຄ່າເລີ່ມຕົ້ນຖືກສະໜອງໂດຍໄດເຣັກທໍຣີຂອງຂະແໜງ.
- `OldValue` ທີ່ຂາດແຄນໃນເວລາເຮັດວຽກ ຈະກັບໄປຄົ້ນຄວ້າທີ່ `commit_ts - 1`; ຖ້າຍັງບໍ່ພົບຈະສົ່ງຄືນຂໍ້ຜິດພາດ, ຈະບໍ່ປະມວນຜົນການອັບເດດເປັນການແຊກໃໝ່ເດັດຂາດ.
- ບັນທຶກການຍົກເລີກ v4 ຈະພາ `abort_lsn` / `abort_time` ຂະໜາດ 24 ໄບຕ໌ໄປນຳ.
- ທຳນຽມຈະຖືກສ້າງອອກເປັນແຕ່ລະແຖວ, ລະຫວ່າງແຕ່ລະແຖວ ຄີວສົ່ງຈະຖືກລຶບໃຫ້ເປັນໂຕ, ແຕ່ລະສະໄຕຣມບັບເຄື່ອງໄດ້ສູງສຸດ 64 MiB (`ReplConfig::max_buffer_len`).

## ທິດທາງເຂົ້າ

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

`SslMode` ຮັບຄ່າ `disable`, `allow`, `prefer`, `require`, `verify-ca` ແລະ `verify-full`.

`PgReplSubscriber` ຈະດຳເນີນ `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, ການ `COPY` ໃນຂັ້ນຕອນເລີ່ມຕົ້ນ ແລະ `START_REPLICATION ... (origin 'none', proto_version '4')` ຕາມລຳດັບ. `applied_lsn` ຈະໃຫ້ຕຳແໜ່ງການສົ່ງເສີງສຸດທ້າຍທີ່ຖືກບັນທຶກລົງດິສ, ຜູ້ເອີ້ນໃຊ້ສາມາດບັນທຶກຄ່ານີ້ໄວ້ ແລະ ສົ່ງໃຫ້ `resume_from` ຫຼັງຈາກເຊື່ອມຕໍ່ຄືນໃໝ່.

`InboundState` ຈະນຳສົ່ງຂໍ້ຄວາມທີ່ໄດ້ຮັບໄປປະຍຸກໃຊ້ກັບ `InboundSink`. `Origin` ບັນທຶກຕຳແໜ່ງແຫຼ່ງທາງເທິງສຸດ ແລະ ຮັບຂໍ້ມູນ, `Message` ຖືກຮັບແຕ່ບໍ່ປ່ຽນສະຖານະ, `BeginPrepare` ເລີ່ມທຳນຽມສອງຂັ້ນຕອນ, `Prepare` ສົ່ງຕໍ່ໄປໃຫ້ `InboundSink::prepare`. ເມື່ອພົບຖານ `'u'`, ຈະອ່ານຂໍ້ມູນປັດຈຸບັນຂອງ TiKV ກ່ອນແລ້ວຈຶ່ງຂຽນຄ່າເດີມກັບຄືນ, ຈະບໍ່ຂຽນເປັນ `NULL` ເດັດຂາດ.

ເມື່ອຮັບເຫດການບັນທຶກລົງດິສພ້ອມກັບ `session_replication_role = replica`, ເອັນຈິນຈະຕິດແທັກ `REPL_INBOUND_SOURCE = 1` ໃຫ້ແຕ່ລະທຳນຽມ, ຕົກທັບກັບ `filter_loop` ທິດທາງອອກ ສ້າງວົງຈອນສອງທິດທີ່ບໍ່ມີການສົ່ງກັບຄືນ.

## ຂອບເຂດດ້ານຫຼັງ

`ReplBackend` ເປັນສັນຍາດ້ານການຈັດເກັບຂໍ້ມູນພຽງໜຶ່ງດຽວ. ຊັ້ນການຕິດຕັ້ງນຳໃຊ້ຄລາຍແອນ keyspace, ແຄຊເຊີໄດເຣັກທໍຣີ ແລະ ຄລາຍແອນ PD ເພື່ອຈັດການມັນ; `pg/repl` ຢູ່ພາຍໃຕ້ `pg/server`, ອາໄສພຽງ `pg/spi` ເທົ່ານັ້ນ.

`PgReplService` ຈັດການ `ReplHandlerSpi`, ການເຊື່ອມຕໍ່ຍັງຄົງຖືກຄອງໂດຍເຊີບເວີ, ໂດຍມັນຈະປະສານການສົ່ງ SQL ພ້ອມກັບຄຳສັ່ງສຳເນົາຕາມຂໍ້ກຳນົດຂອງ `tablesync` ໃນ PostgreSQL 19.

## ຂໍ້ຈຳກັດ

- ປະຕິເສດຄຳສັ່ງການສຳເນົາແບບຟີຊິກ (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` ເທິງຕາຕະລາງທີ່ຕັ້ງຄ່າ `REPLICA IDENTITY NOTHING` ຈະຖືກປະຕິເສດ: `pgoutput` ບໍ່ສາມາດໃຫ້ທູເພລຄີໄດ້.
- `prefer` ຈະໃຊ້ TLS ກ່ອນ, ຈະຍ້ອນກັບໄປໃຊ້ການເຊື່ອມຕໍ່ແບບ plain ກໍຕໍ່ເມື່ອເຊີບເວີປະຕິເສດການອັບເກຣດເທົ່ານັ້ນ; `allow` ຈະໃຊ້ການເຊື່ອມຕໍ່ແບບ plain ກ່ອນ, ເມື່ອເຊີບເວີປະຕິເສດການເຊື່ອມຕໍ່ແບບ plain ຈະລອງໃຊ້ TLS ໃໝ່. ການຢັ້ງຢືນຕົວຕົນລົ້ມເຫຼວຈະບໍ່ມີການລອງໃໝ່.
- ເອນຈິນແລະບັກເອນແຍກກັນ; ການທົດສອບ end-to-end ລະຫວ່າງ TiKV adapter ແລະ PostgreSQL 19 container ຕົກຢູ່ໃນຊັ້ນການຕິດຕັ້ງແລະການລວມລະບົບ.
