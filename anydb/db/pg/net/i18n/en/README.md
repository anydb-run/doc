# anydb_pg_net

anydb's network access layer: each hio worker core independently listens on TCP and Unix domain sockets, completes PostgreSQL startup negotiation and TLS upgrades, and provides reusable framed streams, cross-core cancellation routing, and graceful shutdown.

Single-core runtime based on [hio](https://atomgit.com/net3/hio); the hot path shares no state across threads. Shutdown is driven by signal watching and a zero-buffer close broadcast—no periodic polling required.

## Features

- Each core listens on the same TCP address via `bind_reused`; the kernel distributes incoming connections to each core's queue. The same interface also supports local sockets in the form `/tmp/.s.PGSQL.<port>`.
- The startup packet accepts any minor version of major version 3; minor versions above 3.2 are deferred to the server, which will send `NegotiateProtocolVersion`. The transport layer does not reject them up front.
- `SSLRequest` is upgraded in place to [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); connections share each core's `NetCore::shared_pool()` buffer pool.
- When the first byte is `0x16`, it is direct TLS (`sslnegotiation=direct`): the layer peeks first, keeping those bytes in the kernel receive queue; the TLS layer reads the ClientHello directly, with no prefix splicing or waiting for `SSLRequest`.
- With `hio`'s `tls` feature enabled, traffic runs over kTLS: once the handshake completes, the traffic key is offloaded to the kernel and user-space TLS state is zeroed; a `-EIO` reported by the kernel at a record boundary (peer `close_notify`) is normalized into a clean EOF.
- `NetCfg::tls_mode` offers `Disabled`, `Allow`, and `Require`: when no certificate is configured, `Allow` degrades to `Disabled`, enabling zero-cert startup; for a plaintext `StartupMessage`, `Require` returns SQLSTATE `28000`.
- TLS certificates are hot-swapped per core via `TlsAcceptorSlot`; SIGHUP triggers a file re-read, while in-flight handshakes continue with the old certificate.
- `PgStream` borrows a 4 KiB block from the buffer pool only on the first read; ordinary frames are not copied. When idle it holds no read or write buffers; idle wait wraps only `AsyncReadable::readable()`, and a timeout will not cancel an in-flight `io.read`.
- Both plaintext and kTLS connections can be dehydrated into `IdleState` via `into_idle` and parked in `hio::idle::IdleTcpSet`; `from_idle` resumes subsequent reads and returns `WouldBlock` if bytes remain in the buffer. The first plaintext read goes through `recv_managed()`.
- `CancelHub` routes `CancelReq` to the session core via `pid % core_cnt`; `CancelRegistry` stores only a 16-byte keyed MAC, while `derive_cancel_secret` statelessly derives the key from the `pid`, connection generation, and protocol version.
- `Shutdown` is woken by `watch_shutdown_with` and a `hio::chan` close broadcast; `wait()` uses no polling interval.
- Client-side dialing is unified across `connect_tcp` (Happy Eyeballs v2) and `connect_uds`; `PgReplClient` provides outbound logical replication connections.

## Usage

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Echoes every protocol frame after the startup packet.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // When no data is pending to read, write back immediately to avoid delayed acknowledgment.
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

For a multi-core runtime, use `#[hio::main(core_cnt = 2, mode = "each")]`; each core runs the same binding logic to share the address. See `examples/echo.rs` for a complete example.

## API

### Listening

- `Listener::bind_tcp`: binds TCP via `bind_reused`; multiple cores can bind to the same address.
- `Listener::bind_uds`: binds a Unix domain socket; `uds_path(port)` generates the PostgreSQL default path.
- `Listener::accept`: accepts a connection and completes `SSLRequest`/TLS negotiation as needed, returning `Incoming::Conn` or `Incoming::Cancel`.
- `Listener::serve`: processes sessions sequentially; concurrent sessions are uniformly dispatched to `anydb_net::CoreServer`.
- `NetCfg`: configures frame channels, TLS, `TlsMode`, cancellation routing, startup timeout, and `TCP_NODELAY` (enabled by default); `tcp_defer_accept`, `keep_alive`, and `tcp_user_timeout` map to `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, and `TCP_USER_TIMEOUT` respectively, all off by default—if the backend does not support an option, only a debug log is emitted and connection acceptance is not interrupted; `effective_tls_mode` reports the policy actually in effect.
- The listener does not set `SO_RCVBUF`/`SO_SNDBUF`; receive and send buffers are left to kernel auto-tuning.

### Sessions

- `Conn::read_startup`: reads the startup packet.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: typed-frame I/O.
- `PgStream::buffered_in`: number of request bytes buffered but not yet processed.
- `PgStream::pending_out`: number of response bytes awaiting flush.
- `Conn::into_idle` / `Conn::from_idle`: extracts and restores idle connection state; when leftover data remains in the send or receive buffer, `PgStream::into_idle` returns `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: plaintext, mixed, and mandatory TLS; `Require` rejects plaintext startup and maps it to `28000`.
- `TlsSource::pem` / `der`: certificate source, supporting PEM files or DER generated at runtime.
- `TlsAcceptorSlot::new` / `with_pool`: Create a TLS acceptor for this core, sharing a buffer pool.
- `TlsAcceptorSlot::reload` / `install`: Reload or replace the certificate.
- `TlsAcceptorSlot::arm_reload`: Automatically perform a hot reload upon receiving SIGHUP.

### Cancellation and shutdown

- `CancelReq`: A fixed-size POD containing a pid, key length, and a 256-byte key buffer; `new` validates lengths from 4 to 256 bytes, and `secret_slice` returns the valid prefix.
- `CancelHub::new`: Create a lock-free inbox for each core.
- `CancelHub::pid_for` / `owner_of` / `route`: Allocate, locate, and route a complete `CancelReq` by pid; `route_u32` is compatible with legacy zero-key calls.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Register a session on this core using constant-time verification; entries store only a 16-byte MAC; `register_u32` is compatible with legacy calls.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Stateless derivation of a `CancelKey` from `pid`, `conn_epoch`, and the protocol version; idle sessions need not store keys.
- `is_ktls_close_notify`: Detect `EIO` at kTLS record boundaries.
- `serve_cancel`: Process cancellation requests on the core where the session resides; verification failures do not trigger an `AbortToken`.
- `Shutdown`: Clone the shared SIGINT/SIGTERM latch and shutdown broadcast; `wait` blocks in an event-driven manner, while `trigger` activates it manually.

### Client

- `connect_tcp`: Happy Eyeballs v2: resolve the hostname first to support dual-stack, then interleave connection attempts.
- `connect_uds`: Connect to a local socket.
- `dial`: Select uniformly based on `Endpoint`.
- `ReplCfg`, `PgReplClient`: Start with `replication=database`, using SCRAM-SHA-256 authentication and optionally user-space TLS (without key extraction); `start_replication` sends `START_REPLICATION` and consumes input up to `CopyBothResponse`, then exchanges `XLogData`, `PrimaryKeepalive`, and `StandbyStatusUpdate`; `stream_mut` allows other replication commands to reuse the same frame channel.

## Design highlights

Read buffers are leased from `BufPool`: the first chunk is fixed at 4 KiB, and if a frame arrives within one or two reads, it is borrowed directly without per-frame copying. Frames exceeding the 64 KiB pool limit fall back to heap buffers, which double in capacity based on the current size, yielding amortized read complexity of O(n); after full consumption, buffers exceeding four read chunks are released. Write buffers are returned immediately after flushing, and idle connections retain no user-space buffers.

Writes are batched by frame. When a batch exceeds the capacity of the first segment, a second segment is allocated rather than copying the entire first segment into a larger buffer; flushing uses `hio_buf::IoPair` to pass both segments to a single `writev`, so pipelined responses typically require only one system call.

TLS configurations are held by rustls as `Arc`—the only shared boundary in this crate; after a connection is established, each core retains only an `Rc<TlsAcceptor>` and an `Rc<BufPool>`.

Cancellation requests may land on any core; `CancelHub` selects an inbox based solely on pid, introducing no locks. The target core verifies a 16-byte MAC or derived key using constant-time comparison, and only after successful verification does the core’s `AbortSource` notify the session.

Direct TLS uses `MSG_PEEK` to probe a single byte without consuming the receive queue; handshakes, authentication, and replication frames all reuse the same `PgStream` and per-core buffer pool.
