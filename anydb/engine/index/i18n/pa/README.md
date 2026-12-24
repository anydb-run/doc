# anydb_index

anydb ਦੇ ਸੈਕੰਡਰੀ ਇੰਡੈਕਸ, ਕਲਸਟਰਡ ਮੁੱਲ, ਵੈਕਟਰ ਇੰਡੈਕਸ ਅਤੇ ਆਨਲਾਈਨ ਰੀਫਿਲਿੰਗ।

ਕੀ-ਵੈਲਿਊ ਐਨਕੋਡਿੰਗ ਨੂੰ TiKV 9 `IndexScanExecutor` ਨਾਲ ਸਖ਼ਤੀ ਨਾਲ ਅਲਾਈਨ ਕੀਤਾ ਗਿਆ ਹੈ: ਅਨਿੱਥ ਕਲਸਟਰਡ ਇੰਡੈਕਸ ਨੂੰ `IndexValueForClusteredIndexVersion1` ਵਿੱਚ ਲਿਖਿਆ ਜਾਂਦਾ ਹੈ, ਸਧਾਰਨ ਇੰਡੈਕਸ ਹੈਂਡਲ ਨੂੰ ਕੀ ਦੇ ਅੰਤ ਵਿੱਚ ਜੋੜਦੇ ਹਨ, PostgreSQL ਦੇ `NULLS DISTINCT` ਅਤੇ `NULLS NOT DISTINCT` ਦੋਵਾਂ ਦੇ ਨਿਰਧਾਰਤ ਅਰਥ ਹਨ। ਭਾਗਿਕ ਇੰਡੈਕਸ ਅਤੇ ਐਕਸਪ੍ਰੈਸ਼ਨ ਇੰਡੈਕਸ ਨੂੰ ਲਿਖਣ ਤੋਂ ਪਹਿਲਾਂ ਸਥਾਨਕ ਤੌਰ 'ਤੇ ਮੁਲਾਂਕਣ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, `INCLUDE` ਕਵਰ ਕੀਤੇ ਕਾਲਮਾਂ ਦੇ ਸਥਾਨਕ ਮੁੱਲ ਸੰਭਾਲੇ ਜਾਂਦੇ ਹਨ ਅਤੇ `KvScan` ਦੁਆਰਾ ਡੀਕੋਡ ਕੀਤੇ ਜਾਂਦੇ ਹਨ, TiKV ਤੱਕ ਪੁਸ਼ ਨਹੀਂ ਕੀਤੇ ਜਾਂਦੇ।

ਵੈਕਟਰ ਇੰਡੈਕਸ KV ਨੇਬਰਹੁੱਡ ਟੇਬਲ ਅਤੇ `VectorFloat32` ਬਾਈਨਰੀ ਲੇਆਉਟ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ, Mode A ਦੇ `[0x04, scope]` ਪਾਰਟੀਸ਼ਨ ਅਨੁਸਾਰ ਵੰਡਿਆ ਜਾਂਦਾ ਹੈ, ਅਤੇ L2, ਕੋਸਾਈਨ ਅਤੇ ਡਾਟ ਪ੍ਰੋਡਕਟ ਰੀਟ੍ਰੀਵਲ ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਹੈ। ਆਨਲਾਈਨ ਇੰਡੈਕਸ ਬਣਾਉਣ ਲਈ `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` ਸਟੇਟ ਮਸ਼ੀਨ ਵਰਤੀ ਜਾਂਦੀ ਹੈ; ਕੇਵਲ `Public` ਸਟੇਟ ਆਪਟੀਮਾਈਜ਼ਰ ਲਈ ਦਿਖਾਈ ਦਿੰਦੀ ਹੈ।

## ਵਰਤੋਂ

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // ਕੀ ਕਾਲਮਾਂ, `INCLUDE` ਕਾਲਮਾਂ ਅਤੇ ਹੈਂਡਲ ਨੂੰ ਡੀਕੋਡ ਕਰੋ; ਟੇਬਲ ਵਿੱਚ ਵਾਪਸ ਜਾਣ ਦੀ ਲੋੜ ਨਹੀਂ।
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## ਇੰਟਰਫੇਸ

### ਕੀ ਅਤੇ ਮੁੱਲ

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`।
- `Handle`: `Int` ਨਿਸ਼ਚਿਤ ਅੱਠ ਬਾਈਟ; `Common` (ਸਾਰੇ Mode A ਟੇਬਲਾਂ ਸਮੇਤ) ਵਰਜ਼ਨਡ ਹੈੱਡਰ `tail_len | 125 | 1 | 127 | u16_be(len)` ਵਰਤਦਾ ਹੈ।
- `IndexSpec::entry`: `UNIQUE NULLS [NOT] DISTINCT` ਦੇ ਆਧਾਰ 'ਤੇ ਤੈਅ ਕਰਦਾ ਹੈ ਕਿ ਹੈਂਡਲ ਅਤੇ ਵੈਲਿਊ ਟੈਗ ਜੋੜੇ ਜਾਣ ਜਾਂ ਨਹੀਂ; `IndexSpec::key_of` ਕੇਵਲ ਕੀ ਐਨਕੋਡ ਕਰਦਾ ਹੈ, ਜਿਸਨੂੰ ਡਿਲੀਸ਼ਨ ਅਤੇ ਓਵਰਰਾਈਟਿੰਗ ਇੰਡੈਕਸ ਵਿੱਚ ਮੁੜ ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ।
- `IndexSpec` ਪਹਿਲੀ ਵਾਰ ਵਰਤੇ ਜਾਣ 'ਤੇ ਸਾਂਝੀ ਕੀ ਪ੍ਰੀਫਿਕਸ ਨੂੰ ਕੈਸ਼ ਕਰਦਾ ਹੈ; ਬਾਅਦ ਦੇ ਐਂਟਰੀ ਅਤੇ ਡੀਕੋਡਿੰਗ ਵਿੱਚ ਲੇਆਉਟ ਦੀ ਦੁਬਾਰਾ ਜਾਂਚ ਨਹੀਂ ਕੀਤੀ ਜਾਂਦੀ।
- `IndexSpec::decode`: ਕੀ ਕਾਲਮਾਂ, `INCLUDE` ਕਾਲਮਾਂ ਅਤੇ ਹੈਂਡਲ ਨੂੰ ਮੁੜ ਬਹਾਲ ਕਰਦਾ ਹੈ।
- `supports_tikv_index_pushdown`: `INCLUDE` ਕਾਲਮ ਮੌਜੂਦ ਹੋਣ 'ਤੇ `false` ਲਾਉਂਦਾ ਹੈ।

### ਭਾਗਿਕ ਇੰਡੈਕਸ ਅਤੇ ਐਕਸਪ੍ਰੈਸ਼ਨ ਇੰਡੈਕਸ

- `ExprPlan`: `compile_expr` ਦੁਆਰਾ ਡਾਇਰੈਕਟਰੀ ਵਿੱਚ ਮੌਜੂਦ ਬਾਈਟਾਂ ਤੋਂ ਕੰਪਾਈਲ ਕੀਤਾ ਜਾਂਦਾ ਹੈ ਅਤੇ `anydb_expr` ਦੇ ਫਲੈਟ IR ਮੁਲਾਂਕਣ ਨੂੰ ਮੁੜ ਵਰਤਦਾ ਹੈ।
- `Maintainer::on_update`: ਜਦੋਂ ਪ੍ਰੈਡੀਕੇਟ `false/NULL <-> true` ਵਿਚਕਾਰ ਬਦਲਦਾ ਹੈ, ਤਾਂ ਕੇਵਲ ਸੰਬੰਧਿਤ ਐਂਟਰੀਆਂ ਜੋੜੀਆਂ ਜਾਂ ਹਟਾਈਆਂ ਜਾਂਦੀਆਂ ਹਨ।

### ਵੈਕਟਰ ਇੰਡੈਕਸ

- `KvHnsw`: ਨੇਬਰਹੁੱਡ ਰੋਆਂ, ਵੈਕਟਰ ਰੋਆਂ, ਟੌਮਬਸਟੋਨ ਰੋਆਂ ਅਤੇ ਮਰਜ ਕੀਤੇ ਜਾਣ ਵਾਲੀ ਕਤਾਰ ਲਈ ਕੀ-ਅੰਤਰਾਲ; Mode A ਦੇ ਸਕੋਪ ਸੁਭਾਵਿਕ ਤੌਰ 'ਤੇ ਇੱਕ-ਦੂਜੇ ਤੋਂ ਵੱਖਰੇ ਰਹਿੰਦੇ ਹਨ।
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: ਲਿਖਣਾ, ਮਰਜ ਕਰਨਾ, ਟੌਮਬਸਟੋਨ ਲਗਾਉਣਾ ਅਤੇ ਰੀਟ੍ਰੀਵ ਕਰਨਾ; ਰੀਟ੍ਰੀਵਲ ਵਿਰਲ ਗ੍ਰਾਫ਼ 'ਤੇ ਸੀਮਿਤ ਨੇਬਰਹੁੱਡ ਨਾਲ ਪੂਰਾ ਕੀਤਾ ਜਾਂਦਾ ਹੈ ਅਤੇ ਪੂਰੇ ਵੈਕਟਰ ਸਕੈਨ ਵਿੱਚ ਨਹੀਂ ਬਦਲਦਾ।
- `KvHnswIndex::with_logical_prefix`: ਕਾਲਰ ਦੇ ਲੌਜੀਕਲ ਪ੍ਰੀਫਿਕਸ ਨਾਲ SQL ਫਿਜ਼ੀਕਲ ਟੇਬਲ ਪ੍ਰੀਫਿਕਸ ਨੂੰ ਬਦਲਦਾ ਹੈ, ਤਾਂ ਜੋ Valkey Search ਵਰਗੇ ਗੈਰ-SQL ਇੰਜਣ ਵੱਖਰੇ ਆਰਗਨਾਈਜ਼ੇਸ਼ਨ ਅਤੇ ਰੀਸਾਈਕਲ ਡੋਮੇਨਾਂ ਵਿੱਚ ਇੱਕੋ ਇੰਪਲੀਮੈਂਟੇਸ਼ਨ ਸਾਂਝੀ ਕਰ ਸਕਣ।
- `KvHnswIndex::with_hnsw_params`: ਪਹਿਲੀ ਵਾਰ ਲਿਖੇ ਜਾਣ ਵਾਲੇ ਕੰਫਿਗਰੇਸ਼ਨ ਰੋ ਲਈ ਵਰਤੇ ਜਾਣ ਵਾਲੇ `M` ਅਤੇ `EF_CONSTRUCTION` ਨਿਰਧਾਰਤ ਕਰਦਾ ਹੈ।
- `UpperLayerCache`: `BoundedLru` 'ਤੇ ਆਧਾਰਿਤ ਨੇਬਰਹੁੱਡ ਰੋਆਂ ਦਾ ਕੇਵਲ-ਪੜ੍ਹਨ ਵਾਲਾ ਕੈਸ਼; ਹਿੱਟ ਹੋਣ 'ਤੇ ਟੌਮਬਸਟੋਨ ਰੋਆਂ ਵਾਧੂ ਤੌਰ 'ਤੇ ਨਹੀਂ ਪੜ੍ਹੀਆਂ ਜਾਂਦੀਆਂ, ਅਤੇ ਮਰਜਿੰਗ ਕੇਵਲ ਬਦਲੀਆਂ ਗਈਆਂ ਕੀਆਂ ਨੂੰ ਅਮਾਨ ਕਰਦੀ ਹੈ।

### ਆਨਲਾਈਨ ਰੀਫਿਲਿੰਗ

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`।
- `Maintainer::on_insert`, `on_delete`, `backfill`: ਸਟੇਟ ਅਨੁਸਾਰ ਤੈਅ ਕਰਦੇ ਹਨ ਕਿ ਲਿਖਣ ਅਤੇ ਡਿਲੀਸ਼ਨ ਨੂੰ ਮੈਂਟੇਨ ਕਰਨਾ ਹੈ ਜਾਂ ਨਹੀਂ।
- `write_reorg_batch`: ਇੱਕ TiKV ਟ੍ਰਾਂਜੈਕਸ਼ਨ ਵਿੱਚ ਸੀਮਿਤ ਗਿਣਤੀ ਵਿੱਚ ਇਤਿਹਾਸਕ ਐਂਟਰੀਆਂ ਲਿਖਦਾ ਹੈ; ਪਹਿਲੇ ਪੜਾਅ ਦੀ ਕਮਿਟ `one_pc_commit_ts` ਵਾਪਸ ਕਰੇ ਤਾਂ ਸਿੱਧਾ ਸਮਾਪਤ ਹੋ ਜਾਂਦਾ ਹੈ, ਕੋਈ ਵਾਧੂ `Commit` ਨਹੀਂ ਭੇਜਿਆ ਜਾਂਦਾ। ਦੋ-ਪੜਾਅ ਕਮਿਟ ਵਿੱਚ `min_commit_ts` ਅਤੇ `tso` ਵਿੱਚੋਂ ਵੱਧ ਮੁੱਲ ਲਿਆ ਜਾਂਦਾ ਹੈ; ਕਮਿਟ ਨਾਕਾਮ ਹੋਣ 'ਤੇ ਲੌਕ ਨੂੰ ਯਥਾਸੰਭਵ ਰੋਲਬੈਕ ਕੀਤਾ ਜਾਂਦਾ ਹੈ। `NULLS DISTINCT` ਡਿਗਰੇਡ ਐਂਟਰੀਆਂ ਨੂੰ ਹੁਣ `Assertion::NotExist` ਨਹੀਂ ਜੋੜਿਆ ਜਾਂਦਾ, ਇਸ ਲਈ ਦੁਬਾਰਾ ਰੀਫਿਲ ਕਰਨ 'ਤੇ ਗ਼ਲਤ ਯੂਨੀਕਨੈੱਸ ਟਕਰਾਅ ਦਾ ਪਤਾ ਨਹੀਂ ਲੱਗੇਗਾ।
