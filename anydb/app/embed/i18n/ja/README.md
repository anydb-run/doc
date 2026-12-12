# anydb

`anydb` は anydb の組み込みエンジン crate です。プロセス内に「1 つの Infra/CDC/GC コア + N 個の SQL ワークコア」を組み立て、catalog、実行器、TiKV クライアントを直接呼び出し、PostgreSQL Wire のエンコード/デコードを省略します。

これにより、次の 2 種類の問題が解決されます。

- アプリケーションやテストで、ネットワークおよびプロトコルのオーバーヘッドを導入せずに、同一プロセス内で本格的なマルチテナント SQL エンジンを実行する必要がある場合。
- デーモンプロセス `anydbd` が再利用可能なランタイム基盤を必要とする場合。コア選択、バインド、コアをまたぐ障害ブロードキャスト、課金集約、正常なシャットダウンがすべてここに集約されます。

## クイックスタート

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // さらに 1 つの Infra コアを追加し、計 3 コア
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` は、現在のスレッドにインスタンススロットを 1 つしか持ちません。重複して作成すると `Error::DuplicateInstance` が返され、最初のインスタンスが破棄された後に再作成できます。

## 主要な型

- `AnyDbInstance`：Infra コアと `worker_core_cnt` 個のワークコアを持ちます。コア選択、順序付き CDC 障害ブロードキャスト、課金集約、制御キューを担当します。
- `SessionHandle`：`!Send` の組み込み SQL ハンドルで、現在の reactor にバインドされます。文は `anydb_parser -> anydb_plan -> anydb_exec` を経て実行され、仮想テーブルは `anydb_sysview` によって合成され、`EXPLAIN` は `anydb_gen` によってレンダリングされます。複数テーブルの JOIN、`WHERE`、集計、ウィンドウ関数、`ORDER BY`、`MERGE`、`COPY ... TO`、`UPDATE`、`DELETE`、`ON CONFLICT`、明示的なトランザクション、拡張プロトコルパラメータをサポートします。
- `PgTenantAuth`：`TenantPlane` ベースのログイン解析と接続許可処理。TLS SNI、`tenant` パラメータ、`user@tenant`、デフォルトテナントの順にルーティングし、`SYS_CONN_LEASE` を介してテナント/データベース/ロールの 3 層で接続数上限を実行します。
- `EmbedSqlSession`：`SqlSessionSpi` を実装し、`pg/server` が PG Wire 接続上で直接駆動できるようにします。
- `EmbedReplBackend`：`pg/repl` の `ReplBackend` を実装します。スロットとスナップショットの水位は、楽観的な Percolator トランザクションによる compare-and-put で管理され、変更ストリームは同一 keyspace の CDC から取得されます。
- `UsageFlushMsg`：`Copy` の課金スライス。`hio::chan` を介してワークコアから Infra コアに送信されます。

## 機能ゲート

`pg` 機能は、完全な SQL 実行チェーン、Tier-2、全文検索、パーティショニング機能を有効にし、`sql/*`、`anydb_fts`、`anydb_partition` などの依存関係を取得します。`mariadb`、`oracle`、`valkey` は現在、それぞれの `EngineModuleSpi` 記述子のみを登録し、SQL スタックは導入しません。

PostgreSQL 以外のエンジンのみが必要な場合は、`--no-default-features --features valkey`（または `mariadb`、`oracle`）を使用できます。この場合、組み込み層は設定、モジュール記述、ランタイム指標、課ン金スライスのみを公開し、`AnyDbInstance` や `EmbedSqlSession` などの SQL 型はコンパイルに含まれません。

## 設定

`AnyDbConfig` は、keyspace、コア選択、work_mem、TiKV 9 のチューニング、gRPC 圧縮、AutoID キャッシュ、TLS、課金フラッシュ、コールド層のプレースホルダーを上書きします。`pd_endpoint_li` が空の場合、プロセス内の決定論的な mock クラスターが使用されます。空でない場合は PD に接続し、keyspace を解析または作成し、store を発見して本物の TiKV クライアントを構築します。

`tls_mode_explicit` は、モードが操作者によって明示的に指定されたかどうかを記録します。推論されたモードのみ、証明書が揃っている場合に `allow` に昇格し、明示的に `disabled` とされた場合は変更されません。`auto_create_keyspace` は、keyspace が存在しない場合に作成するかどうかを制御します。

重要な制約：

- `default_tenant_timeout` は `CREATE TENANT` の作成期間用テンプレートにすぎず、デフォルトの `0` は制限なしを意味します。実行時には、グローバルなハードタイムアウト上限は存在しません。
- セッションのタイムアウトは、テナント、データベース、ロール、セッションの 4 層から 0 以外の最小値が採用されます。`SET ... = 0` や超大値を設定しても、上位層の 0 以外の上限を超えることはできません。
- `autoid` のデフォルトは `max_entry = 65536`、`ttl_ms = 60000`、`min_step = 8`、`max_step = 32768`、`max_step_i32 = 4096` です。
- `cold_store` のデフォルトは `None` です。

## 文実行のセマンティクス

- 1 つの `SimpleQuery` には複数の文を含めることができます。`execute_simple` はパーサーが示す文の境界に従って逐次実行し、各文の出力を返します。最初の文で失敗した時点で停止します。明示的なトランザクション内での失敗は、現在のトランザクションをロールバックし、`Failed` 状態に移行します。`SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` は、現在のトランザクション内でセーブポイントの深さを管理し、トランザクション外で使用すると `25P01` を返します。`BEGIN ISOLATION LEVEL ...` は、要求された分離レベルでトランザクションを開始します。直列化トランザクションのライトスケーリングは、コミット時に述語検証によって拒否され、`40001` が返されます。
- 保留中の Portal は、最初の `Execute` 時にすべての行を具現化してキャッシュします。その後の `Execute` ではオフセットに基づいてスライスするのみで、DML を再実行しません。タイムアウトはバインド前にチェックされます。
- データ変更型の CTE は、まず `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` を実行し、返される行を `VALUES` リレーションとして具現化した後に本編の文を実行します。`RETURNING` がない変更型 CTE はサポートされていません。暗黙的なトランザクションでは、文全体が同一のトランザクション内でコミットされます。
- SQLカーソルは`DECLARE ... CURSOR FOR`によってトランザクション内で具現化され、`FETCH`/`MOVE`は`NEXT`、`PRIOR`、`FIRST`、`LAST`、`ALL`、`FORWARD`、`BACKWARD`をサポートします。`CLOSE`は単一またはすべてのカーソルを閉じます。コミットまたはロールバック時に所有されていないカーソルは閉じられ、`WITH HOLD`は`0A000`を返します。
- `now()`や`current_timestamp`などのステートメント時刻は、同一ステートメント内のすべての行と式間で一貫性が保たれます。
- `RETURNING`を伴わないDMLも、実際の影響行数に基づき`INSERT 0 N`、`UPDATE N`、`DELETE N`を生成します。
- `ON CONFLICT DO UPDATE`は競合した行から`SET`列のみを上書きし、`EXCLUDED`とターゲットテーブルの列は同時に式に参加できます。`anydb.on_conflict_defer_autoid`を有効にすると、まず主キーとユニークインデックスの競合を検出し、次にAutoIDを割り当てます。書き込みに失敗した場合は最後に割り当てた値をロールバックします。同一コマンド内で同じ競合ターゲットに2回ヒットすると`21000`が返され、`DO UPDATE`、`DO SELECT`、`MERGE`はそれぞれPostgreSQLの原文によるヒントを伴います。

## Tier-2機能

`SessionHandle`はプランナーの前に一連の拡張ステートメントを処理します。

- `DO $$ ... $$`、`CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`、`DROP [FUNCTION|PROCEDURE] [IF EXISTS]`、`CALL`、および引数なしの`SELECT func()`は`anydb_plpgsql`によってコンパイル・実行されます。現在のホストは制御フロー、代入、`RAISE`、および式のみを実行し、関数本体に埋め込まれたSQLは`0A000`を返します。
- `CREATE TRIGGER` / `DROP TRIGGER`は`anydb_trigger`の記述子を登録し、`INSERT`/`UPDATE`/`DELETE`の前後でイベントごとにステートメントレベルの`BEFORE`/`AFTER`トリガーがそれぞれ1回ずつ実行されます。単純なクエリと拡張クエリは同じトリガーパスをたどりますが、行レベルおよびtransition tableトリガーは依然として実行器の行パイプラインを必要とします。
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n`は`anydb_partition`ディレクトリを作成し、`partition_for(table, key)`はヒットした物理パーティションを返します。
- `to_tsvector(...) @@ to_tsquery(...)`は`anydb_fts`によって直接評価され、引数は最上位のコンマで分割されますが、文字列内のコンマは分割されません。`LISTEN`/`UNLISTEN`/`NOTIFY`はエンジン内のセッションリスンテーブルを介して配信され、`take_notification_li()`が取り出して配信します。`NOTIFY`はトランザクションのコミット時にのみ配信され、ロールバックやステートメントの失敗時には一時保存された項目は破棄されます。`rls_visible(table, cmd, ...)`は`RlsPolicy`/`RlsPlan`を用いて行の可視性を判定します。

## トポロジーとシャットダウン

`new()`は`hio::topo::select_core_li(worker_core_cnt + 1, Placement)`によってコアを選択します。`pin_cpu_li`が非空の場合は`Placement::PinList`が使用されます。制約のあるコンテナでCPUバインドが拒否された場合、選択されたコアは保持され、明確な警告が1回記録されます。

`run_topology()`は`hio::run_each`を用いて実際に`N + 1`個のバインドスレッドを起動します。各スレッド内部で`pin_verify`が呼び出され、Infraコアが各ワーカーコアの`CoreState`を収集し、`ChangeWatcher`から分離された受信エンドポイントを対応するワーカーコアに割り当て、課金スライスを確定させ、実際のクラスター上でGCのセーフポイントを前進させます。各ワーカーコアはエンジンを構築し、呼び出し元から提供されたワークループを実行します。

Infraコアは順序付きカタログCDCパイプライン、GC調整、課金確定を独占的に処理し、ワーカーコア間では書き込み可能な業務ステートは共有されません。`CdcPipeline`はコミット済みの変更をコンパクトな`InvalidationKey`に変換し、`ChangeWatcher`はコミット順に各ワーカーコアのカタログ、テナント、AutoID、パーティション無効化プロセッサに配信します。ワーカーコアのリングキューが満杯になった場合は1回の全量無効化に統合され、復旧後に再配信されるため、静かにパケットが失われることはありません。組み込みのシングルスレッド構成と`run_topology`は同じ`ChangeWatcher`エンドポイントセットを使用します。

シングルインスタンススロットはプロセスレベルのアトミックフラグです。同一プロセス内の2番目のインスタンスは`Error::DuplicateInstance`を返し、最初のインスタンスが破棄されると解放されます。`shutdown()`は作業の受信を停止し、このフラグを解放します。残留ハンドルは生成されません。
