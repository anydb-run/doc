# anydb_store

anydb の行ストレージとトランザクションルーティング。

行データは TiKV Row Format v2 でエンコードされ、CRC32 チェックサムが付随する。`values` 内はタグ除去済みの v2 ペイロード（整数は最小幅リトルエンディアン、浮動小数点は 8 バイトの比較可能エンコーディング、テキストとベクトルは生バイト）であり、TiKV の `write_v2_as_datum` と整合している。チェックサムバイトは `encode_for_checksum` の `i64_le`、`u64_le`、`u32_le(len) || raw` 仕様に従って計算される。チェックサムは生ペイロードスライスに対して直接再計算し、部分列投影では要求していない列のデコードやコピーを行わない。読み取り時は列マスクで投影し、欠落列は `ColumnMeta::default_val` を自動的に取得するため、`ADD COLUMN DEFAULT <定数>` でも既存行の書き戻しは不要である。

Mode A の共有テーブルでは、すべての読み書きキーに `_scope_id` が付与され、スキャン区間は `[0x04 || scope, 0x04 || (scope + 1))` の範囲にクランプされるため、組織間で相互読み出しは発生しない。

トランザクション層は、悲観的・楽観的・パイプラインの 3 形態を統一的に駆動する：単一キーポイントロックは `WakeUpModeForceLock`、複数キーバッチロックは `WakeUpModeNormal` を使用する。`FOR SHARE` / `FOR KEY SHARE` は TiKV 9 の共有ロックに、`FOR UPDATE` / `FOR NO KEY UPDATE` は排他ロックにマッピングされ、いずれも `NOWAIT`、`SKIP LOCKED` をサポートする。

`READ COMMITTED` では `RcCheckTs` がデフォルトで有効：競合は `TimeoutBudget` 内で有界リトライを行う。ページネーションスキャンはタイムスタンプ更新時にスキャン全体を再開し、同一文がページ跨いで異なるスナップショットを見ないよう対策する。

`SAVEPOINT` はローカルオーバーレイ層内で深さごとに書き込み・`NOTIFY`・各キーのロック強度を保存し、サブトランザクションのロールバックでは本層で新たに付加された行ロックのみを解放する。本層で外層の共有ロックを排他ロックへ昇格した場合、ロールバックでは共有ロックへ降格し、外層ロックは変更されない。解放待ちロックはハッシュ集合で重複排除し、ロールバックコストは本層のロック数に比例する。

`SERIALIZABLE` は、読み取りキーの `Mutation::Lock` とテーブルレベルの `SYS_SSI_EPOCH` バージョン行による検証を組み合わせ、コミット時に並行の書き込みスキューを拒否し `40001` を返す。読み取りセットロックとエポック行のプリアウトはともに `DoConstraintCheck` を付与し、TiKV 9 がバージョン競合チェックをスキップするのを防ぐ。`SqlTxn::scan*` を直接呼び出した場合は、区間プレフィックスでエポックを登録する：無符号または共通ハンドル主キーと Mode A スコープはバイトレベルで区別できないため、スコープなしと候補スコープの 2 つのエポックを同時に登録し、Mode B スキャンでテーブルレベルのファントムを読み漏らさないようする。同一テーブルまたはスコープのエポックは 1 回のみ読み出す。

## 使用

以下の例は `mock` 機能を有効化し、プロセス内シミュレーションクラスターを直接駆動する：

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // 書き込みはローカルオーバーレイ層に留まり、コミット時に初めて TiKV へ反映される。
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## インターフェース

### 行ストレージ

- `TableStore::new`：テーブル記述と主キー列をバインドし、物理テーブル番号と Mode A スコープを検証する。
- `TableStore::row_key`、`row_range`：スコープ付きの行キーと区間。
- `TableStore::get`、`batch_get`、`scan`：列マスクで読み出し、欠落列はカタログデフォルト値で補う。`batch_get` はまずトランザクションオーバーレイ層を照会し、残りのキーは 1 回のスナップショットバッチ読み出しに統合し、`BatchPointGet` と `IndexLookUp` のテーブル参照に供する。
- `TableStore::scan_index`：セカンダリインデックスのスキャン。`SERIALIZABLE` 下ではテーブルレベルの述語バージョンも同時に登録する。キー区間は `Included` / `Excluded` エンドポイントを半開スキャン境界に変換する。
- `TableStore::put_row`、`insert`、`update`、`delete`：書き込みとセカンダリインデックスのメンテ。`put_row` はインデックスをメンテしない。`tier_policy` が書き込みを拒否した場合は `Error::ReadOnlyTier`（`25006`）を返す。`insert` は主行キーおよび非デモートの `NULL` ユニークインデックスキーに `Assertion::NotExist` を付加し、重複插入はプリアウトで拒否される。削除と更新は既に読み出した元行の長さを再利用し、削除はキーと述語に必要な列のみデコードする。カバリングインデックス削除は `IndexSpec::key_of` のみでキーを構築するため、`INCLUDE` 列を削除投影に含める必要はない。
- `TableStore::prepare_backfill`：オンラインインデックス構築用の再利用可能なインデックス仕様を生成し、DDL バックフィルの行単位の再利用に供する。
- `encode_row`、`decode_row`：Row v2 のエンコード・デコード。ペイロードはタグ除去済みで、`decode_row` は TiKV 仕様に従い生ペイロードに対して CRC32 を再計算する。

### トランザクション

- `SqlTxn::begin_mock`、`begin_tikv`：トランザクションを作成。`SqlTxnCfg` で分離レベル、並行モード、`txn_source`、タイムアウト予算を指定する。`begin_mock` は `mock` 機能の有効時のみコンパイルされ、本番ビルドではデフォルトでプロセス内シミュレーションクラスターを導入しない。
- `SqlTxn::get`、`batch_get`、`scan`、`put`、`delete`：ポイント読みはまずオーバーレイ層を照会し、次に TiKV スナップショットを読む。`batch_get` はオーバーレイ層未命中のキーのみを 1 回のバッチスナップショット読み出しに送る。スキャンはページネーションで読み出しローカル書き込みをマージし、ローカル削除により結果が `limit` 未満になることはない。パイプラインフラッシュ後の範囲スキャンは非対応を返す。
- `SqlTxn::lock_key_li`、`get_for_update`：`LockStrength` と `LockWait` でロックを付与。`NoWait` は `55P03` を返し、`SkipLocked` は競合キーをスキップする。
- `SqlTxn::savepoint`、`release_savepoint`、`rollback_to_savepoint`、`notify`：サブトランザクションの書き込みと通知バッファ。ベース深度ではオーバーレイ上位の Undo ログは記録せず、`RELEASE` と `ROLLBACK TO` はサブトランザクションログを直接外し親層にマージするため、キーごとのクローンは行わない。
- `SqlTxn::flush_chunk`：ペシミスティックロックもセーブポイントもない場合のみパイプラインフラッシュを有効化。フラッシュ後は `ROLLBACK TO SAVEPOINT` を拒否する。
- `SqlTxn::commit`、`rollback`：コミット前にSSI検証を実行し、ロールバックでは即座に全ロックを解放する。実際のTiKVでは `start_ts` 上の `RcCheckTs` 点読集合で並行コミットを一括検出し、PDへのタイムスタンプ追加取得は不要。シミュレータはローカルバージョンテーブルを照会する。
- `SqlTxn::attach_schema_validator`：ノードローカルのリース証明を付与。リースが有効でバージョンが一致する場合、コミット時のカタログ読取をスキップ。期限切れまたはバージョン不一致の場合は、権威的なカタログフェンスチェックにフォールバックする。
- `SqlTxn::record_usage`、`usage_pending`、`TxnUsageBuf`：セーブポイント深度ごとに `UsageDelta`（行バイト、インデックスバイト、書込行数）を記録。`RELEASE` ではマージ、`ROLLBACK TO` では破棄し、`COMMIT` の `TxnOutcome.usage` でのみ折り畳む。

### 状態とエラー

- `IsolationLevel`：`ReadCommitted`、`RepeatableRead`、`Serializable`。
- `TxnStateTag`：`Idle`、`Active`、`Failed`。失敗後はロールバックのみ許可、エラーコードは `25P02`。
- `Error::sqlstate`：`40001` 直列化失敗、`55P03` ロック利用不可、`57014` 文タイムアウト、`25P04` トランザクションタイムアウト、`25P03` トランザクション内アイドルタイムアウト、`25006` 読み取り専用レイヤリング、`0A000` 非サポート。ラップされたカタログおよびインデックスエラーは各自のSQLSTATEを継承し、`to_pg_diag().sqlstate` と一致する。
