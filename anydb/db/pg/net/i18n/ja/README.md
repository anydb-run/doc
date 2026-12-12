# anydb_pg_net

anydb のネットワークアクセス層：各 hio ワークコアが TCP と Unix ドメインソケットを独立してリッスンし、PostgreSQL の起動ネゴシエーションと TLS アップグレードを完了させ、再利用可能なフレーム分割ストリーム、コア間キャンセルルーティング、および優雅なシャットダウンを提供する。

[hio](https://atomgit.com/net3/hio) に基づくシングルコアランタイムで、ホットパスではスレッド間で状態を共有しない。シャットダウンはシグナル watch とゼロバッファクローズブロードキャストによって駆動され、定時ポーリングはない。

## 機能

- 各コアは `bind_reused` で同一の TCP アドレスをリッスンし、カーネルが接続を各コアのキューに振り分ける。同一のインターフェースは `/tmp/.s.PGSQL.<port>` 形式のローカルソケットもサポートする。
- 起動パケットはメジャーバージョン 3 の任意のマイナーバージョンを受け入れる。3.2 を超えるマイナーバージョンはサーバー側にフォールバックさせ `NegotiateProtocolVersion` を送信させ、トランスポート層は事前拒否しない。
- `SSLRequest` はその場で [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) にアップグレードされ、接続は本コアの `NetCore::shared_pool()` バッファプールを共有する。
- 先頭バイトが `0x16` の場合は直接 TLS（`sslnegotiation=direct`）として処理する：まず peek で探知し、バイトはカーネル受信キューに残ったまま、TLS 層が直接 ClientHello を読み取る。プレフィックス結合や `SSLRequest` の待機は不要。
- `hio` の `tls` 機能を有効にすると kTLS を使用する：ハンドシェイク完了時点でトラフィック鍵をカーネルに渡し、ユーザースペースの TLS 状態はゼロになる。カーネルがレコード境界で報告する `-EIO`（対向の `close_notify`）は通常の EOF に正規化される。
- `NetCfg::tls_mode` は `Disabled`、`Allow`、`Require` を提供する：証明書が設定されていない場合 `Allow` は `Disabled` に退行し、証明書なしで起動可能。`Require` はプレーンテキストの `StartupMessage` に対して SQLSTATE `28000` を返す。
- TLS 証明書は `TlsAcceptorSlot` を通じてシングルコアでホットスワップされ、SIGHUP がファイルの再読み込みをトリガーする。進行中のハンドシェイクは引き続き古い証明書を使用する。
- `PgStream` は初回読み取り時にのみバッファプールから 4 KiB ブロックを借用し、通常のフレームはコピーしない。アイドル時は読み書きバッファを保持せず、アイドル待機は `AsyncReadable::readable()` だけを囲む。タイムアウトでも進行中の `io.read` はキャンセルされない。
- プレーンテキストおよび kTLS 接続は `into_idle` で `IdleState` に脱水され、`hio::idle::IdleTcpSet` に park される。`from_idle` で後続読み取りを回復し、バッファバイトが残っている場合は `WouldBlock` を返す。プレーンテキストの初回読み取りは `recv_managed()` を通る。
- `CancelHub` は `pid % core_cnt` に基づいて `CancelReq` をセッションが存在するコアにルーティングする。`CancelRegistry` は 16 バイトの keyed MAC のみを保持し、`derive_cancel_secret` は `pid`、接続世代、プロトコルバージョンからステートレスに鍵を派生できる。
- `Shutdown` は `watch_shutdown_with` と `hio::chan` のクローズブロードキャストによってウェイクアップされ、`wait()` はポーリング間隔を設定しない。
- クライアントは `connect_tcp`（Happy Eyeballs v2）と `connect_uds` を統一的にダイヤルする。`PgReplClient` はアウトバウンドのロジカルレプリケーション接続を提供する。

## 使用法

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// 起動パケット以降の各プロトコルフレームをエコーする。
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // 読み取り待ちの要求がない場合は即座に書き戻し、ACK の遅延を回避する。
    if conn.stream.buffered_in() == 0 {
      conn.flush().await?;
    }
  }
  conn.flush().await
}

#[hio::main]
async fn main() -> io::Result<()> {
  let listener = Listener::bind_tcp(
    current_net_core(),
    (Ipv4Addr::LOCALHOST, 5432),
    NetCfg::default(),
  )?;
  let stop = Shutdown::new();
  let _ = stop.arm();
  listener.serve(stop, async |conn| echo(conn).await).await?;
  Ok(())
}
```

マルチコアランタイムでは `#[hio::main(core_cnt = 2, mode = "each")]` を使用し、各コアが同一のバインドロジックを実行すればアドレスを再利用できる。完全な例は `examples/echo.rs` を参照。

## インターフェース

### リッスン

- `Listener::bind_tcp`：`bind_reused` で TCP をバインドし、複数コアが同一アドレスをバインドできる。
- `Listener::bind_uds`：Unix ドメインソケットをバインドする。`uds_path(port)` は PostgreSQL のデフォルトパスを返す。
- `Listener::accept`：接続を受理し、必要に応じて `SSLRequest`/TLS ネゴシエーションを完了し、`Incoming::Conn` または `Incoming::Cancel` を返す。
- `Listener::serve`：各セッションをインラインで処理する。並行セッションはすべて `anydb_net::CoreServer` にスケジューリングを委譲する。
- `NetCfg`：フレームチャネル、TLS、`TlsMode`、キャンセルルーティング、起動タイムアウト、`TCP_NODELAY`（デフォルトで有効）を設定する。`tcp_defer_accept`、`keep_alive`、`tcp_user_timeout` はそれぞれ `TCP_DEFER_ACCEPT`、`TCP_KEEP*`、`TCP_USER_TIMEOUT` にマッピングされ、デフォルトでは無効。オプションがバックエンドでサポートされない場合はデバッグログを記録するのみで接続受理を中断しない。`effective_tls_mode` は実際に適用されるポリシーを返す。
- リッスン時は `SO_RCVBUF`/`SO_SNDBUF` を設定せず、送受信バッファはカーネルの自動チューニングに委ねる。

### セッション

- `Conn::read_startup`：起動パケットを読み取る。
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`：型付きフレームの読み書き。
- `PgStream::buffered_in`：バッファリング済みだが未消費の要求バイト数。
- `PgStream::pending_out`：flush を待機中の応答バイト数。
- `Conn::into_idle` / `Conn::from_idle`：アイドル接続の脱水と回復。`PgStream::into_idle` は送受信バッファがまだ残っている場合に `Error::IdleWouldBlock` を返す。

### TLS

- `TlsMode::{Disabled, Allow, Require}`：プレーンテキスト、混合、強制 TLS。`Require` はプレーンテキスト起動を拒否し `28000` にマッピングする。
- `TlsSource::pem` / `der`：証明書ソース、PEM ファイルまたは実行時に生成された DER をサポート。
- `TlsAcceptorSlot::new` / `with_pool`：本コアの acceptor を作成、バッファプールを共有。
- `TlsAcceptorSlot::reload` / `install`：証明書の再読み込みまたは差し替え。
- `TlsAcceptorSlot::arm_reload`：SIGHUP による自動ホットスワップ。

### キャンセルとシャットダウン

- `CancelReq`：固定長 POD、pid・キー長・256 バイトのキーバッファを保持。`new` は 4〜256 バイトを検証、`secret_slice` は有効プレフィックスを取得。
- `CancelHub::new`：各コアごとにロックフリーの受信ボックスを構築。
- `CancelHub::pid_for` / `owner_of` / `route`：pid ごとに完全な `CancelReq` を割り当て・特定・ルーティング。`route_u32` はキーゼロの旧呼び出しと互換。
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：本コアのセッション登録と定常時間検証、エントリには 16 バイトの MAC のみを保存。`register_u32` は旧呼び出しと互換。
- `CancelRegistry::register_derived` / `derive_cancel_secret`：`pid`・`conn_epoch`・プロトコルバージョンから無状態に `CancelKey` を派生、アイドルセッションではキーの保存は不要。
- `is_ktls_close_notify`：kTLS レコード境界の `EIO` を識別。
- `serve_cancel`：セッションが所在するコアでキャンセルリクエストを消費、検証失敗時は `AbortToken` をトリガーしない。
- `Shutdown`：共有の SIGINT/SIGTERM ラッチとクローズブロードキャストをクローン、`wait` はイベント駆動で待機、`trigger` は手動でトリガー。

### クライアント

- `connect_tcp`：Happy Eyeballs v2、ホスト名をまずデュアルスタックで解決し交互に競走。
- `connect_uds`：ローカルソケットへのダイヤル。
- `dial`：`Endpoint` に基づいて統一的に選択。
- `ReplCfg`、`PgReplClient`：`replication=database` で起動、SCRAM-SHA-256 認証、ユーザー態 TLS は任意（キー抽出は無効）、`start_replication` が `START_REPLICATION` を送信し `CopyBothResponse` まで消費、その後 `XLogData`・`PrimaryKeepalive`・`StandbyStatusUpdate` を送受信。`stream_mut` は他のレプリケーションコマンドで同一フレームチャネルを再利用可能。

## 設計の要点

読み込みバッファは `BufPool` から借用：最初のブロックは固定 4 KiB、1 フレームが 1〜2 回の読み込みで届く場合は直接借用しフレームごとのコピーは生じない。64 KiB のプール上限を超えるフレームはヒープバッファにフォールバックし、容量は現在のサイズの 2 倍、読み込みは償却 O(n)。完全に消費後、4 個の読み込みブロックを超えるバッファは解放され、書き込みバッファは flush 直後に返却、アイドル接続はユーザー態バッファを占有しない。

書き込み側はフレーム単位でバッチ蓄積。バッチが第 1 セグメントの容量を超えると第 2 セグメントを追加し、第 1 セグメント全体をより大きなバッファへコピーすることはしない。flush は `hio_buf::IoPair` で 2 セグメントを 1 回の `writev` に渡し、パイプライン応答は通常 1 回のシステムコールのみで済む。

TLS 設定は rustls が `Arc` で保持、これが本 crate で唯一の共有境界。接続確立後は各コアが `Rc<TlsAcceptor>` と `Rc<BufPool>` のみを保持。

キャンセルリクエストは任意のコアに届く可能性がある、`CancelHub` は pid のみで受信ボックスを選択しロックは導入しない。宛先コアは定常時間比較で 16 バイト MAC または派生キーを検証し、合格後に本コアの `AbortSource` がセッションに通知する。

直接 TLS では `MSG_PEEK` で 1 バイトのみ探査し受信キューを消費しない。ハンドシェイク・認証・レプリケーションフレームはすべて同一の `PgStream` とコアごとのバッファプールを再利用。
