# anydb_net

anydb_net 为单核共享网络传输与百万连接脱水池，基于 hio 提供协议无关的监听器、TLS 协商与三层空闲连接托管。

核心能力：

- 零拷贝池化缓冲 RecvBuf，复用各核 BufPool 并支持大帧堆回退
- 协议无关监听器 NetListener 与连接封装 NetConn，支持 TCP/UDS、ALPN 协商、SNI 提取与 kTLS 卸载
- 三层空闲连接池 IdleConnPool，通过 IdleSessionSpi 将活跃连接脱水至 IdleTcpSet 与冷页区 PageArena，并以 1 Hz 周期清理超时或取消的连接
- 停放连接的短请求经 `IdleTcpSet::try_recv`、`try_send` 与 `rearm` 就地处理，不解除停放；处理完重新武装一次性监听，协议未消费的字节作为前缀交给恢复路径
- 跨核取消路由 CancelRouter 与无锁关停闩 Shutdown

## 接口与用法

```rust
use core::time::Duration;
use std::net::Ipv4Addr;

use anydb_engine_spi::{DehydratedOverlay, IdleSessionSpi};
use anydb_net::{
  IdleConnPool, IdleParkReq, IdleTls, ListenerCfg, NetListener, TlsAcceptorSlot, TlsSource,
};
use hio::{net::current_net_core, sync::AbortSource};

// 定义协议会话状态并实现脱水生命周期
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
  // 配置支持 ALPN 的 TLS 槽位并绑定 TCP 监听
  let slot = TlsAcceptorSlot::with_alpn(
    TlsSource::der(cert_der, key_der),
    vec![b"postgresql".to_vec(), b"valkey".to_vec()],
  )?;
  let listener = NetListener::bind_tcp(
    current_net_core(),
    (Ipv4Addr::LOCALHOST, 0),
    ListenerCfg::default(),
  )?;

  // 接收连接并升级为 TLS，同时捕获 SNI 与 ALPN
  let conn = listener.accept_tls(&slot).await?;
  let _sni = conn.sni_host();
  let _alpn = conn.alpn();

  // 脱水并托管到三层空闲连接池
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
