# anydb_net

anydb_net 为单核共享网络传输与百万连接脱水池，基于 hio 提供协议无关的监听器、TLS 协商与三层空闲连接托管。

核心能力：

- 零拷贝池化缓冲 `hio_conn::RecvBuf`，复用各核 BufPool 并支持大帧堆回退
- 协议无关监听器 NetListener 与连接封装 NetConn，支持 TCP/UDS、ALPN 协商、SNI 提取与 kTLS 卸载
- 三层空闲连接池 IdleConnPool，通过 IdleSessionSpi 将活跃连接脱水至 IdleTcpSet 与冷页区 PageArena，并以 1 Hz 周期清理超时或取消的连接
- 停放连接的短请求经 `IdleTcpSet::try_recv`、`try_send` 与 `rearm` 就地处理，不解除停放；处理完重新武装一次性监听，协议未消费的字节作为前缀交给恢复路径
- 跨核取消路由 CancelRouter 与无锁关停闩 Shutdown

## 接口与用法

通过 `Error::Base` 传递的协议、编解码、取消和超时错误，经过 `hio_conn::Error` 往返后保留原类别。调用方可以直接匹配原始消息和超时种类。

连接、监听参数、帧配置和证书来源直接从 `hio_conn` 导入。通过 `IoStream<PlatDriver>` 选择运行平台，`PlatDriver` 来自 `hio`。会话停放请求与生命周期接口由 `anydb_spi_net` 定义。

`IdleSessionSpi::cancel_pid` 返回停放期间不变的会话编号。默认返回 `None`，不加入取消索引。连接被移除后，旧编号不能再取消复用该槽位的连接。

`IdleParkReq::idle_timeout_ms` 是相对时长。填零时使用会话的超时时长，两者都为零时不设相对超时。若同时给出绝对截止时刻 `deadline_ms`，连接池按较早的时刻到期。

`hio_conn::RecvBuf::read_into` 把数据读入指定范围。起点不能超过已初始化长度或终点，终点不能超过缓冲区容量或 `u32::MAX`。范围无效时返回 `InvalidInput`，原样归还池块或堆缓冲区，不发起读取。

`TlsAcceptorSlot` 按精确域名、单层通配域名、默认证书的顺序选择证书。域名忽略 ASCII 大小写。`*.example.com` 匹配 `a.example.com`，不匹配 `example.com` 或 `a.b.example.com`。客户端未发送 SNI 时使用默认证书。

运行中用 `TlsAcceptorSlot::insert` 更新证书。更新通配域名会重建缓存，清除子域名先前的未命中记录。直接修改 `hio_conn::TlsSourceTable` 后，调用 `TlsAcceptorSlot::reload` 刷新缓存。

```rust
use core::time::Duration;
use std::net::Ipv4Addr;

use anydb_net::{IdleConnPool, IdleParkReq, NetListener, TlsAcceptorSlot};
use anydb_spi_net::{DehydratedOverlay, IdleSessionSpi, NetResult};
use hio::{current_net_core, sync::AbortSource};
use hio_conn::{ListenerCfg, TlsSource};

// 定义协议会话状态并实现脱水生命周期
struct DemoSession {
  timeout_ms: u64,
}

impl IdleSessionSpi for DemoSession {
  fn idle_timeout_ms(&self) -> u64 {
    self.timeout_ms
  }

  fn dehydrate_overlay(&mut self) -> Option<DehydratedOverlay> {
    None
  }

  fn rehydrate_overlay(&mut self, _payload: &[u8]) -> NetResult<()> {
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
  let transport = conn.into_idle_transport()?;
  let mut pool = IdleConnPool::new(Duration::from_secs(1), 64)?;
  let abort = AbortSource::new();
  pool.park(1, IdleParkReq {
    io: transport.io,
    tls: transport.tls,
    abort: abort.token(),
    session: DemoSession { timeout_ms: 30_000 },
    idle_timeout_ms: 0,
    deep_delay_ms: 0,
    tenant_id: None,
    deadline_ms: None,
  })?;
  Ok(())
}
```
