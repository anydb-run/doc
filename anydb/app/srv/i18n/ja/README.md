# anydbd

`anydbd` は anydb のサービスデーモンです。`N` 個のワーカーコア上で PostgreSQL リスナーをバインドし、独立した Infra コアが catalog CDC、GC、課金を担当すると同時に、Prometheus 管理エンドポイントも提供します。

単一マシンまたはコンテナ内でマルチテナントの PostgreSQL 互換サービスを運用する必要があるシナリオを対象としています。各ワーカーコアは独自の `SO_REUSEPORT` リスナーにバインドされ、中央スケジューラは存在しません。各セッションは 1 つのコアにのみ属します。

実際のクラスタ起動では `server::run_topology` が実行されます。`anydb::run_topology` によって `N + 1` のバインドトポロジー（Infra コア + ワーカーコア）が構築され、各ワーカーコアは独自のリスナーにバインドされます。最初のワーカーコアは管理エンドポイントを同時に担当します。`--mock` 設定では引き続きシングルスレッドの `serve` が実行され、決定論的テストで直接駆動できます。

複数のエンジン機能を同時に有効にすると、同一ワーカーコアは PostgreSQL リスナーのバインドに加えて、`EngineModuleSpi` 記述子に従って残りのエンジンのデフォルトポート（MariaDB `3306`、Oracle `1521`、Valkey `6379`）にもバインドします。すべてのプロトコルは同じ `hio` イベントループを共有します。非 PostgreSQL エンジンのプロトコル処理は、各サービス crate が後続で接続します。現在のセットアップでは、リスニング、ワーカーコア数、および正常なシャットダウンを担当します。

`pg` 機能を有効にすると、Wire サービスと管理エンドポイントが同時に有効になります。`mariadb`、`oracle`、または `valkey` のみを有効にした場合、`serve` は対応するエンジンのデフォルトポートにのみバインドし、管理エンドポイントは利用できません。各単一機能は独立してコンパイルでき、無関係なプロトコルスタックを相互に引き込むことはありません。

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
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` はプロセス内の決定的クラスタを使用し、開発や統合テストに適しています。このパラメータを付与しない場合、`--pd-endpoint-li` を読み込み、PD を介して keyspace を解決し、store を発見して実際の TiKV クライアントを構築します。

プロセスを停止するには `SIGTERM` または `SIGINT` を使用します：サービスは新規接続の受信を停止し、アイドル接続は `FATAL 57P01` を受信後にクローズされます。まだアクティブなセッションは最大 `--shutdown-grace-ms` まで待機し、タイムアウト後は中止トークンによってロールバックされ、リソースが回収されます。

`/metrics` の `anydb_conn{state="active"|"idle"}` は各 `ServerStat` から取得され、現在のセッション数とパーキング中接続数を反映します。ステートメント実行カウントではありません。

## コマンドライン

- `--config <PATH>`：`.nt` 設定ファイルを読み込みます。
- `--keyspace <NAME>`：API v2 の keyspace 名。デフォルトは `anydb` です。
- `--keyspace-id <24-BIT>`：明示的な keyspace 識別子。
- `--auto-create-keyspace <true|false>`：keyspace が存在しない場合に PD API v2 を介して作成します。デフォルトは有効。明示的な `false` でデフォルト値を上書きできます。
- `--worker-core-cnt <N>`：SQL ワーカコア数。別途 1 つの Infra コアがあります。
- `--pin-cpu-li <0,2,4>`：明示的な CPU バインドリスト。
- `--default-tenant-timeout <MS>`：`CREATE TENANT` の作成期間テンプレート。デフォルトの `0` は無制限を意味します。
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
- `--mock`：プロセス内の決定的クラスタを使用します。

優先度は「コマンドライン > `.nt` ファイル > 組み込みデフォルト」で固定されます。

## 設定ファイル

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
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
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` と `autoid.max_entry` はどちらも使用可能で、両者は等価です。

`default_tenant_timeout` は、`CREATE TENANT` で明示的に制限が指定されない場合の作成時テンプレートにのみ影響し、実行時の厳格な上限ではありません。

## 管理インターフェース

- `GET /healthz`：準備状態チェック。`ok` を返します。
- `GET /livez`：生存状態チェック。`ok` を返します。
- `GET /metrics`：Prometheus 形式のテキスト。接続数、TSO 遅延、TiKV の `slow_score`、CDC 遅延、課金フラッシュ、paging/bucket のロールバック、ロック解析、Region の再試行、レプリケーション遅延が含まれます。接続数とリクエスト数はワーカースレッドのリアルタイムカウンターから取得するため、クエリ直後に値が変化します。

各管理インターフェース接続は独立したタスクで処理され、リクエストヘッダーの読み取りにはタイムアウトが設定され、同時接続数にも上限があります。低速なクライアントが `/metrics`、`/healthz`、`/livez` の処理をブロックすることはありません。

## ネットワークとカーネル

リスナーは `SO_REUSEPORT` と `TCP_DEFER_ACCEPT` を有効にし、接続には keep-alive と、可能な限り適用される `TCP_USER_TIMEOUT` を設定します。`tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` による sysctl の自動チューニングのみに依存し、`SO_RCVBUF` を固定しないことで、受信ウィンドウの自動チューニングが無効になるのを回避します。
