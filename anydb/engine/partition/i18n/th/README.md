# anydb_partition

เลเยอร์พาร์ติชันแบบ declarative ของ anydb.

พาร์ติชัน `RANGE`, `LIST`, `HASH` และพาร์ติชันย่อยหลายระดับใช้ partition directory ร่วมกันเพียงชุดเดียว แต่ละพาร์ติชันมี `phys_table_id` ส่วนตัว การสั่ง `DROP PARTITION` ทำลาย physical region เพียงหนึ่งเดียว ระยะเวลาไม่ขึ้นกับจำนวนแถวสะสม

Partition pruning ไม่พึ่ง `TypePartitionTableScan` ที่ TiKV ยังไม่ได้ implement: planner จะ prune ตาม predicate ก่อน จากนั้นขยายพาร์ติชันที่ match เป็น bounded-concurrency `Append` การ route แบบ range คือ binary search บนขอบเขตต่อเนื่อง การ route แบบ list คือ normalized tuple lookup ครั้งเดียว และการ route แบบ hash คือ modulo lookup ครั้งเดียว

`UPDATE` ข้ามพาร์ติชันจะห้าม one-phase commit เมื่อ physical table ของ source และ target ไม่เหมือนกัน ใช้ Percolator transaction เส้นเดียว การ refresh materialized view และการ incremental maintenance ของ CDC ดูที่ `anydb_ddl`

## การใช้งาน

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // เมื่อตรงกับพาร์ติชันเดียว ส่ง scan เพียงครั้งเดียว เมื่อตรงกับหลายหมื่นพาร์ติชัน window ก็ไม่เกิน budget
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## อินเทอร์เฟซ

### Partition directory

- `SchemeCfg`, `PartitionScheme::new`: กำหนด partition key, policy และ identity ของตาราง root; ขณะ construct จะ validate boundary width, type และ overlap
- `PartitionMeta`: ชื่อพาร์ติชัน, logical table number, physical table number, `TierPolicy` override (ถ้ามี) และ lifecycle state
- `PartitionDirectory::route`: route ตาม partition key ของแต่ละ level ไปยัง leaf partition เพื่อใช้กับ `INSERT`/`UPDATE`
- `PartitionDirectory::prune`: prune ตาม `PartPred` คืน list ของ leaf ที่เรียงตาม range order; พาร์ติชันแบบ `Detached` ถูก exclude อัตโนมัติ
- `PartitionDirectory::attach`, `create_default`: ก่อนเพิ่มพาร์ติชันใหม่จะ scan แถวที่มีอยู่ใน `DEFAULT` partition หาก match กับ boundary ใหม่หรือ explicit partition จะ reject
- `PartitionDirectory::set_tier_policy`: override table-level policy ระดับพาร์ติชัน; พาร์ติชันแบบ `Hash` จะ reject auto-tiering ที่อิง range
- `begin_detach`, `poll_detach`, `drop_partition`: detach แบบสองขั้นตอน; ก่อนเริ่มจะ refuse การเขียนใหม่และรอให้ transaction เก่าใน physical table ของทุก leaf ใต้พาร์ติชันและ subtree ว่างลง จากนั้นทำลาย physical table เหล่านั้น หากล้มเหลวสามารถเรียกซ้ำได้
- `PartitionDirectory::publication_identity`: เมื่อ `publish_via_partition_root` เป็น true, logical table number จะใช้ตาราง root ส่วน physical table number จะชี้ไปที่ leaf partition เสมอ

### Fanout และ ordered early-stop

- `FanoutBudget`: encapsulate adaptive window ของ `kv/flow`, `max_in_flight` กำหนด concurrency limit ต่อ window
- `AppendPlan::execute`: ส่ง scan แบบ windowed, host จะ run พร้อมกันภายใน window, จำนวน window เติบโตเชิงเส้นตามจำนวนพาร์ติชัน แต่จำนวน scan ที่ in-flight พร้อมกันมี upper bound
- `AppendPlan::execute_stream`: ทุกครั้งที่ page หนึ่งเสร็จจะส่งให้ caller ใช้ทันที ไม่เก็บแถวของพาร์ติชันก่อนหน้า; เมื่อ callback คืน `ControlFlow::Break` จะหยุดทันที ไม่ scan พาร์ติชันที่เหลือ และตรวจสอบ statement budget เมื่อเริ่มแต่ละรอบ window
- `OrderedAppendPlan`: เมื่อ `ORDER BY` เริ่มด้วย range partition key ที่ครบถ้วนและไม่เหลือ residual filter predicate จะ scan ตามลำดับพาร์ติชันและ early-terminate; default partition, policy ที่ไม่ใช่ range หรือ sort ที่ไม่ align จะ fallback เป็น `Append` ปกติ หาก short page ไม่ถูก consume ให้หมดจะนับเป็น host violation

### การย้ายแถวข้ามพาร์ติชัน

- `MovePlan`: source/target path, partition key สองระดับ, แถวเดิมและแถวใหม่พร้อม index entry, unique constraint ที่ต้อง re-check
- `move_row`: lock แถวเดิมและ validate ว่าค่าตรงกับค่าใน plan, ลบแถวเดิมและ index, ตรวจสอบ target boundary และ unique constraint, insert แถวใหม่และ index, fire trigger ตามลำดับของ PostgreSQL — `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` และ `RETURNING`; เหตุการณ์ `BEFORE UPDATE` นำค่า OLD และ NEW พร้อมกัน หาก lock value ไม่ตรงจะคืน `40001` ป้องกันการย้ายแถวที่ถูก concurrent modify
- เมื่อ physical table ของ source และ target ไม่เหมือนกัน `MoveTxnReq::forbid_one_pc` จะเป็น true เสมอ; backend จะยังคืน error ตอน one-phase commit
- `MoveHost`: host actor แบบ `!Send` สำหรับ lock, อ่าน/เขียนแถวและ index ภายใน transaction, uniqueness probe และ trigger
