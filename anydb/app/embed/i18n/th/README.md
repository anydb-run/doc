# anydb

`anydb` เป็น crate ของเอนจินฝังตัวใน anydb: จัดประกอบ "คอร์ Infra/CDC/GC หนึ่งตัว + คอร์ SQL worker N ตัว" ในโปรเซส เรียกใช้แคทาล็อก ตัวดำเนินการ และ TiKV client โดยตรง ข้ามการ encode/decode ของ PostgreSQL Wire

แก้ปัญหาสองประเภท:

- แอปพลิเคชันหรือการทดสอบจำเป็นต้องรันเอนจิน SQL พหุผู้เช่า (multi-tenant) ที่แท้จริงในโปรเซสเดียวกัน โดยไม่ต้องรับภาระด้านเครือข่ายหรือโปรโตคอล;
- `anydbd` daemon ต้องการรันไทม์เบสที่นำกลับมาใช้ใหม่ได้: การเลือกรคอร์ การ bind การแพร่ invalidate ข้ามคอร์ การรวบรวม billing และ graceful shutdown ทั้งหมดรวมอยู่ที่จุดนี้

## เริ่มต้นเร็ว

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // เพิ่มคอร์ Infra 1 ตัว รวม 3 คอร์
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` มีสล็อตอินสแตนซ์เพียงหนึ่งช่องต่อเธรด; การสร้างซ้ำจะคืนกลับ `Error::DuplicateInstance` และจะสร้างใหม่ได้ก็ต่อเมื่ออินสแตนซ์แรกถูกปล่อยแล้ว

## ประเภทแกนหลัก

- `AnyDbInstance`: เป็นเจ้าของคอร์ Infra และคอร์ worker `worker_core_cnt` ตัว; รับผิดชอบการเลือกรคอร์ การแพร่ CDC invalidate แบบเรียงลำดับ billing และคิวควบคุม
- `SessionHandle`: แฮนเดิล SQL ฝังตัว `!Send` ที่ผูกกับ Reactor ปัจจุบัน; คำสั่งดำเนินการผ่าน `anydb_parser -> anydb_plan -> anydb_exec`; ตารางเสมือนถูกสังเคราะห์โดย `anydb_sysview` และ `EXPLAIN` ถูกเรนเดอร์โดย `anydb_gen` รองรับ JOIN หลายตาราง `WHERE` การ aggregating window functions `ORDER BY` `MERGE` `COPY ... TO` `UPDATE` `DELETE` `ON CONFLICT` transac-tion แบบชัดเจน และพารามิเตอร์ extended protocol
- `PgOrgAuth`: การ resolve login และการเข้าใช้การเชื่อมต่อแบบอิง `OrgPlane` จัดเส้นทางตามลำดับ TLS SNI พารามิเตอร์ `org` `user@org` และ tenant เริ่มต้น และบังคับใช้ขีดจำกัดการเชื่อมต่อในระดับ tenant/ฐานข้อมูล/บทบาทผ่าน `SYS_CONN_LEASE`
- `EmbedSqlSession`: implement `SqlSessionSpi` ทำให้ `pg/server` ขับเคลื่อนการเชื่อมต่อผ่าน PG Wire โดยตรงได้
- `EmbedReplBackend`: implement `ReplBackend` ใน `pg/repl`; slot และ snapshot watermark ใช้ optimistic Percolator transac-tion เพื่อ CAS แบบอะตอมิก และสตรีมการเปลี่ยนแปลงมีแหล่งจาก CDC ของ key space เดียวกัน
- `UsageFlushMsg`: สไลซ์ billing แบบ `Copy` ที่ส่งจากคอร์ worker ไปยังคอร์ Infra ผ่าน `hio::chan`

## ฟีเจอร์สวิตช์

ฟีเจอร์ `pg` เปิดใช้งานโซ่การดำเนินการ SQL แบบครบถ้วน Tier-2 full-text search และฟีเจอร์การ partition พร้อมนำเข้า dependencies เช่น `sql/*` `anydb_fts` และ `anydb_partition`; ส่วน `mariadb` `oracle` และ `valkey` ปัจจุบันลงทะเบียนเพียง descriptor ของ `EngineModuleSpi` ของแต่ละตัวเท่านั้น ไม่ดึง SQL stack เข้ามา

เมื่อต้องการเฉพาะเอนจินที่ไม่ใช่ PostgreSQL ให้ใช้ `--no-default-features --features valkey` (หรือ `mariadb` `oracle`): ชั้นฝังตัวจะ expose เพียง configuration module descriptor runtime metrics และ billing slice ส่วนชนิด SQL เช่น `AnyDbInstance` และ `EmbedSqlSession` จะไม่ถูก compile

## การกำหนดค่า

`AnyDbConfig` ครอบคลุม key space การเลือกรคอร์ worker memory การ tune TiKV 9 gRPC compression AutoID cache TLS billing flush และ cold store placeholder เมื่อ `pd_endpoint_li` ว่าง จะใช้คลัสเตอร์จำลองแบบ deterministic ในโปรเซส; เมื่อไม่ว่าง จะ connect PD resolve หรือสร้าง key space discover storage node และ establish TiKV client ที่แท้จริง

`tls_mode_explicit` บันทึกว่า mode ดังกล่าวถูกระบุโดย operator แบบชัดเจนหรือไม่: เมื่อ certificate มีอยู่ เฉพาะ mode ที่ถูก infer จะถูก promote เป็น `allow` ส่วน `disabled` ที่ระบุชัดเจนจะคงไว้; `auto_create_keyspace` ควบคุมว่าจะ auto-create key space เมื่อไม่มีหรือไม่

ข้อจำกัด key:

- `default_org_timeout` เป็นเพียง template เมื่อสร้าง `CREATE ORG`; ค่าเริ่มต้น `0` หมายถึงไม่จำกัด ใน runtime ไม่มี hard cap ของ timeout ทั่วโลก
- timeout ของ session ถูกกำหนดโดยค่าที่ไม่เป็นศูนย์ที่ต่ำที่สุดจากระดับ organization database role และ session; `SET ... = 0` หรือค่าที่สูงเกินไม่สามารถ override ขีดจำกัดระดับบนที่ไม่เป็นศูนย์ได้
- ค่าเริ่มต้นของ `autoid`: `max_entry = 65536` `ttl_ms = 60000` `min_step = 8` `max_step = 32768` `max_step_i32 = 4096`.
- `cold_store` มีค่าเริ่มต้นเป็น `None`.

## หลักการปฏิบัติการของคำสั่ง (Statement Execution Semantics)

- `SimpleQuery` สามารถประกอบด้วยหลายคำสั่ง: `execute_simple` ดำเนินการคำสั่งทีละตัวตามขอบเขตที่ parser ให้ คืนผลลัพธ์ของแต่ละคำสั่ง และหยุดที่จุดล้มเหลวแรก; การล้มเหลวภายใน transac-tion แบบชัดเจนจะ rollback transac-tion ปัจจุบันและเข้าสู่สถานะ `Failed`; `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` รักษา savepoint depth ภายใน transac-tion ปัจจุบัน; การใช้งานนอก transac-tion จะคืน `25P01`; `BEGIN ISOLATION LEVEL ...` เปิด transac-tion ที่ isolation level ที่ร้องขอ; write anomaly ใน transac-tion แบบ serializable จะถูกปฏิเสธในขณะ commit ผ่าน predicate validation และคืน `40001`
- Portal ที่รออยู่จะ materialize และ cache ทุกแถวเมื่อ `Execute` ครั้งแรก; `Execute` ถัดไปจะ slice ผลลัพธ์ตาม offset เท่านั้น ไม่ replay DML; timeout ถูกตรวจสอบก่อน bind
- Data-modifying CTE จะดำเนินการ `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` ก่อน materialize แถวที่คืนกลับเป็น VALUES relation แล้วจึงดำเนินการคำสั่งหลัก; modifying CTE ที่ไม่มี `RETURNING` ไม่รองรับ; ใน implicit transac-tion คำสั่งทั้งหมดจะ commit ใน transac-tion เดียวกัน
- เคอร์เซอร์ SQL จะถูก materialize ภายในธุรกรรมผ่าน `DECLARE ... CURSOR FOR`。`FETCH`/`MOVE` รองรับ `NEXT`、`PRIOR`、`FIRST`、`LAST`、`ALL`、`FORWARD` และ `BACKWARD`。`CLOSE` ปิดเคอร์เซอร์ตัวเดียวหรือทั้งหมด。เคอร์เซอร์แบบไม่ถือครองจะปิดเมื่อ commit หรือ rollback。`WITH HOLD` คืนค่า `0A000`。
- แทมป์สแตมป์ของคำสั่ง (เช่น `now()` และ `current_timestamp`) จะคงที่ระหว่างทุกแถวและทุกนิพจน์ภายในคำสั่งเดียวกัน。
- DML ที่ไม่มี `RETURNING` ยังคงสร้าง `INSERT 0 N`、`UPDATE N` และ `DELETE N` ตามจำนวนแถวที่ได้รับผลกระทบจริง。
- `ON CONFLICT DO UPDATE` จะเขียนทับเฉพาะคอลัมน์ในลูกجملة `SET` ด้วยค่าจากแถวที่ขัดแย้งเท่านั้น。คอลัมน์ใน `EXCLUDED` และคอลัมน์ของตารางเป้าหมายสามารถมีส่วนร่วมในการคำนวณนิพจน์ได้。เมื่อเปิดใช้งาน `anydb.on_conflict_defer_autoid` ระบบจะตรวจสอบการขัดแย้งของ primary key และ unique index ก่อนจึงจัดสรร AutoID。หากการเขียนล้มเหลว การจัดสรร AutoID ครั้งสุดท้ายจะถูก rollback。การพบเป้าหมายที่ขัดแย้งครั้งที่สองภายในคำสั่งเดียวกันจะคืนค่า `21000`。`DO UPDATE`、`DO SELECT` และ `MERGE` แต่ละคำสั่งมีข้อความแสดงข้อผิดพลาดดั้งเดิมของ PostgreSQL。

## ความสามารถระดับรอง

`SessionHandle` จะประมวลผลกลุ่มคำสั่งส่วนขยายก่อนขั้นตอนการวางแผน：

- `DO $$ ... $$`、`CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`、`DROP [FUNCTION|PROCEDURE] [IF EXISTS]`、`CALL` และ `SELECT func()` ที่ไม่มีพารามิเตอร์ จะถูกคอมไพล์และดำเนินการโดย `anydb_plpgsql`。โฮสต์ปัจจุบันดำเนินการเฉพาะ control flow、การกำหนดค่า、`RAISE` และนิพจน์เท่านั้น。SQL ที่ฝังอยู่ในร่างฟังก์ชันจะคืนค่า `0A000`。
- `CREATE TRIGGER`/`DROP TRIGGER` จะลงทะเบียน descriptor สำหรับ `anydb_trigger`。ก่อนและหลัง `INSERT`/`UPDATE`/`DELETE` ทริกเกอร์ระดับคำสั่งแบบ `BEFORE`/`AFTER` จะถูกเรียกใช้หนึ่งครั้งต่อเหตุการณ์。โพรโทคอลการสอบถามแบบง่ายและโพรโทคอลการสอบถามแบบขยายใช้เส้นทางทริกเกอร์เดียวกัน。ทริกเกอร์ระดับแถวและทริกเกอร์ตารางชั่วคราวยังต้องอาศัยการสนับสนุน row pipeline จากตัวดำเนินการ。
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` จะสร้างไดเรกทอรี `anydb_partition`。`partition_for(table, key)` คืนค่าพาร์ติชันทางกายภาพที่ตรงกัน。
- `to_tsvector(...) @@ to_tsquery(...)` จะถูกประเมินค่าโดยตรงโดย `anydb_fts`。พารามิเตอร์จะถูกแยกด้วยจุลภาคที่ระดับบนที่สุด โดยจุลภาคภายในสตริงจะไม่ถูกแยก。`LISTEN`/`UNLISTEN`/`NOTIFY` จะถูกกระจายผ่านตารางรับฟังเซสชันของเอนจิน。`take_notification_li()` จะดึงและส่งมอบการแจ้งเตือน。`NOTIFY` จะส่งมอบเฉพาะเมื่อธุรกรรม commit เท่านั้น。เมื่อ rollback หรือคำสั่งล้มเหลว รายการที่รอการดำเนินการจะถูกทิ้ง。`rls_visible(table, cmd, ...)` ใช้ `RlsPolicy`/`RlsPlan` เพื่อตัดสินว่าแถวใดมองเห็นได้หรือไม่。

## โทโพโลยีและการปิดระบบ

`new()` เลือกคอร์ผ่าน `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` เมื่อ `pin_cpu_li` ไม่ว่าง ให้ใช้ `Placement::PinList` หากการผูก CPU ในคอนเทนเนอร์ที่มีข้อจำกัดถูกปฏิเสธ ให้คงคอร์ที่เลือกไว้และบันทึก log คำเตือนที่ชัดเจน

`run_topology()` ใช้ `hio::run_each` เริ่มเธรดที่ผูกจำนวน `N + 1` เธรด แต่ละเธรดเรียกใช้ `pin_verify` ภายใน คอร์อินฟราเก็บรวบรวม `CoreState` จากคอร์ทำงานทั้งหมด ส่งจุดรับที่แยกจาก `ChangeWatcher` ให้คอร์ทำงานที่เกี่ยวข้อง เสร็จสิ้นการแบ่งสไลด์บิลลิ่ง และผลักดันจุดปลอดภัย GC บนคลัสเตอร์จริง แต่ละคอร์ทำงานสร้างเอนจินของตัวเองและทำงานลูปทำงานที่ผู้เรียกให้มา

คอร์อินฟราผูกขาด CDC pipeline ของไดเรกทอรีแบบลำดับ การประสาน GC และการตัดบิลลิ่ง คอร์ทำงานไม่แบ่งปันสถานะธุรกิจที่เขียนร่วมกัน `CdcPipeline` โปรเจกต์การเปลี่ยนแปลงที่ commit แล้วเป็น entries `InvalidationKey` แบบกระชับ `ChangeWatcher` ส่ง entries ตามลำดับ commit ให้ handler การ invalidation ของไดเรกทอรี องค์กร AutoID และพาร์ติชันของคอร์ทำงานแต่ละตัว เมื่อวงแหวนคิวของคอร์ทำงานตัวหนึ่งเต็ม การอัปเดตจะถูกรวมเป็นการแจ้งเตือน invalidation แบบเต็มรูปแบบครั้งเดียว และจะส่งมอบภายหลังกู้คืน ไม่หายไปอย่างเงียบๆ การประกอบแบบฝังตัว single-thread และ `run_topology` ใช้ปลายทาง `ChangeWatcher` เดียวกัน

ซิงเกิลตันสล็อตเป็น atomic flag ระดับกระบวนการ เมื่อสร้างอินสแตนซ์ตัวที่สองในกระบวนการเดียวกัน จะคืนค่า `Error::DuplicateInstance` เมื่ออินสแตนซ์แรกถูกปล่อย flag นั้นจะถูกลบออกตาม `shutdown()` หยุดรับงานและปล่อย flag ไม่เหลือ handle ค้าง
