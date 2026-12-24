# anydb_pg_server

Máy trạng thái phiên PostgreSQL 19 của anydb: xác thực đăng nhập, phân luồng giao thức SQL và sao chép, năm loại hết hạn, giữ kết nối nhàn rỗi.

## Giải quyết vấn đề gì

`pg/net` chỉ chịu trách nhiệm gửi nhận byte và bắt tay TLS, engine chỉ cung cấp giao diện SQL và sao chép, giữa hai thành phần này vẫn còn thiếu một lớp máy trạng thái giao thức. Crate này bổ sung lớp đó: nó phân tích `StartupMessage` thành yêu cầu đăng nhập, hoàn tất xác thực SCRAM-SHA-256 thông qua định tuyến tổ chức, sau đó phân phối các gói tin tiếp theo theo cú pháp cho `SqlSessionSpi` hoặc `ReplHandlerSpi`.

Phiên luôn ở lại trên nhân `hio` đã chấp nhận kết nối. Trong thời gian chạy không có khóa liên nhân, biến nguyên tử hay trạng thái phiên chia sẻ; kết nối nhàn rỗi không giữ lại cả tác vụ lẫn bộ hẹn giờ.

## Kiến trúc

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> siêu dữ liệu về tổ chức, cơ sở dữ liệu và vai trò
      |
      +-- SqlSessionSpi      truy vấn đơn giản, truy vấn mở rộng, thực thi và rollback
      +-- ReplHandlerSpi     lệnh replication=database và luồng CopyBoth
```

`Server<S, R, A>` tham số hóa ba SPI: `S` thực thi SQL, `R` xử lý sao chép, `A` phân tích siêu dữ liệu đăng nhập và kiểm tra hạn ngạch kết nối. Ngoài ra, `SessionOpenSpi` tạo các thực thể `S` và `R` sau khi xác thực thành công.

`Server::stat()` trả về `ServerStat` của nhân hiện tại, trong đó `active()` là số phiên đang đăng ký, `idle()` là số kết nối được giữ; cả hai đều là đếm bằng `Cell`, đầu quản lý trên cùng một reactor có thể đọc trực tiếp.

## Dừng hoạt động một cách lịch sự

Sau khi `stop` được kích hoạt và tác vụ chấp nhận thoát, `Server::run` thực hiện lần lượt:

1. Lấy từng kết nối từ bảng nhàn rỗi, gửi `FATAL 57P01` (`terminating connection due to administrator command`) rồi đóng và giải phóng khe cắm;
2. Đợi các phiên đang hoạt động hoàn tất trong khoảng `ServerCfg::shutdown_grace` (mặc định 30 giây);
3. Sau khi hết hạn, gọi `CancelRegistry::abort_all` đối với các phiên vẫn còn đăng ký để yêu cầu trình thực thi rollback;
4. Khi phiên đang chờ giữa hai khung, nó cũng lắng nghe token hủy, do đó việc dừng hoạt động hoặc hủy có thể đánh thức quá trình đọc và thực hiện rollback trước; các phiên vẫn bị chặn sẽ bị hủy thông qua trình xử lý tác vụ, đảm bảo việc dừng hoạt động không chờ vô hạn.

## Sử dụng

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Mỗi nhân được tạo một lần; CancelCfg là tùy chọn, dùng cho CancelRequest liên nhân.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_org: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // listener do bên gọi cấu hình và bind bằng net, xem examples và các bài kiểm tra tích hợp.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` biến `Disabled` thành "không có chứng chỉ, `SSLRequest` trả về `N`", trì hoãn việc từ chối của `Require` đến giai đoạn gói khởi động, nhờ đó có thể trả về `28000` cho client thay vì ngắt kết nối ngay.

## Khởi động và đăng nhập

`StartupMessage` hỗ trợ `user`, `database`, `options`, `org` và `replication=database`.

Phiên bản chính phải là 3; nếu phiên bản phụ lớn hơn 3.2 thì hạ xuống 3.2 và gửi `NegotiateProtocolVersion` trước. Các tham số khởi động không xác định bắt đầu bằng `_pq_.` cũng được phản hồi qua thông điệp này, client dựa vào đó để xác định phần mở rộng giao thức nào không được chấp nhận.

Nguồn của tổ chức được phân tích theo thứ tự ưu tiên:

1. Dạng `<org>.domain` trong TLS SNI;
2. `options -c org=...` hoặc `-c anydb.org=...`;
3. Tên vai trò hợp thành `<role>@<org>`;
4. Tổ chức mặc định trong cấu hình triển khai đơn tổ chức hoặc nhúng.

`EngineAuthSpi` trả về vai trò, cơ sở dữ liệu và giới hạn thời gian chờ được cô lập theo tổ chức dựa trên `(org_id, name)`; sau đó kiểm tra `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)`, nếu vượt quá sẽ trả về `53300`.

Xác thực luôn sử dụng SCRAM-SHA-256, verifier đến từ `OrgRole.credential` của vai trò. Khi `rolvaliduntil` của vai trò (`OrgRole.valid_until_us`) đã hết hạn, kết nối cũng bị từ chối bằng mã `28P01`, khiến client không thể phân biệt mật khẩu sai với thông tin xác thực hết hạn. Sau khi thành công, hệ thống gửi theo thứ tự của PG 19 các giá trị `server_version=19.0`, `server_version_num=190000`, bộ mã, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` và `is_superuser`, rồi gửi `BackendKeyData` cùng `ReadyForQuery` đầu tiên.

`SessionIdentity` được ghi một lần trong quá trình xác thực và được chia sẻ giữa phiên đang hoạt động và phiên được giữ thông qua `Rc<SessionIdentity>`; tên cơ sở dữ liệu trong đó là tên trần, khớp với `pg_database.datname` trong thư mục.

## Giao thức truy vấn

Truy vấn đơn giản được tách theo dấu chấm phân ở cấp cao nhất, việc tách sử dụng bộ phân tích từ vựng của `anydb_parser`, do đó dấu chấm phân trong dấu ngoặc kép, tham chiếu đô la, chú thích và chuỗi thoát sẽ không bị tách nhầm. Một câu lệnh gặp lỗi sẽ dừng các câu lệnh tiếp theo.

Truy vấn mở rộng hỗ trợ `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` và `Sync`. Sau khi xảy ra lỗi, bỏ qua các gói tin cho đến khi gặp `Sync`; khi `Execute` đạt `max_row` sẽ trả về `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` trả về `25001` nếu nằm ngoài khối giao dịch, còn trong giao dịch thì giao cho trình thực thi liên kết với snapshot toàn cụm.

## Phân luồng sao chép

`replication=database` kết nối không được chuyển nguyên vẹn cho lớp sao chép. Mỗi đoạn truy vấn đơn giản đều được kiểm tra trước xem có phải lệnh sao chép hay không: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION`... đi vào `ReplHandlerSpi`, phần còn lại vẫn là SQL. Cùng một kết nối có thể lần lượt thực thi `BEGIN`, `COPY ... TO STDOUT` và `START_REPLICATION`, tương thích với `CreateSubscription` và tablesync của PG 19.

`START_REPLICATION` trả về luồng được mã hóa theo `CopyBothResponse`, `CopyData`, `CopyDone` và `CommandComplete`, đồng thời đọc `StandbyStatusUpdate` do phía đăng ký gửi đến.

## Hết thời gian chờ

Cả năm GUC đều được tính bởi `EffectiveTimeout::resolve(session, org, database, role)`, mỗi lớp lấy giá trị nhỏ nhất khác không. `0` chỉ có nghĩa lớp đó chưa được thiết lập, không thể vô hiệu hóa giới hạn của lớp trên; không có giới hạn cứng toàn cục trong thời gian chạy.

| GUC | SQLSTATE | Mức độ |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, chỉ đếm thời gian trong lúc thực sự chờ khóa, khi hết hạn cùng lúc với statement thì ưu tiên xử lý trước |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Hết thời gian chờ, hủy hoặc ngắt kết nối đều kích hoạt `AbortToken` trước, sau đó gọi `abort_and_rollback()` để giải phóng khóa bi quan và giao dịch chưa commit.

Giới hạn của tổ chức, cơ sở dữ liệu và vai trò được ghi vào `SessionIdentity` bất biến khi đăng nhập; sau mỗi lệnh `SET`, hệ thống tính lại dựa trên các giới hạn này. Kết nối đã xác thực muốn nhận biết việc hạ thấp giới hạn siêu dữ liệu sau đó thì cần đăng nhập lại.

Phiên còn cung cấp `anydb.on_conflict_defer_autoid` (mặc định `on`), được trả lời trực tiếp qua `SET`, `SHOW`, `RESET`.

## Kết nối nhàn rỗi

Phiên được khử nước khi ở trạng thái `ReadyForQuery('I')` và cả bộ đệm đọc/ghi đều trống:

- socket cùng `PgIdleSession` gọn nhẹ được đưa vào `anydb_net::IdleConnPool`; cấu trúc này có giới hạn 112 byte, thông tin xác thực được chia sẻ bằng `Rc<SessionIdentity>` mà không sao chép danh tính;
- kết nối được lưu trữ không giữ lại tác vụ executor, bộ hẹn giờ hay đăng ký hủy hoạt động, chỉ giữ nguồn hủy và khóa có độ dài cố định trong `IdleCancel`;
- `GucDelta` và `PrepTable` được giữ theo yêu cầu bằng `Box`; khi ngủ sâu thì tuần tự hóa thành `DehydratedOverlay`, khi khôi phục thì giải mã lại;
- mỗi giây thực hiện một lần quét thô kiểm tra `idle_session_timeout`, nếu khớp thì lấy lại kết nối và gửi `FATAL 57P05`;
- khi kết nối có thể đọc lại, nó được lấy ra khỏi tập hợp nhàn rỗi, mở lại executor, khôi phục GUC và câu lệnh đã chuẩn bị có tên, sau đó tiếp tục xử lý gói tin. Lộ trình lấy lại và đóng kết nối vẫn dùng `StreamCfg` của trình lắng nghe, không quay lại cấu hình mặc định.

socket cục bộ không có lộ trình lưu trữ, do đó `ServerCfg.idle_park` tự động bị tắt đối với nó, phiên vẫn giữ trạng thái hoạt động.

## Hủy

kết nối hoạt động lưu MAC có độ dài cố định của khóa trong `CancelRegistry`. Giao thức 3.0 dùng khóa 4 byte, giao thức 3.2 dùng khóa 16 byte phái sinh, việc xác minh đều thực hiện trong thời gian hằng số.

kết nối nhàn rỗi không giữ mục trong `CancelRegistry`, chỉ giữ một mục lưu trữ chứa nguồn hủy và khóa có độ dài cố định: khi `CancelRequest` đến, khóa được phái sinh lại và so sánh dựa trên `pid`, `conn_epoch` và phiên bản giao thức. Yêu cầu hủy được chuyển qua `CancelHub` đến nhân sở hữu kết nối, đánh thức câu lệnh đang chờ; kết nối đã lưu trữ sẽ nhận `57014` và đóng lại trong lần quét tiếp theo.

## Bảo mật truyền tải

- `Disabled`: không có chứng chỉ, `SSLRequest` trả về `N`, chấp nhận dữ liệu dạng văn bản thuần túy.
- `Allow`: cùng một trình lắng nghe chấp nhận cả văn bản thuần túy và TLS, hỗ trợ khởi đầu bằng `0x16` của TLS trực tiếp trong PG 17 và giải tải TLS ở cấp nhân.
- `Require`: khởi động không mã hóa trả về `28000`; `require_tls` của tổ chức cũng trả về `28000`.

SNI được bên tích hợp truyền tải truyền vào trong `serve_conn`. Listener hiện tại của `pg/net` không cung cấp SNI, cổng vào môi trường sản xuất sử dụng tổ chức mặc định hoặc `options`/tên vai trò hợp thành để định tuyến; trong kiểm thử, SNI được truyền trực tiếp để ghi đè thứ tự ưu tiên.

## Thử nghiệm

thử nghiệm tích hợp sử dụng kết nối TCP và TLS loopback thực tế, đồng thời triển khai executor mô phỏng cho ba SPI:

- Khởi động, bùng nổ tham số, `user@org`, `options`, SNI, SCRAM và `28P01`;
- ngừng thực thi khi gặp lỗi trong nhiều câu lệnh, đầy đủ các trường `ErrorResponse`, trạng thái truy vấn mở rộng `'E'` và khôi phục bằng `Sync`, `PortalSuspended`;
- `replication=database` kết hợp SQL và lệnh sao chép trên cùng một kết nối;
- Năm giới hạn thời gian chờ, giới hạn của tổ chức và việc bỏ qua giá trị không, đóng kết nối bằng FATAL;
- hai lộ trình của `CancelRequest` (hoạt động và lưu trữ), khóa lỗi, 3.0 và 3.2;
- lưu trữ/lấy lại `IdleTcpSet`, khôi phục GUC và câu lệnh đã chuẩn bị, tuần tự hóa trang ngủ sâu;
- nâng cấp TLS, TLS trực tiếp và `Disabled` trả về `N`.

Chạy:

```text
cargo nextest run -p anydb_pg_server
```
