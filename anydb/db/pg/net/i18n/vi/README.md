# anydb_pg_net

Lớp truy cập mạng của anydb: mỗi lõi làm việc hio đều độc lập lắng nghe socket TCP và Unix domain, hoàn tất thương lượng khởi động PostgreSQL và nâng cấp TLS, đồng thời cung cấp luồng đóng khung có thể tái sử dụng, định tuyến hủy bỏ liên lõi và khả năng tắt máy thanh lịch.

Môi trường chạy đơn lõi dựa trên [hio](https://atomgit.com/net3/hio); đường đi nóng không chia sẻ bất kỳ trạng thái nào giữa các luồng. Việc tắt máy được điều khiển bởi trình lắng nghe tín hiệu và thông báo đóng khi bộ đệm trống — không cần thăm dò định kỳ.

## Tính năng

- Mỗi lõi lắng nghe cùng một địa chỉ TCP thông qua `bind_reused`; nhân phân phối kết nối đến hàng đợi của từng lõi. Cùng một giao diện cũng hỗ trợ socket cục bộ có dạng `/tmp/.s.PGSQL.<port>`.
- Gói khởi động chấp nhận bất kỳ phiên bản phụ nào của phiên bản chính 3; phiên bản phụ cao hơn 3.2 sẽ được máy chủ xử lý lùi, máy chủ sẽ gửi `NegotiateProtocolVersion`. Lớp truyền tải không từ chối trước.
- `SSLRequest` được nâng cấp tại chỗ thành [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); kết nối chia sẻ.pool bộ đệm `NetCore::shared_pool()` của từng lõi.
- Khi byte đầu tiên là `0x16`, đây là TLS trực tiếp (`sslnegotiation=direct`): thực hiện peek trước để giữ các byte này trong hàng đợi nhận của nhân; lớp TLS đọc trực tiếp ClientHello mà không cần ghép tiền tố hay chờ `SSLRequest`.
- Sau khi bật tính năng `tls` của `hio`, lưu lượng đi qua kTLS: ngay khi bắt tay hoàn tất, khóa lưu lượng được giao cho nhân và trạng thái TLS ở chế độ người dùng được xóa; các `-EIO` do nhân báo tại ranh giới bản ghi (`close_notify` của phía đối diện) sẽ được chuẩn hóa thành EOF sạch.
- `NetCfg::tls_mode` cung cấp `Disabled`, `Allow` và `Require`: khi chưa cấu hình chứng chỉ, `Allow` sẽ hạ cấp thành `Disabled`, hỗ trợ khởi động không có chứng chỉ; đối với `StartupMessage` dạng văn bản thuần, `Require` sẽ trả về SQLSTATE `28000`.
- Chứng chỉ TLS được thay thế nóng theo từng lõi thông qua `TlsAcceptorSlot`; SIGHUP kích thích đọc lại tệp, trong khi các cuộc bắt tay đang diễn ra vẫn tiếp tục sử dụng chứng chỉ cũ.
- `PgStream` chỉ mượn một khối 4 KiB từ pool bộ đệm khi đọc lần đầu; các khung thông thường không bị sao chép. Khi rảnh, không giữ bất kỳ bộ đệm đọc/ghi nào; việc chờ rảnh chỉ bao bọc `AsyncReadable::readable()`, và hết thời gian chờ sẽ không hủy bỏ `io.read` đang diễn ra.
- Cả kết nối văn bản thuần và kết nối kTLS đều có thể được làm khô thành `IdleState` thông qua `into_idle`, và được đặt vào `hio::idle::IdleTcpSet`; `from_idle` sẽ khôi phục việc đọc tiếp theo và trả về `WouldBlock` nếu bộ đệm vẫn còn byte. Lần đọc văn bản thuần đầu tiên sẽ đi qua `recv_managed()`.
- `CancelHub` định tuyến `CancelReq` đến lõi phiên thông qua `pid % core_cnt`; `CancelRegistry` chỉ lưu trữ MAC 16 byte kèm khóa, trong khi `derive_cancel_secret` suy ra khóa một cách không trạng thái từ `pid`, thế hệ kết nối và phiên bản giao thức.
- `Shutdown` được đánh thức bởi `watch_shutdown_with` và thông báo đóng của `hio::chan`; `wait()` không sử dụng khoảng thăm dò.
- Phía máy khách đã thống nhất logic quay số của `connect_tcp` (Happy Eyeballs v2) và `connect_uds`; `PgReplClient` cung cấp kết nối sao chép logic phía xuất.

## Cách sử dụng

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Phản hồi lại mọi khung giao thức sau gói khởi động.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Khi không có dữ liệu chờ đọc, ghi trả ngay lập tức để tránh xác nhận bị trễ.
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

Đối với môi trường chạy đa lõi, hãy sử dụng `#[hio::main(core_cnt = 2, mode = "each")]`; mỗi lõi thực hiện cùng một logic liên kết để chia sẻ địa chỉ. Xem ví dụ đầy đủ tại `examples/echo.rs`.

## API

### Nghe

- `Listener::bind_tcp`: liên kết TCP thông qua `bind_reused`; nhiều lõi có thể liên kết cùng một địa chỉ.
- `Listener::bind_uds`: liên kết socket Unix domain; `uds_path(port)` tạo ra đường dẫn mặc định của PostgreSQL.
- `Listener::accept`: chấp nhận một kết nối và hoàn tất đàm phán `SSLRequest`/TLS khi cần, trả về `Incoming::Conn` hoặc `Incoming::Cancel`.
- `Listener::serve`: xử lý tuần tự từng phiên; các phiên đồng thời đều được phân phối đến `anydb_net::CoreServer`.
- `NetCfg`: cấu hình kênh đóng khung, TLS, `TlsMode`, định tuyến hủy bỏ, thời gian chờ khởi động và `TCP_NODELAY` (mặc định bật); `tcp_defer_accept`, `keep_alive`, `tcp_user_timeout` tương ứng với `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, `TCP_USER_TIMEOUT`, tất cả đều tắt mặc định — nếu backend không hỗ trợ một tùy chọn nào đó, chỉ ghi nhật ký gỡ lỗi mà không ngắt việc chấp nhận kết nối; `effective_tls_mode` báo cáo chính sách thực tế được áp dụng.
- Trình lắng nghe không thiết lập `SO_RCVBUF`/`SO_SNDBUF`; bộ đệm nhận và gửi được nhân tự động điều chỉnh.

### Phiên

- `Conn::read_startup`: đọc gói dữ liệu khởi động.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O cho các khung có kiểu.
- `PgStream::buffered_in`: số byte yêu cầu đã được đệm nhưng chưa xử lý.
- `PgStream::pending_out`: số byte phản hồi đang chờ được đẩy ra.
- `Conn::into_idle` / `Conn::from_idle`: trích xuất và khôi phục trạng thái kết nối rảnh; khi bộ đệm gửi hoặc nhận vẫn còn dữ liệu tồn đọng, `PgStream::into_idle` trả về `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: văn bản thuần, hỗn hợp và TLS bắt buộc; `Require` từ chối khởi động bằng văn bản thuần và ánh xạ thành `28000`.
- `TlsSource::pem` / `der`: nguồn chứng chỉ, hỗ trợ tệp PEM hoặc DER tạo lúc chạy.
- `TlsAcceptorSlot::new` / `with_pool`: Tạo trình chấp nhận TLS cho lõi này, dùng chung bể đệm.
- `TlsAcceptorSlot::reload` / `install`: Nạp lại hoặc thay thế chứng chỉ.
- `TlsAcceptorSlot::arm_reload`: Tự động thay thế nóng khi nhận được SIGHUP.

### Hủy và đóng

- `CancelReq`: POD có kích thước cố định, chứa pid, độ dài khóa và vùng đệm khóa 256 byte; `new` xác thực từ 4 đến 256 byte, `secret_slice` trả về tiền tố hợp lệ.
- `CancelHub::new`: Tạo hộp thư đến không khóa cho mỗi lõi.
- `CancelHub::pid_for` / `owner_of` / `route`: Phân bổ, định vị và định tuyến toàn bộ `CancelReq` theo pid; `route_u32` tương thích với lệnh gọi cũ không có khóa.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Đăng ký phiên trên lõi này, dùng so sánh thời gian hằng; mục chỉ lưu MAC 16 byte; `register_u32` tương thích với lệnh gọi cũ.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Suy ra `CancelKey` không trạng thái từ `pid`, `conn_epoch` và phiên bản giao thức; phiên nhàn rỗi không cần lưu khóa.
- `is_ktls_close_notify`: Phát hiện `EIO` tại ranh giới bản ghi kTLS.
- `serve_cancel`: Xử lý yêu cầu hủy trên lõi sở hữu phiên; xác thực thất bại không kích hoạt `AbortToken`.
- `Shutdown`: Sao chép chốt SIGINT/SIGTERM và thông báo đóng dùng chung; `wait` chặn kiểu điều khiển sự kiện, `trigger` kích hoạt thủ công.

### Bên khách

- `connect_tcp`: Happy Eyeballs v2, phân giải tên máy chủ trước để hỗ trợ song giao thức, sau đó thiết lập kết nối xen kẽ.
- `connect_uds`: Kết nối socket cục bộ.
- `dial`: Chọn đều dựa trên `Endpoint`.
- `ReplCfg`, `PgReplClient`: Khởi động với `replication=database`, xác thực SCRAM-SHA-256, tùy chọn TLS không gian người dùng (không trích xuất khóa); `start_replication` gửi `START_REPLICATION` và tiêu thụ đến `CopyBothResponse`, sau đó trao đổi `XLogData`, `PrimaryKeepalive` và `StandbyStatusUpdate`; `stream_mut` cho phép lệnh sao chép khác dùng chung kênh khung.

## Điểm nổi bật thiết kế

Đệm đọc thuê từ `BufPool`: khối đầu cố định 4 KiB, nếu khung đến trong một hai lần đọc thì mượn trực tiếp, không cần sao chép từng khung. Khung vượt giới hạn bể 64 KiB chuyển về đệm heap, dung lượng tăng gấp đôi theo kích thước hiện tại, độ phức tạp phân bổ đọc là O(n); sau khi tiêu thụ hết, đệm vượt 4 khối đọc sẽ được giải phóng. Đệm ghi trả lại ngay sau khi làm mới, kết nối nhàn rỗi không giữ đệm không gian người dùng.

Ghi theo lô khung. Khi lô vượt dung lượng đoạn đầu, mở đoạn hai thay vì sao chép đoạn đầu sang đệm lớn hơn; thao tác làm mới qua `hio_buf::IoPair` giao hai đoạn cho một `writev` duy nhất, nên phản ứng đường ống thường chỉ cần một gọi hệ thống.

Cấu hình TLS do rustls giữ bằng `Arc` — ranh giới chia sẻ duy nhất trong crate này; sau khi kết nối, mỗi lõi chỉ giữ `Rc<TlsAcceptor>` và `Rc<BufPool>`.

Yêu cầu hủy có thể rơi vào bất kỳ lõi nào; `CancelHub` chỉ dựa pid chọn hộp thư đến, không dùng khóa. Lõi đích xác thực MAC 16 byte hoặc khóa suy ra bằng so sánh thời gian hằng, chỉ sau khi xác thực thành công thì `AbortSource` của lõi đó mới thông báo phiên.

TLS trực tiếp dùng `MSG_PEEK` dò một byte không tiêu thụ hàng đợi nhận; bắt tay, xác thực và khung sao chép đều dùng chung `PgStream` cùng bể đệm theo lõi.
