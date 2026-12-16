# anydb_pg_net

Lớp truy cập mạng của anydb: mỗi lõi worker hio độc lập lắng nghe trên các socket TCP và Unix domain, hoàn tất đàm phán khởi động PostgreSQL và nâng cấp TLS, đồng thời cung cấp các luồng đóng khung có thể tái sử dụng, định tuyến hủy yêu cầu chéo lõi và tắt máy mượt mà.

Môi trường chạy đơn lõi dựa trên [hio](https://atomgit.com/net3/hio); các đường dẫn nóng không chia sẻ trạng thái giữa các luồng. Việc tắt máy được điều khiển bởi các trình theo dõi tín hiệu và một thông điệp phát đóng không bộ đệm—không có polling định kỳ.

## Tính năng

- Mỗi lõi lắng nghe trên cùng một địa chỉ TCP thông qua `bind_reused`; nhân hệ thống phân phối các kết nối đến hàng đợi của từng lõi. Giao diện này cũng hỗ trợ các socket cục bộ có dạng `/tmp/.s.PGSQL.<port>`.
- Gói khởi động chấp nhận bất kỳ phiên bản phụ nào của phiên bản chính 3; các phiên bản phụ trên 3.2 được chuyển giao cho máy chủ để dự phòng, máy chủ sẽ gửi `NegotiateProtocolVersion`. Lớp vận chuyển không từ chối sớm.
- `SSLRequest` được nâng cấp tại chỗ lên [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); các kết nối chia sẻ cùng bộ đệm `NetCore::shared_pool()` của từng lõi.
- Khi byte đầu tiên là `0x16`, TLS trực tiếp (`sslnegotiation=direct`) được kích hoạt: đọc trước (peek) để các byte vẫn còn trong hàng đợi nhận của nhân; lớp TLS đọc trực tiếp ClientHello mà không cần ghép tiền tố hay chờ `SSLRequest`.
- Khi bật tính năng `tls` của `hio`, lưu lượng đi qua kTLS: sau khi bắt tay hoàn tất, các khóa lưu lượng được chuyển giao cho nhân và trạng thái TLS ở không gian người dùng được đặt về không; `-EIO` do nhân báo cáo tại ranh giới bản ghi (peer `close_notify`) được chuẩn hóa thành EOF sạch.
- `NetCfg::tls_mode` cung cấp các tùy chọn `Disabled`, `Allow` và `Require`: khi chưa cấu hình chứng chỉ nào, `Allow` sẽ hạ cấp thành `Disabled`, cho phép khởi động không cần chứng chỉ; `Require` trả về SQLSTATE `28000` đối với `StartupMessage` dạng văn bản thuần.
- Chứng chỉ TLS được thay nóng theo từng lõi thông qua `TlsAcceptorSlot`; SIGHUP kích hoạt việc đọc lại tệp trong khi các quá trình bắt tay đang diễn ra vẫn tiếp tục dùng chứng chỉ cũ.
- `PgStream` chỉ mượn một khối 4 KiB từ bộ đệm trong lần đọc đầu tiên; các khung thông thường không bị sao chép. Không giữ bất kỳ bộ đệm đọc/ghi nào khi ở trạng thái nhàn rỗi; vòng lặp chờ nhàn rỗi chỉ bao bọc `AsyncReadable::readable()`, và hết thời gian chờ không hủy bỏ một lệnh `io.read` đang diễn ra.
- Cả kết nối văn bản thuần và kTLS đều có thể được tách ra thành `IdleState` thông qua `into_idle` và được giữ trong `hio::idle::IdleTcpSet`; `from_idle` tiếp tục các lần đọc tiếp theo và trả về `WouldBlock` khi vẫn còn byte được đệm. Lần đọc văn bản thuần đầu tiên đi qua `recv_managed()`.
- `CancelHub` định tuyến `CancelReq` đến lõi của phiên thông qua `pid % core_cnt`; `CancelRegistry` chỉ lưu trữ một MAC có khóa dài 16 byte, và `derive_cancel_secret` suy ra các khóa một cách phi trạng thái từ `pid`, thế hệ kết nối và phiên bản giao thức.
- `Shutdown` được đánh thức bởi `watch_shutdown_with` và thông báo đóng của `hio::chan`; `wait()` không sử dụng khoảng thời gian thăm dò.
- Client hợp nhất việc gọi `connect_tcp` (Happy Eyeballs v2) và `connect_uds`; `PgReplClient` cung cấp các kết nối sao chép logic hướng ra ngoài.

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
    // Ghi lại ngay lập tức khi không có lệnh đọc nào đang chờ, tránh ACK bị trễ.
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

Đối với các runtime đa lõi, hãy sử dụng `#[hio::main(core_cnt = 2, mode = "each")]`; mỗi lõi chạy cùng một logic bind để chia sẻ địa chỉ. Xem `examples/echo.rs` để biết một ví dụ hoàn chỉnh.

## API

### Nghe

- `Listener::bind_tcp`: bind TCP thông qua `bind_reused`; nhiều lõi có thể bind cùng một địa chỉ.
- `Listener::bind_uds`: bind một Unix domain socket; `uds_path(port)` trả về đường dẫn mặc định của PostgreSQL.
- `Listener::accept`: chấp nhận một kết nối và hoàn tất đàm phán `SSLRequest`/TLS khi cần, trả về `Incoming::Conn` hoặc `Incoming::Cancel`.
- `Listener::serve`: xử lý từng phiên trực tiếp; các phiên đồng thời được phân phối đều đến `anydb_net::CoreServer`.
- `NetCfg`: cấu hình các kênh khung, TLS, `TlsMode`, định tuyến hủy, thời gian chờ khởi động và `TCP_NODELAY` (được bật mặc định); `tcp_defer_accept`, `keep_alive` và `tcp_user_timeout` tương ứng với `TCP_DEFER_ACCEPT`, `TCP_KEEP*` và `TCP_USER_TIMEOUT`, tất cả đều tắt mặc định—nếu backend không hỗ trợ một tùy chọn, một nhật ký gỡ lỗi sẽ được ghi lại mà không làm gián đoạn việc chấp nhận kết nối; `effective_tls_mode` báo cáo chính sách thực thi thực tế.
- Bộ lắng nghe không đặt `SO_RCVBUF`/`SO_SNDBUF`; bộ đệm nhận và gửi được để mặc cho cơ chế tinh chỉnh tự động của kernel.

### Phiên

- `Conn::read_startup`: đọc gói tin khởi động.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O khung có kiểu.
- `PgStream::buffered_in`: số byte yêu cầu đã được đệm nhưng chưa được xử lý.
- `PgStream::pending_out`: số byte phản hồi đang chờ được đẩy ra.
- `Conn::into_idle` / `Conn::from_idle`: thu gọn và khôi phục kết nối ở trạng thái rảnh; `PgStream::into_idle` trả về `Error::IdleWouldBlock` khi bộ đệm gửi hoặc nhận vẫn còn dữ liệu.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: TLS văn bản thuần, hỗn hợp, và bắt buộc; `Require` từ chối khởi động plaintext và ánh xạ đến `28000`.
- `TlsSource::pem` / `der`: nguồn chứng chỉ, hỗ trợ tệp PEM hoặc DER tạo lúc chạy.
- `TlsAcceptorSlot::new` / `with_pool`: tạo bộ chấp nhận cho lõi này, dùng chung một pool đệm.
- `TlsAcceptorSlot::reload` / `install`: tải lại hoặc thay thế chứng chỉ.
- `TlsAcceptorSlot::arm_reload`: thay nóng tự động khi nhận SIGHUP.

### Hủy bỏ và đóng

- `CancelReq`: cấu trúc POD kích thước cố định mang pid, độ dài khóa và bộ đệm khóa 256 byte; `new` xác thực từ 4 đến 256 byte, `secret_slice` trả về phần tiền tố hợp lệ.
- `CancelHub::new`: tạo hộp thư không khóa cho mỗi lõi.
- `CancelHub::pid_for` / `owner_of` / `route`: cấp phát, xác định và định tuyến một `CancelReq` hoàn chỉnh theo pid; `route_u32` tương thích với các lời gọi khóa rỗng trước đây.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: đăng ký phiên trên lõi này với xác thực thời gian hằng; mỗi mục chỉ lưu một MAC 16 byte; `register_u32` tương thích với các lời gọi trước đây.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: suy ra `CancelKey` từ `pid`, `conn_epoch` và phiên bản giao thức một cách không trạng thái; các phiên rảnh không cần lưu khóa.
- `is_ktls_close_notify`: phát hiện `EIO` tại ranh giới bản ghi kTLS.
- `serve_cancel`: xử lý các yêu cầu hủy trên lõi chứa phiên; thất bại xác thực không kích hoạt `AbortToken`.
- `Shutdown`: sao chép cờ SIGINT/SIGTERM dùng chung và tín hiệu đóng hệ thống phát broadcast; `wait` chặn theo sự kiện, `trigger` khởi động thủ công.

### Bên khách

- `connect_tcp`: Happy Eyeballs v2, phân giải tên máy chủ cho dual-stack trước, sau đó xen kẽ các kết nối.
- `connect_uds`: kết nối đến socket cục bộ.
- `dial`: chọn đồng đều dựa trên `Endpoint`.
- `ReplCfg`, `PgReplClient`: khởi động với `replication=database`, xác thực SCRAM-SHA-256, TLS user-space tùy chọn (không trích xuất khóa); `start_replication` gửi `START_REPLICATION` và nhận đến `CopyBothResponse`, sau đó trao đổi `XLogData`, `PrimaryKeepalive` và `StandbyStatusUpdate`; `stream_mut` cho phép các lệnh replication khác tái sử dụng cùng kênh frame.

## Điểm nổi bật trong thiết kế

Buffer đọc được cấp phát từ `BufPool`: khối đầu tiên cố định ở 4 KiB, và khi một frame đến trong một hoặc hai lần đọc, nó được mượn trực tiếp mà không sao chép từng frame. Frame vượt giới hạn pool 64 KiB sẽ chuyển sang buffer heap, với dung lượng tăng gấp đôi dựa trên kích thước hiện tại và các lần đọc có chi phí O(n) trung gian; sau khi tiêu thụ hoàn toàn, các buffer vượt quá 4 khối đọc sẽ được giải phóng. Buffer viết được trả về ngay sau khi flush, và các kết nối ở trạng thái nghỉ không giữ bất kỳ buffer user-space nào.

Ghi được nhóm theo từng frame. Khi một nhóm vượt quá dung lượng phân đoạn đầu tiên, một phân đoạn thứ hai được mở thay vì sao chép toàn bộ phân đoạn đầu tiên vào một buffer lớn hơn; flush chuyển cả hai phân đoạn cho một lần `writev` duy nhất qua `hio_buf::IoPair`, nên các phản hồi pipelined thường chỉ sinh ra một system call.

Cấu hình TLS do rustls giữ sau một `Arc`—giới hạn chia sẻ duy nhất trong crate này; sau khi kết nối được thiết lập, mỗi core chỉ giữ `Rc<TlsAcceptor>` và `Rc<BufPool>`.

Yêu cầu hủy có thể đến bất kỳ core nào; `CancelHub` chọn hộp thư nhập chỉ bằng pid, không đưa vào khóa nào. Core đích xác thực MAC 16 byte hoặc khóa dẫn xuất bằng so sánh thời gian hằng, và chỉ sau khi xác thực thành công, `AbortSource` của core này mới thông báo cho phiên.

TLS trực tiếp sử dụng `MSG_PEEK` để dò một byte duy nhất mà không tiêu thụ hàng đợi nhận; các bước bắt tay, xác thực và frame replication đều tái sử dụng cùng một `PgStream` và pool buffer theo từng core.
