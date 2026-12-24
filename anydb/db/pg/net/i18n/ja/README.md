# anydb_pg_net

anydb のネットワークアクセス層：各 hio ワークコアは独立して TCP と Unix ドメインソケットをリッスンし、PostgreSQL の起動ネゴシエーションと TLS アップグレードを完了させ、再利用可能なフレーム化ストリーム、コア間を跨ぐキャンセルルーティング、および優雅なシャットダウン機能を提供します。

[hio](https://atomgit.com/net3/hio) ベースのシングルコア実行時環境。ホットパスではスレッド間で状態を一切共有しません。シャットダウンはシグナルリッスンとゼロバッファクローズブロードキャストにより駆動され、周期的なポーリングは不要です。

## 機能

- 各コアは `bind_reused` を介して同一の TCP アドレスをリッスンし、カーネルが接続を各コアのキューに振り分けます。同じインターフェースは `/tmp/.s.PGSQL.<port>` のようなローカルソケットもサポートします。
- 起動パケットはメジャーバージョン 3 の任意のマイナーバージョンを受容します。3.2 を超えるマイナーバージョンはサーバーのフォールバック処理に委ねられ、サーバーは `NegotiateProtocolVersion` を送信します。トランスポート層は事前拒否を行いません。
- `SSLRequest` はその場で [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) にアップグレードされます。接続は各コアの `NetCore::shared_pool()` バッファプールを共有します。
- 先頭バイトが `0x16` の場合、直接 TLS（`sslnegotiation=direct`）です。まずピーク（peek）を行い、これらのバイトをカーネル受信キューに保持します。TLS 層は ClientHello を直接読み取り、プレフィックスの結合や `SSLRequest` の待ちは不要です。
- `hio` の `tls` 機能を有効にすると、トラフィックは kTLS を経由します。ハンドシェイク完了後即座にトラフィック鍵をカーネルへ引き渡すとともに、ユーザーモードの TLS 状態をゼロクリアします。カーネルがレコード境界（対側 `close_notify`）で報告する `-EIO` は、クリーンな EOF に正規化されます。
- `NetCfg::tls_mode` は `Disabled`、`Allow`、`Require` を提供します。証明書が未設定の場合、`Allow` は `Disabled` にダウングレードされ、証明書ゼロでの起動をサポートします。プレーンテキストの `StartupMessage` に対しては、`Require` が SQLSTATE `28000` を返します。
- TLS 証明書は `TlsAcceptorSlot` を介してコアごとにホットスワップされます。SIGHUP でファイルの再読み込みがトリガーされ、進行中のハンドシェイクは引き続き旧証明書を使用します。
- `PgStream` は初回読み込み時にのみバッファプールから 4 KiB ブロックを借用します。通常フレームはコピーされません。アイドル時は読み書きバッファを一切保持しません。アイドル待機は `AsyncReadable::readable()` のみをラップし、タイムアウトにより進行中の `io.read` がキャンセルされることはありません。
- プレーンテキスト接続と kTLS 接続はいずれも `into_idle` により `IdleState` にデウォーターされ、`hio::idle::IdleTcpSet` に格納されます。`from_idle` は後続の読み込みを再開し、バッファにまだバイトが残っている場合は `WouldBlock` を返します。初回プレーンテキスト読み込みは `recv_managed()` を通ります。
- `CancelHub` は `pid % core_cnt` により `CancelReq` をセッションコアへルーティングします。`CancelRegistry` は 16 バイトの鍵付き MAC のみを格納し、`derive_cancel_secret` は `pid`、接続世代、プロトコルバージョンからステートレスに鍵を派生します。
- `Shutdown` は `watch_shutdown_with` および `hio::chan` のクローズブロードキャストでウェイクアップされます。`wait()` はポーリング間隔を使用しません。
- クライアントは `connect_tcp`（Happy Eyeballs v2）と `connect_uds` のダイヤルロジックを統一しました。`PgReplClient` はアウトバウンドのロジカルレプリケーション接続を提供します。

## 使用方法

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// スタートアップパケット以降のすべてのプロトコルフレームをエコーする。
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // 読み込み待ちデータがない場合は即座に書き戻し、確認の遅延を回避します。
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

マルチコア実行時環境では `#[hio::main(core_cnt = 2, mode = "each")]` を使用してください。各コアが同一のバインドロジックを実行してアドレスを共有します。完全な例は `examples/echo.rs` を参照してください。

## API

### リスニング

- `Listener::bind_tcp`：`bind_reused` を介して TCP にバインドします。複数のコアが同一アドレスにバインド可能です。
- `Listener::bind_uds`：Unix ドメインソケットにバインドします。`uds_path(port)` が PostgreSQL のデフォルトパスを生成します。
- `Listener::accept`：接続を受け取り、必要に応じて `SSLRequest`/TLS 交渉を完了し、`Incoming::Conn` または `Incoming::Cancel` を返す。
- `Listener::serve`：各セッションを順次処理します。並行セッションはすべて `anydb_net::CoreServer` に一元的にディスパッチされます。
- `NetCfg`：フレームチャネル、TLS、`TlsMode`、キャンセルルーティング、起動タイムアウト、および `TCP_NODELAY`（デフォルトで有効）を設定します。`tcp_defer_accept`、`keep_alive`、`tcp_user_timeout` はそれぞれ `TCP_DEFER_ACCEPT`、`TCP_KEEP*`、`TCP_USER_TIMEOUT` に対応し、デフォルトではすべて無効です。バックエンドが特定のオプションをサポートしない場合、接続の受入を中断せずデバッグログのみを記録します。`effective_tls_mode` は実際に有効なポリシーを報告します。
- リスナーは `SO_RCVBUF`/`SO_SNDBUF` を設定しません。受信・送信バッファはカーネルの自動調整に委ねられます。

### セッション

- `Conn::read_startup`：起動パケットを読み込みます。
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`：型付きフレームの I/O。
- `PgStream::buffered_in`：バッファリング済みだが未処理のリクエストバイト数。
- `PgStream::pending_out`：フラッシュ待ちの応答バイト数。
- `Conn::into_idle` / `Conn::from_idle`：アイドル接続の状態を抽出・復元します。送信または受信バッファに残留データがある場合、`PgStream::into_idle` は `Error::IdleWouldBlock` を返します。

### TLS

- `TlsMode::{Disabled, Allow, Require}`：プレーンテキスト、混合、強制 TLS。`Require` はプレーンテキストの起動を拒否し `28000` にマッピングします。
- `TlsSource::pem` / `der`: 証明書ソース。PEMファイルまたは実行時に生成されたDERに対応。
- `TlsAcceptorSlot::new` / `with_pool`：このコアのために TLS アクセプターを作成し、バッファプールを共有する。
- `TlsAcceptorSlot::reload` / `install`：証明書を読み替え、または差し替える。
- `TlsAcceptorSlot::arm_reload`：SIGHUP を受信した際に自動的にホットスワップを実行する。

### キャンセルとシャットダウン

- `CancelReq`：pid、鍵の長さ、256 バイトの鍵バッファを含む固定サイズ POD。`new` は 4〜256 バイトを検証し、`secret_slice` は有効な先頭部分を返す。
- `CancelHub::new`：各コアに対してロックレスなインボックスを作成する。
- `CancelHub::pid_for` / `owner_of` / `route`：pid ごとに割り当て、特定し、完全な `CancelReq` をルーティングする。`route_u32` は旧版のゼロキー呼び出しに互換。
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：現在のカーネル（コア）でセッションを登録し、定数時間検証を採用する。エントリは 16 バイトの MAC のみを格納する。`register_u32` は旧版呼び出しに互換。
- `CancelRegistry::register_derived` / `derive_cancel_secret`：`pid`、`conn_epoch`、プロトコルバージョンからステートレスに `CancelKey` を導出する。アイドルのセッションは鍵を保存しなくてよい。
- `is_ktls_close_notify`：kTLS レコード境界で `EIO` を検出する。
- `serve_cancel`：セッションが存在するコアでキャンセル要求を処理する。検証に失敗しても `AbortToken` はトリガーされない。
- `Shutdown`：共有の SIGINT/SIGTERM ラッチとシャットダウンブロードキャストをクローンする。`wait` はイベント駆動でブロックし、`trigger` は手動でトリガーする。

### クライアント

- `connect_tcp`：Happy Eyeballs v2 を実装。デュアルスタック対応のためまずホスト名を解決し、その後接続をインターリーブして確立する。
- `connect_uds`：ローカルソケットに接続する。
- `dial`：`Endpoint` に基づいて一様選択する。
- `ReplCfg`、`PgReplClient`：`replication=database` で起動し、SCRAM-SHA-256 認証を採用、ユーザー空間 TLS（鍵抽出なし）が任意。`start_replication` は `START_REPLICATION` を送信し `CopyBothResponse` まで消費し、その後は `XLogData`、`PrimaryKeepalive`、`StandbyStatusUpdate` を交信する。`stream_mut` は他のレプリケーションコマンドが同一フレームチャネルを再利用できるようにする。

## デザインのハイライト

読み取りバッファは `BufPool` から借り出す。最初のブロックは固定 4 KiB で、フレームが 1〜2 回の読み込みで届く場合はそのまま借用でき、フレームごとのコピーは不要。64 KiB のプール上限を超えるフレームはヒープバッファにフォールバックし、容量は現在のサイズから倍増して拡張される。読み込みの償却コストは O(n) である。完全に消費された後、読み込みブロックが 4 個を超えるバッファは解放される。書き込みバッファはフラッシュ直後に返却され、アイドルの接続はユーザー空間バッファを一切保持しない。

書き込みはフレーム単位のバッチで処理される。バッチが最初のセグメントの容量を超えた場合は 2 番目のセグメントを確保し、最初のセグメント全体をより大きなバッファにコピーしない。フラッシュ操作は `hio_buf::IoPair` を通じて両セグメントを単一の `writev` に一括渡すため、パイプライン的な応答は通常 1 回のシステムコールで足りる。

TLS 設定は rustls が `Arc` で保持する。これは本クレート内における唯一の共有境界である。接続確立後、各コアは `Rc<TlsAcceptor>` と `Rc<BufPool>` のみを保持する。

キャンセルリクエストは任意のコアに届く可能性があります。`CancelHub` は pid のみに基づいて受信トレイを選択し、いかなるロックも導入しません。対象コアは定数時間比較によって 16 バイトの MAC または派生キーを検証し、検証が通った場合のみ、そのコアの `AbortSource` によってセッションに通知されます。

直接 TLS は `MSG_PEEK` を用いて単一バイトを探索しつつ受信キューを消費せず、ハンドシェイク、認証、複製フレームはいずれも同一の `PgStream` とコアごとのバッファプールを再利用します。
