# anydb

`anydb` คือ crate เอนจินแบบฝังสำหรับ anydb: ประกอบ "แกน Infra/CDC/GC หนึ่งแกน + แกน SQL worker N แกน" ไว้ในกระบวนการเดียวกัน โดยเรียกใช้ catalog, executor และ TiKV client โดยตรง ข้ามการเข้ารหัส/ถอดรหัส PostgreSQL Wire

แก้ปัญหาสองประเภท:

- แอปพลิเคชันหรือการทดสอบต้องรันเอนจิน SQL หลายองค์กรจริงในกระบวนการเดียวกันโดยไม่เกิด overhead ด้านเครือข่ายหรือโปรโตคอล;
- เดมอน `anydbd` ต้องการโครงสร้าง runtime ที่นำกลับมาใช้ใหม่ได้: การเลือกแกน การผูก การกระจาย invalidate ข้ามแกน การรวมยอดบิลลิ่ง และการปิดระบบอย่างนุ่มนวล ล้วนถูกจัดรวมที่นี่

## เริ่มต้นอย่างรวดเร็ว

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // เพิ่ม Infra core 1 แกน รวมเป็น 3 แกน
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` มีสล็อตอินสแตนซ์เพียงหนึ่งเดียวต่อเธรด การสร้างซ้ำจะคืนค่า `Error::DuplicateInstance`; สามารถสร้างอินสแตนซ์ใหม่ได้หลังจากอินสแตนซ์แรกถูกทำลายแล้ว

## ประเภทแกนหลัก

- `AnyDbInstance`: เป็นเจ้าของ Infra core และ worker core จำนวน `worker_core_cnt` แกน; รับผิดชอบการเลือกแกน การกระจาย invalidate CDC แบบเรียงลำดับ การบิลลิ่ง และคิวควบคุม
- `SessionHandle`: แฮนเดิล SQL แบบฝังที่ `!Send` ผูกกับ reactor ปัจจุบัน คำสั่งถูกดำเนินการผ่าน `anydb_parser -> anydb_plan -> anydb_exec`; ตารางเสมือนถูกสังเคราะห์โดย `anydb_sysview` และ `EXPLAIN` ถูกเรนเดอร์โดย `anydb_gen` รองรับ multi-table JOIN, `WHERE`, การรวมผล, ฟังก์ชัน window, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, ธุรกรรมแบบชัดแจ้ง และพารามิเตอร์โปรโตคอลแบบขยาย
- `PgOrgAuth`: การระบุตัวตนการเข้าสู่ระบบและการอนุญาตการเชื่อมต่อโดยอิงจาก `OrgPlane` กำหนดเส้นทางตามลำดับ TLS SNI, พารามิเตอร์ `org`, `user@org` และ org เริ่มต้น พร้อมบังคับใช้ขีดจำกัดการเชื่อมต่อในระดับ org/database/role ผ่าน `SYS_CONN_LEASE`
- `EmbedSqlSession`: ใช้งาน `SqlSessionSpi` ทำให้ `pg/server` สามารถขับเคลื่อนโดยตรงผ่านการเชื่อมต่อ PG Wire
- `EmbedReplBackend`: ใช้งาน `ReplBackend` จาก `pg/repl`; สล็อตและ watermark ของ snapshot ใช้ธุรกรรม Percolator แบบ optimistic สำหรับการเปรียบเทียบและใส่แบบอะตอมมิก โดยมีสตรีมการเปลี่ยนแปลงมาจาก CDC ของ keyspace เดียวกัน
- `UsageFlushMsg`: สไลซ์บิลลิ่งแบบ `Copy` ที่ส่งจาก worker cores ไปยัง Infra core ผ่าน `hio::chan`

## คุณสมบัติเกต (Feature Gates)

คุณสมบัติ `pg` จะเปิดใช้งานห่วงโซ่การประมวลผล SQL แบบเต็มรูปแบบ, Tier-2, การค้นหาข้อความเต็ม (full-text search) และความสามารถในการแบ่งส่วนข้อมูล (partitioning) พร้อมทั้งดึงส่วนที่ต้องพึ่งพา (dependencies) เช่น `sql/*`, `anydb_fts` และ `anydb_partition` เข้ามาด้วย ขณะที่ `mariadb`, `oracle` และ `valkey` ในปัจจุบันจะลงทะเบียนเพียงตัวอธิบาย `EngineModuleSpi` ของตนเท่านั้น โดยไม่ได้ดึงสแต็ก SQL เข้ามาด้วย

เมื่อต้องการเพียงเอนจินที่ไม่ใช่ PostgreSQL ให้ใช้ `--no-default-features --features valkey` (หรือ `mariadb`, `oracle`): ในกรณีนี้ ชั้นที่ฝังตัว (embedded layer) จะเปิดให้ใช้งานเพียงการกำหนดค่า, ตัวอธิบายโมดูล, ตัวชี้วัดขณะทำงาน (runtime metrics) และส่วนแบ่งการเรียกเก็บเงิน (billing slices) เท่านั้น ขณะที่ประเภทข้อมูล SQL เช่น `AnyDbInstance` และ `EmbedSqlSession` จะไม่ถูกรวมอยู่ในการคอมไพล์

## การกำหนดค่า

`AnyDbConfig` ครอบคลุมคีย์สเปซ (keyspace), การเลือกคอร์ (core selection), work_mem, การปรับแต่ง TiKV 9, การบีบอัด gRPC, แคช AutoID, TLS, การ flush การเรียกเก็บเงิน และตัวยึดตำแหน่งสำหรับชั้นข้อมูลเย็น (cold-tier) เมื่อ `pd_endpoint_li` ว่างเปล่า จะใช้คลัสเตอร์จำลองที่กำหนดได้ (in-process deterministic mock cluster) แต่เมื่อมีค่า จะเชื่อมต่อกับ PD, แก้ไขหรือสร้างคีย์สเปซ, ค้นหาสโตร์ (stores) และสร้างไคลเอนต์ TiKV ที่ใช้งานจริง

`tls_mode_explicit` จะบันทึกว่าโหมดดังกล่าวถูกระบุโดยผู้ปฏิบัติการ (operator) อย่างชัดเจนหรือไม่: เฉพาะโหมดที่ระบบคาดเดาขึ้น (inferred mode) เท่านั้นที่จะถูกเลื่อนสถานะเป็น `allow` เมื่อมีใบรับรอง (certificates) พร้อมใช้งาน ขณะที่ค่า `disabled` ที่ระบุไว้อย่างชัดเจนจะยังคงไม่เปลี่ยนแปลง `auto_create_keyspace` ควบคุมว่าจะให้สร้างคีย์สเปซหรือไม่เมื่อไม่มีอยู่

ข้อจำกัดของคีย์:

- `default_org_timeout` เป็นเพียงเทมเพลตสำหรับการสร้าง `CREATE ORG` เท่านั้น ค่าเริ่มต้น `0` หมายถึงไม่มีขีดจำกัด และไม่มีการกำหนดเพดานเวลาหมดอายุสูงสุดแบบสากล (global timeout hard cap) ขณะทำงาน
- เวลาหมดอายุของเซสชัน (Session timeout) จะถูกกำหนดโดยค่าต่ำสุดที่ไม่ใช่ศูนย์จากทุกระดับ ได้แก่ ระดับองค์กร (org), ฐานข้อมูล (database), บทบาท (role) และเซสชัน (session) การใช้ `SET ... = 0` หรือค่าที่สูงเกินไปไม่สามารถเขียนทับขีดจำกัดของระดับที่สูงกว่าซึ่งมีค่าไม่ใช่ศูนย์ได้
- ค่าเริ่มต้นของ `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`
- `cold_store` มีค่าเริ่มต้นเป็น `None`

## หลักการปฏิบัติการของคำสั่ง (Statement Execution Semantics)

- `SimpleQuery` อาจประกอบด้วยหลายคำสั่ง: `execute_simple` จะดำเนินการคำสั่งทีละคำสั่งตามขอบเขตที่กำหนดโดย parser คืนค่าผลลัพธ์ของแต่ละคำสั่ง และหยุดเมื่อพบข้อผิดพลาดแรก หากมีข้อผิดพลาดภายใน explicit transaction จะ roll back transaction ปัจจุบันและเปลี่ยนเข้าสู่สถานะ `Failed` `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` จะรักษาระดับความลึกของ savepoint ภายใน transaction ปัจจุบัน การใช้อยู่นอก transaction จะคืนค่า `25P01` `BEGIN ISOLATION LEVEL ...` จะเริ่ม transaction ที่ isolation level ที่ระบุ write-skew ใน serializable transaction จะถูกปฏิเสธในขณะ commit โดย predicate validation และคืนค่า `40001`
- Portal ที่ยังอยู่ในสถานะ pending จะ materialize และ cache แถวทั้งหมดใน `Execute` ครั้งแรก การเรียก `Execute` ถัดไปจะตัดส่วนตาม offset เท่านั้นและจะไม่ replay DML ใหม่ Timeouts จะถูกตรวจสอบก่อนการ bind
- Data-modifying CTE จะดำเนินการ `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` ก่อน จากนั้น materialize แถวที่คืนค่ากลับมาเป็น `VALUES` relation แล้วจึงดำเนินการคำสั่งหลัก modifying CTE โดยไม่มี `RETURNING` ไม่ได้รับการสนับสนุน ในกรณี implicit transaction คำสั่งทั้งหมดจะ commit ใน transaction เดียวกัน
- SQL cursor จะถูก materialize ภายใน transaction ผ่าน `DECLARE ... CURSOR FOR` `FETCH`/`MOVE` รองรับ `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` และ `BACKWARD` `CLOSE` ปิด cursor หนึ่งตัวหรือทุก cursor Cursor ที่ไม่ได้ hold จะถูกปิดเมื่อ commit หรือ rollback `WITH HOLD` จะคืนค่า `0A000`
- Statement timestamps เช่น `now()` และ `current_timestamp` จะคงที่ตลอดทุกแถวและทุก expression ภายในคำสั่งเดียวกัน
- DML ที่ไม่มี `RETURNING` ยังคงสร้าง `INSERT 0 N`, `UPDATE N`, และ `DELETE N` ตามจำนวนแถวที่ถูกกระทบจริง
- `ON CONFLICT DO UPDATE` จะ override เฉพาะคอลัมน์ `SET` จากแถวที่ขัดแย้ง ทั้งคอลัมน์ `EXCLUDED` และคอลัมน์ของตารางเป้าหมายสามารถมีส่วนร่วมใน expression ได้ เมื่อ `anydb.on_conflict_defer_autoid` ถูกเปิดอยู่ การขัดแย้งของ primary-key และ unique-index จะถูกตรวจพบก่อนที่ AutoID จะถูกกำหนด หากการเขียนล้มเหลวจะ roll back การกำหนด AutoID ครั้งสุดท้าย การชนกับ conflict target เดียวกันครั้งที่สองภายในคำสั่งเดียวกันจะคืนค่า `21000` `DO UPDATE`, `DO SELECT`, และ `MERGE` แต่ละตัวมีข้อความ error เฉพาะตัวของ PostgreSQL

## ความสามารถระดับ Tier-2

`SessionHandle` จะประมวลผลชุดคำสั่ง extension ก่อน planner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL`, และ `SELECT func()` แบบไม่มีพารามิเตอร์ จะได้รับการคอมไพลและดำเนินการโดย `anydb_plpgsql` โฮสต์ปัจจุบันดำเนินการเฉพาะการไหลของโปรแกรม การกำหนดค่า `RAISE` และนิพจน์ SQL ที่ฝังอยู่ในตัวฟังก์ชันจะส่งคืน `0A000`
- `CREATE TRIGGER`/`DROP TRIGGER` ลงทะเบียนดีสคริปเตอร์สำหรับ `anydb_trigger` ก่อนและหลัง `INSERT`/`UPDATE`/`DELETE` ตัวกระตุ้นระดับสคริปต์ `BEFORE`/`AFTER` จะทำงานหนึ่งครั้งต่อเหตุการณ์ โปรโตคอลแบบสอบถามแบบง่ายและแบบขยายใช้เส้นทางตัวกระตุ้นร่วมกัน ตัวกระตุ้นระดับแถวและตารางทรานซิชันยังคงต้องการท่อข้อมูลแถวของตัวดำเนินการ
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` สร้างไดเรกทอรี `anydb_partition` `partition_for(table, key)` ส่งคืนพาร์ติชันทางกายภาพที่ตรงกัน
- `to_tsvector(...) @@ to_tsquery(...)` ถูกประเมินโดยตรงโดย `anydb_fts` พารามิเตอร์จะถูกแบ่งตามจุลภาคระดับบนสุด จุลภาคภายในสตริงจะไม่ถูกแบ่ง `LISTEN`/`UNLISTEN`/`NOTIFY` จะถูกดำเนินการผ่านตารางรับฟังเซสชันของเอนจิน `take_notification_li()` ดึงและเผยแพร่การแจ้งเตือน `NOTIFY` จะถูกส่งมอบเฉพาะเมื่อคอมมิตธุรกรรม รายการค้างจะถูกทำลายเมื่อรอลแบ็กหรือคำสั่งล้มเหลว `rls_visible(table, cmd, ...)` กำหนดการมองเห็นแถวโดยใช้ `RlsPolicy`/`RlsPlan`

## โทโพโลยีและการปิดระบบ

`new()` เลือกคอร์ผ่าน `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` เมื่อ `pin_cpu_li` ไม่ใช่ค่าว่าง จะใช้ `Placement::PinList` หากการผูก CPU ถูกปฏิเสธในคอนเทนเนอร์ที่ถูกจำกัด คอร์ที่เลือกจะถูกเก็บไว้และบันทึกลำดับเหตุการณ์เตือนแบบชัดเจนเพียงครั้งเดียว

`run_topology()` ใช้ `hio::run_each` ในการเริ่มต้นเทดที่ผูกไว้จริงจำนวน `N + 1` เส้น เทดแต่ละเส้นเรียก `pin_verify` ภายใน คอร์ Infra จะรวบรวม `CoreState` จากคอร์ผู้ทำงานทั้งหมด ส่งมอบเอนด์พอยต์รับที่ถูกแยกจาก `ChangeWatcher` ไปยังคอร์ผู้ทำงานที่เกี่ยวข้อง สรุปสไลซ์บิลลิ่ง และเคลื่อนจุดปลอดภัยของ GC บนคลัสเตอร์จริง คอร์ผู้ทำงานแต่ละคอร์สร้างเอนจินของตัวเองและรันลูปงานที่ผู้เรียกให้มา

แกน Infra เป็นเจ้าของ pipeline CDC ของแคตตาล็อกแบบเรียงลำดับ การประสานงาน GC และการสรุปการเรียกเก็บเงินแต่เพียงผู้เดียว แกนทำงานจะไม่แบ่งปันสถานะทางธุรกิจที่เขียนได้ `CdcPipeline` จะแปลงการเปลี่ยนแปลงที่ commit แล้วให้เป็นรายการ `InvalidationKey` แบบกระชับ `ChangeWatcher` จะส่งรายการเหล่านั้นตามลำดับการ commit ไปยังตัวจัดการการ invalidate ของแคตตาล็อก องค์กร AutoID และพาร์ติชันของแกนทำงานแต่ละตัว เมื่อคิวแบบวงแหวนของแกนทำงานเต็ม การอัปเดตจะถูกรวมเข้าด้วยกันเป็นการ invalidate แบบเต็มรูปแบบครั้งเดียวและจะถูกส่งหลังจากกู้คืนระบบแล้ว โดยไม่มีการสูญเสียข้อมูลแบบเงียบ ชุดประกอบแบบ single-threaded ที่ฝังอยู่และ `run_topology` ใช้ endpoint ของ `ChangeWatcher` ชุดเดียวกัน

สล็อต singleton คือแฟล็กอะตอมมิกระดับโปรเซส อินสแตนซ์ที่สองในโปรเซสเดียวกันจะคืนค่า `Error::DuplicateInstance` แฟล็กจะถูกปล่อยหลังจากอินสแตนซ์แรกถูกทำลายแล้ว `shutdown()` จะหยุดรับงานและปล่อยแฟล็ก จะไม่มีการสร้าง handle ที่ค้างอยู่
