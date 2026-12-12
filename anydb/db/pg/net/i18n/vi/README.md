# anydb_pg_net

Lớp truy cập mạng của anydb: mỗi nhân hio làm việc độc lập lắng nghe socket TCP và Unix domain, hoàn tất thương lượng khởi động PostgreSQL và nâng cấp TLS, đồng thời cung cấp luồng phân khung có thể tái sử dụng, định tuyến hủy bỏ liên nhân và tắt máy thanh lịch.

Thời gian chạy đơn nhân dựa trên [hio](https://atomgit.com/net3/hio), đường đi nóng không chia sẻ trạng thái xuyên luồng. Việc tắt máy do signal watch và broadcast đóng không bộ đệm điều khiển, không có polling theo định kỳ.

## Tính năng

- Mỗi nhân dùng `bind_reused` để lắng nghe cùng một địa chỉ TCP, nhân phân chia kết nối vào hàng đợi của từng nhân; cùng bộ giao diện cũng hỗ trợ socket cục bộ dạng `/tmp/.s.PGSQL.<port>`.
- Gói khởi động chấp nhận bất kỳ phiên bản phụ nào của phiên bản chính 3; các phiên bản phụ cao hơn 3.2 sẽ được chuyển cho phía máy chủ hạ cấp và gửi `NegotiateProtocolVersion`, lớp truyền tải không từ chối trước.
- `SSLRequest` được nâng cấp tại chỗ thành [hio_tls](https://atomgit.com/net3/hio/tree/main/tls), kết nối chia sẻ pool bộ đệm `NetCore::shared_pool()` của nhân hiện tại.
- Khi byte đầu tiên là `0x16`, xử lý theo TLS trực tiếp (`sslnegotiation=direct`): trước tiên peek thăm dò, byte vẫn giữ trong hàng đợi nhận của nhân, lớp TLS đọc trực tiếp ClientHello mà không cần ghép tiền tố hay chờ `SSLRequest`.
- Khi bật tính năng `tls` của `hio`, sẽ sử dụng kTLS: ngay khi hoàn tất handshake, khóa lưu lượng được giao cho nhân, trạng thái TLS ở chế độ người dùng được đặt về không; `-EIO` (đối phương `close_notify`) do nhân báo cáo tại ranh giới bản ghi được chuẩn hóa thành EOF bình thường.
- `NetCfg::tls_mode` cung cấp `Disabled`, `Allow`, `Require`: khi chưa cấu hình chứng chỉ, `Allow` sẽ hạ cấp thành `Disabled`, cho phép khởi động không cần chứng chỉ; `Require` trả về SQLSTATE `28000` đối với `StartupMessage` dạng văn bản thuần.
- Chứng chỉ TLS được thay nóng trên một nhân duy nhất thông qua `TlsAcceptorSlot`, SIGHUP kích hoạt đọc lại tệp, các handshake đang diễn ra tiếp tục dùng chứng chỉ cũ.
- `PgStream` chỉ thuê khối 4 KiB từ pool bộ đệm khi đọc lần đầu, các khung bình thường không sao chép; khi rảnh rỗi không giữ bộ đệm đọc/ghi, chờ rảnh rỗi chỉ bao bọc `AsyncReadable::readable()`, hết thời gian chờ không hủy `io.read` đang diễn ra.
- Kết nối văn bản thuần và kTLS có thể được khử nước thành `IdleState` bằng `into_idle`, park vào `hio::idle::IdleTcpSet`; `from_idle` khôi phục đọc tiếp, nếu vẫn còn byte trong bộ đệm sẽ trả về `WouldBlock`. Lần đọc đầu tiên của văn bản thuần đi qua `recv_managed()`.
- `CancelHub` định tuyến `CancelReq` đến nhân sở hữu phiên theo `pid % core_cnt`; `CancelRegistry` chỉ giữ MAC có khóa 16 byte, `derive_cancel_secret` có thể tạo khóa không trạng thái dựa trên `pid`, thế hệ kết nối và phiên bản giao thức.
- `Shutdown` được đánh thức bởi `watch_shutdown_with` và broadcast đóng của `hio::chan`, `wait()` không đặt khoảng polling.
- Máy khách thống nhất dùng `connect_tcp` (Happy Eyeballs v2) và `connect_uds` để lập kết nối; `PgReplClient` cung cấp kết nối sao chép logic phía xuất.

## Sử dụng

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Echo lại mỗi khung giao thức sau gói khởi động.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Khi không có yêu cầu nào chờ đọc, ghi trả ngay lập tức để tránh trễ ACK.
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

Khi chạy đa nhân, dùng `#[hio::main(core_cnt = 2, mode = "each")]`, mỗi nhân chỉ cần thực thi cùng một đoạn logic bind là có thể tái sử dụng địa chỉ. Xem ví dụ đầy đủ tại `examples/echo.rs`.

## Giao diện

### Lắng nghe

- `Listener::bind_tcp`: bind TCP bằng `bind_reused`, nhiều nhân có thể bind cùng một địa chỉ.
- `Listener::bind_uds`: bind socket Unix domain; `uds_path(port)` cung cấp đường dẫn mặc định của PostgreSQL.
- `Listener::accept`: chấp nhận kết nối và hoàn tất thương lượng `SSLRequest`/TLS khi cần, trả về `Incoming::Conn` hoặc `Incoming::Cancel`.
- `Listener::serve`: xử lý trực tiếp từng phiên; các phiên đồng thời đều được chuyển cho `anydb_net::CoreServer` điều phối.
- `NetCfg`: cấu hình kênh khung, TLS, `TlsMode`, định tuyến hủy bỏ, thời gian chờ khởi động và `TCP_NODELAY` (mặc định bật); `tcp_defer_accept`, `keep_alive` và `tcp_user_timeout` lần lượt ánh xạ tới `TCP_DEFER_ACCEPT`, `TCP_KEEP*` và `TCP_USER_TIMEOUT`, mặc định tắt, nếu backend không hỗ trợ tùy chọn thì chỉ ghi log gỡ lỗi mà không ngắt việc chấp nhận; `effective_tls_mode` cho biết chính sách thực thi thực tế.
- Lắng nghe không thiết lập `SO_RCVBUF`/`SO_SNDBUF`, để nhân tự động điều chỉnh bộ đệm nhận và gửi.

### Phiên

- `Conn::read_startup`: đọc gói khởi động.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: đọc/ghi khung có kiểu.
- `PgStream::buffered_in`: số byte yêu cầu đã đệm nhưng chưa tiêu thụ.
- `PgStream::pending_out`: số byte phản hồi đang chờ flush.
- `Conn::into_idle` / `Conn::from_idle`: khử nước và khôi phục kết nối rảnh rỗi; `PgStream::into_idle` trả về `Error::IdleWouldBlock` khi vẫn còn bộ đệm nhận/gửi.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: văn bản thuần, hỗn hợp và bắt buộc TLS; `Require` từ chối khởi động bằng văn bản thuần và ánh xạ tới `28000`.
- `TlsSource::pem` / `der`：Nguồn chứng chỉ, hỗ trợ tệp PEM hoặc DER được tạo tại thời điểm chạy.
- `TlsAcceptorSlot::new` / `with_pool`：Thiết lập acceptor cho nhân này, chia sẻ chung vùng đệm.
- `TlsAcceptorSlot::reload` / `install`：Đọc lại hoặc thay thế chứng chỉ.
- `TlsAcceptorSlot::arm_reload`：Tự động thay nóng khi nhận SIGHUP.

### Hủy và tắt máy

- `CancelReq`：POD độ dài cố định, mang theo pid, độ dài khóa và vùng đệm khóa 256 byte; `new` xác minh từ 4 đến 256 byte, `secret_slice` lấy tiền tố hợp lệ.
- `CancelHub::new`：Tạo hộp thư đến không khóa cho mỗi nhân.
- `CancelHub::pid_for` / `owner_of` / `route`：Phân bổ, định vị và định tuyến toàn bộ `CancelReq` theo pid; `route_u32` tương thích với lệnh gọi cũ không có khóa.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：Đăng ký phiên và xác minh thời gian hằng cho nhân này, mục chỉ lưu MAC 16 byte; `register_u32` tương thích lệnh gọi cũ.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：Tạo không trạng thái `CancelKey` dựa trên `pid`, `conn_epoch` và phiên bản giao thức, phiên rảnh không cần lưu khóa.
- `is_ktls_close_notify`：Nhận diện `EIO` tại ranh giới bản ghi kTLS.
- `serve_cancel`：Tiêu thụ yêu cầu hủy tại nhân sở hữu phiên, xác minh thất bại sẽ không kích hoạt `AbortToken`.
- `Shutdown`：Nhân bản chốt SIGINT/SIGTERM và kênh phát đóng chung, `wait` chờ theo sự kiện, `trigger` kích hoạt thủ công.

### Máy khách

- `connect_tcp`：Happy Eyeballs v2, phân giải cả hai giao thức cho tên trước rồi chạy đua xen kẽ.
- `connect_uds`：Gọi kết nối socket cục bộ.
- `dial`：Lựa chọn thống nhất theo `Endpoint`.
- `ReplCfg`、`PgReplClient`：Khởi động với `replication=database`, xác thực SCRAM-SHA-256, tùy chọn TLS ở chế độ người dùng (không bật trích xuất khóa), `start_replication` gửi `START_REPLICATION` và tiêu thụ đến `CopyBothResponse`, sau đó gửi nhận `XLogData`, `PrimaryKeepalive` và `StandbyStatusUpdate`; `stream_mut` cho phép các lệnh sao chép khác tái dụng cùng một kênh khung.

## Điểm chính thiết kế

Vùng đệm đọc thuê từ `BufPool`: khối đầu cố định 4 KiB, khi một khung đến trong một đến hai lần đọc thì mượn trực tiếp, không tạo sao chép theo khung. Khung vượt quá giới hạn 64 KiB của vùng đệm sẽ chuyển về vùng đệm heap, dung lượng tăng gấp đôi theo kích thước hiện tại, việc đọc có chi phí trung bình O(n); sau khi tiêu thụ hoàn toàn, vùng đệm vượt quá 4 khối đọc sẽ được giải phóng, vùng đệm ghi được trả lại ngay sau flush, kết nối rảnh không chiếm vùng đệm ở chế độ người dùng.

Bên ghi tích lũy theo lô khung. Khi lô vượt quá dung lượng đoạn đầu, sẽ mở thêm đoạn thứ hai, không sao chép toàn bộ đoạn đầu vào vùng đệm lớn hơn; flush dùng `hio_buf::IoPair` để giao hai đoạn cho một lần `writev`, phản hồi theo đường ống thường chỉ tạo một lần gọi hệ thống.

Cấu hình TLS được rustls giữ bằng `Arc`, đây là ranh giới chia sẻ duy nhất của crate này; sau khi kết nối được thiết lập, mỗi nhân chỉ giữ `Rc<TlsAcceptor>` và `Rc<BufPool>`.

Yêu cầu hủy có thể rơi vào bất kỳ nhân nào, `CancelHub` chỉ chọn hộp thư đến theo pid mà không dùng khóa; nhân đích xác minh MAC 16 byte hoặc khóa dẫn xuất bằng so sánh thời gian hằng, sau khi vượt qua mới thông báo cho phiên qua `AbortSource` của nhân đó.

TLS trực tiếp dùng `MSG_PEEK` chỉ thăm dò một byte, không tiêu thụ hàng đợi nhận; bắt tay, xác thực và khung sao chép đều tái dụng cùng một `PgStream` và vùng đệm theo nhân.
