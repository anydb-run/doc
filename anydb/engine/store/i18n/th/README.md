# anydb_store

การเก็บข้อมูลแบบแถวและการกำหนดเส้นทางธุรกรรมของ anydb。

ข้อมูลแถวถูกเข้ารหัสตาม TiKV Row Format v2 พร้อม CRC32 checksum; ใน `values` เป็น payload v2 แบบไม่มีแท็ก (จำนวนเต็มใช้ความกว้างต่ำสุด little-endian, ตัวเลขทศนิยมลอยใช้รหัสเปรียบเทียบ 8 ไบต์, ข้อความและเวกเตอร์เป็นไบต์แบบดิบ) ตรงกับ TiKV `write_v2_as_datum` ส่วนไบต์ checksum คำนวณตามมาตรฐาน `encode_for_checksum` ของ `i64_le`, `u64_le`, `u32_le(len) || raw` การตรวจสอบคำนวณใหม่จากสไลด์ของ payload ดิบโดยตรง การโปรเจกต์เฉพาะคอลัมน์ย่อยจะไม่ถอดรหัสหรือคัดลอกคอลัมน์ที่ไม่ได้ขอ เมื่ออ่านจะโปรเจกต์ตาม col mask คอลัมน์ที่ขาดหายจะรับค่าจาก `ColumnMeta::default_val` อัตโนมัติ ดังนั้น `ADD COLUMN DEFAULT <ค่าคงที่>` ไม่จำเป็นต้องเขียนใหม่ข้อมูลแถวที่มีอยู่。

ในตารางแบบ Mode A ทุกคีย์การอ่าน/เขียนจะมี `_scope_id` ประกอบอยู่ โดยช่วงสแกนจะถูกจำกัดให้อยู่ภายใน `[0x04 || scope, 0x04 || (scope + 1))` ไม่มีการอ่านข้ามองค์กร

ชั้น transaction ขับเคลื่อนรูปแบบทั้งสาม — pessimistic, optimistic และ pipeline — อย่างรวมศูนย์: ล็อคจุดแบบคีย์เดี่ยวใช้ `WakeUpModeForceLock`, ล็อคแบทช์แบบคีย์หลายตัวใช้ `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` แมปเป็น shared lock ของ TiKV 9, `FOR UPDATE` / `FOR NO KEY UPDATE` แมปเป็น exclusive lock รองรับทั้ง `NOWAIT` และ `SKIP LOCKED`

`READ COMMITTED` เปิดใช้ `RcCheckTs` ตามค่าเริ่มต้น: ความขัดแย้งจะถูกรีไทม์แบบมีขอบเขตภายใน `TimeoutBudget`; การสแกนแบบเพจจะเปิดสแกนใหม่ทั้งหมดเมื่อรีเฟรช timestamp เพื่อไม่ให้คำสั่งเดียวกันเห็น snapshot ต่างกันข้ามเพจ

`SAVEPOINT` บันทึกการเขียน `NOTIFY` และระดับล็อคของทุกคีย์ตามความลึกในชั้น overlay แบบ local; การ rollback sub-transaction จะปลดปล่อยเฉพาะ row lock ที่เพิ่มใหม่ในชั้นนี้เท่านั้น; เมื่อชั้นนี้ยกระดับ shared lock ของชั้นนอกเป็น exclusive lock การ rollback จะลดระดับกลับเป็น shared lock โดยไม่กระทบล็อคชั้นนอก; ล็อคที่รอปลดปล่อยจะถูก dedup ด้วย hash set ทำให้ต้นทุน rollback แปรผันตามจำนวนล็อคในชั้นนี้

`SERIALIZABLE` ตรวจสอบผ่าน `Mutation::Lock` ของคีย์ที่อ่านแบบจุดและ version row ของ `SYS_SSI_EPOCH` ระดับตาราง เพื่อปฏิเสธ write skew แบบ concurrent และคืนค่า `40001` ตอน commit ทั้ง read-set lock และการ prewrite ของ epoch row ล้วนมี `DoConstraintCheck` ประกอบ เพื่อไม่ให้ TiKV 9 ข้ามการตรวจสอบ version conflict เมื่อเรียก `SqlTxn::scan*` โดยตรง จะลงทะเบียน epoch ตาม prefix ของช่วง: unsigned หรือ public handle primary key กับ Mode A scope แยกกันไม่ออกในแง่ byte ดังนั้นจึงลงทะเบียน epoch ทั้งแบบไม่มี scope และ candidate scope พร้อมกัน เพื่อไม่ให้ Mode B scan ข้าม table-level phantom อ่าน epoch ของตารางหรือ scope เดียวกันเพียงครั้งเดียว

## การใช้งาน

ตัวอย่างต่อไปนี้เปิดใช้ฟีเจอร์ `mock` เพื่อขับเคลื่อนคลัสเตอร์จำลองในโปรเซสโดยตรง:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // การเขียนจะค้างอยู่ในชั้น overlay แบบ local และเข้าสู่ TiKV เฉพาะตอน commit
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## อินเทอร์เฟซ

### Row Store

- `TableStore::new`: ผูก table descriptor กับ primary key columns ตรวจสอบ physical table number กับ Mode A scope
- `TableStore::row_key`, `row_range`: row key และช่วงที่มี scope
- `TableStore::get`, `batch_get`, `scan`: อ่านตาม column mask คีย์ที่ขาดเติมค่า default จาก catalog; `batch_get` จะ query transaction overlay ก่อน คีย์ที่เหลือรวมเป็น snapshot batch read ครั้งเดียว ใช้กับ `BatchPointGet` และ `IndexLookUp` สำหรับกลับ table
- `TableStore::scan_index`: สแกน secondary index; ภายใต้ `SERIALIZABLE` จะลงทะเบียน table-level predicate version ด้วย ช่วงคีย์จะแปลง endpoint แบบ `Included` / `Excluded` เป็นขอบเขตสแกนแบบ half-open
- `TableStore::put_row`, `insert`, `update`, `delete`: การเขียนและการรักษา secondary index; `put_row` ไม่รักษา index; `tier_policy` ปฏิเสธการเขียนคืน `Error::ReadOnlyTier` (`25006`); `insert` เพิ่ม `Assertion::NotExist` ให้กับ primary row key และ unique index key แบบ non-demoted `NULL`, การ insert ซ้ำจะถูก prewrite ปฏิเสธ; การลบและ update ใช้งานความยาว row เดิมที่อ่านมาแล้ว, การลบ decode เฉพาะ key กับ columns ที่ predicate ต้องการ; การลบ covering index ใช้ `IndexSpec::key_of` สร้าง key อย่างเดียว ดังนั้น column ใน `INCLUDE` ไม่ต้องเข้าสู่การลบ
- `TableStore::prepare_backfill`: สร้าง index spec ที่ใช้ซ้ำได้สำหรับ online index creation ให้ DDL backfill ใช้ต่อเป็นราย row
- `encode_row`, `decode_row`: Row v2 encode/decode; payload ตัด tag, `decode_row` คำนวณ CRC32 ใหม่ให้กับ raw payload ตาม spec ของ TiKV

### Transaction

- `SqlTxn::begin_mock`, `begin_tikv`: สร้าง transaction, `SqlTxnCfg` ระบุ isolation level, concurrency mode, `txn_source` และ timeout budget; `begin_mock` compile เฉพาะเมื่อเปิดฟีเจอร์ `mock`; build แบบ production ไม่ใส่ in-process simulated cluster โดยค่าเริ่มต้น
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: จุดอ่าน query overlay ก่อน แล้วค่อยอ่าน TiKV snapshot; `batch_get` ส่งเฉพาะคีย์ที่ไม่ hit overlay ไป snapshot batch read ครั้งเดียว; สแกนแบบเพจอ่านและรวมการเขียน local, local delete จะไม่ทำให้ผลลัพธ์น้อยกว่า `limit`; การสแกนช่วงหลัง pipeline flush คืนค่าว่าไม่รองรับ
- `SqlTxn::lock_key_li`, `get_for_update`: ล็อคตาม `LockStrength` กับ `LockWait`; `NoWait` คืน `55P03`, `SkipLocked` ข้ามคีย์ที่ชน
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: การเขียนและการ buffer ของ sub-transaction; base depth ไม่บันทึก undo log ของ overlay ชั้นบน, `RELEASE` กับ `ROLLBACK TO` ลาก sub-transaction log ออกตรงๆ และ merge เข้า parent layer ไม่ clone ทุกคีย์
- `SqlTxn::flush_chunk`: เปิดใช้งานการ flush แบบ pipeline เฉพาะเมื่อไม่มี pessimistic lock และไม่มี savepoint เท่านั้น; หลังการ flush จะปฏิเสธ `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: ก่อน commit จะดำเนินการตรวจสอบ SSI ส่วน rollback จะปล่อย lock ทั้งหมดทันที ใน TiKV จริงจะใช้ `RcCheckTs` ณ `start_ts` เพื่อตรวจจับการ commit ที่เกิดขึ้นพร้อมกันในครั้งเดียว โดยไม่ต้องขอ timestamp จาก PD เพิ่มเติม; ตัวจำลองจะค้นหาตารางเวอร์ชันภายในเครื่อง.
- `SqlTxn::attach_schema_validator`: เชื่อมต่อหลักฐาน lease ภายในเครื่องของโหนด; เมื่อ lease ยังไม่หมดอายุและเวอร์ชันตรงกัน การ commit จะข้ามการอ่านไดเรกทอรี แต่หาก lease หมดอายุหรือเวอร์ชันไม่ตรงกัน จะกลับไปใช้การตรวจสอบ directory fence ที่เป็นแหล่งอ้างอิง.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: บันทึก `UsageDelta` (ไบต์ของแถว, ไบต์ของอินเด็กซ์, จำนวนแถวที่เขียน) ตามระดับความลึกของ savepoint; `RELEASE` จะรวมค่า ส่วน `ROLLBACK TO` จะทิ้งค่า และจะรวมค่าใน `TxnOutcome.usage` เฉพาะตอน `COMMIT` เท่านั้น.

### สถานะและข้อผิดพลาด

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; หลังเกิดข้อผิดพลาดจะอนุญาตให้ทำได้เพียง rollback เท่านั้น โดยมีรหัสข้อผิดพลาด `25P02`.
- `Error::sqlstate`: `40001` serialization failure, `55P03` lock ไม่พร้อมใช้, `57014` statement timeout, `25P04` transaction timeout, `25P03` idle timeout ภายในทรานแซกชัน, `25006` read-only tier, `0A000` ไม่รองรับ; ข้อผิดพลาดของไดเรกทอรีและอินเด็กซ์ที่ถูกห่อจะยังคงใช้ SQLSTATE ของตนเอง และสอดคล้องกับ `to_pg_diag().sqlstate`.
