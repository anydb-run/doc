# anydb_net

anydb_net is a single-core shared network transport and million-connection dehydration pool, providing protocol-agnostic listeners, TLS negotiation, and three-tier idle connection hosting on top of hio.

Core capabilities:

- Zero-copy pooled buffer RecvBuf, reusing per-core BufPool with large-frame heap fallback
- Protocol-agnostic listener NetListener and connection wrapper NetConn, supporting TCP/UDS, ALPN negotiation, SNI extraction, and kTLS offload
- Three-tier idle connection pool IdleConnPool, dehydrating active connections into IdleTcpSet and the cold page arena PageArena via IdleSessionSpi, with a 1 Hz periodic sweep of timed-out or cancelled connections
- Short requests on parked connections are handled in place via `IdleTcpSet::try_recv`, `try_send`, and `rearm` without unparking; once processed, a one-shot listener is re-armed and unconsumed protocol bytes are passed as a prefix to the resumption path
- Cross-core cancellation router CancelRouter and lock-free shutdown latch Shutdown

## Interface and Usage

`RecvBuf::read_into` reads data into the given range. The start must not exceed the initialized length or the end, and the end must not exceed the buffer capacity or `u32::MAX`. Returns `InvalidInput` for an invalid range, returning the pool block or heap buffer as-is without issuing a read.

`TlsAcceptorSlot` selects a certificate in order: exact domain name, single-level wildcard domain, then default certificate. Domain names are case-insensitive (ASCII). `*.example.com` matches `a.example.com` but not `example.com` or `a.b.example.com`. If the client does not send an SNI, the default certificate is used.

Use `TlsAcceptorSlot::insert` to update certificates at runtime. Updating a wildcard domain rebuilds the cache, clearing any prior negative entries for subdomains. After modifying `TlsSourceTable` directly, call `TlsAcceptorSlot::reload` to refresh the cache.

```rust
use core::time::Duration;
use std::net::Ipv4Addr;

use anydb_engine_spi::{DehydratedOverlay, IdleSessionSpi};
use anydb_net::{
  IdleConnPool, IdleParkReq, IdleTls, ListenerCfg, NetListener, TlsAcceptorSlot, TlsSource,
};
use hio::{current_net_core, sync::AbortSource};

// Define the protocol session state and implement the dehydration lifecycle
struct DemoSession {
  deadline_ms: u64,
}

impl IdleSessionSpi for DemoSession {
  fn can_dehydrate(&self) -> bool {
    true
  }

  fn idle_deadline_ms(&self) -> u64 {
    self.deadline_ms
  }

  fn dehydrate_overlay(&mut self) -> Option<DehydratedOverlay> {
    None
  }

  fn rehydrate_overlay(&mut self, _overlay: DehydratedOverlay) -> anydb_base::Result<()> {
    Ok(())
  }
}

async fn demo(cert_der: Vec<u8>, key_der: Vec<u8>) -> anydb_net::Result<()> {
  // Configure a TLS slot with ALPN support and bind a TCP listener
  let slot = TlsAcceptorSlot::with_alpn(
    TlsSource::der(cert_der, key_der),
    vec![b"postgresql".to_vec(), b"valkey".to_vec()],
  )?;
  let listener = NetListener::bind_tcp(
    current_net_core(),
    (Ipv4Addr::LOCALHOST, 0),
    ListenerCfg::default(),
  )?;

  // Accept the connection, upgrade to TLS, and capture SNI and ALPN
  let conn = listener.accept_tls(&slot).await?;
  let _sni = conn.sni_host();
  let _alpn = conn.alpn();

  // Dehydrate and hand off to the three-tier idle connection pool
  let (transport, mode) = conn.into_idle_transport()?;
  let mut pool = IdleConnPool::new(Duration::from_secs(1), 64)?;
  let abort = AbortSource::new();
  pool.park(IdleParkReq {
    id: 1,
    io: transport.io,
    tls: IdleTls::from_parts(mode, transport.tls),
    abort: abort.token(),
    session: DemoSession { deadline_ms: 0 },
    deep_at_ms: 0,
  })?;
  Ok(())
}
```
