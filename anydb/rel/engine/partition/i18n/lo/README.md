# anydb_partition

ຊັ້ນ partition ແບບຖະແຫຼງຂອງ anydb.

`RANGE`, `LIST`, `HASH` ແລະ partition ຂຶ້ນນຳຫຼາຍຊັ້ນໃຊ້ partition directory ລວມກັນ. partition ທຸກຕົວມີ `phys_table_id` ຂອງຕົນເອງ, `DROP PARTITION` ຕ້ອງພຽງທຳລາຍ interval ຟີຊິຄະນຳດຽວ, ເວລາໃຊ້ບໍ່ກ່ຽວຂ້ອງກັບຈຳນວນລາຍການທີ່ຜ່ານມາ.

ການປັກປິດ partition ບໍ່ອີງໃສ່ `TypePartitionTableScan` ທີ່ TiKV ຍັງບໍ່ໄດ້ອະທິບາຍ: planner ກ່ອນຕັດຕອບຕາມ predicate, ຈາກນັ້ນຂະຫຍາຍ partition ທີ່ຄາມໄປເປັນ `Append` ທີ່ມີ concurrency ມີຂອບເຂດ. ການ route ແບບ range ເປັນການຄົ້ນຫາ binary ເທິ boundary ຕໍ່ເນື່ອງ, ການ route ແບບ list ເປັນການຄົ້ນຫາ tuple ທີ່ໄດ້ປະຕິບັດແລ້ວໄທດຽວ, ການ route ແບບ hash ເປັນການຄົ້ນຫາ mod ໄທດຽວ.

ການ `UPDATE` ລ່າງ partition ຖືກກັນເມື່ອ physical table ຂອງ source ແລະ target ບໍ່ກັນ, ໃຊ້ Percolator transaction ນຳດຽວ. ການ update materialized view ແລະ CDC incremental maintenance ເບິ່ງ `anydb_ddl`.

## ໃຊ້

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
  // ເມື່ອຄາມ partition ຕົວດຽວ ສົ່ງ scan ໄທດຽວ; ເມື່ອຄາມຫຼາຍພັນ partition ກໍ່ window ບໍ່ແອ້ມ budget.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## ຊີ່ວກັນ

### Partition directory

- `SchemeCfg`, `PartitionScheme::new`: ຖະແຫຼງ partition key, strategy ແລະ identity ຂອງ root table; ເວລາ construct ເລກ boundary ທີ່ກວ້າງ, type ແລະ ການຊ້ຳກັນ.
- `PartitionMeta`: ຊື່ partition, ເລກ table ລາຍການ, ເລກ table ຟີຊິຄະ, ທີ່ໃຊ້ໄປຍ້ອນໄຫຼວ `TierPolicy` ແລະ ສະຖິຕິ lifecycle.
- `PartitionDirectory::route`: ປະຕິບັດ partition key ທຸກຊັ້ນເພື່ອ route ໄປ partition ຍອດ, ໃຫ້ `INSERT`/`UPDATE` ໃຊ້.
- `PartitionDirectory::prune`: ຕັດຕອບຕາມ `PartPred`, ຕັດສິດກັບລາຍການ partition ຍອດຕາມລຳດັບ range; partition ທີ່ `Detached` ຖືກກັດອອກໂດຍອັດຕະໂນມັດ.
- `PartitionDirectory::attach`, `create_default`: ກ່ອນເພີ່ມ partition ໃໝ່, ຫາ `DEFAULT` partition ທີ່ມີລາຍການຢູ່ແລ້ວ, ຖ້າລາຍການນັ້ນຄາມ boundary ໃໝ່ ຫຼື partition ທີ່ຊີ້ເນີຍ, ຖືກກັນ.
- `PartitionDirectory::set_tier_policy`: ໃຊ້ partition ກວມເອົາ policy ລະດັບ table; partition ແບບ `Hash` ຖືກກັນ tier ອັດຕະໂນມັດຕາມ range.
- `begin_detach`, `poll_detach`, `drop_partition`: detach ສອງຂັ້ນ; ກ່ອນທຸກກັນຂໍ້ຂຽນໃໝ່ ແລະ ຢືມໃຫ້ transaction ເດີມທຸກຕົວໃນ partition ນັ້ນ ແລະ ຕົວປ່ຽນໃຕ້ມັນ ຫ້າ, ຈາກນັ້ນທຳລາຍ partition ຟີຊິຄະນັ້ນ, ຖ້າ fail ສາມາດເລີ່ມຄືນໄດ້.
- `PartitionDirectory::publication_identity`: ເມື່ອ `publish_via_partition_root` ເປັນ true ເລກ table ລາຍການເອົາຈາກ root table, ເລກ table ຟີຊິຄະຕົກທ້າຍກາງ partition ຍອດ.

### Fan-out ແລະ ກະທັດຮັບຕາມລຳດັບ

- `FanoutBudget`: ໃຊ້ adaptive window ຂອງ `kv/flow`, `max_in_flight` ກຳນົດ concurrency ກ່າງສູງ per window.
- `AppendPlan::execute`: ຕັດ scan ຕາມ window, ອະທິບາຍ parallel ໃນ window, ຈຳນວນ window ເພີ່ມຕາມ partition, ແຕ່ scan ທີ່ເຮັດພ້າມຢູ່ມີຂອບເຂດ.
- `AppendPlan::execute_stream`: ທຸກ page ທີ່ຈ້າງ, ສົ່ງໃຫ້ caller ແທນໄພ, ບໍ່ຄັງລາຍການຈາກ partition ທີ່ຜ່ານມາ; ຖ້າ callback ຕັດສິດ `ControlFlow::Break` ຕົກທ້າຍທັນທີ, ບໍ່ scan partition ຕໍ່, ແລະ ທຸກ window ຕົກທ້າຍກ່ອນກວດກາ statement budget.
- `OrderedAppendPlan`: ເມື່ອ `ORDER BY` ເລີ່ມດ້ວຍ partition key range ທັງໝົດ ແລະ ບໍ່ມີ residual filter predicate, scan ຕາມລຳດັບ partition ແລະ ຕົກທ້າຍຕໍ່ໜ້າ; partition ທີ່ default, strategy ທີ່ບໍ່ແມ່ນ range ຫຼື ລຳດັບທີ່ບໍ່ກັງຫາ ກັບກັບ `Append` ດຽມ. page ທີ່ສັ້ນທີ່ບໍ່ໄດ້ຖືກຄັງຈົບ ຖືກພິຈາລະນາເປັນການຜິດຕໍາແໜ່ງຂອງ host.

### ການຍ້າຍລາຍການລ່າງ partition

- `MovePlan`: ລຳທາງ source/target, partition key ສອງຊັ້ນ, ລາຍການເດີມ ແລະ ລາຍການໃໝ່ ແລະ ລາຍການ index ຂອງມັນ, unique constraint ທີ່ຕ້ອງກວດຄືນ.
- `move_row`: ການດຶງ row ເດີມ ແລະ ກວດວ່າຄ່າກັນກັບ row ເດີມໃນ plan, ຕັດ row ເດີມ ແລະ index, ກວດ boundary target ແລະ unique constraint, ໃສ່ row ໃໝ່ ແລະ index, ໃຫ້ trigger `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` ແລະ `RETURNING` ຕາມລຳດັບ PostgreSQL; ເຫດ `BEFORE UPDATE` ພ້ອມ OLD ແລະ NEW ຄ່າ. ຖ້າຄ່າທີ່ດຶງບໍ່ກັນ ຕັດສິດ `40001`, ອຳນວຍການຍ້າຍ row ທີ່ຖືກແກ້ໄຂແລ້ວ.
- ເມື່ອ physical table source ແລະ target ບໍ່ກັນ, `MoveTxnReq::forbid_one_pc` ເປັນ true ຕະຫຼອດ; backend ຍັງຕັດສິດຄວາມຜິດເມື່ອ one-phase commit.
- `MoveHost`: ຮ່າງ host ທີ່ບໍ່ `!Send` ສຳລັບການດຶງໃນ transaction, ຂຽນ/ອ່ານ row ແລະ index, unique probe, ແລະ trigger.
