# anydb

`anydb` は anydb の組み込みエンジンパッケージです。プロセス内で「1つの Infra/CDC/GC コア + N 個の SQL ワーカーコア」を構築し、カタログ、エグゼキューター、TiKV クライアントを直接呼び出し、PostgreSQL ワイヤのエンコード/デコードをバイパスします。

以下の2カテゴリの問題に対処します：

- アプリケーションやテストが、ネットワークやプロトコルのオーバーヘッドを伴わずに同じプロセス内で実在する複数組織対応 SQL エンジンを実行する必要がある；
- `anydbd` デーモンが再利用可能なランタイム基盤を必要とする：コア選択、バインド、コア間無効化ブロードキャスト、請求集計、正常なシャットダウンがすべてここで集中管理されます。

## クイックスタート

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Infraコアを1つ追加、合計3コア
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` はスレッドごとに単一インスタンススロットを持ちます。重複作成は `Error::DuplicateInstance` を返します。最初のインスタンスが破棄された後、再作成が可能です。

## コアタイプ

- `AnyDbInstance`：Infra コアと `worker_core_cnt` 個のワーカーコアを所有し、コア選択、順序付き CDC 無効化ブロードキャスト、請求、制御キューを担当します。
- `SessionHandle`：現在のリアクターにバインドされた `!Send` な組み込み SQL ハンドルです。ステートメントは `anydb_parser -> anydb_plan -> anydb_exec` を経由して実行されます。仮想テーブルは `anydb_sysview` により合成され、`EXPLAIN` は `anydb_gen` によりレンダリングされます。複数テーブル JOIN、`WHERE`、集計、ウィンドウ関数、`ORDER BY`、`MERGE`、`COPY ... TO`、`UPDATE`、`DELETE`、`ON CONFLICT`、明示トランザクション、拡張プロトコルパラメータをサポートします。
- `PgOrgAuth`：`OrgPlane` に基づくログイン解決と接続アドミッションを実行し、TLS SNI、`org` パラメータ、`user@org`、デフォルト org の順でルーティング、`SYS_CONN_LEASE` 経由で org/データベース/ロールレベルの接続制限を適用します。
- `EmbedSqlSession`：`SqlSessionSpi` を実装し、`pg/server` が PG ワイヤ接続を介して直接駆動できるようにします。
- `EmbedReplBackend`：`pg/repl` の `ReplBackend` を実装します。スロットとスナップショットウォーターマークは楽観的 Percolator トランザクションによるアトミックな比較置換を使用し、変更ストリームは同一キー空間の CDC から取得されます。
- `UsageFlushMsg`：ワーカーコアから `hio::chan` を経由して Infra コアへ送信される `Copy` な請求スライスです。

## 機能ゲート

`pg` 機能により、SQL 実行チェーン全体、Tier-2、全文検索、およびパーティショニング機能が有効になり、`sql/*`、`anydb_fts`、`anydb_partition` などの依存関係を引き込みます。`mariadb`、`oracle`、`valkey` は現在、SQL スタックを引き込まず、各自の `EngineModuleSpi` 記述子のみを登録します。

PostgreSQL 以外のエンジンのみを必要とする場合は、`--no-default-features --features valkey`（または `mariadb`、`oracle`）を使用します。このとき、組み込みレイヤーは設定、モジュール記述子、実行時メトリクス、および課金スライスのみを公開し、`AnyDbInstance` や `EmbedSqlSession` などの SQL 型はコンパイルから除外されます。

## 設定

`AnyDbConfig` は、キースペース、コア選択、work_mem、TiKV 9 チューニング、gRPC 圧縮、AutoID キャッシュ、TLS、課金フラッシュ、およびコールドティアのプレースホルダーをカバーします。`pd_endpoint_li` が空の場合、プロセス内の決定論的モッククラスターが使用されます。非空の場合、PD に接続し、キースペースを解決または作成、ストアを発見し、実際の TiKV クライアントを確立します。

`tls_mode_explicit` は、モードがオペレーターによって明示的に指定されたかどうかを記録します。推論されたモードは証明書が利用可能な場合のみ `allow` に昇格され、明示的に指定された `disabled` は変更されません。`auto_create_keyspace` は、キースペースが存在しない場合に作成するかどうかを制御します。

主要な制約事項：

- `default_org_timeout` は `CREATE ORG` における作成時テンプレートにすぎません。デフォルトの `0` は無制限を意味します。実行時にはグローバルタイムアウトの上限はありません。
- セッションタイムアウトは、org、database、role、session 各レベルのうちゼロ以外の最小値をとることにより決定されます。`SET ... = 0` や上限超過の値では、上位レベルの非ゼロ上限を上書きできません。
- `autoid` のデフォルト値：`max_entry = 65536`、`ttl_ms = 60000`、`min_step = 8`、`max_step = 32768`、`max_step_i32 = 4096`。
- `cold_store` のデフォルトは `None` です。

## 文の実行セマンティクス

- `SimpleQuery` は複数のステートメントを含む場合があります。`execute_simple` はパーサーが提供する境界でこれらを逐次実行し、各ステートメントの出力を返却し、最初の失敗で停止します。明示的なトランザクション内での失敗は、現在のトランザクションをロールバックし、`Failed` ステートに遷移します。`SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` は現在のトランザクション内でセーブポイントの深度を維持します。トランザクション外で使用すると `25P01` が返されます。`BEGIN ISOLATION LEVEL ...` は要求された分離レベルでトランザクションを開始します。シリアライザブルトランザクションにおけるライトスキューは、コミット時に述部検証により拒否され、`40001` が返されます。
- 保留中のポータルは最初の `Execute` 時に全行をマテリアライズしてキャッシュします。その後の `Execute` 呼び出しはオフセットによるスライスのみを行い、DML を再実行しません。タイムアウトはバインド前にチェックされます。
- データ変更 CTE はまず `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` を実行し、返された行を `VALUES` 関係にマテリアライズした後、メインステートメントを実行します。`RETURNING` を伴わない変更 CTE はサポートされていません。暗黙のトランザクション下では、ステートメント全体が同じトランザクション内でコミットされます。
- SQL カーソルは `DECLARE ... CURSOR FOR` によりトランザクション内でマテリアライズされます。`FETCH`/`MOVE` は `NEXT`、`PRIOR`、`FIRST`、`LAST`、`ALL`、`FORWARD`、`BACKWARD` をサポートします。`CLOSE` は単一のカーソルまたはすべてのカーソルを閉じます。保持していないカーソルはコミットまたはロールバック時に閉じられます。`WITH HOLD` は `0A000` を返します。
- `now()` や `current_timestamp` などのステートメントタイムスタンプは、同じステートメント内の全行および全表現に対して一貫して保持されます。
- `RETURNING` を伴わない DML でも、実際に影響を受けた行数に基づいて `INSERT 0 N`、`UPDATE N`、`DELETE N` が生成されます。
- `ON CONFLICT DO UPDATE` は競合行の `SET` 対象カラムのみを上書きします。`EXCLUDED` とターゲットテーブルのカラムの両方が式に参加できます。`anydb.on_conflict_defer_autoid` が有効な場合、AutoID の割り当ての前に主キーおよび一意インデックスの競合がまず検出されます。書き込み失敗時には最後の AutoID 割り当てがロールバックされます。同じコマンド内で同じ競合対象に2度目ヒットした場合、`21000` が返されます。`DO UPDATE`、`DO SELECT`、`MERGE` はそれぞれ独自の PostgreSQL ネイティブエラーメッセージを持ちます。

## Tier-2 機能

`SessionHandle` はプランナーの前に一連の拡張ステートメントを処理します：

- `DO $$ ... $$`、`CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`、`DROP [FUNCTION|PROCEDURE] [IF EXISTS]`、`CALL`、パラメータなしの `SELECT func()` は `anydb_plpgsql` によってコンパイル・実行されます。現在のホストが実行するのは制御フロー、代入、`RAISE`、式のみです。関数本体に埋め込まれた SQL は `0A000` を返します。
- `CREATE TRIGGER`/`DROP TRIGGER` は `anydb_trigger` の記述子を登録します。`INSERT`/`UPDATE`/`DELETE` の前後で、ステートメントレベルの `BEFORE`/`AFTER` トリガーがイベントごとに1回発火します。簡易クエリプロトコルと拡張クエリプロトコルは同じトリガー経路を共有します。行レベルおよびトランジションテーブルのトリガーは、エグゼキュータの行パイプラインを依然として必要とします。
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` は `anydb_partition` ディレクトリを作成します。`partition_for(table, key)` は該当する物理パーティションを返します。
- `to_tsvector(...) @@ to_tsquery(...)` は `anydb_fts` によって直接評価されます。パラメータはトップレベルのカンマで分割されます。文字列内部のカンマは分割されません。`LISTEN`/`UNLISTEN`/`NOTIFY` はエンジンのセッションリスニングテーブルを通じてディスパッチされます。`take_notification_li()` は通知を取得して配信します。`NOTIFY` はトランザクションコミット時のみ配信されます。保留中の項目はロールバックまたはステートメント失敗時に破棄されます。`rls_visible(table, cmd, ...)` は `RlsPolicy`/`RlsPlan` を用いて行の可視性を判定します。

## トポロジとシャットダウン

`new()` は `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` を介してコアを選択します。`pin_cpu_li` が空でない場合、`Placement::PinList` が使用されます。制限付きコンテナ内で CPU バインディングが拒否された場合、選択されたコアは保持され、明示的な警告が1回ログに記録されます。

`run_topology()` は `hio::run_each` を用いて実際の `N + 1` つのバインドスレッドを起動します。各スレッドは内部で `pin_verify` を呼び出します。Infra コアはすべてのワーカーコアから `CoreState` を収集し、`ChangeWatcher` から分割された受信エンドポイントを対応するワーカーコアに渡し、課金スライスを確定し、実際のクラスタ上で GC セーフポイントを進めます。各ワーカーコアは独自のエンジンを構築し、呼び出し側が提供するワークループを実行します。

インフラコアは、順序付きカタログのCDCパイプライン、GC調整、および請求の最終処理を排他的に所有します。ワーカーコアは書き込み可能なビジネス状態を共有しません。`CdcPipeline`はコミットされた変更をコンパクトな`InvalidationKey`エントリに投影します。`ChangeWatcher`はそれらをコミット順に、各ワーカーコアのカタログ、org、AutoID、およびパーティションの無効化ハンドラに配信します。ワーカーコアのリングキューが満杯の場合、更新は単一の完全無効化に集約され、復旧後に配信されます。暗黙的なデータ損失は発生しません。組み込みシングルスレッドアセンブリと`run_topology`は、同一の`ChangeWatcher`エンドポイントを共有します。

シングルトンスロットはプロセスレベルのアトミックフラグです。同一プロセス内での2つ目のインスタンスは`Error::DuplicateInstance`を返します。このフラグは最初のインスタンスがドロップされた後に解放されます。`shutdown()`は作業の受け入れを停止し、フラグを解放します。残留ハンドルは生成されません。
