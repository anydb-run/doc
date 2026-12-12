# anydb_pg_proto

Trình mã hóa/giải mã thuần Rust cho giao thức dòng PostgreSQL v3: gói tin phía trước và phía sau, bắt tay hai chiều SCRAM-SHA-256, định dạng văn bản và nhị phân kết nối với `anydb_base::Datum`, cùng `CopyBoth` và trình mã hóa/giải mã `pgoutput` v1–v4 cần cho sao chép logic.

Không phụ thuộc môi trường chạy bất đồng bộ, không giữ socket. Gói tin trực tiếp mượn byte đã nhận; khi mã hóa, dữ liệu ghi vào `WireBuf` do bên gọi triển khai, lớp mạng có thể ghi trực tiếp vào khối gửi đã cấp phát sẵn và điền độ dài bốn byte tại chỗ. Việc phân mảnh và gộp gói do lớp mạng đảm nhận, crate này chỉ xác minh số byte của một khung và số tham số.

OID tham số của `Parse`, giá trị tham số và mã định dạng của `Bind` trong truy vấn mở rộng được lưu trực tiếp nội tuyến ở quy mô thông thường (8 tham số, 2 mã định dạng); mỗi thông điệp không cấp phát riêng bộ nhớ heap cho các danh sách này, chỉ khi vượt quá dung lượng nội tuyến mới chuyển sang heap.

Giai đoạn khởi động hỗ trợ từ v3.0 đến v3.2: độ dài khóa của `CancelRequest` và `BackendKeyData` được phân tích theo độ dài trên mạng; v3.2 có thể mang khóa từ 4 đến 256 byte. `PG19_PARAMETER_STATUS` liệt kê các tham số tiêu chuẩn cần phản hồi sau khi khởi động PG 19 hoàn tất.

## Cách sử dụng

### Gói tin và khung

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Tham số khởi động mượn builder, cần giữ sống cho đến khi mã hóa hoàn tất
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query và Sync là hai gói tin liền kề, trình phân tích lần lượt lấy từ cùng một đoạn byte
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Số nguyên mở rộng sử dụng OID cố định và định dạng nhị phân big-endian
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

Xem ví dụ đầy đủ tại `examples/wire_round_trip.rs`.

Kết quả giải mã mượn byte đầu vào, nên cần loại bỏ gói tin trước đó trước khi phân tích lần kế tiếp.

### Xác thực

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Trong triển khai thực tế, verifier lấy từ pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // nonce cố định giúp dễ tái hiện; phía máy chủ có thể dùng thay ServerExchange::random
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

Xem ví dụ đầy đủ tại `examples/scram_handshake.rs`.

## Giao diện

### Khởi động và phía trước

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` của `CancelRequest` là slice mượn, giới hạn độ dài từ 4 đến 256 byte. Tham số khởi động cung cấp bộ truy cập `user`, `database`, `options`, `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: số phiên bản giao thức; `SslRequest { direct }` đánh dấu kết nối TLS trực tiếp mà byte đầu tiên chính là TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: tham số thương lượng khởi động của PG 19.
- `StartupParamBuilder`: nối các cặp tham số `name\0value`; `StartupParam` lặp bằng cách mượn byte của chúng.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: chọn đánh dấu `p` dùng chung để phân tích theo mật khẩu văn bản thuần/MD5 hay phản hồi SASL.

### Phía sau

- `BeMessage`: toàn bộ `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: đầy đủ các trường `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE năm byte, các điều kiện thường gặp được cung cấp dưới dạng hằng số liên kết; bao gồm hết hạn giao dịch `25P04`, hết hạn giao dịch rảnh `25P03`, không thể khóa tài nguyên `55P03`, hết hạn phiên rảnh `57P05`, giao dịch thất bại `25P02`, deadlock `40P01` và thao tác bị vô hiệu trong giao dịch đang hoạt động `25001`.
- `FieldDescription`: tên cột, OID bảng, số thuộc tính, OID kiểu, độ rộng, bộ sửa đổi kiểu và định dạng; `new_array` tạo cột mảng một chiều, trả về `None` khi kiểu phần tử không có OID mảng.

### Mã hóa và giới hạn

- `WireBuf`: giao diện đích để mã hóa, `Vec<u8>` là triển khai mặc định; lớp mạng có thể triển khai giao diện này cho khối gửi đã cấp phát sẵn, nhờ đó ghi trực tiếp gói tin vào khối gửi.
- `MAX_FRAME_LEN`: giới hạn mặc định cho một khung là 64 MiB; độ dài khai báo vượt quá giới hạn sẽ bị từ chối.
- `MAX_UNAUTH_FRAME_LEN`: giới hạn cho một khung trước khi xác thực hoàn tất là 16 KiB, tránh kết nối chưa xác thực làm phình bộ đệm.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: giới hạn đếm số tham số, cột kết quả và phần tử mảng.
- `MAX_SASL_METHOD`: giới hạn số cơ chế SASL được thông báo trong một yêu cầu xác thực.
- `MAX_STARTUP_PACKET_LEN`: giới hạn trên của gói khởi động, khớp với 10000 byte của PostgreSQL.

### OID kiểu và Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ánh xạ thống nhất giữa OID vô hướng và OID mảng, trực tiếp tái sử dụng `anydb_pg_err::OidMap` và `SqlType`, không duy trì bảng OID mảng trùng lặp; `typlen` áp dụng cho các kiểu định độ rộng, `cstring` là `-2`, `vector` là độ dài biến đổi.
- `DynamicOidMap`: học OID động từ phía phát hành dựa trên `Type ('Y')` trong luồng sao chép, tra cứu hai chiều theo OID hoặc tên kiểu để lấy `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` và `vector`.
- `encode_datum_text`, `encode_datum_binary`: số nguyên dùng `itoa`, số dấu phẩy động dùng `zmij`, ghi trực tiếp vào bộ đệm đầu ra.
- `encode_datum_typed`: phân biệt tiền tố văn bản và cờ `is_cidr` nhị phân của `inet` và `cidr` theo kiểu cột; văn bản `timestamptz` được thêm hậu tố độ lệch `+00`.
- `DecodeBuf`: giải mã văn bản và nhị phân; văn bản và chuỗi byte mượn dữ liệu đầu vào, còn `numeric`, `bytea` đã thoát ký tự, `vector` và `varbit` nhị phân mượn bộ đệm nội bộ.
- Ghi đè `bool`, mọi độ rộng số nguyên, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` và `numeric`.
- `pg_lsn` được giải mã thành `Uint8`, `varbit` dạng văn bản được giải mã thành `Text`; cả hai đều không có biến thể riêng trong `Datum`.
- `infinity` của `timestamp` và mảng đa chiều không nằm trong phạm vi biểu diễn của `Datum`, sẽ trả về lỗi `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: định dạng văn bản và nhị phân của mảng một chiều, mã hóa từng phần tử theo kiểu đã khai báo.
- `encode_record_binary`, `decode_record_binary`: chuỗi trường nhị phân của `record` ẩn danh (OID 2249), phần tải của các trường được giữ nguyên theo kiểu tương ứng, có thể lồng mảng như `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: quá trình đi-đến nhị phân của mảng `_record` (OID 2287), phần đầu mảng và độ dài từng phần tử đều được phân tích bởi cấu trúc định độ dài.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: các cấu trúc định độ dài `zerocopy`, sử dụng `I32`/`U32` big-endian, tiền tố của mảng và record phức hợp không còn được cắt lát thủ công theo độ lệch byte.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: các hằng số OID chuẩn cho `record`, `_record` và `unknown`; tham số `unknown` được liên kết dưới dạng văn bản trong cả định dạng văn bản lẫn nhị phân.

### SCRAM và MD5

- `ServerSecret`: phân tích, tạo và xuất `SCRAM-SHA-256$<số_vòng_lặp>:<muối>$<StoredKey>:<ServerKey>`.
- Máy khách và máy chủ áp dụng SASLprep (RFC 4013) cho mật khẩu trước PBKDF2; khi không thể chuẩn hóa sẽ quay về byte gốc, tương thích với PostgreSQL.
- `ServerExchange`: quá trình bắt tay ba bước phía máy chủ; `client_first` trả về `server-first-message`, `client_final` xác minh chứng minh và trả về `server-final-message`.
- `ClientExchange`: quá trình bắt tay phía máy khách; `first`, `final_message`, `verify_server_final`.
- `md5_password`: tạo phản hồi kiểu cũ của PostgreSQL `md5(md5(password || user) || salt)`.

### Sao chép logic

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) và `HotStandbyFeedback` (`'h'`) trên luồng `CopyBoth`; khi mã hóa không mang theo nhãn `CopyData` bên ngoài, `parse` cũng nhận phần tải của chúng.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, cùng giao dịch luồng v2, `BeginPrepare ('b')`/hai giai đoạn v3 và `StreamAbort` mở rộng v4; `Prepare` và `StreamPrepare` có bố cục giống nhau, đều bắt đầu bằng `flag`. Từ v2 trở đi, giao dịch luồng có `xid` ngay sau các byte nhãn `Message`/`Type`/`Relation`, đồng thời cung cấp `parse_in_stream`.
- `PgOutputVersion`: từ `V1` đến `V4`; `StreamAbort` ở v2/v3 chỉ có `xid` và `subxid`, v4 bổ sung `abort_lsn` và `abort_time`, mã hóa và giải mã phải tuân thủ nghiêm ngặt bố cục theo phiên bản.
- `TupleData`、`TupleValue`、`OldTuple`：bốn loại giá trị cột `'n'`、`'u'`、`'t'`、`'b'` mượn byte khung theo kiểu zero-copy.
- `PgLsn`：hiển thị và phân tích dạng thập lục phân `X/YYYYYYYY`；`PG_EPOCH_UNIX_MICRO`、`PG_EPOCH_UNIX_DAY` cho độ lệch kỷ nguyên so với 2000-01-01.
