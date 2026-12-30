# anydb_autoid

การแจก ID อัตโนมัติแบบปรับได้และหน้าต่างหน่วยความจำแบบมีขอบเขตของ anydb

แต่ละลำดับจะสงวน ID ส่วนหนึ่งที่ขอรับไว้แล้วในหน่วยความจำ การแทรกปกติจะไม่เข้าถึง TiKV อีก; จะใช้ conditional update เพียงครั้งเดียวเพื่อขอรับส่วนถัดไปก็ต่อเมื่อหน้าต่างหมดเท่านั้น ขั้นตอนเริ่มต้นจาก 8 หากหมดภายใน 1 นาทีให้คูณสอง หลังหมดเวลาว่างให้หดลงตามปริมาณการใช้งานจริง ทั้งช่วยให้การแทรกแบบ batch มี RPC น้อยลง และลดช่องว่างหลังรีสตาร์ทหรือถูกขับออกให้เหลือเพียงเล็กน้อย

หน้าต่างถูกจัดเก็บใน LRU ที่มีความจุคงที่ โดยแต่ละคอร์สามารถเก็บลำดับที่ค้างอยู่ได้สูงสุด `65536` รายการ ดังนั้นการเพิ่มขึ้นของจำนวนองค์กรจึงไม่ทำให้หน่วยความจำฮีปสูงขึ้น

## การใช้งาน

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // เมื่อ retry จากการชนกันและยังไม่ได้ใช้ ID สุดท้าย ให้เก็บกลับที่เดิม ไม่ทิ้งช่องว่าง
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // INSERT หลายบรรทัด ขอรับช่วงต่อเนื่องในครั้งเดียว
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` ถูกส่งมาจาก caller ทำให้การทดสอบสามารถควบคุมขอบเขต TTL ได้อย่างแม่นยำ; ในสภาพแวดล้อมการผลิตจะใช้นาฬิกาแบบ monotonic หน่วยมิลลิวินาที

## อินเทอร์เฟซ

### หน้าต่างและขั้นตอน

- `AutoIdKey`: สร้างขึ้นด้วย `AutoIdKey::system(kind, org_id, db_id)` หรือ `AutoIdKey::column(org_id, db_id, table_id, col_id)` สำหรับลำดับคอลัมน์ จะเข้ารหัสหมายเลขตาราง 31 บิตและหมายเลขคอลัมน์ 32 บิตลงใน `seq_id` โดยฟิลด์ระบุระบบจะใช้บิตสูงสุดในการทำเครื่องหมาย `from_raw(org_id, db_id, seq_id)` จะสร้างคีย์เดียวกันขึ้นใหม่จากสามองค์ประกอบที่ถอดรหัสได้จาก `SYS_AUTOID`
- `AutoIdKind`: `Int2` / `Int4` / `Int8` สอดคล้องกับลำดับ SQL ส่วน `Oid`, `PhysTable`, `Org`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` สอดคล้องกับฟิลด์ระบุทั่วทั้งคลัสเตอร์
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`
- เริ่มต้นเย็น `step = 8`; หากหน้าต่างหมดใน TTL ให้ `step = (step * 2).min(max_step)`
- เมื่อ TTL หมดเวลาแต่หน้าต่างยังไม่หมด ให้ทิ้ง ID ที่เหลือ: หากยังไม่ถูกบริโภคหรือว่างเกินสองรอบ TTL ให้รีเซ็ตเป็น 8; หากถูกบริโภคเกินครึ่งให้คงขั้นตอนเดิมเพื่อหลีกเลี่ยงการสั่นใกล้ threshold; มิฉะนั้นให้หดลงหนึ่งระดับตาม `used.next_power_of_two()`
- แต่ละครั้งขอรับจะ clamp ด้วย `type_max - current` ไม่เกินขีดจำกัดของชนิดคอลัมน์; เมื่อหมดจริงๆ จะคืน `AutoIdErr::Overflow` SQLSTATE เป็น `22003`

### แคชแบบมีขอบเขต

- `BoundedAutoIdCache`: ช่อง `hio_slab::Slab`, doubly-linked list แบบ intrusive ของ `u32` และดัชนี `ihash::HashMap`; hit, insert, eviction เป็น O(1) ทั้งหมด
- ลงทะเบียน `hio::try_register_reclaim` เมื่อหน่วยความจำกดดันให้ trim เหลือครึ่งความจุ; `reclaim(target_cnt)` สามารถ trim ได้อย่างชัดเจน
- `sweep_expired(now_ms)` ล้างหน้าต่างที่ไม่ได้ใช้งาน `invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` ใช้สำหรับ ทำให้ข้อมูลไม่ถูกต้องเมื่อ DROP และ DDL จากฝั่งไกล ส่วน `clear()` จะล้างแคชทั้งหมด
- การ assign พร้อมกันของ hot key เดิมเดียวกันจะรวมผ่าน `SingleFlight` ลอคอลเป็น storage RPC ครั้งเดียว ผู้รอจะแบ่งปันหน้าต่างใหม่

### batch และวงจรชีวิต

- `alloc_batch(key, kind, count, now_ms)`: เมื่อแคชมีเหลือเพียงพอให้ตัดแบ่งโดยตรง; เมื่อไม่พอให้ขอรับครั้งเดียวตาม `step.max(count.next_power_of_two()).max(count)` รับประกันว่าคืนช่วงต่อเนื่องและเพิ่มอย่างเข้มงวด; เมื่อชนิดเหลือไม่เพียงพอคืน `Overflow` และสงวน ID ที่เหลือในแคชสำหรับการ assign บรรทัดเดียว
- `try_rollback_last(key, allocated_id)`: คืนกลับ `next` ก็ต่อเมื่อ ID นั้ยังเป็นค่านำที่ส่งมอบสุดท้ายของหน้าต่างลอคอล ใช้สำหรับ `ON CONFLICT` retry
- `rebase(key, kind, min_next_val, now_ms)`: ผลักดันระดับน้ำใน storage ไปข้างหน้าแบบ monotonic และ sync ระดับน้ำกลับเข้าหน้าต่างลอคอล; หลัง `INSERT` ชัดเจน, `setval`, `RESTART` จะไม่ชนกัน ระดับน้ำสุดท้ายของหน้าต่างลอคอลจะถูกยกระดับขึ้นไป ถึงขีดจำกัดชนิดแล้วจะไม่ทำคำขอ storage ที่ไร้ประโยชน์อีก

### storage

- คีย์คือ `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be`
- `TiKvAutoIdStore`: บน `SYS_AUTOID` ใช้ `start_ts` เดิมอ่านก่อนแล้วจึงเขียน row ที่ไม่มีใช้ `Assertion::NotExist` row ที่มีใช้ `Assertion::Exist`; หลัง conflict ให้ retry ด้วย bounded jitter 1–16 มิลลิวินาที สูงสุด 16 รอบ หมดแล้วคืน `40001`
- `AutoIdStore::fetch_add_budget`: นำ `TimeoutBudget` ของคำส่งจาก caller เข้า read, prewrite และ commit ตรวจ deadline ก่อนเริ่มแต่ละรอบ หมดเวลาคืน `57014`
- `MemAutoIdStore`: implementation หน่วยความจำแบบ thread เดียว สำหรับทดสอบและ run เดียวเครื่อง; `pause_next_fetch()` เป็น deterministic test hook ที่เปิดเฉพาะ implementation หน่วยความจำ
- `SysIdAllocator`: บน adaptive window cache เดิมเดียวกัน ให้การ assign table, schema, view, sequence, OID, row number, GIN document number, GC task number และ DDL job number; ทุก stateless node แบ่งปันระดับน้ำแถวเดียวกัน
