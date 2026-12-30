# anydb_index

Mga secondary index, clustered value, vector index, at online backfill ng anydb.

Mahigpit na naka-align sa TiKV 9 `IndexScanExecutor` ang key-value encoding: isinusulat ang unique clustered index sa `IndexValueForClusteredIndexVersion1`, habang idinaragdag ang handle sa dulo ng key para sa mga ordinaryong index; parehong may tiyak na semantika ang `NULLS DISTINCT` at `NULLS NOT DISTINCT` ng PostgreSQL. Ang mga partial index at expression index ay sinusuri muna nang lokal bago isulat; ang mga column na sakop ng `INCLUDE` ay iniimbak bilang lokal na value at dine-decode ng `KvScan` sa halip na i-pushdown sa TiKV.

Nagbibigay ang vector index ng KV adjacency table at binary layout para sa `VectorFloat32`, na naka-partition ayon sa `[0x04, scope]` ng Mode A, at sumusuporta sa L2, cosine, at inner-product retrieval. Ang online index creation ay gumagamit ng state machine na `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`, kung saan `Public` lamang ang nakikita ng optimizer.

## Paggamit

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

  // I-decode ang mga key column, INCLUDE column, at handle nang hindi na kailangang bumalik sa table.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Mga interface

### Key at value

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` na may takdang walong byte; ang `Common` (kabilang ang lahat ng Mode A table) ay gumagamit ng versioned header na `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: tinutukoy kung idaragdag ang handle at value marker batay sa `UNIQUE NULLS [NOT] DISTINCT`; ang `IndexSpec::key_of` ay nag-e-encode lamang ng key para muling magamit sa pag-delete at pag-overwrite ng index.
- Sa unang paggamit ng `IndexSpec`, ini-cache nito ang shared key prefix, kaya hindi na kailangang paulit-ulit na i-validate ang layout para sa mga susunod na entry at sa pag-decode.
- `IndexSpec::decode`: ibinabalik ang mga key column, `INCLUDE` column, at handle.
- `supports_tikv_index_pushdown`: nagbabalik ng `false` kapag mayroong `INCLUDE` column.

### Mga partial index at expression index

- `ExprPlan`: kinocompile mula sa mga byte sa directory gamit ang `compile_expr`, at muling ginagamit ang flat IR evaluation ng `anydb_expr`.
- `Maintainer::on_update`: kapag nagbago ang predicate sa pagitan ng `false/NULL <-> true`, ang kaukulang entry lamang ang idinaragdag o binubura.

### Vector index

- `KvHnsw`: mga key range para sa adjacency row, vector row, tombstone row, at queue na naghihintay ng merge; likas na hiwalay ang mga scope ng Mode A.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: para sa pag-write, merge, tombstone, at retrieval; sa retrieval, kinukumpleto ito gamit ang bounded neighborhood sa sparse graph, kaya hindi ito nauuwi sa full vector scan.
- `KvHnswIndex::with_logical_prefix`: pinapal
- `KvHnswIndex::with_hnsw_params`：Tinutukoy ang `M` at `EF_CONSTRUCTION` na ginagamit kapag unang isinusulat ang configuration row.
- `UpperLayerCache`：Read-only cache para sa mga adjacent row na nakabase sa `BoundedLru`; kapag may hit, hindi na kailangang magbasa pa ng mga tombstone row, at sa merge, ang mga susi lamang na na-rewrite ang mawawalan ng bisa.

### Online Backfill

- `IndexState`：`Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`：Batay sa estado, tinutukoy kung gagawin ang maintenance ng insert at delete.
- `write_reorg_batch`：Sa isang TiKV transaction, nagsusulat ng may hangganang bilang ng mga historical entry; kapag ang one-phase commit ay nagbalik ng `one_pc_commit_ts`, direktang nagtatapos nang hindi na nagpapadala ng `Commit`. Sa two-phase commit, kinukuha ang mas mataas na halaga sa pagitan ng `min_commit_ts` at `tso`; kapag nabigo ang commit, susubukang i-rollback ang mga lock. Ang mga `NULLS DISTINCT` na na-downgrade na entry ay hindi na dinadagdagan ng `Assertion::NotExist`, kaya ang paulit-ulit na backfill ay hindi na magbubunga ng maling unique conflict.
