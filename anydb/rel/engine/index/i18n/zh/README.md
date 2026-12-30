# anydb_index

anydb 的二级索引、聚簇值、向量索引与在线回填。

键值编码把唯一聚簇索引写成 `IndexValueForClusteredIndexVersion1`，普通索引把句柄追加到键尾，PostgreSQL 的 `NULLS DISTINCT` 与 `NULLS NOT DISTINCT` 都有确定语义。部分索引与表达式索引在写入前本地求值，`INCLUDE` 覆盖列存入本地值，由 `KvScan` 解码而无需回表。

向量索引在共享的 `t{phys_id}_i{index_id}` 前缀下提供 KV 邻接表，向量行以原始小端 `f32` 存放，单字节行标记区分邻接/墓碑行、向量载荷与待合并队列；SQL 向量数据使用 `VectorFloat32` 编解码。检索支持 L2、余弦与内积。在线建索引用 `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` 状态机，只有 `Public` 对优化器可见。

## 使用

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

  // 解码回键列、INCLUDE 列与句柄，无需回表。
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## 接口

### 键与值

- `index_key`：`t{phys_id}_i{index_id}{key columns}{handle?}`。
- `Handle`：`Int` 固定八字节；`Common`（通用句柄表）使用版本化头 `tail_len | 125 | 1 | 127 | u16_be(len)`。
- `IndexSpec::entry`：按 `UNIQUE NULLS [NOT] DISTINCT` 决定是否追加句柄以及值标记；`IndexSpec::key_of` 只编码键，供删除与覆盖索引复用。
- `IndexSpec` 首次使用时缓存共享键前缀，后续条目与解码不再重复校验布局。
- `IndexSpec::decode`：还原键列、`INCLUDE` 列与句柄。

### 部分索引与表达式索引

- `ExprPlan`：由 `compile_expr` 从目录中的字节编译，复用 `anydb_expr` 的扁平 IR 求值。
- `Maintainer::on_update`：谓词在 `false/NULL <-> true` 间变化时，只增删对应的条目。

### 向量索引

- 余弦距离用 `vec_dist::l2_norm_f32` 计算范数。范数和点积都用双精度累加，保持近邻的排序规则。
- `KvHnsw`：邻接/墓碑行、向量行与待合并队列的键前缀（`adjacency_range`、`vector_prefix`、`delta_prefix`），按索引前缀自然隔离。
- `KvHnswIndex::put_node`、`enqueue`、`flush_delta`、`mark_tombstone`、`search`：写入、合并、墓碑与检索；检索在稀疏图上用有界邻域补全，不会退化为全量向量扫描。
- `KvHnswIndex::with_logical_prefix`：用调用方逻辑前缀替换 SQL 物理表前缀，供 Valkey Search 等非 SQL 引擎在独立组织与回收域共用同一实现。
- `KvHnswIndex::with_hnsw_params`：指定首次写入配置行时使用的 `M` 与 `EF_CONSTRUCTION`。

### 在线回填

- `IndexState`：`Absent`、`DeleteOnly`、`WriteOnly`、`WriteReorg`、`Public`。
- `Maintainer::on_insert`、`on_delete`、`backfill`：按状态决定是否维护写入与删除。
- `write_reorg_batch`：在一个 KV 事务中写入有界数量的历史条目；一阶段提交返回 `one_pc_commit_ts` 时直接结束，不补发 `Commit`。两阶段提交取 `min_commit_ts` 与 `tso` 的较大值，提交失败会尽力回滚锁。`NULLS DISTINCT` 降级条目不再附加 `Assertion::NotExist`，重复回填不会误判唯一冲突。
