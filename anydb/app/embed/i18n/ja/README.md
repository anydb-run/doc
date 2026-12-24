# anydb

`anydb` は anydb の組み込みエンジン crate です。プロセス内で「Infra/CDC/GC コア 1 個 + SQL ワーカーコア N 個」を組み立て、ディレクトリ、エグゼキュータ、TiKV クライアントを直接呼び出し、PostgreSQL Wire のエンコード/デコードをバイパスします。

以下の2カテゴリの問題に対処します：

- アプリケーションやテストで、ネットワークやプロトコルのオーバーヘッドを負担せずに、同一プロセス内で本物のマルチテナント SQL エンジンを実行する必要がある場合；
- `anydbd` デーモンプロセスには再利用可能なランタイム基盤が必要です。コアの選択、バインド、コア間をまたぐ無効化ブロードキャスト、課金の集約、および正常なシャットダウンはすべてここに集中されています。

## クイックスタート

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Infra コアを 1 個追加し、合計 3 コア
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` はスレッドごとにインスタンススロットを 1 つしか持ちません。重複して作成すると `Error::DuplicateInstance` が返されます。最初のインスタンスが解放されてからでなければ再作成できません。

## コアタイプ

- `AnyDbInstance`：Infra コアと `worker_core_cnt` 個のワーカーコアを持ちます。コアの選択、順序付きの CDC 無効化ブロードキャスト、課金、および制御キューを担当します。
- `SessionHandle`：現在の Reactor にバインドされた `!Send` の組み込み SQL ハンドルです。ステートメントは `anydb_parser -> anydb_plan -> anydb_exec` を通じて実行されます。仮想テーブルは `anydb_sysview` によって合成され、`EXPLAIN` は `anydb_gen` によってレンダリングされます。複数テーブルの JOIN、`WHERE`、集約、ウィンドウ関数、`ORDER BY`、`MERGE`、`COPY ... TO`、`UPDATE`、`DELETE`、`ON CONFLICT`、明示トランザクション、および拡張プロトコルパラメータをサポートします。
- `PgOrgAuth`：`OrgPlane` ベースのログイン解析と接続認可です。TLS SNI、`org` パラメータ、`user@org`、デフォルトテナントの順にルーティングし、`SYS_CONN_LEASE` を介してテナント/データベース/ロールレベルで接続制限を強制適用します。
- `EmbedSqlSession`：`SqlSessionSpi` を実装し、`pg/server` が PG Wire を介して直接ドライバに接続できるようにします。
- `EmbedReplBackend`：`pg/repl` の `ReplBackend` を実装します。スロットとスナップショットのウォーターマークは、楽観 Percolator トランザクションを用いてアトミックな比較置換（CAS）を実現し、変更ストリームは同一キー空間の CDC から生成されます。
- `UsageFlushMsg`：ワーカーコアから `hio::chan` を介して Infra コアに送信される、`Copy` 課金のスライスです。

## 機能スイッチ

`pg` 機能を有効にすると、完全な SQL 実行チェーン、Tier-2、全文検索、およびパーティショニング機能が有効になり、`sql/*`、`anydb_fts`、`anydb_partition` などの依存関係が導入されます。一方、`mariadb`、`oracle`、`valkey` は現在、それぞれの `EngineModuleSpi` 記述子のみの登録にとどまり、SQL スタックは導入されません。

PostgreSQL 以外のエンジンのみが必要な場合は、`--no-default-features --features valkey`（または `mariadb`、`oracle`）を使用してください。この場合、組み込み層は設定、モジュール記述子、ランタイムメトリクス、および課金スライスのみを公開し、`AnyDbInstance` や `EmbedSqlSession` などの SQL 型はコンパイルに含められません。

## 設定

`AnyDbConfig` には、キー空間、コアの選択、ワーキングメモリ、TiKV 9 チューニング、gRPC 圧縮、AutoID キャッシュ、TLS、課金フラッシュ、およびコールドストレージのプレースホルダーが含まれます。`pd_endpoint_li` が空の場合、プロセス内の決定論的なシミュレーションクラスターが使用されます。空でない場合は、PD に接続し、キー空間を解析または作成し、ストレージノードを検出して実際の TiKV クライアントを構築します。

`tls_mode_explicit` は、このモードがオペレーターによって明示的に指定されたかどうかを記録するために使用されます。証明書が利用可能な場合、推定されたモードのみが `allow` に昇格され、明示的に指定された `disabled` は変更されません。`auto_create_keyspace` は、キー空間が存在しない場合に自動作成するかどうかを制御します。

キー制約：

- `default_org_timeout` は `CREATE ORG` 作成時のテンプレートとしてのみ使用されます。デフォルトの `0` は制限なしを意味します。ランタイムにグローバルなタイムアウトのハード上限はありません。
- セッションのタイムアウトは、組織、データベース、ロール、セッションの各レベルにおける 0 以外の最小値によって決定されます。`SET ... = 0` や過大な値では、0 以外の上位レベルの上限を上書きできません。
- `autoid` のデフォルト値：`max_entry = 65536`、`ttl_ms = 60000`、`min_step = 8`、`max_step = 32768`、`max_step_i32 = 4096`。
- `cold_store` のデフォルトは `None` です。

## 文の実行セマンティクス

- `SimpleQuery` に複数のステートメントを含めることができます。`execute_simple` はパーサーが提供する境界に従ってこれらのステートメントを 1 つずつ実行し、各ステートメントの出力を返して、最初の失敗で停止します。明示トランザクション内の失敗は、現在のトランザクションをロールバックして `Failed` 状態に移行します。`SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` は、現在のトランザクション内でセーブポイントの深さを維持します。トランザクション外でこれらを使用すると `25P01` が返されます。`BEGIN ISOLATION LEVEL ...` は、要求された分離レベルでトランザクションを開始します。セリアライザブルトランザクションにおける書き込みのずらりは、コミット時に述語検証によって拒否され、`40001` が返されます。
- 未処理の Portal は、最初の `Execute` 時にすべての行を物化してキャッシュします。以降の `Execute` 呼び出しでは、オフセットに応じて結果を切り取るのみで、DML は再実行されません。タイムアウトはバインド前にチェックされます。
- データ変更 CTE は、まず `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` を実行し、返された行を `VALUES` リレーションとして物化してから、メインのステートメントを実行します。`RETURNING` を含まない変更型 CTE はサポートされていません。暗黙トランザクションでは、ステートメント全体が同一のトランザクション内でコミットされます。
- SQLカーソルは `DECLARE ... CURSOR FOR` によりトランザクション内でマテリアライズされます。`FETCH`/`MOVE` は `NEXT`、`PRIOR`、`FIRST`、`LAST`、`ALL`、`FORWARD`、`BACKWARD` をサポートします。`CLOSE` は単一カーソルまたは全カーソルをクローズします。非ホールドカーソルはコミットまたはロールバック時にクローズされます。`WITH HOLD` は `0A000` を返します。
- ステートメントタイムスタンプ（`now()` や `current_timestamp` など）は、同一ステートメント内のすべての行と式間にわたり一貫性が保たれます。
- `RETURNING` を含まない DML でも、実際に影響を受けた行数に基づいて `INSERT 0 N`、`UPDATE N`、`DELETE N` が生成されます。
- `ON CONFLICT DO UPDATE` は、競合行の値のみで `SET` 句の列を上書きします。`EXCLUDED` とターゲットテーブルの列は、いずれも式計算に含められます。`anydb.on_conflict_defer_autoid` を有効にすると、まずプライマリキーおよびユニークインデックスの競合を検出してから AutoID を割り当てます。書き込みに失敗した場合、直近の AutoID 割り当てがロールバックされます。同一コマンド内で同じ競合対象に2回ヒットすると `21000` が返されます。`DO UPDATE`、`DO SELECT`、`MERGE` はそれぞれ PostgreSQL 固有のエラーメッセージを伴います。

## 二次機能

`SessionHandle` はプランナーの手前で、一連の拡張ステートメントを処理します。

- `DO $$ ... $$`、`CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`、`DROP [FUNCTION|PROCEDURE] [IF EXISTS]`、`CALL`、および引数なし `SELECT func()` は `anydb_plpgsql` によってコンパイル・実行されます。現在のホストは制御フロー、代入、`RAISE`、および式のみを実行します。関数本体に埋め込まれた SQL は `0A000` を返します。
- `CREATE TRIGGER`/`DROP TRIGGER` は `anydb_trigger` にディスクリプタを登録します。`INSERT`/`UPDATE`/`DELETE` の前と後で、ステートメントレベルの `BEFORE`/`AFTER` トリガーは各イベントにつき1回発火します。単純クエリプロトコルと拡張クエリプロトコルは同じトリガーパスを共有します。行レベルトリガーおよび遷移テーブルトリガーには、いまだにエグゼキュータの行パイプラインサポートが必要です。
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` は `anydb_partition` ディレクトリを作成します。`partition_for(table, key)` は該当する物理パーティションを返します。
- `to_tsvector(...) @@ to_tsquery(...)` は `anydb_fts` により直接評価されます。引数はトップレベルのカンマで区切られ、文字列内のカンマは区切りとして扱われません。`LISTEN`/`UNLISTEN`/`NOTIFY` はエンジンのセッションリスニングテーブルを介して配信されます。`take_notification_li()` は通知を取得して投递します。`NOTIFY` はトランザクションがコミットされた場合にのみ投递されます。ロールバックまたはステートメント失敗時は保留中の項目が破棄されます。`rls_visible(table, cmd, ...)` は `RlsPolicy`/`RlsPlan` を用いて行の可視性を判定します。

## トポロジーとシャットダウン

`new()` は `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` を用いてコアを選択します。`pin_cpu_li` が空でない場合は `Placement::PinList` を使用します。制限されたコンテナ内で CPU バインディングが拒否された場合、選択済みのコアを保持し、明確な警告ログを記録します。

`run_topology()` は `hio::run_each` を用いて、実際の `N + 1` 個のバインドスレッドを起動します。各スレッド内部で `pin_verify` が呼び出されます。Infra コアは全ワーカーコアから `CoreState` を収集し、`ChangeWatcher` から分割された受信エンドポイントを対応するワーカーコアに渡し、課金スライスを完了させ、実クラスタ上で GC セーフポイントを前進させます。各ワーカーコアは自身のエンジンを構築し、呼び出し元が提供したワークループを実行します。

Infra コアは、順序付きディレクトリの CDC パイプライン、GC 調整、および課金精算を独占的に処理します。ワーカーコア間では書き込み可能な業務ステートは共有されません。`CdcPipeline` はコミット済みの変更をコンパクトな `InvalidationKey` エントリとして投影します。`ChangeWatcher` はコミット順に各エントリを、各ワーカーコアのディレクトリ、組織、AutoID、およびパーティション無効化プロセッサに配信します。あるワーカーコアのリングキューが満杯になった場合、更新は1回の全量無効化通知にマージされ、復旧後に配信されるため、サイレントに失われることはありません。組み込みシングルスレッドアセンブリと `run_topology` は同じ `ChangeWatcher` エンドポイントを共有します。

シングルトンスロットはプロセスレベルのアトミックフラグです。同一プロセス内で2番目のインスタンスが作成されると `Error::DuplicateInstance` が返されます。最初のインスタンスが解放されると、このフラグも解除されます。`shutdown()` はタスクの受信を停止しフラグを解放しますが、残留ハンドルは一切生じません。
