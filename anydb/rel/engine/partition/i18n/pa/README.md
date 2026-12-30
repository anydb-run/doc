# anydb_partition

anydb ਦਾ ਡੀਕਲੇਰੇਟਿਵ ਪਾਰਟੀਸ਼ਨਿੰਗ ਪਰਤ।

`RANGE`, `LIST`, `HASH` ਅਤੇ ਬਹੁ-ਤਹਿਰੀ ਸਬ-ਪਾਰਟੀਸ਼ਨ ਇੱਕ ਸਾਂਝੀ ਪਾਰਟੀਸ਼ਨ ਡਾਇਰੈਕਟਰੀ ਵਰਤਦੇ ਹਨ। ਹਰ ਪਾਰਟੀਸ਼ਨ ਦਾ ਆਪਣਾ ਅਲੱਗ `phys_table_id` ਹੁੰਦਾ ਹੈ; `DROP PARTITION` ਸਿਰਫ਼ ਇੱਕ ਫਿਜ਼ਿਕਲ ਇੰਟਰਵਲ ਖ਼ਤਮ ਕਰਦਾ ਹੈ, ਖ਼ਰਚਾਇਆ ਸਮਾਂ ਇਤਿਹਾਸਕ ਰਾਂ ਦੀ ਗਿਣਤੀ ਤੋਂ ਨਹੀਂ ਨਿਰਭਰ।

ਪਾਰਟੀਸ਼ਨ ਪ੍ਰਿੰਨਿੰਗ ਦਾ ਆਧਾਰ TiKV ਵਿੱਚ ਅਜੇ ਅਮਲੀ ਨਹੀਂ ਹੋਏ `TypePartitionTableScan` 'ਤੇ ਨਹੀਂ: ਪਲੈਨਰ ਪਹਿਲਾਂ ਪ੍ਰੀਡੀਕੇਟ ਨਾਲ ਕਟਾਈ ਕਰਦਾ ਹੈ, ਫਿਰ ਮਿਲੇ ਹੋਏ ਪਾਰਟੀਸ਼ਨਾਂ ਨੂੰ ਸੀਮਿਤ ਕਨਕਰੰਸੀ ਵਾਲੇ `Append` ਵਿੱਚ ਖੋਲ੍ਹਦਾ ਹੈ। ਰੇਂਜ ਰਾਉਟਿੰਗ ਲਗਾਤਾਰ ਬਾਉਂਡਰੀਆਂ 'ਤੇ ਬਾਈਨਰੀ ਸਰਚ ਹੈ, ਲਿਸਟ ਰਾਉਟਿੰਗ ਇੱਕ ਨਾਰਮਲਾਈਜ਼ਡ ਟੂਪਲ ਲੁੱਕਅੱਪ ਹੈ, ਹਾਸ਼ ਰਾਉਟਿੰਗ ਇੱਕ ਮੋਡਿਊਲੋ ਲੁੱਕਅੱਪ ਹੈ।

ਕ੍ਰਾਸ-ਪਾਰਟੀਸ਼ਨ `UPDATE` ਵਿੱਚ ਜਦੋਂ ਸੋਰ ਅਤੇ ਟੀਚਤ ਫਿਜ਼ਿਕਲ ਟੇਬਲ ਵੱਖਰੇ ਹੁੰਦੇ ਹਨ ਤਾਂ ਇੱਕ-ਪੌਰਟੀ ਕਮਿੱਟ ਚਾਕਸੀ ਹੈ, ਸਾਰਾ ਕੰਮ ਇੱਕ Percolator ਟ੍ਰਾਂਜ਼ੈਕਸ਼ਨ ਰਾਹੀਂ ਹੁੰਦਾ ਹੈ। ਮਟਾਰੀਅਲਾਈਜ਼ਡ ਵਿਊ ਰਿਫਰੈਸ਼ ਅਤੇ CDC ਇੰਕਰੀਮੈਂਟਲ ਮੈਂਟੇਨੈਂਸ ਲਈ `anydb_ddl`।

## ਆਧਾਰਿਕ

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
  // ਜਦੋਂ ਇੱਕ ਪਾਰਟੀਸ਼ਨ ਮਿਲਦਾ ਹੈ ਤਾਂ ਸਿਰਫ਼ ਇੱਕ ਸਕੈਨ ਭੇਜਿਆ ਜਾਂਦਾ ਹੈ; ਜਦੋਂ ਹਜ਼ਾਰਾਂ ਪਾਰਟੀਸ਼ਨ ਮਿਲਦੇ ਹਨ ਤਾਂ ਵੀ ਵਿੰਡੋ ਬਜਟ ਤੋਂ ਨਹੀਂ ਫੈਲਦੀ।
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## ਇੰਟਰਫੇਸ

### ਪਾਰਟੀਸ਼ਨ ਡਾਇਰੈਕਟਰੀ

- `SchemeCfg`, `PartitionScheme::new`: ਪਾਰਟੀਸ਼ਨ ਕੀ, ਆਯੋਜਨ ਅਤੇ ਰੂਟ ਟੇਬਲ ਪਛਾਣ ਦਾ ਐਲਾਨ; ਬਣਾਉਂਦੇ ਸਮੇਂ ਬਾਉਂਡਰੀ ਚੌੜਾਈ, ਟਾਈਪ ਅਤੇ ਓਵਰਲੈਪ ਦੀ ਜਾਂਚ।
- `PartitionMeta`: ਪਾਰਟੀਸ਼ਨ ਨਾਮ, ਲੌਜਿਕਲ ਟੇਬਲ ਨੰਬਰ, ਫਿਜ਼ਿਕਲ ਟੇਬਲ ਨੰਬਰ, ਵਿਕਲਪਕ `TierPolicy` ਓਵਰਰਾਈਡ ਅਤੇ ਲਾਈਫ਼ਸਿੱਕਲ ਸਥਿਤੀ।
- `PartitionDirectory::route`: ਹਰ ਤਹਿਰ ਦੇ ਪਾਰਟੀਸ਼ਨ ਕੀ ਰਾਹੀਂ ਲੀਫ ਪਾਰਟੀਸ਼ਨ ਤੱਕ ਰਾਉਟ ਕਰਦਾ ਹੈ, `INSERT`/`UPDATE` ਲਈ।
- `PartitionDirectory::prune`: `PartPred` ਨਾਲ ਕਟਾਈ ਕਰਦਾ ਹੈ, ਰੇਂਜ ਕ੍ਰਮ ਵਿੱਚ ਲੀਫ਼ ਸੂਚੀ ਵਾਪਸ ਕਰਦਾ ਹੈ; `Detached` ਪਾਰਟੀਸ਼ਨ ਆਪਣੇ ਅੰਦਰ ਹੀ ਛੱਡੇ ਜਾਂਦੇ ਹਨ।
- `PartitionDirectory::attach`, `create_default`: ਨਵਾਂ ਪਾਰਟੀਸ਼ਨ ਜੋੜਨ ਤੋਂ ਪਹਿਲਾਂ `DEFAULT` ਪਾਰਟੀਸ਼ਨ ਦੀਆਂ ਮੌਜੂਦਾ ਰਾਂ ਦੀ ਸਕੈਨਿੰਗ ਕਰਦਾ ਹੈ; ਨਵੀਂ ਬਾਉਂਡਰੀ ਜਾਂ ਖੁੱਲ੍ਹ ਕੇ ਦੱਸੇ ਹੋਏ ਪਾਰਟੀਸ਼ਨ ਨਾਲ ਟਕਰਾਉਣ 'ਤੇ ਨਕਾਰਾ।
- `PartitionDirectory::set_tier_policy`: ਪਾਰਟੀਸ਼ਨ ਦੇ ਹਿਸਾਬ ਨਾਲ ਟੇਬਲ-ਤਹਿਰੀ ਆਯੋਜਨ 'ਤੇ ਓਵਰਰਾਈਡ; `Hash` ਪਾਰਟੀਸ਼ਨ ਰੇਂਜ-ਆਧਾਰਿਤ ਆਟੋਮੈਟਿਕ ਟਿਅਰਿੰਗ ਨੂੰ ਖਾਰਜ ਕਰਦੇ ਹਨ।
- `begin_detach`, `poll_detach`, `drop_partition`: ਦੋ-ਪੜਾਅ ਵਿੱਚ ਵਿੱਚਾਰੀ; ਪਹਿਲਾਂ ਨਵੀਆਂ ਲੇਖਾਂ ਨੂੰ ਰੋਕਣਾ ਅਤੇ ਉਸ ਪਾਰਟੀਸ਼ਨ ਅਤੇ ਇਸ ਦੇ ਸਬ-ਟ੍ਰੀ ਵਿੱਚ ਹਰ ਲੀਫ ਫਿਜ਼ਿਕਲ ਟੇਬਲ ਦੀਆਂ ਪੁਰਾਣੀਆਂ ਟ੍ਰਾਂਜ਼ੈਕਸ਼ਨਾਂ ਖ਼ਤਮ ਹੋਣ ਦੀ ਉਡੀਕ, ਫਿਰ ਇਹ ਫਿਜ਼ਿਕਲ ਟੇਬਲ ਖ਼ਤਮ ਕਰਨ, ਅਸਫਲ ਹੋਣ 'ਤੇ ਦੁਬਾਰਾ ਸੱਕਦੇ ਹੋ।
- `PartitionDirectory::publication_identity`: `publish_via_partition_root` ਸੱਚ ਹੋਣ 'ਤੇ ਲੌਜਿਕਲ ਟੇਬਲ ਨੰਬਰ ਰੂਟ ਟੇਬਲ ਦਾ ਹੁੰਦਾ ਹੈ, ਫਿਜ਼ਿਕਲ ਟੇਬਲ ਨੰਬਰ ਹਮੇਸ਼ਾ ਲੀਫ ਪਾਰਟੀਸ਼ਨ ਵੱਲ ਇਸ਼ਾਰਾ ਕਰਦਾ ਹੈ।

### ਫੈਨ-ਆਉਟ ਅਤੇ ਕ੍ਰਮ-ਬੱਧ ਅੱਗ-ਟਿਕਾਈ

- `FanoutBudget`: `kv/flow` ਦਾ ਆਦਪਟਿਵ ਵਿੰਡੋ ਪ੍ਰੋਤਸੇਸ਼, `max_in_flight` ਇੱਕ ਵਿੰਡੋ ਵਿੱਚ ਕਨਕਰੰਸੀ ਦੀ ਤੱਟ ਸੀਮਾ ਨਿਰਧਾਰਤ ਕਰਦਾ ਹੈ।
- `AppendPlan::execute`: ਵਿੰਡੋ ਦੇ ਹਿਸਾਬ ਨਾਲ ਸਕੈਨ ਜਿਊਂਦਾ ਹੈ, ਹੋਸਟ ਵਿੰਡੋ ਦੇ ਅੰਦਰ ਸਮਾਨਲਾਈ ਚਲਾਉਂਦਾ ਹੈ; ਵਿੰਡੋ ਗਿਣਤੀ ਪਾਰਟੀਸ਼ਨ ਗਿਣਤੀ ਨਾਲ ਲਿਨੀਅਰ ਵਧਦੀ ਹੈ, ਇੰਨ-ਫਲਾਈਟ ਸਕੈਨਾਂ ਦੀ ਗਿਣਤੀ ਸੀਮਿਤ ਰਹਿੰਦੀ ਹੈ।
- `AppendPlan::execute_stream`: ਹਰ ਪੇਜ ਪੂਰਾ ਹੋਣ 'ਤੇ ਉਸਨੂੰ ਕਾਲਰ ਨੂੰ ਸੌਂਪ ਦਿੱਤਾ ਜਾਂਦਾ ਹੈ, ਪੁਰਾਣੇ ਪਾਰਟੀਸ਼ਨ ਰਾਂ ਨੂੰ ਨਹੀਂ ਰੱਖਿਆ ਜਾਂਦਾ; ਕਾਲਬੈਕ `ControlFlow::Break` ਰਿਟਰਨ ਕਰੇ ਤਾਂ ਤੁਰੰਤ ਰੋਕਿਆ ਜਾਂਦਾ ਹੈ, ਬਾਕੀ ਪਾਰਟੀਸ਼ਨਾਂ ਦੀ ਸਕੈਨਿੰਗ ਨਹੀਂ ਕੀਤੀ ਜਾਂਦੀ, ਅਤੇ ਹਰ ਵਿੰਡੋ ਰਾਊਂਡ ਸ਼ੁਰੂ ਹੋਣ 'ਤੇ ਸਟੇਟਮੈਂਟ ਬਜਟ ਦੀ ਜਾਂਚ ਕੀਤੀ ਜਾਂਦੀ ਹੈ।
- `OrderedAppendPlan`: ਜਦੋਂ `ORDER BY` ਪੂਰੇ ਰੇਂਜ ਪਾਰਟੀਸ਼ਨ ਕੀ ਨਾਲ ਸ਼ੁਰੂ ਹੋਵੇ ਅਤੇ ਕੋਈ ਬਾਕੀ ਫਿਲਟਰ ਪ੍ਰੀਡੀਕੇਟ ਨਾ ਹੋਵੇ, ਤਾਂ ਪਾਰਟੀਸ਼ਨ ਕ੍ਰਮ ਵਿੱਚ ਸਕੈਨ ਕਰ ਕੇ ਅੱਗੇ ਵੇਲੇ ਰੋਕਿਆ ਜਾਂਦਾ ਹੈ; ਡੀਫੌਲਟ ਪਾਰਟੀਸ਼ਨ, ਗ਼ੈਰ-ਰੇਂਜ ਆਯੋਜਨ ਜਾਂ ਗ਼ੈਰ-ਅਲਾਈਨਡ ਆਰਡਰਿੰਗ ਆਪਣੇ ਅੰਦਰ ਹੀ ਆਮ `Append` ਵਿੱਚ ਵਾਪਸ ਹੋ ਜਾਂਦੇ ਹਨ। ਛੋਟਾ ਪੇਜ ਖ਼ਤਮ ਨਾ ਹੋਣਾ ਹੋਸਟ ਦੇ ਸਮਝੌਤੇ ਦੀ ਉਲੰਘਾ ਮੰਨਿਆ ਜਾਂਦਾ ਹੈ।

### ਕ੍ਰਾਸ-ਪਾਰਟੀਸ਼ਨ ਰਾ ਟ੍ਰਾਂਸਫ਼ਰ

- `MovePlan`: ਸੋਰ/ਟੀਚਤ ਪਾਠ, ਦੋ ਤਹਿਰਾਂ ਦੇ ਪਾਰਟੀਸ਼ਨ ਕੀ, ਪੁਰਾਣੀ ਅਤੇ ਨਵੀਂ ਰਾਂ ਅਤੇ ਉਨ੍ਹਾਂ ਦੇ ਇੰਡੈਕਸ ਆਈਟਮ, ਦੁਬਾਰਾ ਜਾਂਚ ਲਈ ਯੂਨੀਕ ਕੰਸਟ੍ਰੇਂਟ।
- `move_row`: ਪੁਰਾਣੀ ਰਾਂ ਨੂੰ ਲਾਕ ਕਰ ਕੇ ਜਾਂਚਦਾ ਹੈ ਕਿ ਉਸ ਦਾ ਮੁੱਲ ਪਲਾਨ ਵਿੱਚ ਪੁਰਾਣੀ ਰਾਂ ਨਾਲ ਮੇਲ ਖਾਂਦਾ ਹੈ, ਪੁਰਾਣੀ ਰਾਂ ਅਤੇ ਇੰਡੈਕਸ ਕੱਟ ਕੇ ਟੀਚਤ ਬਾਉਂਡਰੀ ਅਤੇ ਯੂਨੀਕ ਕੰਸਟ੍ਰੇਂਟ ਦੀ ਜਾਂਚ ਕਰਦਾ ਹੈ, ਨਵੀਂ ਰਾਂ ਅਤੇ ਇੰਡੈਕਸ ਭਰਦਾ ਹੈ, PostgreSQL ਕ੍ਰਮ ਅਨੁਸਾਰ `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` ਅਤੇ `RETURNING` ਟਰਿਗਰ ਹੁੰਦੇ ਹਨ; `BEFORE UPDATE` ਈਵੈਂਟ OLD ਅਤੇ NEW ਮੁੱਲ ਦੋਵੇਂ ਲਿਆਉਂਦਾ ਹੈ। ਲਾਕ ਕੀਤਾ ਮੁੱਲ ਨਾ ਮੇਲਣ 'ਤੇ `40001` ਰਿਟਰਨ ਹੁੰਦਾ ਹੈ, ਤਾਂ ਜੋ ਪੈਰਲਲ-ਅੱਪਡੇਟ ਹੋਈ ਰਾਂ ਗਲਤੀ ਨਾਲ ਟ੍ਰਾਂਸਫ਼ਰ ਨਾ ਹੋਵੇ।
- ਸੋਰ ਅਤੇ ਟੀਚਤ ਫਿਜ਼ਿਕਲ ਟੇਬਲ ਵੱਖਰੇ ਹੋਣ 'ਤੇ `MoveTxnReq::forbid_one_pc` ਹਮੇਸ਼ਾ ਸੱਚ ਹੁੰਦਾ ਹੈ; ਬੈਕਐਂਡ ਇੱਕ-ਪੌਰਟੀ ਕਮਿੱਟ ਵਾਪਸ ਕਰੇ ਤਾਂ ਐਰਰ ਆਉਂਦਾ ਹੈ।
- `MoveHost`: ਟ੍ਰਾਂਜ਼ੈਕਸ਼ਨ ਦੇ ਅੰਦਰ ਲਾਕ, ਰਾਂ ਅਤੇ ਇੰਡੈਕਸ ਪੜ੍ਹ-ਲੇਖਣ, ਯੂਨੀਕੀਟੀ ਪ੍ਰੋਬ, ਟਰਿਗਰਾਂ ਦਾ `!Send` ਹੋਸਟ ਰੋਲ।
