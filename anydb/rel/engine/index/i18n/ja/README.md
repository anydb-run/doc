# anydb_index

anydb のセカンダリインデックス、クラスタリング値、ベクトルインデックス、およびオンラインバックフィル。

キーと値のエンコーディングは TiKV 9 の `IndexScanExecutor` に厳密に準拠します。一意クラスタリングインデックスは `IndexValueForClusteredIndexVersion1` に書き込まれ、通常インデックスはハンドルをキー末尾に追加します。PostgreSQL の `NULLS DISTINCT` と `NULLS NOT DISTINCT` はいずれも明確なセマンティクスを持ちます。部分インデックスと式インデックスは書き込み前にローカルで評価され、`INCLUDE` カバレッジ列はローカル値として保存されます。デコードは `KvScan` が行い、TiKV へのプッシュダウンはしません。

ベクトルインデックスは KV 隣接リストと `VectorFloat32` のバイナリレイアウトを提供し、Mode A の `[0x04, scope]` でパーティション化します。L2、コサイン類似度、内積の検索に対応します。オンラインインデックス作成は `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` の状態マシンを用い、`Public` のみがオプティマイザに可視化されます。

## 使用方法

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

  // キー列、INCLUDE 列、ハンドルをデコードし、テーブルへの参照（バックテーブル）は不要です。
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## インターフェース

### キーと値

- `index_key`：`t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`。
- `Handle`：`Int` は固定 8 バイト。`Common`（Mode A の全テーブルを含む）はバージョン付きヘッダー `tail_len | 125 | 1 | 127 | u16_be(len)` を使用します。
- `IndexSpec::entry`：`UNIQUE NULLS [NOT] DISTINCT` に基づいてハンドルの追加と値マーキングの有無を判定します。`IndexSpec::key_of` はキーのみをエンコードし、削除およびカバリングインデックスで再利用できます。
- `IndexSpec` は初回使用時に共有キープレフィックスをキャッシュし、以降のエントリ生成およびデコードではレイアウトの再検証を行いません。
- `IndexSpec::decode`：キー列、`INCLUDE` 列、ハンドルを復元します。
- `supports_tikv_index_pushdown`：`INCLUDE` 列が存在する場合 `false` を返します。

### 部分インデックスと式インデックス

- `ExprPlan`：`compile_expr` によってディレクトリ内のバイト列からコンパイルされ、`anydb_expr` のフラット IR 評価を再利用します。
- `Maintainer::on_update`：述語が `false/NULL <-> true` で変化した場合、対応するエントリのみを追加・削除します。

### ベクトルインデックス

- `KvHnsw`：隣接行、ベクトル行、tombstone 行、マージ待ちキューのキー区間を管理します。Mode A スコープで自然に分離されます。
- `KvHnswIndex::put_node`、`enqueue`、`flush_delta`、`mark_tombstone`、`search`：書き込み、マージ、tombstone 処理、検索を行います。検索は疎グラフ上で有界近傍を補完するため、ベクトルの全量スキャンに劣化しません。
- `KvHnswIndex::with_logical_prefix`：呼び出し側の論理プレフィックスで SQL の物理テーブルプレフィックスを置き換えます。これにより Valkey Search などの非 SQL エンジンが、独立な組織化とリクレームドメインで同一実装を共有できます。
- `KvHnswIndex::with_hnsw_params`：初回設定行の書き込み時に使用する `M` と `EF_CONSTRUCTION` を指定します。
- `UpperLayerCache`：`BoundedLru` ベースの隣接行読み取り専用キャッシュ。ヒット時には tombstone 行の追加読み込みを行わず、マージ時は書き換えられたキーのみ無効化します。

### オンラインバックフィル

- `IndexState`：`Absent`、`DeleteOnly`、`WriteOnly`、`WriteReorg`、`Public`。
- `Maintainer::on_insert`、`on_delete`、`backfill`：状態に応じて書き込み・削除のメンテナンスを行うかどうかを判定します。
- `write_reorg_batch`：1 つの TiKV トランザクション内で有界数の履歴エントリを書き込みます。一フェーズコミットで `one_pc_commit_ts` が返された場合は直接終了し、`Commit` の補送は行いません。二フェーズコミットでは `min_commit_ts` と `tso` のうち大きい方を採用し、コミット失敗時は可能な範囲でロックをロールバックします。`NULLS DISTINCT` のダウングレードエントリには `Assertion::NotExist` を付与しないため、重複バックフィルによる誤った一意性違反の判定は発生しません。
