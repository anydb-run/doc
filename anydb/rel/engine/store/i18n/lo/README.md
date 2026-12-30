# anydb_store

ການເກັບຂໍ້ມູນແບບແຖວ ແລະ ການສູງທາງ transaction ຂອງ anydb.

ຂໍ້ມູນແຖວຖືກເລີ່ງໂຄດຕາມ TiKV Row Format v2 ແລະ ຕາມມາຮວມການກວດສອບ CRC32; ໃນ `values` ແມ່ນ payload v2 ທີ່ຕັດ label ໄປແລ້ວ (ຈຳນວນເຕັມຕາມຂະໜາດນ້ອຍສຸດ little-endian, ຈຳນວນຂ້າງຕົວປ່ຽນໃຊ້ການເລີ່ງໂຄດ comparable 8 ໄບດ, ຂໍ້ມູນທັກສະ ແລະ vector ເປັນ byte ຊົດມູນ), ຕັ້ງໃຫ້ເປັນແບບດຽວກັບ TiKV `write_v2_as_datum`, byte ກວດສອບຄິດໄລ່ຕາມມາດຕະຖານ `i64_le`, `u64_le`, `u32_le(len) || raw` ຂອງ `encode_for_checksum`. ການກວດສອບຄິດໄລ່ໃໝ່ໂດຍກົງຕໍ່ slice ຂອງ payload ຊົດມູນ, ການ projection ຊຽບບາງຂໍ້ມູນ ຈະບໍ່ decode ຫຼື copy ຂໍ້ມູນທີ່ບໍ່ໄດ້ຮ້ອງຂໍ. ເວລາອ່ານ ຈະ projection ຕາມ column mask, ຂໍ້ມູນທີ່ຫາກາຍຈະໃຊ້ `ColumnMeta::default_val` ໂດຍອັດຕະໂນມັດ, ດ້ວຍເຫດນີ້ `ADD COLUMN DEFAULT <ຄ່າຄົງທີ່>` ບໍ່ຈຳເປັນຕ້ອງຂຽນໃໝ່ຂໍ້ມູນແຖວທີ່ມີຢູ່ແລ້ວ.

ຕາຕະລາງແບບແບ່ງປັນ Mode A ຄູ່ (key) ທຸກໆຕົວຂອງການອ່ານ/ຂຽນມີ `_scope_id`, ເຂດການ scan ຖືກຈຳກັດໃນ `[0x04 || scope, 0x04 || (scope + 1))`, ບໍ່ມີການອ່ານຂ້າມຈາກ organization ໜຶ່ງໄປອີກ organization ໜຶ່ງ.

ຊັ້ນ transaction ປັບຄຸມສາມຮູບແບບ: pessimistic, optimistic ແລະ pipeline ໂດຍສະໝ່ຳສະເໝີ: ການ lock ດີມດຶງ key ດຽວໃຊ້ `WakeUpModeForceLock`, ການ lock ເປັນກຸ່ມ key ຫຼາຍຕົວໃຊ້ `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` map ເປັນ shared lock TiKV 9, `FOR UPDATE` / `FOR NO KEY UPDATE` map ເປັນ exclusive lock, ທັງໝົດຮອງຮັບ `NOWAIT`, `SKIP LOCKED`.

`READ COMMITTED` ເປີດ `RcCheckTs` ໂດຍອັດຕະໂນມັດ: ການແຊກ (conflict) ເຮັດ retry ມີຄວາມສູງໃນ `TimeoutBudget`; ການ scan ແບບໜ້າ ເມື່ອ update timestamp ຈະເປີດ scan ໃໝ່ທັງໝົດ, ເພື່ອບໍ່ໃຫ້ເຫັນ snapshot ບໍ່ຄືກັນໃນ statement ເດີມຂ້າມໜ້າ.

`SAVEPOINT` ບັນທຶກການຂຽນ, `NOTIFY` ແລະ ຂະໜາດ lock ຂອງ key ແຕ່ລະຕົວ ຕາມລະດັບ ໃນຊັ້ນ overlay ທ້ອງຮາງ, ການ rollback ຕຸກ transaction ເຊັ່ນ ຈະເປີດ row lock ໃໝ່ຂອງຊັ້ນນີ້ເທົ່ານັ້ນ; ເມື່ອຊັ້ນນີ້ upgrade shared lock ຂອງຊັ້ນພາຍນອກ ເປັນ exclusive lock, ການ rollback ຈະ downgrade ກັບ shared lock, lock ຂອງຊັ້ນພາຍນອກ ລັດເກົ່າຢູ່. ການ free lock ໃຊ້ hash set ການກວດສອບຄຽງ, ຄ່າ rollback ຕັ້ງອັດຕາສ່ວນກັບຈຳນວນ lock ຂອງຊັ້ນນີ້.

`SERIALIZABLE` ຜ່ານ `Mutation::Lock` ຂອງ key ທີ່ອ່ານ point ແລະ ການກວດສອບລາຍການປະລິມານ `SYS_SSI_EPOCH` ລະດັບຕາຕະລາງ, ໃນເວລາ commit ຈະປ້ານກັບ write skew ທີ່ເກີດພ້ອມກັນ ແລະ ຍ້ອນກັບ `40001`. ລອກຊຸດການອ່ານ ແລະ ການຂຽນລ່ວງໜ້າ epoch row ທັງສອງມີ `DoConstraintCheck`, ເພື່ອກັ່ງ TiKV 9 ສາບານການກວດສອບຂັດແຍ່ງປະລິມານ. ເມື່ອເອີ້ນ `SqlTxn::scan*` ໂດຍກົງ ຈະລົງທະບຽນ epoch ຕາມ interval prefix: primary key ທີ່ບໍ່ມີ signature ຫຼື common handle ກັບ scope ຂອງ Mode A ບໍ່ສາມາດແຍກກັນໄດ້ໃນລະດັບ byte, ດັ່ງນັ້ນຈຶ່ງລົງທະບຽນ epoch ສອງອັນຮ່ວມກັນ ຄື ບໍ່ມີ scope ແລະ candidate scope, ເພື່ອກັ່ງ Mode B scan ສາບານ table-level phantom read. Epoch ຂອງຕາຕະລາງດຽວກັນ ຫຼື scope ດຽວກັນ ຈະອ່ານພຽງຄັ້ງດຽວ.

## ການນຳໃຊ້

ຕົວຢ່າງລຶ່ງນີ້ເປີດໃຊ້ feature ຂອງ `mock`, ດຳເນີນການກຸ່ມຄລັອສສຸມມຸນລະດັບ in-process ໂດຍກົງ:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // ການຂຽນຈະຢູ່ໃນ overlay ທ້ອງຖິ່ນ, ຈະເຂົ້າສູ່ TiKV ກໍເມື່ອ commit.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## ໜ້າຕໍ່ເຊື່ອມ

### ການເກັບຮັກສາແບບແຖບ

- `TableStore::new`: ກຳກັບຄຳອະທິບາຍຕາຕະລາງ ແລະ ຕົ້ນທາງຫຼັກ, ກວດສອບເລກຕາຕະລາງສານ ແລະ ວົງເນື້ອງ Mode A.
- `TableStore::row_key`, `row_range`: ຕົ້ນທາງແຖບ ແລະ ຈ່າງແດ ທີ່ມີວົງເນື້ອງ.
- `TableStore::get`, `batch_get`, `scan`: ອ່ານຕາມມາສກ໌ຕົ້ນທາງ, ຕົ້ນທາງທີ່ຂາດໃຫ້ຄ່າເລກຕົ້ນຂອງໂດເຣັກຕອຣີ; `batch_get` ກວດເຂັ້ນທຳເລກເຕຣນເຊັກຊັນກ່ອນ, ພັນທຸເຫຼືອລວມເປັນການອ່ານໂປຣເທຣຍຊຸດດຽວ, ເພື່ອໃຫ້ `BatchPointGet` ແລະ `IndexLookUp` ໃຊ້ກັບຄືນສູ່ຕາຕະລາງ.
- `TableStore::scan_index`: ສະແກນເອກເຊັມປັນຕີຖັງ 2; ທີ່ລະດັບ `SERIALIZABLE` ຈະບັນທຶກເວີຊັນປີເດີໄຄັດຖັງຕາຕະລາງພ້ອມກັນ. ຈ່າງແດຂອງພັນທຸປ່ຽນດ້ານ `Included` / `Excluded` ເປັນຂອບເນື້ອງການສະແກນເປີດທາງດຽວ.
- `TableStore::put_row`, `insert`, `update`, `delete`: ການຂຽນ ແລະ ການບຳລຸງເອກເຊັມປັນຕີຖັງ 2; `put_row` ບໍ່ບຳລຸງເອກເຊັມປັນຕີ; ເມື່ອ `tier_policy` ປະຕິເສດການຂຽນ ຈະກັກຖອນ `Error::ReadOnlyTier` (`25006`). `insert` ໃຫ້ `Assertion::NotExist` ດ້ວຍພັນທຸແຖບຫຼັກ ແລະ ພັນທຸເອກເຊັມປັນຕີທຸກຕົ້ນທີ່ບໍ່ແມ່ນ `NULL` ທີ່ຜ່ອນລະດັບ, ຄຳຊ້ອມຖືກຂ້າມດ້ວຍການຂຽນລ່ວງໜ້າ. ການລຶບ ແລະ ການປັບແຕ່ງ ໃຊ້ຄວາມຍາວແຖບດັ້ງເດີມທີ່ອ່ານມາແລ້ວ, ການລຶບໂຕດີໂຄດສະເພາະພັນທຸ ແລະ ຕົ້ນທາງທີ່ປີເດີໄຄັດຕ້ອງການ; ການລຶບເອກເຊັມປັນຕີຊັບເພີ້ມໃຊ້ແຕ່ `IndexSpec::key_of` ສ້າງພັນທຸ, ດັ່ງນັ້ນ ຕົ້ນທາງ `INCLUDE` ບໍ່ຈຳເປັນຕ້ອງເຂົ້າເປັນສ່ວນຂອງການໂປຣເຈັກຊັນການລຶບ.
- `TableStore::prepare_backfill`: ສ້າງຄຳອະທິບາຍເອກເຊັມປັນຕີທີ່ໃຊ້ຊ້ຳໄດ້ ສຳຫຼັບການສ້າງເອກເຊັມປັນຕີຕາມລາຍ, ເພື່ອໃຫ້ DDL ເມຊເຄັດໃຊ້ຊ້ຳແຕ່ລະແຖບ.
- `encode_row`, `decode_row`: ເອັນໂຄດ/ເດໂຄດ Row v2; ໂປຣເມີຖອນໄທກ, `decode_row` ຄິດໄລ່ CRC32 ໃໝ່ສຳຫຼັບໂປຣເມີດັ້ງເດີມຕາມມາດຕະຖານ TiKV.

### ເຕຣນເຊັກຊັນ

- `SqlTxn::begin_mock`, `begin_tikv`: ສ້າງເຕຣນເຊັກຊັນ, `SqlTxnCfg` ກຳນົດລະດັບການແຍກ, ໂໝດການປະມູນ, `txn_source` ແລະ ຄ່າເວລາສູງສຸດ. `begin_mock` ຄືນຄັມພຽງເມື່ອປິ່ງ `mock` ຟີເຈີ; ການຖຶກສ້າງຜະລິດຕະພັນຮັບຮູ້ບໍ່ເຂົ້າກຸ່ມສິມເມເວໃນໂປຣເຊັສ.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: ອ່ານຈຸດກວດເຂັ້ນທຳເລກກ່ອນ ສຸດອ່ານໂປຣເທຣຍ TiKV; `batch_get` ເອົາພັນທຸທີ່ບໍ່ທຳເລກໃນເຂັ້ນສົ່ງເຂົ້າການອ່ານໂປຣເທຣຍເຊັກເດີດັ່ງໜຶ່ງ; ການສະແກນອ່ານແບບເຊກັ້ນ ແລະ ລວມຄຳຂຽນທ້ອງຄິມ, ຄຳລຶບທ້ອງຄິມບໍ່ເຮັດໃຫ້ຜົນໄດ້ໜ້ອຍກວ່າ `limit`; ການສະແກນຕາມຈ່າງແດຫຼັງການຟລາດໄຟ້ຣ໌ກັກຖອນບໍ່ຮອງຮັບ.
- `SqlTxn::lock_key_li`, `get_for_update`: ເກັບໂລກຕາມ `LockStrength` ແລະ `LockWait`; `NoWait` ກັກຖອນ `55P03`, `SkipLocked` ຊ່ອງພັນທຸຂໍ້ຂັດແຍ່ງ.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: ຄຳຂຽນເຕຣນເຊັກຊັນພວກຍ່ອຍ ແລະ ບັບເຟີນໍຕີໄຟ; ລະດັບພື້ນຖານບໍ່ບັນທຶກລັກສະນະຍ້ອນກັບຂອງເຂັ້ນທຳເລກ, `RELEASE` ແລະ `ROLLBACK TO` ຖອນລັກສະນະເຕຣນເຊັກຊັນພວກຍ່ອຍອອກໂດຍກົງ ແລະ ລວມເຂົ້າເຂັ້ນຄ້ອນ, ບໍ່ແຄອບແຕ່ລະພັນທຸ.
- `SqlTxn::flush_chunk`：ເມື່ອບໍ່ມີ pessimistic lock ແລະ ບໍ່ມີ savepoint ເທົ່ານັ້ນ ຈຶ່ງເປີດໃຊ້ pipeline flush; ຫຼັງຈາກ flush ແລ້ວ ຈະບໍ່ອະນຸຍາດ `ROLLBACK TO SAVEPOINT`。
- `SqlTxn::commit`、`rollback`：ກ່ອນ commit ຈະກວດສອບ SSI, rollback ຈະເປີດ lock ທັງໝົດທັນທີ; TiKV ເດັດໃຊ້ `RcCheckTs` ເທິ `start_ts` ເປັນ point-read set ເພື່ອສອບຖາມ concurrent commit ໃນຄັ້ງດຽວ ບໍ່ຕ້ອງຮ້ອງຫາ PD timestamp ເພີ່ມເຕີມອີກ; simulator ຈະສອບ local version table。
- `SqlTxn::attach_schema_validator`：ເຊື່ອມຕໍ່ node local lease proof; ເມື່ອ lease ມີຜົນ ແລະ ເວີຊັນຊັນຊົດກັນ ຈຶ່ງຕັດ catalog read ໃນ commit; ຖ້າ lease ຕາ ຫຼື ເວີຊັນຊັນບໍ່ຖືກ ຈະແຕກກັບກຸ້ມ catalog fence check ທີ່ເປັນອີກ。
- `SqlTxn::record_usage`、`usage_pending`、`TxnUsageBuf`：ຂຽນໂທດ `UsageDelta` (row bytes, index bytes, ຈຳນວນ row ທີ່ຂຽນ) ຕາມຄວາມເລິກຂອງ savepoint; `RELEASE` ລວມ, `ROLLBACK TO` ຖອດຖວງ, ລະດັບຈະລວມເຂົ້າ `TxnOutcome.usage` ຂອງ `COMMIT` ເທົ່ານັ້ນ。

### ສະຖານະ ແລະ ຜິດພາດ

- `IsolationLevel`：`ReadCommitted`、`RepeatableRead`、`Serializable`。
- `TxnStateTag`：`Idle`、`Active`、`Failed`；ຫຼັງຈາກຜິດພາດ ຈະອະນຸຍາດ rollback ເທົ່ານັ້ນ, error code `25P02`。
- `Error::sqlstate`：`40001` serialization ຜິດພາດ、`55P03` lock ບໍ່ສາມາດໃຊ້ໄດ້、`57014` statement timeout、`25P04` transaction timeout、`25P03` idle-in-transaction timeout、`25006` read-only tier、`0A000` ບໍ່ຮອງຮັບ; ຜິດພາດ catalog ແລະ index ທີ່ຖືກ wrap ຈະໃຊ້ SQLSTATE ຂອງຕົນເອງ ແລະ ຊົດກັບ `to_pg_diag().sqlstate`。
