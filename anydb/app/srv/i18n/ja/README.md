# anydbd

`anydbd` は anydb のサービスデーモンです。`N` 個のワーカーコア上で PostgreSQL リスナーをバインドし、独立した Infra コアが catalog CDC、GC、課金を担当すると同時に、Prometheus 管理エンドポイントも提供します。

これは、単一マシンまたはコンテナ内で複数の組織の PostgreSQL 互換サービスを運用する必要があるシナリオを対象とする。各ワーカーコアは独自の `SO_REUSEPORT` リスナーにバインドされ、中央スケジューラは存在しない。各セッションは 1 つのコアにのみ属する。

実際のクラスタ起動は `server::run_topology` を通す。`anydb::run_topology` が `N + 1` のバインドトポロジー（Infra コア + ワーカーコア）を構築し、各ワーカーコアが独自のリスナーにバインドされる。最初のワーカーコアは管理エンドポイントも同時に担う。

複数のエンジン機能を同時に有効にすると、同一ワーカーコアは PostgreSQL リスナーのバインドに加えて、`EngineModuleSpi` 記述子に従って残りのエンジンのデフォルトポート（MariaDB `3306`、Oracle `1521`、Valkey `6379`）にもバインドします。すべてのプロトコルは同じ `hio` イベントループを共有します。非 PostgreSQL エンジンのプロトコル処理は、各サービス crate が後続で接続します。現在のセットアップでは、リスニング、ワーカーコア数、および正常なシャットダウンを担当します。

`pg` 機能を有効にすると、Wire サービスと管理エンドポイントが同時に有効になります。`mariadb`、`oracle`、または `valkey` のみを有効にした場合、`serve` は対応するエンジンのデフォルトポートにのみバインドし、管理エンドポイントは利用できません。各単一機能は独立してコンパイルでき、無関係なプロトコルスタックを相互に引き込むことはありません。

## 組織管理と計算グループ

専用デプロイでは `ANYDB_VALKEY_PLANE=sys` を設定して組織ディレクトリを開放するか、`usage` に設定して自組織の利用量照会を開放できる。両者は別々にデプロイし、独立したキー空間と認証情報を使用する。起動時には `ANYDB_VALKEY_PASSWORD` を必ず指定する。用途が設定されていない場合、通常のリスナーではこれらのコマンドは提供されない。`SELECT` では用途を切り替えることはできない。詳細は[管理インターフェース](https://atomgit.com/anydb/anydb/tree/main/app/admin/api)を参照。

組織の停止ステータスはシステムキー空間に保存される。PostgreSQL ディレクトリとシステムディレクトリが分離されている場合、ワーカーノードは組織のメタデータにもサブスクライブし、各々の進捗に応じてサブスクリプションを復旧する。Valkey はシステムの変更ストリームを再利用する。停止がコミットされた後、各ノードは通知を受信してはじめて古い接続を閉じる。個別にデプロイされた管理アカウントと利用量読み取りアカウントは、別途権限の剥奪が必要である。

プロトタイプでは新しい組織・データベースレコード形式を使用する。バージョン切り替え時は空のキー空間を使用し、計算グループとアカウント権限を再初期化する。サービスは古いデータを自動的に移行しない。

`ANYDB_POLICY_SOCKET` と `ANYDB_POLICY_PASSWORD` を同時に設定し、PostgreSQL と Valkey のワーカーコアがローカルソケット経由で管理ライブラリを読み取れるようにする。先に `anydb_admin::AdminExt::set_policy_password` でサービスの読み取り専用アカウントを有効にする。いずれかの変数が欠落または空の場合、エラーになる。両方が設定されていない場合はローカルのデフォルトグループを使用し、1 リクエストあたりの CPU 時間上限は 1 秒である。

各ワーカーコアは組織とバインド済みユーザーごとにキャッシュの保持期限を管理する。バインドされていないユーザーは読み取り専用グループ 1 に属する。プラットフォームは数値のグループ番号で `group` ハッシュを設定し、組織アカウントは読み取り専用である。最初の読み取り時には並行リクエストをマージし、キャッシュヒット時は管理ライブラリを待機しない。アクティブユーザーはキャッシュが 2.5 秒経過後にバックグラウンド更新をトリガーし、5 秒経過後は必ず新しい値を取得する必要がある。アイドルユーザーはポーリングをトリガーしない。

グループ読み取りには最大 2 秒のキュー待ちが含まれ、この待機時間は業務 CPU に計上されない。有効なポリシーがない場合は実行を拒否し、PostgreSQL は開いているトランザクションをロールバックする。すでに開始されたリクエストは元の予算を引き継ぐ。グループの設定変更はライブラリの権限や過去の利用量を変更しない。

## カスタムプラグイン

`ServerApp` はデフォルトで、現在の機能で有効なすべての組み込み拡張をロードし、その上にカスタム拡張を重ねることができます。ステートレスプラグインは `with_auto_plugin` によって起動時に自動的にインストールされ、`with_plugin` は拡張を登録するだけで `CREATE EXTENSION` を待ちます：

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "カスタム拡張の例")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

`Rc` や `Cell` などのコア内状態を保持するプラグインは `with_plugin_factory` または `with_auto_plugin_factory` を使用します。ファクトリクロージャはコア間で渡され、プラグインインスタンス自体には `Send` が不要で、各ワーカコアで再構築されます：

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

完全なサンプルは `examples/custom_plugin.rs` を参照してください。

不要な組み込み拡張は `Cargo.toml` で切り捨てられ、必要なエンジン特性は保持されます：

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

`pg_trgm`、`pgcrypto`、`uuid_ossp`、`citext`、`unaccent`、`fuzzystrmatch`、`pgvector`、`hstore` のうち有効にしたものだけがコンパイルに含まれます。無効な拡張とその依存関係はバイナリに入りません。

## ビルドと実行

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

まず PD と TiKV を起動する。`--pd-endpoint-li` または設定ファイルで PD のアドレスを指定する。サービスは PD 経由でキー空間を解決し TiKV に接続する。初めてキー空間を作成する場合は `--auto-create-keyspace` を有効にする必要がある。

プロセスを停止するには `SIGTERM` または `SIGINT` を使用します：サービスは新規接続の受信を停止し、アイドル接続は `FATAL 57P01` を受信後にクローズされます。まだアクティブなセッションは最大 `--shutdown-grace-ms` まで待機し、タイムアウト後は中止トークンによってロールバックされ、リソースが回収されます。

`/metrics` の `anydb_conn{state="active"|"idle"}` は各 `ServerStat` から取得され、現在のセッション数とパーキング中接続数を反映します。ステートメント実行カウントではありません。

### デバッグビルド

ワークスペース内では、`anydb_srv` の開発ビルドとテストビルドで O1（レベル 1）最適化を有効にし、デバッグアサーションとスタック展開（例外用）を保持する。これにより全プロトコルビルドのスタック展開テーブルを縮小し、macOS のコンパクト展開形式のオフセット範囲を超える事態を回避できる。

`cargo build -p anydb_srv --all-features --bin anydbd` でサーバーサイドをビルドした後、`size -m target/debug/anydbd` を実行して `__eh_frame` のサイズを確認できる。

## コマンドライン

- `--config <PATH>`：`.nt` 設定ファイルを読み込みます。
- `--keyspace <NAME>`：API v2 の keyspace 名。デフォルトは `anydb` です。
- `--keyspace-id <24-BIT>`：明示的な keyspace 識別子。
- `--auto-create-keyspace <true|false>`：keyspace が存在しない場合に PD API v2 を介して作成します。デフォルトは有効。明示的な `false` でデフォルト値を上書きできます。
- `--worker-core-cnt <N>`：SQL ワーカコア数。別途 1 つの Infra コアがあります。
- `--pin-cpu-li <0,2,4>`：明示的な CPU バインドリスト。
- `--default-org-timeout <MS>`：`CREATE ORG` の作成期間テンプレート。デフォルトの `0` は無制限を意味する。
- `--tls-mode <disabled|allow|require>`：転送セキュリティモード。明示的な `disabled` は証明書ペアによって `allow` に書き換えられることはありません。
- `--tls-cert <PATH>` / `--tls-key <PATH>`：サーバー証明書と秘密鍵。
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`：プレーンテキスト用と独立 TLS 用のリッスンアドレス。両者は同時に有効になります。
- `--admin-listen <ADDR>`：管理用のアドレス。デフォルトは `127.0.0.1:9187` です。
- `--pg-port <PORT>`：ローカルソケットファイル名に含まれるポート。
- `--uds-dir <DIR>`：ローカルソケットのディレクトリ。設定すると `.s.PGSQL.<port>` でも追加リッスンします。
- `--shutdown-grace-ms <MS>`：シャットダウン猶予期間。デフォルトは `30000` です。
- `--grpc-compression <none|gzip>` および `--grpc-gzip-level`、`--grpc-compress-min-byte`、`--grpc-max-decode-byte`：TiKV gRPC 圧縮。
- `--autoid-max-entries`、`--autoid-min-step`、`--autoid-max-step`、`--autoid-max-step-i32`、`--autoid-ttl-ms`：AutoID キャッシュ。
- `--pd-endpoint-li <A,B>`：カンマ区切りの PD アドレス。

優先度は「コマンドライン > `.nt` ファイル > 組み込みデフォルト」で固定されます。

## 設定ファイル

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 60000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` と `autoid.max_entry` はどちらも使用可能で、両者は等価です。

`default_org_timeout` は `CREATE ORG` で明示的な制限が指定されていない場合の作成期間テンプレートに影響のみであり、実行時の厳格な上限ではない。

## 利用量のバッチ書き込み

`usage.flush_interval_ms` はバックグラウンドで TiKV へ利用量を書き込む間隔を制御し、デフォルトは 60 秒である。クエリは計算グループごとに CPU 時間上限をリアルタイムでチェックする。これらの 2 つの設定は独立している。

業務ライブラリは安定したユーザー番号ごとにスレッドの CPU ナノ秒を集計し、識別できないユーザーは単独の列として扱う。ストレージは各プロセスのローカル純増減に基づいて計算され、1 分ごとに増減が 128 MB に達したかをチェックし、残りは UTC の正時にコミットする。組織ディレクトリと利用量照会用の専用ライブラリは課金キューに接続されない。管理エンドポイントが役割ごとに 표시する診断統計は、もはや課金ライブラリに書き込まれない。

同一コレクターが各組織の増分をマージし、最初のデータを受信してから計時を開始する。継続的なクエリがコミットを遅らせることはない。アイドル時はデータベースの利用量は書込まれず、各エンジンの各ノードは正時のみコミット進捗を更新する。書き込み待ちエントリが容量の半分に達した場合、明示的なフラッシュ、または正常なシャットダウン時には、前倒しでコミットを試行する。1 回のフラッシュは対象キー空間ごとにチャンク化され、失敗時はバッチ番号を再利用して再試行する。

シングルイベントループの PostgreSQL サービスは、10 秒ごとにハートビートに合わせて増分を収集し、期限切れかをチェックする。デフォルト設定では、直前のハートビートを逃した増分は約 70 秒待たなければ書き込みが開始されないことがある。マルチコアサービスは増分を受信した時点でコレクターをウェイクアップする。

マルチコア PostgreSQL のシャットダウン時は、ワーカーコアが処理を完了し残りの増分を受信するまで待機する。Valkey は業務リスナーの起動前に書き込み側の登録を待ち、正常なシャットダウン時は最大 1 秒待機してキューを空にする。タイムアウトした場合でも、受信済みのデータのコミットを試行し、欠報状態を保持する。プロセスの異常終了により、未コミットの増分が失われることがある。間隔を短縮すると正常稼働時のリスクウィンドウは縮小されるが、書き込み回数は増加する。

## 各データベースの利用量公開

信頼されるバックグラウンドプロセスが `server::ledger::publish_database` を呼び出し、業務キー空間の利用量ストレージ、課金ライブラリの接続、ディレクトリで検証済みのデータベース開設レシート、および `end_hour` を渡す。各データベースは 1 つの公開タスクによって時系列で処理される。通常のクエリは課金ライブラリに接続しない。

- `end_hour` は集計に含まれないカットオフの時刻（時間単位）である。UTC の暦月単位で累計し、翌月 1 日 0 時に前月の締めを行う。
- 業務エンジンの TiKV スナップショットからノードの進捗を自動的に読み取る。登録中、アクティブ、欠報の各ノードが照合に参加する。リクエストのカットオフ時刻が最も遅いノードの確定時刻を超えている場合は公開を拒否する。`TiKvUsageStore::source_progress` で調査する。バックグラウンドの自動スケジューリングと欠報の修復はまだ実装されていない。
- デフォルトユーザーはアイドル状態であってもゼロ値が保持される。帰属先のない利用量はユーザー番号 0 の列として扱う。データベース全体の集計と明細は同一の読み取りから取得されるため、二重に計上することはできない。公開に失敗した場合は、まず同一のバッチを再試行する。

リポジトリのルートディレクトリで `./app/admin/test.sh --ledger` を実行する。Docker テストイメージ、`valkey-server`、`valkey-cli` が必要。`VALKEY_SERVER` でプログラムのパスを指定できる。スクリプトは一時的な TiKV と Valkey を起動し、2ノードのリプレイ、月をまたぐ容量、レポート欠落時の拒否、読み取り専用クエリを検証し、終了後にクリーンアップする。`ANYDB_TEST_PD` を指定すると、外部のテストクラスターを再利用し、その中のテストデータを保持する。

## Valkey のバックグラウンド回収を検証

`cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` を実行し、再起動後に滞留タスクがクリアされるか、各ラウンドが上限に達した直後に継続できるか、アイドル時にスキャンが停止されるかを確認する。小範囲のデータはキー単位で削除し、大範囲のデータはまとめて回収できる。テストは回収待ちキューを検証するため、一括削除された回数から処理済みタスク数やストレージ使用量を推定してはならない。

## 管理インターフェース

- `GET /healthz`：準備状態チェック。`ok` を返します。
- `GET /livez`：生存状態チェック。`ok` を返します。
- `GET /metrics`：Prometheus 形式のテキスト。接続数、TSO 遅延、TiKV の `slow_score`、CDC 遅延、課金フラッシュ、paging/bucket のロールバック、ロック解析、Region の再試行、レプリケーション遅延が含まれます。接続数とリクエスト数はワーカースレッドのリアルタイムカウンターから取得するため、クエリ直後に値が変化します。

各管理インターフェース接続は独立したタスクで処理され、リクエストヘッダーの読み取りにはタイムアウトが設定され、同時接続数にも上限があります。低速なクライアントが `/metrics`、`/healthz`、`/livez` の処理をブロックすることはありません。

## ネットワークとカーネル

リスナーは `SO_REUSEPORT` と `TCP_DEFER_ACCEPT` を有効にし、接続には keep-alive と、可能な限り適用される `TCP_USER_TIMEOUT` を設定します。`tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` による sysctl の自動チューニングのみに依存し、`SO_RCVBUF` を固定しないことで、受信ウィンドウの自動チューニングが無効になるのを回避します。
