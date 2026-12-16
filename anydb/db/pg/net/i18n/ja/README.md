# anydb_pg_net

anydbのネットワークアクセス層。各hioワーカーコアはTCPおよびUnixドメインソケットを独立にリッスンし、PostgreSQLの起動ネゴシエーションとTLSアップグレードを完了するとともに、再利用可能なフレーム化ストリーム、コア間のキャンセルルーティング、およびグレースフルシャットダウンを提供します。

[hio](https://atomgit.com/net3/hio)に基づくシングルコアランタイム。ホットパスはスレッド間で状態を共有しない。シャットダウンはシグナルウォッチとゼロバッファクローズブロードキャストによって駆動され、周期的なポーリングは行われない。

## 機能

- 各コアは`bind_reused`を介して同一のTCPアドレスでリッスンし、カーネルが接続をコアごとのキューに分散する。同じインターフェースは`/tmp/.s.PGSQL.<port>`形式のローカルソケットもサポートする。
- 起動パケットはメジャーバージョン3の任意のマイナーバージョンを受け入れる。3.2を超えるマイナーバージョンはフォールバックのためにサーバーへ引き継がれ、サーバーが`NegotiateProtocolVersion`を送信する。トランスポート層は早期に拒否しない。
- `SSLRequest`はインプレースで[hio_tls](https://atomgit.com/net3/hio/tree/main/tls)にアップグレードする。接続はコアごとの`NetCore::shared_pool()`バッファプールを共有する。
- 最初のバイトが`0x16`の場合、ダイレクトTLS（`sslnegotiation=direct`）が有効になる。まずpeekすることでバイトがカーネル受信キューに残留するようになり、TLS層はプレフィックスの結合や`SSLRequest`の待機をせず、直接ClientHelloを読み取る。
- `hio`の`tls`機能が有効な場合、トラフィックはkTLSを通過する。ハンドシェイク完了後、トラフィックキーはカーネルに引き渡され、ユーザー空間のTLS状態はゼロ化される。カーネルがレコード境界（ピアの`close_notify`）で報告する`-EIO`は、クリーンなEOFに正規化される。
- `NetCfg::tls_mode`には`Disabled`、`Allow`、`Require`の3モードがある。証明書が設定されていない場合、`Allow`は`Disabled`にダウングレードされ、証明書なしの起動が可能になる。`Require`はプレーンテキストの`StartupMessage`に対してSQLSTATE `28000`を返す。
- TLS証明書は`TlsAcceptorSlot`を介してコアごとにホットスワップされる。SIGHUPによりファイルの再読み込みがトリガーされ、進行中のハンドシェイクは旧証明書で継続する。
- `PgStream`はバッファプールから4 KiBブロックを借りるタイミングは初回読み取り時のみで、通常のフレームはコピーされない。アイドル時は読み書きバッファを保持しない。アイドル待機は`AsyncReadable::readable()`のみをラップし、タイムアウトは進行中の`io.read`をキャンセルしない。
- プレーンテキスト接続もkTLS接続も`into_idle`を介して`IdleState`に脱水（dehydrate）でき、`hio::idle::IdleTcpSet`に停車させられる。`from_idle`は後続の読み取りを再開し、バッファ済みのバイトが残っている場合は`WouldBlock`を返す。プレーンテキストの初回読み取りは`recv_managed()`を通過する。
- `CancelHub` は `pid % core_cnt` によりセッションのコアへ `CancelReq` をルーティングする；`CancelRegistry` は 16 バイトのキー付き MAC のみを保存し、`derive_cancel_secret` は `pid`、コネクション世代、プロトコルバージョンからステートレスに鍵を導出する。
- `Shutdown` は `watch_shutdown_with` および `hio::chan` のクローズブロードキャストで起動される；`wait()` はポーリング間隔を使用しない。
- クライアントは `connect_tcp`（Happy Eyeballs v2）と `connect_uds` のダイヤルを統合する；`PgReplClient` は外向きの論理的レプリケーション接続を提供する。

## 使い方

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
    // 読み取りが保留されていない場合、遅延 ACK を避けるため即座に書き戻す。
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

マルチコアルランタイムでは `#[hio::main(core_cnt = 2, mode = "each")]` を使用する；各コアが同じバインドロジックを実行してアドレスを共有する。完全な例は `examples/echo.rs` を参照。

## API

### リスニング

- `Listener::bind_tcp`：`bind_reused` 経由で TCP をバインドする；複数コアが同一アドレスをバインド可能。
- `Listener::bind_uds`：Unix ドメインソケットをバインドする；`uds_path(port)` が PostgreSQL のデフォルトパスを返す。
- `Listener::accept`：接続を受け取り、必要に応じて `SSLRequest`/TLS 交渉を完了し、`Incoming::Conn` または `Incoming::Cancel` を返す。
- `Listener::serve`：各セッションをインラインで処理する；並行セッションは `anydb_net::CoreServer` に統一的にディスパッチされる。
- `NetCfg`：フレームチャネル、TLS、`TlsMode`、キャンセルルーティング、スタートアップタイムアウト、`TCP_NODELAY`（デフォルトで有効）を設定する；`tcp_defer_accept`、`keep_alive`、`tcp_user_timeout` はそれぞれ `TCP_DEFER_ACCEPT`、`TCP_KEEP*`、`TCP_USER_TIMEOUT` にマッピングされ、すべてデフォルトで無効—バックエンドがオプションをサポートしない場合は accepts を中断せずにデバッグログが記録される；`effective_tls_mode` が実際の適用ポリシーを報告する。
- リスナーは`SO_RCVBUF`/`SO_SNDBUF`を設定しません。受信・送信バッファはカーネルの自動チューニングに委ねられます。

### セッション

- `Conn::read_startup`: 起動パケットを読み込みます。
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: タイプ付きフレームI/O。
- `PgStream::buffered_in`: バッファリング済みだがまだ消費されていないリクエストバイト数。
- `PgStream::pending_out`: フラッシュ待ちの応答バイト数。
- `Conn::into_idle` / `Conn::from_idle`: アイドル接続のデハイドレーションと復元。`PgStream::into_idle`は送信または受信バッファが残っている場合に`Error::IdleWouldBlock`を返します。

### TLS

- `TlsMode::{Disabled, Allow, Require}`: 平文、混合、TLS強制。`Require`は平文の起動を拒否し、`28000`にマッピングされます。
- `TlsSource::pem` / `der`: 証明書ソース。PEMファイルまたは実行時に生成されたDERに対応。
- `TlsAcceptorSlot::new` / `with_pool`: このコア用アクセプターを作成し、バッファプールを共有します。
- `TlsAcceptorSlot::reload` / `install`: 証明書を再読み込みまたは置き換えます。
- `TlsAcceptorSlot::arm_reload`: SIGHUP時の自動ホットリプレース。

### キャンセルとシャットダウン

- `CancelReq`: pid、キー長、256バイトのキーバッファを保持する固定サイズPOD。`new`は4〜256バイトを検証し、`secret_slice`は有効なプレフィックスを返します。
- `CancelHub::new`: 各コア用にロックフリーのインボックスを作成します。
- `CancelHub::pid_for` / `owner_of` / `route`: pidに基づいて完全な`CancelReq`を割り当て、特定、ルーティングします。`route_u32`は旧来のゼロキー呼び出しと互換性があります。
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: 一定時間検証でこのコアにセッションを登録します。エントリは16バイトのMACのみを格納します。`register_u32`は旧来の呼び出しと互換性があります。
- `CancelRegistry::register_derived` / `derive_cancel_secret`: 状態を保持せずに`pid`、`conn_epoch`、プロトコルバージョンから`CancelKey`を派生させます。アイドルセッションはキーを格納する必要はありません。
- `is_ktls_close_notify`: kTLSレコード境界での`EIO`を検出します。
- `serve_cancel`: セッションが存在するコア上でキャンセルリクエストを処理します。検証失敗は`AbortToken`をトリガーしません。
- `Shutdown`: 共有のSIGINT/SIGTERMラッチとシャットダウンブロードキャストをクローンします。`wait`はイベント駆動でブロックし、`trigger`は手動で開始します。

### クライアント

- `connect_tcp`: Happy Eyeballs v2。まずホスト名をデュアルスタックで解決し、その後接続を交互に試行します。
- `connect_uds`: ローカルソケットに接続します。
- `dial`: `Endpoint`に基づいて均等に選択します。
- `ReplCfg`、`PgReplClient`：`replication=database`で開始し、SCRAM-SHA-256認証を使用。オプションでユーザースペースTLS（鍵抽出なし）に対応。`start_replication`は`START_REPLICATION`を送信し、`CopyBothResponse`まで消費した後、`XLogData`、`PrimaryKeepalive`、`StandbyStatusUpdate`を交換する。`stream_mut`により、他のレプリケーションコマンドが同じフレームチャネルを再利用できる。

## 設計上のハイライト

読み込みバッファは`BufPool`からリースされる。最初のブロックは4 KiBに固定されており、1～2回の読み込み以内にフレームが到着した場合はフレームごとのコピーなしで直接借用される。64 KiBのプール上限を超えるフレームはヒープバッファにフォールバックし、容量は現在のサイズに基づいて倍増、読み込みは償却O(n)となる。完全に消費された後、4読み込みブロックを超えるバッファは解放される。書き込みバッファはフラッシュ直後に返却され、アイドル状態の接続はユーザースペースバッファを保持しない。

書き込みはフレームごとにバッチ化される。バッチが最初のセグメントの容量を超えた場合、最初のセグメント全体をより大きなバッファにコピーする代わりに2番目のセグメントが開放される。フラッシュ時には`hio_buf::IoPair`を介して両セグメントを単一の`writev`に渡すため、パイプライン化された応答は通常1回のシステムコールで完了する。

TLS設定は`Arc`の背後でrustlsが保持する。これはこのクレート内で唯一の共有境界である。接続が確立された後、各コアは`Rc<TlsAcceptor>`と`Rc<BufPool>`のみを保持する。

キャンセル要求は任意のコアに届く可能性がある。`CancelHub`はpidのみで受信トレイを選択するため、ロックは導入されない。対象コアは16バイトのMACまたは派生キーを定数時間比較で検証し、検証が成功した後で初めて、そのコアの`AbortSource`がセッションに通知する。

直接TLSは`MSG_PEEK`を使用して受信キューを消費せずに1バイトをプローブする。ハンドシェイク、認証、レプリケーションフレームはすべて、同じ`PgStream`とコアごとのバッファプーを再利用する。
