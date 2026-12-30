# anydb_catalog

ไดเรกทอรี `u64` แบบไร้ขีดจำกัดของ anydb, การจัดวางเชิงกายภาพแบบรางเดียว `phys_table_id` และการหมดอายุในระดับมิลลิวินาที

ชื่อสเปซสี่ระดับ `OrgId -> DatabaseId -> SchemaId -> TableId` ไม่มีขีดจำกัดบน เมตาข้อมูลถูกจัดเก็บในตารางระบบที่สำรองไว้ซึ่งมี `phys_table_id` อยู่ในช่วง `1..=1023` สามารถค้นหาอ็อบเจกต์เดี่ยวตามต้องการได้ ส่วนข้อมูลที่คงอยู่ในหน่วยความจำจะขึ้นอยู่กับจำนวนตารางที่ใช้งานบ่อยเท่านั้น


## การใช้งาน

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

ตัวระบุทั่วทั้งระบบถูกจัดสรรโดย `anydb_autoid::SysIdAllocator` อย่างเป็นเอกภาพ ชั้นไดเรกทอรีจะไม่ถือตัวจัดสรรเฉพาะที่อีกต่อไป

## อินเทอร์เฟซ

### ชื่อสเปซและตารางระบบ

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: จัดเรียงแถวค้นหาตาม `(org, database, schema, table)`
- `SYS_META_OID`: ค้นหาแบบย้อนกลับ `(org, database, oid) -> obj_key`; ช่วง `1..=16383` สำรองไว้สำหรับอ็อบเจกต์บูตในตัว ส่วนอ็อบเจกต์ของผู้ใช้เริ่มต้นที่ `16384`
- ช่วงเมตาข้อมูลของ CDC คือ `[SYS_META_DB, 64)` ประกอบด้วยฐานข้อมูล สคีมา อ็อบเจกต์ OID ย้อนกลับ ตารางบทบาท และตารางระบบขององค์กร; `meta_stream_range` ใช้คำนำหน้าตารางขนาด
- ตารางประสานงานอยู่ที่ `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; `SYS_SSI_EPOCH=72` ซึ่งเรียกใช้บ่อย ทั้งหมดไม่เข้าสู่ metadata stream ของ CDC.
- ส่วนระบบที่ไม่ใช่ CDC ช่วง `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` ครอบคลุมทั้งช่วง การ encode/decode คีย์ลงท้ายด้วย `org_id_be || db_id_be || ... || node_id` รองรับการอัปเดตแยกตามโหนดแบบ lock-free.
- `SYS_AUTOID`: watermark ของหน้าต่าง auto-increment คีย์คือ `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` ระบุช่วงที่แม่นยำสำหรับการทำความสะอาดตามองค์กร.
- `SYS_GC_LEASE`: lease ของผู้ประสานงาน GC ต่อ Keyspace ผู้ถือคือ process unique ID 128 บิต เวลาหมดอายุใช้ PD TSO (physical ms); `Catalog::acquire_gc_lease` ใช้ `start_ts` เดียวกันในการอ่าน ตรวจหมดอายุ และ CAS write สำหรับคีย์ที่ไม่อยู่จะใช้ `Assertion::NotExist`.
- `SYS_NODE_LEASE`: ใจเต็มนโหนด บันทึกหมายเลขโหนด ผู้ถือ lease รุ่น schema ที่ apply แล้ว และ `start_ts` ของธุรกรรมที่เก่าที่สุดที่ยัง active.

ตารางระบบทั้งหมดใช้รูปแบบ `b't' || encode_i64(id) || b"_r"` สามารถใช้ TiKV transactions, Row v2 และ CDC ได้โดยตรง ชั้น catalog และ auto-increment ใช้ commit kernel เดียวกัน: เมื่อเป็น single region และจำนวนคีย์ไม่เกินลิมิต จะพยายาม one-phase commit; หากพบ `already_committed_ts` ถือว่าสำเร็จทันที; ในระหว่าง one-phase ที่ยังไม่เสร็จ จะอ่านสถานะ primary key เท่านั้น; เมื่อเข้าสู่ two-phase แล้วจะไม่ส่ง rollback ไปยัง secondary keys.

### การจัดวางเชิงกายภาพแบบรางเดียว `phys_table_id`

- Physical tables, schemas, views, sequences, OIDs, row numbers, GIN document numbers, GC task numbers และ DDL job numbers ถูกจัดสรรโดย stateless monotonic window ของ `anydb_autoid` โหนดคำนวณทั้งหมดแชร์ watermark row เดียวกัน.

### Cache และ Invalidation

- `BoundedLru`: สล็อตของ `hio_slab::Slab` รวมกับ intrusive doubly-linked list hit, insert, evict ทั้งหมดเป็น O(1); ตารางสล็อตและดัชนีขยายตามความต้องการ เมื่อ idle reclaim จะ trim และ release container.
- `CatalogCache` เก็บ `Rc<TableMeta>` และ dialect extensions hit แล้ว zero-copy; `get_cached` คืนค่า shared entry โดยตรง.
- `CatalogInvalidation`: `Copy` message ประกอบด้วย `u64` ห้าตัวเท่านั้น สามารถ broadcast ข้าม core ผ่าน `hio` mesh; `table_id == 0` หมายถิง clear cache ทั้งหมด อื่่น ๆ evict เฉพาะตารางเป้าหมาย `apply_invalidation` ใช้ borrow `&self` เท่านั้น.
- `MetaStream::invalidation`: แปลง CDC events ในช่วง metadata 9 bytes เป็น invalidation message คีย์ที่ไม่ใช่ metadata จะข้ามแบบ zero-allocation.

### โมเดลเมตาข้อมูล

- `ColumnMeta`: `col_id >= 1`, `default_val` รองรับการเติมคอลัมน์แบบ zero-rewrite ใน Row v2, `attgenerated` แยกประเภทคอลัมน์ธรรมดา, stored generated และ virtual generated.
- `ConstraintMeta` : รองรับ constraint first-class `NOT NULL` บน PostgreSQL 17+ ขึ้นไป (`contype = 'n'`) รวมถึง `conenforced` และ `conperiod`。
- `IndexMeta` : เก็บไบต์นิพจน์ลำดับ, `nulls_not_distinct`, คอลัมน์ `INCLUDE` และสถานะออนไลน์。
- `OrgMeta` : `timeout_ceiling` เป็นค่าเพดานระดับองค์กร, `max_conn` จำกัดจำนวนการเชื่อมต่อขององค์กร (`0` คือไม่จำกัด), `require_tls` บังคับใช้ TLS ต่อองค์กร。
- `DatabaseMeta` : นอกเหนือจากชื่อฐานข้อมูล, ผู้ครอบครอง และข้อมูลการเรียงลำดับ เพิ่ม `timeout_ceiling` และ `max_conn` โดยตอนเขียนต้องไม่กว้างกว่าองค์กรต้นสังกัด。
- `RoleMeta` : เก็บตาม `(org_id, role_id)`, สร้างดัชนีชื่อตาม `(org_id, name)`; มี `scope`, `allowed_db_id`, แฟลกเข้าสู่ระบบ/สร้างฐานข้อมูล/สร้าง role/audit/replication, `conn_limit`, `rolvaliduntil`, ตัวตรวจสอบ SCRAM และ `timeout_ceiling`。องค์กรต่าง ๆ สามารถมี role ชื่อเดียวกันเช่น `app`, `readonly` ได้。
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li` : ตอนเขียนตรวจสอบว่าระดับย่อยต้องไม่กว้างกว่าองค์กร, เกินขอบเขตคืน SQLSTATE `42501`, role ชื่อซ้ำในองค์กรเดียวกันคืน `42710`; การสร้างและการเปลี่ยนชื่อใช้ assertion ว่าไม่มีอยู่เพื่อกำหนดให้ดัชนีชื่อมีเพียงรายการเดียว, การลบและการเปลี่ยนชื่อดูแลดัชนีชื่อพร้อมกัน。
- `TableMeta.tier_policy` : กลยุทธ์การแบ่งชั้นร้อน-เย็นและกลยุทธ์การเขียน, ค่าเริ่มต้น `HOT_ONLY`。
- `DatabaseMeta` : เติม `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype` ให้ครบถ้วน。
- การเข้ารหัสมีรูปแบบกระชับมาตรฐานเพียงหนึ่งเดียว: ฟิลด์หลักคงที่ตามด้วยส่วนท้าย TLV สำหรับ dialect แบบตัวเลือก。คอลัมน์อาร์เรย์รักษาทั้งการแทนแบบเฉพาะ `*Array` และ `AnyArray + elem_type` พร้อมกัน, โดย `elem_type` ย้อนกลับได้โดยไม่สูญเสียข้อมูล。
- การเขียนแบบประกอบทั้งหมดเสร็จสิ้นทั้งการอ่านตรวจสอบและการเขียนล่วงหน้าภายใน `start_ts` เดียวกัน; `register_table` บันทึก watermark การหมดอายุที่สังเกตได้ก่อนเขียน, หลัง commit เติมกลับแคชตามความสดของข้อมูล。
