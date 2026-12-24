# anydb_partition

anydb ၏ ကြေညာပုံ partition layer။

`RANGE`၊ `LIST`၊ `HASH` နှင့် multi-level sub-partition များသည် partition catalog တစ်ခုတည်းကို မျှဝေကြသည်။ partition တိုင်းတွင် `phys_table_id` သီးခြားရှိပြီး၊ `DROP PARTITION` သည် physical segment တစ်ခုကို ရယ်ွတ်ရုံသာ လိုအပ်ကာ ကြာချိန်သည် သမိုင်း row count နှင့် သက်ဆိုင်မှု မရှိပါ။

partition pruning သည် TiKV တွင် အမြဲအစွမ်းထည် မဟုတ်သေးသော `TypePartitionTableScan` ကို မမှီခိုပါ - planner သည် predicate ဖြင့် pruning ပြုလုပ်ပြီး ဝင်ရောက်သော partition များကို bounded concurrency `Append` အဖြစ် ချဲ့ထွင်သည်။ range routing သည် contiguous boundary အပေါ် binary search ဖြစ်ပြီး၊ list routing သည် normalized tuple lookup တစ်ခါ ဖြစ်ကာ၊ hash routing သည် modulus lookup တစ်ခါ ဖြစ်သည်။

cross-partition `UPDATE` တွင် source နှင့် target physical table မတူညီပါက one-phase commit ပိတ်ဆို့ပြီး၊ Percolator transaction တစ်ခုတည်းဖြင့် ပြီးစေသည်။ materialized view refresh နှင့် CDC incremental maintenance သည် `anydb_ddl` တွင် ကြည့်ပါ။

## အသုံးပြုနည်း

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
  // partition တစ်ခုသို့ ဝင်ရောက်သည့်အခါ scan တစ်ကြိမ်သာ ပေးပို့သည်။ partition ထောင်ချာဝေသို့ ဝင်ရောက်သည့်အခါ window သည် budget ကို မကျော်လွန်တော့ပါ။
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## interface

### partition directory

- `SchemeCfg`၊ `PartitionScheme::new` - partition key၊ strategy နှင့် root table identity ကို ကြေညာသည်။ ဖွဲ့စည်းတုန်းတွင် boundary width၊ type နှင့် overlap ကို စစ်ဆေးသည်။
- `PartitionMeta` - partition name၊ logical table ID၊ physical table ID၊ optional `TierPolicy` override နှင့် lifecycle state။
- `PartitionDirectory::route` - layer တိုင်း၏ partition key ဖြင့် leaf partition သို့ route ပေးပြီး `INSERT`/`UPDATE` အတွက် အသုံးပြုသည်။
- `PartitionDirectory::prune` - `PartPred` ဖြင့် pruning ပြုလုပ်ပြီး range order ပေါ်မူတည်သော leaf list ကို ပြန်ကြားသည်။ `Detached` partition များကို အလိုအလျောက် ပယ်ဖျက်သည်။
- `PartitionDirectory::attach`၊ `create_default` - partition အသစ် ဖွင့်မီ `DEFAULT` partition တွင်ရှိသော existing rows များကို scan ပြီး၊ မိမိ boundary သို့ explicit partition သို့ ဝင်ရောက်ပါက လက်မခံသည်။
- `PartitionDirectory::set_tier_policy` - partition အလိုက် table-level policy ကို override ပေးသည်။ `Hash` partition များသည် range-based automatic tiering ကို ငြင်းပယ်သည်။
- `begin_detach`၊ `poll_detach`၊ `drop_partition` - two-phase detach။ အစဉ်တွင် ဝင်ရောက်မှုအသစ်များကို ငြင်းပြီး partition နှင့် ၎င်း subtree ထဲရှိ leaf physical table အသီးသီး၏ old transaction များ ပြီးဆုံးသွားရုံ စောင့်သည်။ ထို့နောက် ထို physical table များကို ရယ်ွတ်သည်။ မည်နည်းပါက ပြန်လည်ခေါ်ဆိုနိုင်သည်။
- `PartitionDirectory::publication_identity` - `publish_via_partition_root` သည် true ဖြစ်ပါက logical table ID သည် root table ကို ယူပြီး၊ physical table ID သည် အမြဲ leaf partition ကို ညွှန်ပြသည်။

### fanout နှင့် ordered early stop

- `FanoutBudget` - `kv/flow` ၏ adaptive window ကို wrap ပေးပြီး၊ `max_in_flight` သည် single window concurrency limit ကို ဆုံးဖြတ်သည်။
- `AppendPlan::execute` - window အလိုက် scan များကို submit ပေးသည်။ host သည် window ထဲတွင် concurrent ဖြင့် ခွင့်သည်။ window count သည် partition count နှင့် linearly တိုးသွားပြီး၊ simultaneously in-flight scan count သည် bounded ဖြစ်သည်။
- `AppendPlan::execute_stream` - page တစ်ခု ပြီးသည်နှင့် caller ကို ဆက်ပေးပြီး၊ သမိုင်း partition rows များကို မသိမ်းတော့ပါ။ callback မှ `ControlFlow::Break` ပြန်လာပါက အမြန်ရပ်ပြီး နောက် partition များကို မတိုက်တော့။ window စတင်ချိန်တိုင်းတွင် statement budget ကို စစ်ဆေးသည်။
- `OrderedAppendPlan` - `ORDER BY` သည် complete range partition key ဖြင့် စတင်ပြီး residual filter predicate မရှိပါက partition order ဖြင့် scan ပြီး early termination ပြုလုပ်သည်။ default partition၊ non-range strategy၊ သို့မဟုတ် non-aligned sort သည် ပုံမှန် `Append` သို့ နောက်ပြန်သွားသည်။ short page မပြည့်ပါက host violation ဟု သတ်မှတ်သည်။

### partition များကြား row ပြောင်းရွှေ့ခြင်း

- `MovePlan` - source/target path၊ two-level partition key၊ old row နှင့် new row ၏ index entries၊ unique constraint များကို ပြန်စစ်ရန် လိုအပ်သော များ။
- `move_row` - old row ကို lock ပြီး ၎င်း value သည် plan တွင်ရှိသော old row နှင့် တူညီကြောင်း စစ်ဆေးသည်။ old row နှင့် index များကို delete ပြီး၊ target boundary နှင့် unique constraint များကို စစ်ဆေးကာ၊ new row နှင့် index များကို insert ပြီး၊ PostgreSQL order ဖြင့် `BEFORE UPDATE`၊ `BEFORE/AFTER DELETE`၊ `BEFORE/AFTER INSERT` နှင့် `RETURNING` များကို trigger လုပ်သည်။ `BEFORE UPDATE` event သည် OLD နှင့် NEW values များကို တစ်ပြိုင်နက် မှတ်သားသည်။ lock တန်ဖိုး မတူညီပါက `40001` ပြန်ကြားပြီး၊ concurrent modification ခံရသော row များကို move မပြုလုပ်ရန် ကာကွယ်သည်။
- source နှင့် target physical table မတူညီပါက `MoveTxnReq::forbid_one_pc` သည် အမြဲ true ဖြစ်သည်။ backend သည် one-phase commit ပြုလုပ်ပါက error ပြန်ကြားသည်။
- `MoveHost` - transaction ထဲတွင် lock၊ row နှင့် index သတ်မှတ်/ဖတ်၊ uniqueness probe၊ trigger ၏ `!Send` host trait။
