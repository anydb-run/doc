# anydb_pg_server

anydb の PostgreSQL 19 セッション状態マシン：認証ログイン、SQL とレプリケーションプロトコルの分岐、5 種類のタイムアウト、アイドル接続の一時停止。

## 解決する問題

`pg/net` はバイトの送受信と TLS ハンドシェイクのみを担当し、エンジン側は SQL とレプリケーションのインターフェースのみを公開します。両者の間にはプロトコル状態マシンがもう 1 層必要です。この crate はその層を補完します。`StartupMessage` をログインリクエストとして解析し、テナントルーティングを経て SCRAM-SHA-256 認証を完了させ、その後のパケットを構文に従って `SqlSessionSpi` または `ReplHandlerSpi` に振り分けます。

セッションは常に接続を受け付けた `hio` コア上に留まります。実行時にコアをまたぐロック、アトミック変数、共有セッション状態は存在せず、アイドル接続はタスクやタイマーすら保持しません。

## アーキテクチャ

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> テナント、データベース、ロールのメタデータ
      |
      +-- SqlSessionSpi      シンプルクエリ、拡張クエリ、実行とロールバック
      +-- ReplHandlerSpi     replication=database コマンドと CopyBoth ストリーム
```

`Server<S, R, A>` は 3 つの SPI をジェネリックに受け取ります。`S` は SQL を実行し、`R` はレプリケーションを処理し、`A` はログインメタデータを解析して接続クォータを検証します。また、`SessionOpenSpi` が認証成功後に `S` と `R` のインスタンスを作成します。

`Server::stat()` はこのコアの `ServerStat` を返します。そのうち `active()` は登録中のセッション数、`idle()` は一時停止中の接続数です。両方とも `Cell` によるカウンタであり、同じ reactor 上の管理側から直接読み取れます。

## 優雅な停止

`stop` がヒットした後、受け付けタスクは終了します。`Server::run` は以下を順に実行します。

1. アイドルテーブルから各接続を取り出し、`FATAL 57P01`（`terminating connection due to administrator command`）を送信した後に接続を閉じ、スロットを解放します。
2. `ServerCfg::shutdown_grace`（デフォルト 30 秒）の範囲で、アクティブなセッションの完了を待ちます。
3. タイムアウト後もまだ登録されているセッションに対して `CancelRegistry::abort_all` を呼び出し、実行器にロールバックさせます。
4. セッションが 2 フレームの間待機しているときも中止トークンを監視するため、停止やキャンセルによって読み込みが喚起され、先にロールバックされます。それでもブロックされているセッションはタスクハンドルによってキャンセルされ、停止が無限に待機することはありません。

## 使用方法

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// 各コアで 1 回構築します。CancelCfg はオプションで、コアをまたぐ CancelRequest に使用します。
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_tenant: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // listener は呼び出し側が net で設定してバインドします。examples と統合テストを参照してください。
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` は `Disabled` を「証明書なし、`SSLRequest` に `N` を返す」状態に変換し、`Require` の拒否を起動パケットの段階まで遅らせます。これにより、クライアントに直接切断するのではなく `28000` を返すことが可能になります。

## 起動とログイン

`StartupMessage` は `user`、`database`、`options`、`tenant`、`replication=database` をサポートします。

メジャーバージョンは 3 でなければなりません。マイナーバージョンが 3.2 より大きい場合は 3.2 にフォールバックし、まず `NegotiateProtocolVersion` を送信します。`_pq_.` で始まる未知の起動パラメータも同様のメッセージで応答し、クライアントはそれによってどのプロトコル拡張が受け入れられなかったかを判断できます。

テナントのソースは優先度順に解析されます。

1. TLS SNI の `<tenant>.domain`；
2. `options -c tenant=...` または `-c anydb.tenant=...`；
3. 複合ロール名 `<role>@<tenant>`；
4. 単一テナントまたは組み込みデプロイメント設定のデフォルトテナント。

`EngineAuthSpi` は `(tenant_id, name)` に基づき、テナントごとに分離されたロール、データベース、タイムアウト上限を返します。その後、`min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)` を検証し、上限を超えた場合は `53300` を返します。

認証では常に SCRAM-SHA-256 を使用し、検証用サルトはロールの `TenantRole.credential` から取得します。ロールの `rolvaliduntil`（`TenantRole.valid_until_us`）が期限切れの場合も `28P01` で拒否しますが、クライアントはこれによってパスワードの誤りと資格情報の期限切れを区別できません。成功後は PG 19 の順序で `server_version=19.0`、`server_version_num=190000`、エンコーディング、`DateStyle`、`TimeZone`、`integer_datetimes`、`standard_conforming_strings`、`is_superuser` を送信し、続いて `BackendKeyData` と最初の `ReadyForQuery` を送信します。

`SessionIdentity` は認証時に一度だけ書き込まれ、`Rc<SessionIdentity>` としてアクティブなセッションと一時停止中のセッション間で共有されます。その中のデータベース名はプレーンな名前で、ディレクトリ内の `pg_database.datname` と一致します。

## クエリプロトコル

シンプルクエリは最上位レベルのセミコロンで分割されます。分割には `anydb_parser` の字句解析器を使用するため、引用符、ドルリファレンス、コメント、エスケープ文字列内のセミコロンが誤って分割されることはありません。1 つの文でエラーが発生すると、以降の文は停止します。

拡張クエリは `Parse`、`Bind`、`Describe`、`Execute`、`Close`、`Flush`、`Sync` をサポートします。エラー発生後は `Sync` までパケットを無視します。`Execute` が `max_row` に達した場合は `PortalSuspended` を返します。

`SET TRANSACTION SNAPSHOT '<id>'` は、トランザクションブロック外では `25001` を返し、トランザクション内では実行器に渡してクラスター全体のスナップショットに関連付けます。

## レプリケーションの分岐

`replication=database` 接続は、その全体をレプリケーション層に移管しません。各単純クエリ断片について、まずレプリケーションコマンドであるかを判断します。`IDENTIFY_SYSTEM`、`CREATE_REPLICATION_SLOT`、`START_REPLICATION` などは `ReplHandlerSpi` に渡され、それ以外は引き続き SQL として処理されます。同一接続で `BEGIN`、`COPY ... TO STDOUT`、`START_REPLICATION` を順に実行でき、PG 19 の `CreateSubscription` と tablesync に対応します。

`START_REPLICATION` が返すストリームは `CopyBothResponse`、`CopyData`、`CopyDone`、`CommandComplete` でエンコードされ、同時にサブスクライバー側から送られる `StandbyStatusUpdate` も読み取ります。

## タイムアウト

5 つの GUC はいずれも `EffectiveTimeout::resolve(session, tenant, database, role)` で計算され、各層で最小の非ゼロ値が採用されます。`0` はその層が未設定であることを示すだけで、上位層の上限を無効にすることはできません。グローバルな実行時ハードリミットはありません。

| GUC | SQLSTATE | レベル |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR。実際のロック待機期間のみ計時し、statement と同時に期限が切れる場合は優先 |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

タイムアウト、キャンセル、切断のいずれも、まず `AbortToken` をトリガーし、次に `abort_and_rollback()` を呼び出して悲観的ロックと未コミットトランザクションを解放します。

テナント、データベース、ロールの上限はログイン時に不変の `SessionIdentity` に書き込まれます。`SET` のたびにこれらの上限に基づいて再計算されます。認証済み接続が事後に引き下げられたメタデータ上限を反映するには、再ログインが必要です。

セッションは `anydb.on_conflict_defer_autoid`（デフォルト `on`）を公開し、`SET`、`SHOW`、`RESET` で直接応答します。

## アイドル接続

セッションが `ReadyForQuery('I')` かつ読み書きバッファが空の場合、脱水処理が行われます：

- socket とコンパクトな `PgIdleSession` が `anydb_net::IdleConnPool` に格納されます。この構造体の上限は 112 バイトで、認証情報は `Rc<SessionIdentity>` で共有され、アイデンティティのコピーは行われません。
- 格納された接続は、実行タスク、タイマー、アクティブなキャンセル登録を保持せず、`IdleCancel` 内に中止元と固定長キーのみを保持します。
- `GucDelta` と `PrepTable` は `Box` で必要に応じて保持されます。深いスリープ時は `DehydratedOverlay` にシリアライズされ、復元時にデコードされます。
- 毎秒 1 回の粗いスキャンで `idle_session_timeout` を実行し、該当した接続は再取得して `FATAL 57P05` を送信します。
- 接続が再び読み取り可能になると、アイドル集合から復元し、実行器を再開して GUC と名前付き準備済みステートメントを復元し、メッセージ処理を継続します。復元とクローズのパスはリスナーの `StreamCfg` を引き継ぎ、デフォルト設定には戻りません。

ローカル socket には格納パスがないため、`ServerCfg.idle_park` は自動的に無効化され、セッションはアクティブなまま維持されます。

## キャンセル

アクティブ接続は `CancelRegistry` にキーの固定長 MAC を保存します。プロトコル 3.0 は 4 バイトキーを、プロトコル 3.2 は派生した 16 バイトキーを使用し、検証はすべて定数時間で行われます。

アイドル接続は `CancelRegistry` のエントリを保持せず、中止元と固定長キーを含む格納エントリのみを保持します。`CancelRequest` が到着すると、`pid`、`conn_epoch`、プロトコルバージョンに基づいて再派生して比較します。キャンセルは `CancelHub` 経由で接続が属するコアに配信され、待機中のステートメントが再開されます。格納された接続は次回のスキャン時に `57014` を受信してクローズされます。

## 転送セキュリティ

- `Disabled`：証明書なし。`SSLRequest` に `N` を返し、プレーンテキストを受け入れます。
- `Allow`：同一リスナーでプレーンテキストと TLS の両方を受け付けます。PG 17 の直接 TLS による `0x16` 開始およびカーネル TLS オフロードに対応します。
- `Require`：プレーンテキストでの起動には `28000` を返します。テナントの `require_tls` も `28000` を返します。

SNI は転送層統合者が `serve_conn` 時に渡します。`pg/net` の現在のリスナーは SNI を公開しないため、本番環境の入口ではデフォルトテナントまたは `options`/複合ロール名でルーティングを完了します。テストでは SNI を直接渡して優先度をオーバーライドします。

## テスト

統合テストでは、実際のループバック TCP と TLS 接続を使用し、3 つの SPI のシミュレーション実行器を実装します：

- 起動、パラメータバースト、`user@tenant`、`options`、SNI、SCRAM、`28P01`。
- 複数ステートメントでのエラー停止、完全な `ErrorResponse` フィールド、拡張クエリの `'E'` ステータスと `Sync` による復旧、`PortalSuspended`。
- `replication=database` による同一接続内での SQL とレプリケーションコマンドの混在。
- 5 つのタイムアウト、テナント上限とゼロ値のバイパス、FATAL によるクローズ。
- `CancelRequest` のアクティブと格納の 2 つのパス、不正キー、3.0 と 3.2。
- `IdleTcpSet` の格納/復元、GUC と準備済みステートメントの復元、深いスリープページのシリアライズ。
- TLS アップグレード、直接 TLS、`Disabled` での `N` 返信。

実行：

```text
cargo nextest run -p anydb_pg_server
```
