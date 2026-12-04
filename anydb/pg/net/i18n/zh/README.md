# anydb_pg_net

anydb 的网络接入层：每个 hio 工作核独立监听 TCP 与 Unix 域套接字，完成 PostgreSQL 启动协商与 TLS 升级，并提供可复用的分帧流、跨核取消路由和优雅停机。

基于 [hio](https://atomgit.com/net3/hio) 的单核运行时，热路径不跨线程共享状态。停机由信号 watch 与零缓冲关闭广播驱动，没有定时轮询。

## 特性

- 每核用 `bind_reused` 监听同一 TCP 地址，内核把连接分到各核队列；同一套接口也支持 `/tmp/.s.PGSQL.<port>` 形式的本地套接字。
- 启动包接受主版本 3 的任意次版本；高于 3.2 的次版本交给服务端回落并发送 `NegotiateProtocolVersion`，传输层不提前拒绝。
- `SSLRequest` 原地升级为 [hio_tls](https://atomgit.com/net3/hio/tree/main/tls)，连接共享本核 `NetCore::shared_pool()` 缓冲池。
- 首字节为 `0x16` 时按直接 TLS（`sslnegotiation=direct`）处理：先 peek 探测，字节留在内核接收队列，TLS 层直接读取 ClientHello，无需拼接前缀或等待 `SSLRequest`。
- 启用 `hio` 的 `tls` 特性后走 kTLS：握手完成即把流量密钥交给内核，用户态 TLS 状态归零；内核在记录边界上报的 `-EIO`（对端 `close_notify`）归一为正常 EOF。
- `NetCfg::tls_mode` 提供 `Disabled`、`Allow`、`Require`：未配置证书时 `Allow` 退化为 `Disabled`，可零证书启动；`Require` 对明文 `StartupMessage` 返回 SQLSTATE `28000`。
- TLS 证书通过 `TlsAcceptorSlot` 单核热换，SIGHUP 触发重读文件，进行中的握手继续使用旧证书。
- `PgStream` 首次读取才从缓冲池租借 4 KiB 块，正常帧不复制；空闲时不持有读写缓冲，空闲等待只包住 `AsyncReadable::readable()`，超时不会取消进行中的 `io.read`。
- 明文与 kTLS 连接可用 `into_idle` 脱水为 `IdleState`，park 进 `hio::idle::IdleTcpSet`；`from_idle` 恢复后续读，仍有缓冲字节时返回 `WouldBlock`。明文首次读走 `recv_managed()`。
- `CancelHub` 按 `pid % core_cnt` 把 `CancelReq` 路由到会话所在核；`CancelRegistry` 只保留 16 字节 keyed MAC，`derive_cancel_secret` 可按 `pid`、连接代际与协议版本无状态派生密钥。
- `Shutdown` 由 `watch_shutdown_with` 与 `hio::chan` 关闭广播唤醒，`wait()` 不设轮询间隔。
- 客户端统一 `connect_tcp`（Happy Eyeballs v2）与 `connect_uds` 拨号；`PgReplClient` 提供出站逻辑复制连接。

## 使用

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
    // 没有待读请求时立即写回，避免延迟 ACK。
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

多核运行时用 `#[hio::main(core_cnt = 2, mode = "each")]`，每个核执行同一段绑定逻辑即可复用地址。完整示例见 `examples/echo.rs`。

## 接口

### 监听

- `Listener::bind_tcp`：`bind_reused` 绑定 TCP，多个核可绑定同一地址。
- `Listener::bind_uds`：绑定 Unix 域套接字；`uds_path(port)` 给出 PostgreSQL 默认路径。
- `Listener::accept`：接受连接并按需完成 `SSLRequest`/TLS 协商，返回 `Incoming::Conn` 或 `Incoming::Cancel`。
- `Listener::serve` / `serve_concurrent`：内联处理或每连接一个本地任务；停机后排空在途会话。
- `NetCfg`：配置帧通道、TLS、`TlsMode`、取消路由、启动超时与 `TCP_NODELAY`（默认开启）；`tcp_defer_accept`、`keep_alive` 与 `tcp_user_timeout` 分别映射 `TCP_DEFER_ACCEPT`、`TCP_KEEP*` 与 `TCP_USER_TIMEOUT`，默认关闭，选项后端不支持时只记录调试日志而不中断接受；`effective_tls_mode` 给出实际执行策略。
- 监听不设置 `SO_RCVBUF`/`SO_SNDBUF`，把收发送缓冲交给内核自动调优。

### 会话

- `Conn::read_startup`：读取启动包。
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`：类型化帧读写。
- `PgStream::buffered_in`：已缓冲但未消费的请求字节数。
- `PgStream::pending_out`：等待 flush 的响应字节数。
- `Conn::into_idle` / `Conn::from_idle`：空闲连接脱水与恢复；`PgStream::into_idle` 在仍有收发缓冲时返回 `Error::IdleWouldBlock`。

### TLS

- `TlsMode::{Disabled, Allow, Require}`：明文、混合与强制 TLS；`Require` 拒绝明文启动并映射 `28000`。
- `TlsSource::pem` / `der`：证书来源，支持 PEM 文件或运行时生成的 DER。
- `TlsAcceptorSlot::new` / `with_pool`：建立本核 acceptor，共享缓冲池。
- `TlsAcceptorSlot::reload` / `install`：重新读取或替换证书。
- `TlsAcceptorSlot::arm_reload`：SIGHUP 自动热换。

### 取消与停机

- `CancelReq`：定长 POD，携带 pid、密钥长度与 256 字节密钥缓冲；`new` 校验 4 至 256 字节，`secret_slice` 取有效前缀。
- `CancelHub::new`：为每个核建立无锁收件箱。
- `CancelHub::pid_for` / `owner_of` / `route`：按 pid 分配、定位并路由完整 `CancelReq`；`route_u32` 兼容旧的零密钥调用。
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：本核会话注册与常时间校验，条目只存 16 字节 MAC；`register_u32` 兼容旧调用。
- `CancelRegistry::register_derived` / `derive_cancel_secret`：按 `pid`、`conn_epoch`、协议版本无状态派生 `CancelKey`，空闲会话无需保存密钥。
- `is_ktls_close_notify`：识别 kTLS 记录边界的 `EIO`。
- `serve_cancel`：在会话所在核消费取消请求，校验失败不会触发 `AbortToken`。
- `Shutdown`：克隆共享的 SIGINT/SIGTERM 闩锁与关闭广播，`wait` 事件驱动地等待，`trigger` 手动触发。

### 客户端

- `connect_tcp`：Happy Eyeballs v2，名称先双栈解析再交错竞速。
- `connect_uds`：本地套接字拨号。
- `dial`：按 `Endpoint` 统一选择。
- `ReplCfg`、`PgReplClient`：以 `replication=database` 启动、SCRAM-SHA-256 认证，可选用户态 TLS（不启用密钥提取），`start_replication` 发送 `START_REPLICATION` 并消费到 `CopyBothResponse`，随后收发 `XLogData`、`PrimaryKeepalive` 与 `StandbyStatusUpdate`；`stream_mut` 供其他复制命令复用同一帧通道。

## 设计要点

读缓冲从 `BufPool` 租借：首块固定 4 KiB，一帧在一到两次读内到达时直接借用，不产生逐帧拷贝。超过 64 KiB 池上限的帧回退到堆缓冲，容量按当前大小翻倍，读取为摊还 O(n)；完全消费后超过 4 个读块的缓冲会被释放，写缓冲在 flush 后立即归还，空闲连接不占用户态缓冲。

写侧按帧批量累积。批次超过首段容量时另开第二段，不再把首段整体复制进更大的缓冲；flush 以 `hio_buf::IoPair` 把两段交给一次 `writev`，流水线响应通常只产生一次系统调用。

TLS 配置由 rustls 以 `Arc` 持有，这是本 crate 唯一的共享边界；连接建立后每核只保留 `Rc<TlsAcceptor>` 与 `Rc<BufPool>`。

取消请求可能落到任意核，`CancelHub` 只按 pid 选择收件箱，不引入锁；目标核以常时间比较校验 16 字节 MAC 或派生密钥，通过后才由本核的 `AbortSource` 通知会话。

直接 TLS 用 `MSG_PEEK` 只探测一个字节，不消耗接收队列；握手、认证与复制帧都复用同一套 `PgStream` 与按核缓冲池。
