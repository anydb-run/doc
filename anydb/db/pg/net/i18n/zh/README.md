# anydb_pg_net

anydb 的网络访问层：每个 hio 工作核心都会独立监听 TCP 和 Unix 域套接字，完成 PostgreSQL 启动协商与 TLS 升级，并提供可复用的帧化流、跨核心取消路由以及优雅关机能力。

基于 [hio](https://atomgit.com/net3/hio) 的单核心运行时；热路径在线程之间不共享任何状态。关机由信号监听与零缓冲区关闭广播驱动——无需周期性轮询。

## 特性

- 每个核心通过 `bind_reused` 监听同一个 TCP 地址；内核将连接分发到各核心的队列。同一接口还支持形如 `/tmp/.s.PGSQL.<port>` 的本地套接字。
- 启动包接受主版本 3 的任意次版本；高于 3.2 的次版本会交由服务器回退处理，服务器将发送 `NegotiateProtocolVersion`。传输层不会提前拒绝。
- `SSLRequest` 会就地升级为 [hio_tls](https://atomgit.com/net3/hio/tree/main/tls)；连接共享各核心的 `NetCore::shared_pool()` 缓冲区池。
- 当首字节为 `0x16` 时，即为直接 TLS（`sslnegotiation=direct`）：先窥探（peek），使这些字节保留在内核接收队列中；TLS 层直接读取 ClientHello，无需拼接前缀或等待 `SSLRequest`。
- 开启 `hio` 的 `tls` 特性后，流量走 kTLS：握手完成即把流量密钥交给内核，并清零用户态 TLS 状态；内核在记录边界（对端 `close_notify`）报告的 `-EIO` 会被归一为干净的 EOF。
- `NetCfg::tls_mode` 提供 `Disabled`、`Allow` 和 `Require`：未配置证书时，`Allow` 降级为 `Disabled`，从而支持零证书启动；对于明文 `StartupMessage`，`Require` 会返回 SQLSTATE `28000`。
- TLS 证书通过 `TlsAcceptorSlot` 按核心热替换；SIGHUP 触发重新读取文件，而进行中的握手继续使用旧证书。
- `PgStream` 仅在首次读取时从缓冲区池借用一个 4 KiB 块；普通帧不会被复制。空闲时不持有任何读写缓冲区；空闲等待只包裹 `AsyncReadable::readable()`，超时不会取消正在进行的 `io.read`。
- 明文连接和 kTLS 连接都可以通过 `into_idle` 脱水为 `IdleState`，并停放于 `hio::idle::IdleTcpSet`；`from_idle` 会恢复后续读取，并在缓冲区仍有字节时返回 `WouldBlock`。首次明文读取会经过 `recv_managed()`。
- `CancelHub` 通过 `pid % core_cnt` 将 `CancelReq` 路由至会话核心；`CancelRegistry` 仅存储 16 字节带密钥 MAC，而 `derive_cancel_secret` 从 `pid`、连接代次和协议版本中无状态地派生密钥。
- `Shutdown` 由 `watch_shutdown_with` 及 `hio::chan` 关闭广播唤醒；`wait()` 不使用轮询间隔。
- 客户端统一了 `connect_tcp`（Happy Eyeballs v2）与 `connect_uds` 的拨号逻辑；`PgReplClient` 提供出站逻辑复制连接。

## 用法

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// 回显启动包之后的每个协议帧。
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // 无待读数据时立即回写，避免延迟确认。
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

对于多核运行时，请使用 `#[hio::main(core_cnt = 2, mode = "each")]`；每个核心执行相同的绑定逻辑以共享地址。完整示例请参见 `examples/echo.rs`。

## API

### 监听

- `Listener::bind_tcp`：通过 `bind_reused` 绑定 TCP；多个核心可绑定同一地址。
- `Listener::bind_uds`：绑定 Unix 域套接字；`uds_path(port)` 生成 PostgreSQL 默认路径。
- `Listener::accept`：接受连接并按需完成 `SSLRequest`/TLS 协商，返回 `Incoming::Conn` 或 `Incoming::Cancel`。
- `Listener::serve`：按序处理各会话；并发会话统一分派至 `anydb_net::CoreServer`。
- `NetCfg`：配置帧通道、TLS、`TlsMode`、取消路由、启动超时及 `TCP_NODELAY`（默认启用）；`tcp_defer_accept`、`keep_alive`、`tcp_user_timeout` 分别对应 `TCP_DEFER_ACCEPT`、`TCP_KEEP*`、`TCP_USER_TIMEOUT`，默认均关闭——若后端不支持某选项，仅记录调试日志而不中断连接接受；`effective_tls_mode` 报告实际生效的策略。
- 监听器不设置 `SO_RCVBUF`/`SO_SNDBUF`；接收与发送缓冲区交由内核自动调优。

### 会话

- `Conn::read_startup`：读取启动数据包。
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`：带类型帧的 I/O。
- `PgStream::cfg()` 返回归一化后的通道配置。后端消息编码使用其中的帧长上限，行流按写缓冲阈值分批发送。
- `PgStream::buffered_in`：已缓冲但尚未处理的请求字节数。
- `PgStream::pending_out`：等待刷出的响应字节数。
- `Conn::into_idle` / `Conn::from_idle`：提取并恢复空闲连接状态；当发送或接收缓冲区仍有残留数据时，`PgStream::into_idle` 返回 `Error::IdleWouldBlock`。

### TLS

- `TlsMode::{Disabled, Allow, Require}`：明文、混合与强制 TLS；`Require` 拒绝明文启动并映射为 `28000`。
- `TlsSource::pem` / `der`：证书来源，支持 PEM 文件或运行时生成的 DER。
- `TlsAcceptorSlot::new` / `with_pool`：为此核心创建 TLS 接受器，共享缓冲区池。
- `TlsAcceptorSlot::reload` / `install`：重新加载或替换证书。
- `TlsAcceptorSlot::arm_reload`：收到 SIGHUP 时自动热替换。

### 取消与关闭

- `CancelReq`：固定大小的 POD，包含 pid、密钥长度及 256 字节密钥缓冲区；`new` 验证 4 至 256 字节，`secret_slice` 返回有效前缀。
- `CancelHub::new`：为每个核心创建无锁收件箱。
- `CancelHub::pid_for` / `owner_of` / `route`：按 pid 分配、定位并路由完整的 `CancelReq`；`route_u32` 兼容旧版零密钥调用。
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：在本核心注册会话，采用常量时间校验；条目仅存储 16 字节 MAC；`register_u32` 兼容旧版调用。
- `CancelRegistry::register_derived` / `derive_cancel_secret`：无状态地从 `pid`、`conn_epoch` 和协议版本派生 `CancelKey`；空闲会话无需存储密钥。
- `is_ktls_close_notify`：在 kTLS 记录边界处检测 `EIO`。
- `serve_cancel`：在会话所在的核心处理取消请求；校验失败不会触发 `AbortToken`。
- `Shutdown`：克隆共享的 SIGINT/SIGTERM 闩锁与关闭广播；`wait` 以事件驱动方式阻塞，`trigger` 手动触发。

### 客户端

- `connect_tcp`：Happy Eyeballs v2，先解析主机名以支持双栈，再交错建立连接。
- `connect_uds`：连接本地套接字。
- `dial`：基于 `Endpoint` 均匀选择。
- `ReplCfg`、`PgReplClient`：以 `replication=database` 启动，采用 SCRAM-SHA-256 认证，可选用户空间 TLS（不含密钥提取）；`start_replication` 发送 `START_REPLICATION` 并消费至 `CopyBothResponse`，随后交换 `XLogData`、`PrimaryKeepalive` 和 `StandbyStatusUpdate`；`stream_mut` 允许其他复制命令复用同一帧通道。

## 设计亮点

读取缓冲区从 `BufPool` 租赁：首块固定为 4 KiB，若帧在一两次读取内到达则直接借用，无需逐帧拷贝。超出 64 KiB 池上限的帧回退至堆缓冲区，容量基于当前大小翻倍增长，读取的摊还复杂度为 O(n)；完全消费后，超过 4 个读取块的缓冲区将被释放。写入缓冲区在刷新后立即归还，空闲连接不保留任何用户空间缓冲区。

写入按帧批量处理。当批次超出首段容量时，开辟第二段，而非将首段整体拷贝至更大的缓冲区；刷新操作通过 `hio_buf::IoPair` 将两段一并交给单个 `writev`，因此流水线式响应通常只需一次系统调用。

TLS 配置由 rustls 以 `Arc` 持有——这是本 crate 中唯一的共享边界；连接建立后，每个核心仅保留 `Rc<TlsAcceptor>` 和 `Rc<BufPool>`。

取消请求可能落在任意核心上；`CancelHub` 仅凭 pid 选择收件箱，不引入任何锁。目标核心通过常数时间比较验证 16 字节 MAC 或派生密钥，仅在验证通过后才由该核心的 `AbortSource` 通知会话。

直接 TLS 使用 `MSG_PEEK` 探测单个字节而不消耗接收队列；握手、认证和复制帧均复用相同的 `PgStream` 及每核心缓冲区池。
