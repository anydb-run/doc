# anydb_pg_repl

การจำลองเชิงตรรกะสองทิศทางระหว่าง PostgreSQL 19 มาตรฐานกับ TiKV

ทิศทางขาออกจะแปลง TiKV CDC เป็น `pgoutput` v1–v4 โดย PostgreSQL 19 ฝั่ง standby ที่ไม่ได้รับการแก้ไขสามารถใช้ `CREATE SUBSCRIPTION` กับ `anydb` ได้โดยตรง

ทิศทางขาเข้าจะอ่านข้อมูลจาก primary มาตรฐาน โดยคงคอลัมน์ TOAST ที่ไม่เปลี่ยนแปลงไว้ และติดแท็กให้กับทุกการเขียน เพื่อป้องกันไม่ให้ CDC ขาออกส่งการเขียนกลับไปยัง primary

## ขาออก

`LsnTsoCodec` จะแมป timestamp ที่ TiKV commit ไปยังตำแหน่ง PostgreSQL สามตำแหน่ง:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

การแมปนี้สร้างลำดับรวมบน 59 บิตล่างของ TSO เมื่อเริ่มทำงานจะใช้ `assert_commit_ts` เพื่อปฏิเสธ timestamp ที่อยู่นอกช่วงเวลาที่กำหนด

`PrimaryKeepalive.wal_end` จะไม่เกิน `(min_unflushed_commit_ts - 1) << 1` และ heartbeat จะไม่ยืนยันธุรกรรมที่ยังส่งไปยัง standby ไม่สำเร็จ

`ReplHandlerSpi` จัดการ `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` และ `START_REPLICATION ... LOGICAL` โดย `systemid` จะใช้ `hash64(pd_cluster_id, keyspace_id)` และไม่เปิดเผยตัวระบุของ PD

ตัวเลือก `streaming`, `two_phase` และ `messages` ของ `START_REPLICATION` จะถูกส่งต่อไปยัง `StreamSetup` และ publish stream ตามเดิม ตัวเลือก `streaming` ต้องการ `proto_version` อย่างน้อย 2 ส่วน `two_phase` ต้องการอย่างน้อย 3 และ slot ต้องเปิดใช้งาน `two_phase` ตอนสร้าง มิฉะนั้นจะคืนค่าข้อผิดพลาดของโปรโตคอล

สถานะของ slot จะถูกเขียนลงใน `SYS_REPL_SLOT` โดย epoch ของ lease จะเพิ่มขึ้นอย่างต่อเนื่อง ทั้งการรับ การยืนยัน และการปล่อยล้วนเป็นการเขียนแบบ compare-and-put กับแถวที่อ่านแล้ว ดังนั้น worker สองตัวจึงไม่สามารถชนะ epoch เดียวกันพร้อมกันได้ worker ตัวเก่าจะได้รับ `LeaseFenced` และจะไม่เขียนทับตำแหน่งที่ยืนยันแล้ว ทุกครั้งที่มี `StandbyStatusUpdate` จะเรียก PD `SetGCBarrier` ด้วย `confirmed_commit_ts - 1` เพื่อติดตั้ง GC Barrier โดยใช้ชื่อที่มี prefix เป็น keyspace คือ `anydb_ks{id}_slot_{id}`

`SYS_REPL_SNAPSHOT` บันทึกสถานะ `SNAPSHOT 'export' | 'use' | 'nothing'` ในระดับคลัสเตอร์ ทำให้ `tablesync` worker บน core ใดก็ตามสามารถอ่าน `snapshot_ts` เดียวกันได้ ขณะส่งออก snapshot ยังมีการลงทะเบียนจุดปลอดภัยของบริการ PD เพื่อป้องกันไม่ให้ข้อมูลถูก GC ก่อนที่ `COPY` เริ่มต้นจะเสร็จสิ้น

## เฟรม

`ResolvedHeap` จะรวม data stream กับเหตุการณ์ `SYS_META_OBJ` / `SYS_DDL_JOB` ให้เป็นลำดับเดียวตาม `(commit_ts, start_ts)`

- ในโหมด A คำสั่ง `TRUNCATE` จะส่ง `Truncate ('T')` ณ timestamp ที่ตัวเอง commit พร้อมระบุบิตของตัวเลือก `CASCADE` และ `RESTART IDENTITY` ของคำสั่งนั้น ลงทะเบียนขอบเขตเก่าที่เลิกใช้งาน และบล็อกคีย์ที่ถูกลบแบบล่าช้าของ `old_scope_id`
- ประเภทข้อมูลส่วนขยาย (`i8..u128`, `vector`) จะส่ง `Type ('Y')` ก่อนที่จะมี `Relation ('R')` ตัวแรกที่อ้างอิงถึงประเภทนั้น
- `Relation` จะตั้งค่าแฟล็ก primary key เป็น `0x01` เท่านั้น ส่วน `NOT NULL` และค่าเริ่มต้นจะถูกกำหนดโดยไดเรกทอรีของฝั่ง standby
- สำหรับ `OldValue` ที่ขาดหายไปใน cold start จะมีการค้นหาย้อนกลับที่ `commit_ts - 1` หากยังไม่พบจะเกิดข้อผิดพลาด และจะไม่ถือว่าการอัปเดตเป็นการแทรกข้อมูลโดยเด็ดขาด
- บันทึกการยกเลิกของ v4 จะมี `abort_lsn` / `abort_time` ขนาด 24 ไบต์
- ธุรกรรมจะถูกสร้างทีละแถว และระหว่างแถวจะมีการล้างคิวการส่งข้อมูล โดย stream เดียวจะบัฟเฟอร์ได้สูงสุด 64 MiB (`ReplConfig::max_buffer_len`)

## ขาเข้า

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

`SslMode` รองรับ `disable`, `allow`, `prefer`, `require`, `verify-ca` และ `verify-full`

`PgReplSubscriber` จะดำเนินการตามลำดับ ได้แก่ `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `COPY` เริ่มต้น และ `START_REPLICATION ... (origin 'none', proto_version '4')` โดย `applied_lsn` จะระบุตำแหน่ง commit ล่าสุดที่ลงดิสก์แล้ว ผู้เรียกสามารถบันทึกค่านี้ไว้และส่งต่อไปยัง `resume_from` เมื่อเชื่อมต่อใหม่

`InboundState` จะนำข้อความที่ได้รับไปประยุกต์ใช้กับ `InboundSink` โดย `Origin` จะบันทึกตำแหน่งล่าสุดของแหล่งข้อมูล upstream และทำการ consume ส่วน `Message` จะถูก consume แต่ไม่เปลี่ยนสถานะ `BeginPrepare` จะเปิดธุรกรรมแบบสองเฟส จากนั้น `Prepare` จะส่งต่อไปยัง `InboundSink::prepare` เมื่อพบคอลัมน์ `'u'` จะอ่านแถวปัจจุบันจาก TiKV ก่อน แล้วจึงเขียนค่าเดิมกลับ โดยจะไม่เขียนเป็น `NULL` เด็ดขาด

เมื่อ hook ที่ลงดิสก์ได้รับ `session_replication_role = replica` พร้อมกัน engine จะติดแท็ก `REPL_INBOUND_SOURCE = 1` ให้กับทุกธุรกรรม ซึ่งทำงานร่วมกับ `filter_loop` ขาออกเพื่อสร้างวงจรปิดสองทิศทางที่ไม่มีการวนกลับ

## ขอบเขตส่วนหลังบ้าน

`ReplBackend` เป็นสัญญาของ storage เพียงหนึ่งเดียว ชั้นการปรับใช้จะใช้ keyspace client, แคชไดเรกทอรี และ PD client เพื่อสร้างส่วนนี้ขึ้นมา ส่วน `pg/repl` อยู่ภายใต้ `pg/server` และพึ่งพาเพียง `pg/spi` เท่านั้น

`PgReplService` จะ implement `ReplHandlerSpi` โดยคอนเนกชันยังคงถูกถือโดยเซิร์ฟเวอร์ ซึ่งจะทำหน้าที่ผสมผสานการส่ง SQL และคำสั่ง replication ตามที่ PostgreSQL 19 `tablesync` กำหนด

## ข้อจำกัด

- ปฏิเสธคำสั่งคัดลอกข้อมูลเชิงกายภาพ (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- คำสั่ง `DELETE` บนตารางที่ใช้ `REPLICA IDENTITY NOTHING` จะถูกปฏิเสธ: `pgoutput` ไม่สามารถระบุคีย์ทูเพิลได้.
- โหมด `prefer` จะใช้ TLS ก่อน และจะกลับไปใช้ข้อความธรรมดาเฉพาะเมื่อเซิร์ฟเวอร์ปฏิเสธการอัปเกรด ส่วนโหมด `allow` จะเริ่มจากข้อความธรรมดาก่อน หากเซิร์ฟเวอร์ปฏิเสธข้อความธรรมดาจะลองใช้ TLS อีกครั้ง การยืนยันตัวตนล้มเหลวจะไม่ลองใหม่.
- แยกส่วนเอนจินออกจากส่วนหลังบ้าน การทดสอบแบบครบวงจร (end-to-end) ระหว่างตัวปรับ TiKV และคอนเทนเนอร์ PostgreSQL 19 จัดอยู่ในชั้นการปรับใช้และการผสานรวม.
