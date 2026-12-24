# anydb_partition

anydb の宣言的パーティション層。

`RANGE`、`LIST`、`HASH` および多層サブパーティションは 1 つのパーティションディレクトリを共用する。各パーティションは独立した `phys_table_id` を持ち、`DROP PARTITION` は物理区間を 1 つ破棄するだけで済み、所要時間は過去の実行数とは無関係である。

パーティションプルーニングは TiKV に未実装の `TypePartitionTableScan` に依存しない：プランナーはまず述語でプルーニングし、該当パーティションを有界並列の `Append` に展開する。レンジルーティングは連続境界上の二分探索、リストルーティングは正規化済みタプルの単一参照、ハッシュルーティングは単一の剰余演算参照である。

パーティションまたがる `UPDATE` は、ソースとターゲットの物理テーブルが異なる場合、1フェーズコミットを禁止し、一貫して Percolator トランザクション 1 件を経由する。物化ビューの更新と CDC の増分メンテナンスは `anydb_ddl` を参照。

## 使い方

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
  // 1 つのパーティションに該当した場合はスキャンを 1 回のみ発行；1 万以上のパーティションに該当してもウィンドウは予算を超えない。
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## インターフェース

### パーティションディレクトリ

- `SchemeCfg`、`PartitionScheme::new`：パーティションキー、戦略、ルートテーブルのアイデンティティを宣言；構築時に境界幅、型、重複を検証。
- `PartitionMeta`：パーティション名、論理テーブル番号、物理テーブル番号、任意の `TierPolicy` オーバーライドとライフサイクル状態。
- `PartitionDirectory::route`：各レイヤーのパーティションキーでリーフパーティションにルーティングし、`INSERT`/`UPDATE` に使用。
- `PartitionDirectory::prune`：`PartPred` でプルーニングし、レンジ順に並べたリーフリストを返す；`Detached` パーティションは自動除外。
- `PartitionDirectory::attach`、`create_default`：新規パーティション追加前に `DEFAULT` パーティションの既存行をスキャンし、新区間境界または明示パーティションにヒットした場合は拒否。
- `PartitionDirectory::set_tier_policy`：パーティション単位でテーブルレベル戦略をオーバーライド；`Hash` パーティションはレンジベースの自動階層化を拒否。
- `begin_detach`、`poll_detach`、`drop_partition`：2フェーズのデタッチ；まず新規書き込みを拒否し、該当パーティションとそのサブツリー配下の各リーフ物理テーブルの旧トランザクションが排空するのを待った後、これらの物理テーブルを破棄する。失敗時は再呼び出し可能。
- `PartitionDirectory::publication_identity`：`publish_via_partition_root` が真の場合、論理テーブル番号はルートテーブルを採る。物理テーブル番号は常にリーフパーティションを指す。

### ファンアウトと順序付き早期停止

- `FanoutBudget`：`kv/flow` のアダプティブウィンドウをラップし、`max_in_flight` が単一ウィンドウの並列上限を決定。
- `AppendPlan::execute`：ウィンドウ単位でスキャンを投入し、ホストはウィンドウ内で並列実行。ウィンドウ数はパーティション数に比例して線形増加し、同時実行中のスキャン数は有界を維持。
- `AppendPlan::execute_stream`：1 ページ完了ごとに呼び出し側に消費させ、過去のパーティション行は保持しない；コールバックが `ControlFlow::Break` を返した時点で即停止し、以降のパーティションのスキャンを行わず、各ウィンドウラウンド開始時にステートメント予算を確認。
- `OrderedAppendPlan`：`ORDER BY` が完全なレンジパーティションキーで始まり、残存フィルタ述語がない場合、パーティション順でスキャンし早期終了する；デフォルトパーティション、非レンジ戦略、非アライメントソートの場合、通常の `Append` に自動フォールバック。短ページが未処理で残った場合はホストの規約違反とみなされる。

### パーティションまたがる行移動

- `MovePlan`：ソース/ターゲットパス、2 層のパーティションキー、旧行と新行およびそのインデックス項目、再確認が必要な一意制約。
- `move_row`：旧行をロックし、その値が計画内の旧行と一致するか検証、旧行とインデックスを削除、ターゲット境界と一意制約を検証、新行とインデックスを挿入、PostgreSQL の順序で `BEFORE UPDATE`、`BEFORE/AFTER DELETE`、`BEFORE/AFTER INSERT`、`RETURNING` をトリガー；`BEFORE UPDATE` イベントは OLD と NEW の値を同時に携行。ロック値が一致しない場合は `40001` を返し、並行修正された行の移動を回避する。
- ソースとターゲットの物理テーブルが異なる場合、`MoveTxnReq::forbid_one_pc` は常に真；バックエンドが 1 フェーズコミットを返した場合はエラー。
- `MoveHost`：トランザクション内のロック取得、行とインデックスの読み書き、一意性プローブ、トリガーの `!Send` ホストロール。
