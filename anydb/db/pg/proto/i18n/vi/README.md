# anydb_pg_proto

Bộ mã-giải-mã giao thức dây PostgreSQL v3, thuần Rust: hỗ trợ tin nhắn phía trước và phía sau, bắt tay SCRAM-SHA-256 hai chiều, định dạng văn bản và nhị phân có thể trao đổi với `anydb_base::Datum`, cùng bộ mã-giải-mã `CopyBoth` và `pgoutput` v1–v4 phục vụ sao chép logic.

Không phụ thuộc runtime bất đồng bộ, không giữ quyền sở hữu socket. Tin nhắn trực tiếp mượn (borrow) các byte nhận được; mã hóa ghi vào `WireBuf` do phía gọi thực thi, tầng mạng có thể ghi trực tiếp vào bộ đệm gửi pool hóa và lấp đầy trường độ dài bốn byte tại chỗ. Việc đóng khung và gộp tin do tầng mạng xử lý; crate này chỉ kiểm tra số byte và số tham số mỗi khung.

Với truy vấn mở rộng, OID tham số của `Parse`, giá trị tham số và mã định dạng của `Bind` được lưu nội tuyến (inline) theo kích thước phổ biến (8 tham số, 2 mã định dạng); các danh sách này không gây cấp phát vùng đống cho mỗi tin nhắn. Chỉ khi vượt quá dung lượng nội tuyến mới kích hoạt cấp phát vùng đống.

Giai đoạn khởi động hỗ trợ v3.0 đến v3.2: độ dài khóa của `CancelRequest` và `BackendKeyData` được suy ra từ độ dài trên dây, v3.2 có thể mang khóa từ 4 đến 256 byte. `PG19_PARAMETER_STATUS` liệt kê các tham số chuẩn mà máy chủ nên báo cáo sau khi khởi động PG 19 hoàn tất.

## Usage

### Messages and Frames

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Tham số khởi động được mượn từ builder; phải duy trì sống (alive) cho đến khi mã hóa hoàn tất
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query và Sync là hai tin nhắn liền kề; bộ phân tích trích lần lượt từ cùng một lát cắt byte
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Số nguyên mở rộng dùng OID cố định và định dạng nhị phân big-endian
  let mut binary = Vec::new();
  encode_datum_binary(Datum::Int128(i128::MIN), &mut binary)?;
  let mut buf = DecodeBuf::new();
  assert_eq!(
    buf.decode_binary(SqlType::Int128, &binary)?,
    Datum::Int128(i128::MIN)
  );

  Ok(())
}
```

Xem `examples/wire_round_trip.rs` để có ví dụ đầy đủ.

Kết quả giải mã được mượn từ các byte đầu vào, do đó tin nhắn trước phải được hủy bỏ (drop) trước lần phân tích tiếp theo.

### Xác thực

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Trong môi trường sản xuất, bộ xác thực (verifier) lấy từ pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Nonce cố định đảm bảo khả năng tái hiện; máy chủ có thể chuyển sang ServerExchange::random
  let mut server = ServerExchange::with_nonce_text(&secret, "server-nonce")?;
  let mut client = ClientExchange::with_nonce_text("alice", "pencil", "client-nonce")?;

  let client_first = client.first();
  let server_first = server.client_first(&client_first)?;
  let client_final = client.final_message(&server_first)?;
  let server_final = server.client_final(&client_final)?;
  client.verify_server_final(&server_final)?;

  Ok(())
}
```

Xem `examples/scram_handshake.rs` để có ví dụ đầy đủ.

## API

### Khởi động và phía trước

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` trong `CancelRequest` là lát cắt được mượn, độ dài giới hạn từ 4 đến 256 byte. Các tham số khởi động phơi bày bộ truy cập (accessor) `user`, `database`, `options` và `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: mã phiên bản giao thức; `SslRequest { direct }` đánh dấu kết nối TLS trực tiếp, byte đầu tiên là TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: các tham số đàm phán khởi động PG 19.
- `StartupParamBuilder`: nối các cặp tham số `name\0value`; `StartupParam` mượn bộ lặp byte của nó.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: quyết định cờ `p` dùng chung được phân tích là mật khẩu plaintext/MD5 hay phản hồi SASL.

### Phía sau

- `BeMessage`: chứa tất cả `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: đầy đủ các trường `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE năm byte; các điều kiện phổ biến được cung cấp dưới dạng hằng số liên kết; bao gồm thời hạn giao dịch `25P04`, thời hạn giao dịch nhàn rỗi `25P03`, khóa không khả dụng `55P03`, thời hạn phiên nhàn rỗi `57P05`, thất bại giao dịch `25P02`, deadlock `40P01`, và thao tác bị cấm trong giao dịch đang hoạt động `25001`.
- `FieldDescription`: tên cột, OID bảng, số thuộc tính, OID kiểu, độ rộng, bộ sửa kiểu và định dạng; `new_array` tạo cột mảng một chiều, trả về `None` khi kiểu phần tử không có OID mảng.

### Mã hóa và Giới hạn

- `WireBuf`: giao diện mục tiêu mã hóa; `Vec<u8>` là triển khai mặc định; tầng mạng có thể thực thi giao diện này cho bộ đệm gửi pool hóa, ghi tin nhắn trực tiếp vào bộ đệm.
- `MAX_FRAME_LEN`: giới hạn mặc định mỗi khung 64 MiB; độ dài khai báo vượt quá giới hạn này sẽ bị từ chối.
- `MAX_UNAUTH_FRAME_LEN`: giới hạn mỗi khung trước khi xác thực hoàn tất là 16 KiB, ngăn kết nối chưa xác thực khuếch đại mức sử dụng bộ đệm.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: giới hạn số tham số, số cột kết quả và số phần tử mảng.
- `MAX_SASL_METHOD`: giới hạn số cơ chế SASL được thông báo trong một yêu cầu xác thực.
- `MAX_STARTUP_PACKET_LEN`: kích thước tối đa gói khởi động, đồng nhất với 10000 byte của PostgreSQL.

### OID kiểu và Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ánh xạ thống nhất giữa OID vô hướng và OID mảng, trực tiếp tái sử dụng `anydb_pg_err::OidMap` và `SqlType`, không cần duy trì bảng OID mảng trùng lặp; `typlen` bao phủ các kiểu độ dài cố định, `cstring` là `-2`, `vector` là kiểu biến dài.
- `DynamicOidMap`: học OID động từ người phát hành dựa trên `Type ('Y')` trong luồng sao chép; hỗ trợ `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` và `vector` tra cứu hai chiều theo OID hoặc tên kiểu.
- `encode_datum_text`, `encode_datum_binary`: số nguyên qua `itoa`, số thực qua `zmij` ghi trực tiếp vào bộ đệm đầu ra.
- `encode_datum_typed`: phân biệt tiền tố văn bản và cờ `is_cidr` nhị phân giữa `inet` và `cidr` theo kiểu cột; bổ sung offset `+00` cho văn bản `timestamptz`.
- `DecodeBuf`: giải mã văn bản và nhị phân; văn bản và chuỗi byte mượn từ đầu vào, còn `numeric`, `bytea` đã thoát, `vector` và `varbit` nhị phân mượn từ bộ đệm nội bộ.
- Bao gồm `bool`, mọi độ rộng số nguyên, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` và `numeric`.
- `pg_lsn` giải mã thành `Uint8`, `varbit` văn bản giải mã thành `Text`; cả hai đều không có biến thể riêng trong `Datum`.
- `infinity` của `timestamp` và mảng đa chiều vượt quá phạm vi biểu diễn của `Datum`; sẽ trả về lỗi `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: định dạng văn bản và nhị phân cho mảng một chiều, mã hóa từng phần tử theo kiểu đã khai báo.
- `encode_record_binary`, `decode_record_binary`: chuỗi trường nhị phân của kiểu tổng hợp vô danh `record` (OID 2249); payload từng trường giữ nguyên theo kiểu, mảng như `text[]` có thể lồng nhau.
- `encode_record_array_binary`, `decode_record_array_binary`: round-trip nhị phân cho mảng `_record` (OID 2287); phần đầu mảng và chiều dài từng phần tử đều được phân tích thống nhất qua cấu trúc thể kích thước cố định.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: các cấu trúc thể `zerocopy` kích thước cố định dùng `I32`/`U32` big-endian; tiền tố mảng và bản ghi tổng hợp không còn cắt thủ công theo offset byte.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: hằng số OID chuẩn cho `record`, `_record` và `unknown`; tham số `unknown` được gắn làm văn bản trong cả định dạng văn bản lẫn nhị phân.

### SCRAM và MD5

- `ServerSecret`: phân tích, tạo và xuất `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Cả bên client lẫn server đều áp dụng chuẩn hóa SASLprep (RFC 4013) lên mật khẩu trước khi chạy PBKDF2; nếu không thể chuẩn hóa thì dùng byte gốc, nhất quán với hành vi của PostgreSQL.
- `ServerExchange`: bắt tay máy chủ ba bước; `client_first` trả về `server-first-message`, `client_final` xác minh bằng chứng và trả về `server-final-message`.
- `ClientExchange`: bắt tay phía client; `first`, `final_message`, `verify_server_final`.
- `md5_password`: tạo phản hồi `md5(md5(password || user) || salt)` của PostgreSQL phiên bản cũ.

### Sao chép logic

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) và `HotStandbyFeedback` (`'h'`) trên luồng `CopyBoth`; khi mã hóa bỏ đánh dấu `CopyData` bên ngoài, `parse` cũng chấp nhận payload đó.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, cùng giao dịch streaming v2, `BeginPrepare ('b')`/cam kết hai pha v3 và `StreamAbort` mở rộng v4; `Prepare` và `StreamPrepare` dùng chung layout, đều bắt đầu bằng `flag`. Từ v2, giao dịch streaming đặt `xid` ngay sau byte đánh dấu `Message`/`Type`/`Relation` và cung cấp `parse_in_stream`.
- `PgOutputVersion`: từ `V1` đến `V4`; `StreamAbort` ở v2/v3 chỉ mang `xid` và `subxid`, v4 thêm `abort_lsn` và `abort_time`; mã hóa và giải mã chọn layout nghiêm ngặt theo phiên bản.
- `TupleData`, `TupleValue`, `OldTuple`: mượn zero-copy byte khung cho bốn kiểu giá trị cột `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: hiển thị và phân tích hex dạng `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` và `PG_EPOCH_UNIX_DAY` cung cấp offset so với epoch 2000-01-01.
