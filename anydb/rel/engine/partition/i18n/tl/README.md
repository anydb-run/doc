# anydb_partition

Ang declarative partition layer ng anydb.

Ang `RANGE`, `LIST`, `HASH`, at ang multi-level sub-partitioning ay nagbabahagi ng iisang partition directory. Bawat partition ay may sariling `phys_table_id`; ang `DROP PARTITION` ay nangangailangan lamang ng pag-destroy ng isang physical range, kaya ang tagal nito ay hindi nakadepende sa bilang ng mga nakaraang row.

Hindi umaasa ang partition pruning sa `TypePartitionTableScan` na hindi pa naipapatupad sa TiKV: una, ginagawa ng planner ang pruning ayon sa predicate, pagkatapos ay pinalalawak ang mga tumutugmang partition sa isang bounded-concurrency `Append`. Ang range routing ay binary search sa mga consecutive boundary, ang list routing ay isang normalized tuple lookup, at ang hash routing ay isang modulo lookup.

Kapag magkaiba ang source at target na physical table sa isang cross-partition `UPDATE`, ipinagbabawal ang one-phase commit at isinasama ito sa iisang Percolator transaction. Para sa pag-refresh ng materialized view at incremental maintenance ng CDC, tingnan ang `anydb_ddl`.

## Paggamit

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
  // Kapag isang partition lang ang tumugma, isang beses lang ang magpapadala ng scan; kahit libu-libong partition ang tumugma, hindi pa rin lalampas sa budget ang window.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Mga interface

### Partition directory

- `SchemeCfg`, `PartitionScheme::new`: idinedeklara ang partition key, strategy, at root table identity; habang kinokonstruct, sinusuri ang lapad ng boundary, type, at overlap.
- `PartitionMeta`: pangalan ng partition, logical table ID, physical table ID, opsyonal na `TierPolicy` override, at lifecycle state.
- `PartitionDirectory::route`: nagro-route sa mga leaf partition ayon sa partition key ng bawat layer, para magamit ng `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: ginagawang prune ayon sa `PartPred` at nagbabalik ng listahan ng mga leaf na nakaayos ayon sa range order; awtomatikong hindi isinasama ang mga `Detached` na partition.
- `PartitionDirectory::attach`, `create_default`: bago magdagdag ng partition, ini-scan ang mga umiiral na row sa `DEFAULT` na partition; tinatanggihan ang operasyon kapag tumugma sa bagong boundary o sa isang tahasang partition.
- `PartitionDirectory::set_tier_policy`: nag-o-override sa table-level policy ayon sa partition; tinatanggihan ng `Hash` na partition ang range-based na automatic tiering.
- `begin_detach`, `poll_detach`, `drop_partition`: two-phase na detach; una, tinatanggihan ang mga bagong write at hinihintay na matapos ang mga lumang transaction sa partition na iyon at sa bawat leaf physical table sa ilalim nito, saka piniputol ang mga physical table na iyon. Maaaring ulitin ang tawag kung mabigo.
- `PartitionDirectory::publication_identity`: kapag totoo ang `publish_via_partition_root`, ang logical table ID ay kinukuha mula sa root table; ang physical table ID ay palaging tumuturo sa leaf partition.

### Fanout at ordered early stop

- `FanoutBudget`: nagbabalot sa adaptive window ng `kv/flow`; tinutukoy ng `max_in_flight` ang concurrency ceiling sa isang window.
- `AppendPlan::execute`: nagsusumite ng scan ayon sa window; sabay-sabay itong isinasagawa ng host sa loob ng window. Lumalaki nang linear ang bilang ng window kasabay ng bilang ng partition, habang nananatiling bounded ang bilang ng mga in-flight scan.
- `AppendPlan::execute_stream`: sa bawat makumpletong page, ipinapasa ito sa caller para i-consume at hindi iniingatan ang mga nakaraang partition row; kapag nagbalik ang callback ng `ControlFlow::Break`, agad itong humihinto at hindi na i-scan ang mga sumunod na partition. Sinusuri rin ang statement budget sa simula ng bawat window round.
- `OrderedAppendPlan`: kapag nagsisimula ang `ORDER BY` sa buong range partition key at walang natitirang filter predicate, nag-i-scan ito ayon sa partition order at maagang humihinto; awtomatikong babalik sa ordinaryong `Append` para sa default partition, non-range strategy, o hindi naka-align na sort. Ang hindi pagubos sa maikling page ay ituturing na host violation.

### Paglipat ng row sa pagitan ng mga partition

- `MovePlan`: source/target path, dalawang layer ng partition key, lumang row at bagong row kasama ang mga index entry nito, at mga unique constraint na kailangang muling suriin.
- `move_row`: ni-lock ang lumang row at tinitiyak na tumutugma ang mga value nito sa lumang row sa plano; binubura ang lumang row at mga index nito, sinusuri ang target boundary at mga unique constraint, at ini-insert ang bagong row at mga index nito. Ayon sa pagkakasunod-sunod ng PostgreSQL, pinu-trigger ang `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT`, at `RETURNING`; dala rin ng `BEFORE UPDATE` event ang mga value ng OLD at NEW. Kapag hindi magkatugma ang mga naka-lock na value, nagbabalik ng `40001` para maiwasan ang paglipat ng row na binago na ng sabay-sabay na transaction.
- Kapag magkaiba ang source at target na physical table, palaging totoo ang `MoveTxnReq::forbid_one_pc`; magbabalik pa rin ang backend ng error kapag sinubukan ang one-phase commit.
- `MoveHost`: ang `!Send` host role para sa pag-lock sa loob ng transaction, pagbasa/pagsulat ng mga row at index, unique constraint probing, at pag-trigger ng mga trigger.
