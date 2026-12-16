# anydb_pg_repl

การทำรีพลิเคชันเชิงตรรกะแบบสองทิศทางระหว่าง PostgreSQL 19 มาตรฐานและ TiKV

ทิศทางขาออกจะแปลง TiKV CDC เป็น `pgoutput` v1–v4 โดยรีพลิกา PostgreSQL 19 ที่ไม่ได้ดัดแปลงสามารถรัน `CREATE SUBSCRIPTION` กับ `anydb` ได้โดยตรง

ทิศทางขาเข้าจะบริโภค primary มาตรฐาน รักษาคอลัมน์ TOAST ที่ไม่เปลี่ยนแปลงไว้ และติดแท็กทุกการเขียนเพื่อป้องกันไม่ให้ outbound CDC ส่งการเขียนย้อนกลับไปยัง primary

## ขาออก

`LsnTsoCodec` จับคู่ committed timestamp ของ TiKV กับตำแหน่ง PostgreSQL สามตำแหน่ง:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

การจับคู่นี้ก่อให้เกิดลำดับรวมเหนือ 59 บิตต่ำของ TSO เมื่อเริ่มทำงาน `assert_commit_ts` จะปฏิเสธ timestamp ที่อยู่นอกหน้าต่าง

`PrimaryKeepalive.wal_end` ไม่เกิน `(min_unflushed_commit_ts - 1) << 1`; heartbeat จะไม่ยืนยันธุรกรรมที่ยังไม่ได้ส่งไปยังรีพลิกา

`ReplHandlerSpi` จัดการ `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` และ `START_REPLICATION ... LOGICAL` โดย `systemid` ถูกตั้งเป็น `hash64(pd_cluster_id, keyspace_id)` เพื่อไม่เปิดเผยตัวตนของ PD

อ็อปชัน `streaming`, `two_phase` และ `messages` บน `START_REPLICATION` จะถูกส่งผ่านตามตัวอักษรเข้าไปยัง `StreamSetup` และ publish stream โดย `streaming` ต้องการ `proto_version` ≥ 2 ส่วน `two_phase` ต้องการ ≥ 3 และต้องเปิด `two_phase` ไว้ตั้งแต่ตอนสร้าง slot มิฉะนั้นจะคืนค่าข้อผิดพลาดของโปรโตคอล

สถานะของ slot ถูกเขียนลงใน `SYS_REPL_SLOT`; lease epoch เพิ่มขึ้นแบบโมโนโทนิก การได้มา การยืนยัน และการปล่อย ล้วนเป็นการเขียนแบบ compare-and-put เทียบกับแถวที่อ่านไว้ก่อนหน้า ดังนั้น worker สองตัวจึงไม่สามารถชนะ epoch เดียวกันพร้อมกันได้; worker ที่ข้อมูลล้าสมัยจะได้รับ `LeaseFenced` และจะไม่เขียนทับตำแหน่งที่ยืนยันไปแล้ว `StandbyStatusUpdate` แต่ละครั้งจะเรียก `SetGCBarrier` ของ PD ด้วย `confirmed_commit_ts - 1` เพื่อติดตั้ง GC barrier ซึ่งระบุด้วย `anydb_ks{id}_slot_{id}` ที่มี keyspace นำหน้า

`SYS_REPL_SNAPSHOT` เก็บเรกคอร์ดระดับคลัสเตอร์ของ `SNAPSHOT 'export' | 'use' | 'nothing'` เพื่อให้ worker `tablesync` บน core ใดก็ได้สามารถอ่าน `snapshot_ts` เดียวกันได้ เมื่อส่งออก snapshot จะมีการลงทะเบียน service safe point ของ PD ด้วย เพื่อป้องกันไม่ให้ `COPY` เริ่มต้นถูก GC เก็บคืนก่อนที่จะเสร็จสิ้น

## เฟรม

`ResolvedHeap` รวมสตรีมข้อมูลเข้ากับอีเวนต์ `SYS_META_OBJ` / `SYS_DDL_JOB` เป็นลำดับเดียวโดยเรียงตาม `(commit_ts, start_ts)`

- Mode A `TRUNCATE` จะส่ง `Truncate ('T')` ตาม commit timestamp ของตัวเอง พร้อมบิตตัวเลือก `CASCADE` และ `RESTART IDENTITY` ของคำสั่ง ลงทะเบียน scope เก่าที่ถูกยกเลิก และระงับ key การลบแบบ deferred ของ `old_scope_id`
- ประเภทขยาย (`i8..u128`, `vector`) จะส่ง `Type ('Y')` ก่อน `Relation ('R')` แรกที่อ้างอิงถึงพวกนั้น
- `Relation` กำหนดเฉพาะ flag primary-key `0x01` เท่านั้น; `NOT NULL` และค่าเริ่มต้นจะถูกป้อนโดย catalog ของ replica
- เมื่อ `OldValue` พลาดใน cold-miss ระบบจะค้นที่ `commit_ts - 1`; หากยังไม่มีค่า จะขึ้น error—การอัปเดตจะไม่เคยถูกมองเป็นการแทรกข้อมูล
- บันทึก abort ของ v4 มีข้อมูล `abort_lsn` / `abort_time` ขนาด 24 ไบต์
- ธุรกรรมถูกส่งทีละแถว; คิวการส่งจะถูก flush ระหว่างแถว และสตรีมเดียวจะ buffer ไม่เกิน 64 MiB (`ReplConfig::max_buffer_len`)

## Inbound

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

`SslMode` รับค่า `disable`, `allow`, `prefer`, `require`, `verify-ca`, และ `verify-full`

`PgReplSubscriber` จะรัน `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `COPY` ครั้งแรก และ `START_REPLICATION ... (origin 'none', proto_version '4')` อย่างละตามลำดับ `applied_lsn` คือตำแหน่ง commit ล่าสุดที่ถูก persist ซึ่ง caller สามารถเก็บไว้แล้วส่งให้ `resume_from` หลัง reconnect

`InboundState` นำข้อความที่ได้รับไปใช้กับ `InboundSink` `Origin` บันทึกตำแหน่ง upstream ล่าสุดแล้วถูก consume; `Message` ถูก consume โดยไม่เปลี่ยน state; `BeginPrepare` เปิดธุรกรรมแบบสองเฟส และ `Prepare` ส่งต่อให้ `InboundSink::prepare` เมื่อพบคอลัมน์ `'u'` ระบบจะอ่านแถวปัจจุบันจาก TiKV ก่อนแล้วจึงเขียนค่าเดิมกลับ—จะไม่เขียนเป็น `NULL`

persistence hook ยังรับ `session_replication_role = replica` ด้วย; engine จะประทับตราทุกธุรกรรมด้วย `REPL_INBOUND_SOURCE = 1` ซึ่งเมื่อรวมกับ outbound `filter_loop` จะสร้างวงจร zero-loop ทวิภาค

## ขอบเขต Backend

`ReplBackend` คือสัญญา storage เพียงอย่างเดียว; เลเยอร์ deployment จะ implement ด้วย keyspace client, catalog cache และ PD client โดย `pg/repl` อยู่ภายใต้ `pg/server` และพึ่งพาเฉพาะ `pg/spi` เท่านั้น

`PgReplService` implement `ReplHandlerSpi` ฝั่งเซิร์ฟเวอร์เป็นผู้ถือครองการเชื่อมต่อ ซึ่งผสมผสานและนำทางคำสั่ง SQL และคำสั่ง replication ตามข้อกำหนด `tablesync` ของ PostgreSQL 19

## ข้อจำกัด

- ปฏิเสธคำสั่ง physical replication (`BASE_BACKUP`, `UPLOAD_MANIFEST`)
- คำสั่ง `DELETE` บนตารางที่มี `REPLICA IDENTITY NOTHING` จะถูกปฏิเสธ: `pgoutput` ไม่สามารถส่ง key tuple ได้
- `prefer` จะพยายามเชื่อมต่อด้วย TLS ก่อนและ fallback ไป plaintext เฉพาะเมื่อเซิร์ฟเวอร์ปฏิเสธการ upgrade; `allow` จะพยายาม plaintext ก่อนแล้ว retry ด้วย TLS เมื่อเซิร์ฟเวอร์ปฏิเสธ plaintext ความล้มเหลวในการยืนยันตัวตนจะไม่ retry ใหม่
- engine แยกส่วนออกจาก backend การทดสอบ end-to-end ของ TiKV adapter ร่วมกับ PostgreSQL 19 container จัดอยู่ในชั้น deployment และ integration
