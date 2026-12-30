# anydb_ddl

anydb のオンライン DDL とマテリアライズドビュー更新層。

`DdlJob` は `hash64(org_id)` に基づき `SYS_DDL_JOB` の複数シャードに分散され、組織ごとに `CREATE`、`ALTER`、`DROP` が独立したキーで処理されるため、グローバルロックもホットスポット行も存在しない。

`TRUNCATE` と `DROP TABLE` は、単一のディレクトリートランザクション内で物理テーブル番号またはスコープを交換し、テーブル記述を削除し、古い行区間と全インデックス区間を GC キューに書き込むだけである。区間の破棄は各 Keyspace の `GcCoordinator` によって駆動され、PD API v2 の GC セーフポイントとサービスセーフポイントの両方が `drop_ts` を超えた後にのみ `unsafe_destroy_range` が呼び出されるため、フロントエンドの処理時間はテーブルサイズに依存しない。

`CREATE INDEX` は `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` の4段階で進む。`WriteOnly` 以降、新規書き込みがインデックスを維持し、`WriteReorg` 期間中は有界トランザクションで既存行をバックフィルし、`Public` になって初めてオプティマイザから見える。各段階の進捗は `SYS_DDL_JOB` に書き込まれる。

`ADD COLUMN DEFAULT <定数>` は `ColumnMeta::default_val` を更新し `table_version` をインクリメントするだけで、読み取り側はデフォルト値で列を補完するためスキャンは不要である。`random()`、シーケンスなど変動するデフォルト値は有界バッチによるバックフィルに変更される。

`ALTER TABLE` はディレクトリ記述と OID マッピングの書き換えのみを行い、物理テーブル番号やスコープの変更は禁止される。物理的識別子を変更するには `TRUNCATE` を使用しなければならない。

共有 Region の Mode A テーブルは `StaleRead(target_ts)` とトランザクションによる差分再書き込みを使用し、Region をフリーズしない。物理テーブルを排他的に使用する場合にのみ、管理者の認可があり `target_ts >= gc_safe_point` を満たすときに Region レベルの flashback が呼び出される。

マテリアライズドビューは、アトミックなテーブル交換による全量更新と、ユニークキーに基づく外部結合による並列更新をサポートする。並列更新ではユニークキーでページ分割して両側のスナップショットを読み取り、有界トランザクションで最小差分をコミットし、スナップショット全体をメモリに読み込むことはない。CDC による増分維持は代数的に維持可能なクエリのみを受け付け、`SYS_IVM_LEASE` の単一書き込み者リースで複数ノードの更新をフェンスする。

全ディレクトリ書き込みは対応する `commit_ts` と同一トランザクションでコミットされ、CDC が観測する構造変更と DML はコミット順序に厳密に従って並べられる。

## 使用例

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_kv::MockCluster;

async fn demo(
  cluster: MockCluster,
  queue: DdlQueue<MockCluster>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(cluster, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // 同一組織の DDL は直列化され、他のシャードには影響しない。
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## インターフェース

### シャードキュー

- `DdlQueue::new`、`shard_of`：組織ハッシュに基づき固定シャードにルーティングする。
- `DdlQueue::submit`、`next`、`pending`、`complete`：シャード内のタスクの書き込み、読み取り、削除を行う。
- `DdlQueue::try_lease`：単一シャードをリースする。異なるシャードは同時にリース可能である。

### テーブル再構築とリサイクル

- `DdlExecutor::truncate_table`：Mode B では新しい物理テーブル番号を割り当て、Mode A ではスコープを進め、旧区間に対応する GC タスクを返す。
- `DdlExecutor::drop_table`：テーブル記述と OID マッピングを削除し、全区間を登録する。
- `DdlExecutor::alter_table`：テーブルバージョンをインクリメントし、記述と OID マッピングをアトミックに書き換える。物理的識別子の変更は拒否される。
- `DdlExecutor::create_index`：オンラインでインデックスを作成し、最終記述、バックフィル行数、`job_id`、シャードを返す。失敗時はタスクを `Failed` としてマークし、コミット済みの段階はこれに基づいて再開できる。
- `DdlOutcome.reset_byte_li` / `ResetTableByte`：`DROP` と `TRUNCATE` がコミット時に該当テーブルの論理バイト数をゼロにリセットするため、課金側はドリフト照合を待つ必要がない。
- `GcQueue::enqueue`、`drain`、`advance_and_drain`：セーフポイントが `drop_ts` を超えた後にのみ区間を削除する。
- `GcQueue::acquire_lease`：ディレクトリ行の CAS（比較付与）でリースの取得または更新を行う。並列競合時には1つのコアのみが成功し、期限切れのリースはより高い `lease_epoch` によってフェンスされる。
- `prefix_next`、`table_range`：オーバーフローしない区間の上限。`i64::MAX` の場合は `b'u'` で終了する。

### 列と復元

- `DdlExecutor::add_column`：定数のデフォルト値はディレクトリに直接書き込み、変動するデフォルト値の場合は `BackfillJob` を返す。
- `DdlExecutor::run_backfill`：ローカル Region キャッシュに沿ってスキャンタスクを分割し、バッチ単位で既存行を書き換える。リクエストには `not_fill_cache` と `internal_ddl` ソースが指定され、書き込み競合時はバッチサイズを縮小して再試行する。ループ間で協調してスケジューリングを譲り、全体は `TimeoutBudget` の制約を受ける。
- `DdlExecutor::flashback_shared`：`StaleRead` スキャンと差分再書き込みにより、行と全二次インデックスを同一トランザクションで復元し、Region をフリーズしない。
- `DdlExecutor::flashback_isolated`：管理者の認可とセーフポイントを検証した後に `RegionFlashbackHook` を呼び出す。
- `load_table`：ディレクトリオブジェクトのキーに基づいて最新テーブル記述を読み込む。

### マテリアライズドビューと増分維持

- `MatView`：ビュー識別子、名前、可視物理テーブル、単調増加する更新代数、充填済みフラグ、候補ユニークインデックスのリスト。`MatView::new` で充填済みビューを作成し、`MatView::new_without_data` で未充填ビューを作成する。
- `UniqueIndex`、`UniqueIndexSpec`：並列更新に必要なユニークインデックスの記述。有効で、部分的ではなく、遅延されておらず、式でもない単純な列のユニークインデックスのみが差分照合に使用できる。
- `validate_concurrent`：未充填ビューまたは適切なユニークインデックスが欠ける並列更新を拒否し、`55000` を返す。
- `refresh_full`：`phys_table_id` をアトミックに交換し、旧テーブル区間を `DestroyHost` に引き継いで遅延リサイクルを行い、更新代数を進める。
- `refresh_concurrently`：一意キーでページングしながら新旧スナップショットを読み取り、有界トランザクションで最小差分をコミット；`begin_refresh` はまずビュー単位のリフレッシュフェンスを占有し、2番目の並行リフレッシュは即座に `RefreshEpochChanged` を受け、途中で失敗した場合はフェンスを解放してビューに全量再読込のマークを付与することで、可視テーブルが無マークの半リフレッシュ状態に留まるのを防ぐ。
- `MatViewHost`：テーブル切替、共有リードタイムスタンプ、ページングスナップショットスキャン、単一トランザクションによる差分適用、リフレッシュフェンスの占有と失敗時解放を担うホスト側；差分適用時は `expected_phys_table_id` と `expected_refresh_epoch` を検証しなければならない。
- `ViewShape`、`action_for`：クエリが増分メンテナンス可能かどうかを判定；単一テーブルのフィルタリング・プロジェクト、有界プライマリ／フォワードキー INNER JOIN、および `COUNT`/`SUM`/`AVG` については `Delta` を生成し、それ以外の場合は全量リフレッシュにフォールバックする。
- `ivm_lease_key`：増分メンテナンスのリースは `SYS_IVM_LEASE` に存在し、キーは組織・データベース・ビューで構成される。
- `acquire`、`renew`、`mark_applied`、`release`：比較して書込（CAS）でリースを管理；`acquire` はゼロオーナーのセンチネルを拒否（`22023` を返す）、期限切れのリースはより高い epoch で引き継ぎ、旧ライターは次回書き込み時にフェンスで遮断される。
