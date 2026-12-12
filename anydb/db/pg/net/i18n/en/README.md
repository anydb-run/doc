# anydb_pg_net

anydb's network access layer: each hio worker core independently listens on TCP and Unix domain sockets, completes PostgreSQL startup negotiation and TLS upgrade, and provides reusable framed streams, cross-core cancel routing, and graceful shutdown.

A single-core runtime based on [hio](https://atomgit.com/net3/hio); hot paths share no state across threads. Shutdown is driven by signal watches and a zero-buffer close broadcast—no periodic polling.

## Features

- Each core listens on the same TCP address via `bind_reused`; the kernel distributes connections to per-core queues. The same interface also supports local sockets of the form `/tmp/.s.PGSQL.<port>`.
- The startup packet accepts any minor version of major version 3; minor versions above 3.2 are handed off to the server for fallback, which sends `NegotiateProtocolVersion`. The transport layer does not reject early.
- `SSLRequest` upgrades in place to [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); connections share the per-core `NetCore::shared_pool()` buffer pool.
- When the first byte is `0x16`, direct TLS (`sslnegotiation=direct`) is in effect: peek first so the bytes remain in the kernel receive queue; the TLS layer reads ClientHello directly without prefix stitching or waiting for `SSLRequest`.
- With `hio`'s `tls` feature enabled, traffic goes through kTLS: once the handshake completes, traffic keys are handed off to the kernel and user-space TLS state is zeroed; `-EIO` reported by the kernel at record boundaries (peer `close_notify`) is normalized to a clean EOF.
- `NetCfg::tls_mode` offers `Disabled`, `Allow`, and `Require`: when no certificate is configured, `Allow` degrades to `Disabled`, enabling zero-certificate startup; `Require` returns SQLSTATE `28000` for a plaintext `StartupMessage`.
- TLS certificates are hot-swapped per-core via `TlsAcceptorSlot`; SIGHUP triggers a file re-read while in-progress handshakes continue with the old certificate.
- `PgStream` borrows a 4 KiB block from the buffer pool only on the first read; normal frames are not copied. No read/write buffers are held when idle; the idle wait wraps only `AsyncReadable::readable()`, and a timeout does not cancel an in-progress `io.read`.
- Both plaintext and kTLS connections can be dehydrated to `IdleState` via `into_idle` and parked in `hio::idle::IdleTcpSet`; `from_idle` resumes subsequent reads and returns `WouldBlock` when buffered bytes remain. The first plaintext read goes through `recv_managed()`.
- `CancelHub` routes `CancelReq` to the session's core via `pid % core_cnt`; `CancelRegistry` stores only a 16-byte keyed MAC, and `derive_cancel_secret` derives keys statelessly from `pid`, connection generation, and protocol version.
- `Shutdown` is woken by `watch_shutdown_with` and the `hio::chan` close broadcast; `wait()` uses no polling interval.
- The client unifies `connect_tcp` (Happy Eyeballs v2) and `connect_uds` dialing; `PgReplClient` provides outbound logical replication connections.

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
    // Writes back immediately when no reads are pending, avoiding delayed ACK.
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

For multi-core runtimes, use `#[hio::main(core_cnt = 2, mode = "each")]`; each core runs the same bind logic to share the address. See `examples/echo.rs` for a complete example.

## API

### Listening

- `Listener::bind_tcp`: binds TCP via `bind_reused`; multiple cores can bind the same address.
- `Listener::bind_uds`: binds a Unix domain socket; `uds_path(port)` yields the PostgreSQL default path.
- `Listener::accept`: accepts a connection and completes `SSLRequest`/TLS negotiation as needed, returning `Incoming::Conn` or `Incoming::Cancel`.
- `Listener::serve`: handles each session inline; concurrent sessions are uniformly dispatched to `anydb_net::CoreServer`.
- `NetCfg`: configures frame channels, TLS, `TlsMode`, cancel routing, startup timeout, and `TCP_NODELAY` (enabled by default); `tcp_defer_accept`, `keep_alive`, and `tcp_user_timeout` map to `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, and `TCP_USER_TIMEOUT` respectively, all off by default—if the backend does not support an option, a debug log is recorded without interrupting accepts; `effective_tls_mode` reports the actual enforcement policy.
- Listeners do not set `SO_RCVBUF`/`SO_SNDBUF`; receive and send buffers are left to the kernel's automatic tuning.

### Sessions

- `Conn::read_startup`: reads the startup packet.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: typed frame I/O.
- `PgStream::buffered_in`: number of request bytes buffered but not yet consumed.
- `PgStream::pending_out`: number of response bytes awaiting flush.
- `Conn::into_idle` / `Conn::from_idle`: dehydrate and restore idle connections; `PgStream::into_idle` returns `Error::IdleWouldBlock` when send or receive buffers are still present.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: plaintext, mixed, and enforced TLS; `Require` rejects plaintext startup and maps to `28000`.
- `TlsSource::pem` / `der`: certificate source, supporting PEM files or DER generated at runtime.
- `TlsAcceptorSlot::new` / `with_pool`: create an acceptor for this core, sharing a buffer pool.
- `TlsAcceptorSlot::reload` / `install`: reload or replace the certificate.
- `TlsAcceptorSlot::arm_reload`: automatic hot-replacement on SIGHUP.

### Cancellation and shutdown

- `CancelReq`: a fixed-size POD carrying a pid, key length, and a 256-byte key buffer; `new` validates 4 to 256 bytes, `secret_slice` returns the valid prefix.
- `CancelHub::new`: create a lock-free inbox for each core.
- `CancelHub::pid_for` / `owner_of` / `route`: allocate, locate, and route a complete `CancelReq` by pid; `route_u32` is compatible with older zero-key calls.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: register a session on this core with constant-time validation; entries store only a 16-byte MAC; `register_u32` is compatible with older calls.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: statelessly derive a `CancelKey` from `pid`, `conn_epoch`, and protocol version; idle sessions do not need to store keys.
- `is_ktls_close_notify`: detect `EIO` at kTLS record boundaries.
- `serve_cancel`: consume cancellation requests on the core where the session resides; validation failures do not trigger `AbortToken`.
- `Shutdown`: clone the shared SIGINT/SIGTERM latch and shutdown broadcast; `wait` blocks event-driven, `trigger` initiates manually.

### Client

- `connect_tcp`: Happy Eyeballs v2, resolves the hostname for dual-stack first, then interleaves connections.
- `connect_uds`: connect to a local socket.
- `dial`: select uniformly based on `Endpoint`.
- `ReplCfg`, `PgReplClient`: start with `replication=database`, SCRAM-SHA-256 authentication, optional user-space TLS (without key extraction); `start_replication` sends `START_REPLICATION` and consumes up to `CopyBothResponse`, then exchanges `XLogData`, `PrimaryKeepalive`, and `StandbyStatusUpdate`; `stream_mut` allows other replication commands to reuse the same frame channel.

## Design highlights

Read buffers are leased from `BufPool`: the first block is fixed at 4 KiB, and when a frame arrives within one or two reads it is borrowed directly with no per-frame copying. Frames exceeding the 64 KiB pool limit fall back to a heap buffer, with capacity doubling based on the current size and reads taking amortized O(n); after full consumption, buffers exceeding 4 read blocks are released. Write buffers are returned immediately after flush, and idle connections hold no user-space buffers.

Writes are batched per frame. When a batch exceeds the first segment's capacity, a second segment is opened instead of copying the entire first segment into a larger buffer; flush hands both segments to a single `writev` via `hio_buf::IoPair`, so pipelined responses typically result in one system call.

TLS configurations are held by rustls behind an `Arc`—the only shared boundary in this crate; after a connection is established, each core retains only `Rc<TlsAcceptor>` and `Rc<BufPool>`.

Cancellation requests may land on any core; `CancelHub` selects an inbox by pid alone, introducing no locks. The target core validates a 16-byte MAC or derived key via constant-time comparison, and only after validation does this core's `AbortSource` notify the session.

Direct TLS uses `MSG_PEEK` to probe a single byte without consuming the receive queue; handshakes, authentication, and replication frames all reuse the same `PgStream` and per-core buffer pool.
