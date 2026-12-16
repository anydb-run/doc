# anydb_pg_proto

Mã hóa Pure Rust cho giao thức dây PostgreSQL v3: thông điệp phía trước và phía sau, bắt tay SCRAM-SHA-256 hai chiều, định dạng văn bản và nhị phân tương tác với `anydb_base::Datum`, cùng mã hóa `CopyBoth` và `pgoutput` v1–v4 cho sao chép logic.

Không phụ thuộc runtime async, không sở hữu socket. Thông điệp mượn trực tiếp các byte nhận được; mã hóa ghi vào `WireBuf` do người gọi triển khai, mà tầng mạng có thể ghi trực tiếp vào bộ đệm gửi đã pool hóa và điền lại độ dài bốn byte tại chỗ. Phân khung và hợp nhất do tầng mạng xử lý; crate này chỉ xác nhận số byte và số tham số cho mỗi khung.

Đối với truy vấn mở rộng, OID tham số của `Parse`, giá trị tham số của `Bind`, và mã định dạng được lưu trữ inline đến các kích thước phổ biến (8 tham số, 2 mã định dạng); không có phân bổ heap cho từng thông điệp đối với các danh sách này. Phân bổ heap chỉ diễn ra khi vượt quá sức chứa inline.

Giai đoạn khởi động hỗ trợ từ v3.0 đến v3.2: độ dài khóa của `CancelRequest` và `BackendKeyData` được phân tích từ độ dài trên dây, và v3.2 có thể mang khóa từ 4 đến 256 byte. `PG19_PARAMETER_STATUS` liệt kê các tham số chuẩn mà máy chủ nên báo cáo sau khi khởi động PG 19 hoàn tất.

## Sử dụng

### Thông điệp và Khung

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Tham số khởi động mượn từ builder; chúng phải tồn tại cho đến khi mã hóa hoàn tất
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query và Sync là hai thông điệp liền kề; trình phân tích trích chúng lần lượt từ cùng một lát cắt byte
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

Tham khảo `examples/wire_round_trip.rs` để xem một ví dụ hoàn chỉnh.

Kết quả giải mã được mượn từ các byte đầu vào, vì vậy thông điệp trước đó phải bị hủy bỏ trước khi phân tích lần tiếp theo.

### Xác thực

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Trong môi trường sản xuất, bộ xác minh lấy từ pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Nonce cố định giúp tái lập kết quả; máy chủ có thể chuyển sang ServerExchange::random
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

Tham khảo `examples/scram_handshake.rs` để xem một ví dụ hoàn chỉnh.

## API

### Khởi động và phía trước

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` trong `CancelRequest` là một lát cắt được mượn với giới hạn độ dài từ 4 đến 256 byte. Các tham số khởi động cung cấp phương thức truy cập `user`, `database`, `options` và `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: các số phiên bản giao thức; `SslRequest { direct }` đánh dấu kết nối TLS trực tiếp, nơi byte đầu tiên là TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: các tham số đàm phán khởi động PG 19.
- `StartupParamBuilder`: nối các cặp tham số `name\0value`; `StartupParam` mượn bộ lặp byte của nó.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: xác định xem bộ đánh dấu `p` dùng chung được phân tích là mật khẩu plain/MD5 hay phản hồi SASL.

### Phía sau

- `BeMessage`: bao gồm tất cả `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: đầy đủ các trường `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE năm byte; các điều kiện phổ biến được cung cấp dưới dạng hằng số liên kết; bao gồm timeout giao dịch `25P04`, timeout khi rảnh trong giao dịch `25P03`, khóa không khả dụng `55P03`, timeout phiên rảnh `57P05`, giao dịch thất bại `25P02`, deadlock `40P01`, và thao tác bị cấm trong giao dịch đang hoạt động `25001`.
- `FieldDescription`: tên cột, OID bảng, số thuộc tính, OID kiểu, độ rộng, bộ điều chỉnh kiểu, và định dạng; `new_array` tạo một cột mảng một chiều, trả về `None` khi kiểu phần tử không có OID mảng.

### Mã hóa và Giới hạn

- `WireBuf`: giao diện đích mã hóa; `Vec<u8>` là cài đặt mặc định; lớp mạng có thể triển khai nó cho các bộ đệm gửi dùng chung để ghi trực tiếp thông điệp vào bộ đệm.
- `MAX_FRAME_LEN`: giới hạn mặc định mỗi khung là 64 MiB; độ dài khai báo vượt quá giới hạn này sẽ bị từ chối.
- `MAX_UNAUTH_FRAME_LEN`: giới hạn mỗi khung là 16 KiB trước khi xác thực hoàn tất, ngăn các kết nối chưa xác thực khuếch đại việc sử dụng bộ đệm.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: giới hạn trên về số tham số, số cột kết quả, và số phần tử mảng.
- `MAX_SASL_METHOD`: giới hạn trên về số cơ chế SASL được công bố trong một yêu cầu xác thực.
- `MAX_STARTUP_PACKET_LEN`: Kích thước gói khởi động tối đa, phù hợp với 10000 byte của PostgreSQL.

### OID kiểu và Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ánh xạ thống nhất giữa OID vô hướng và OID mảng, trực tiếp tái sử dụng `anydb_pg_err::OidMap` và `SqlType` mà không cần duy trì bảng OID mảng trùng lặp; `typlen` bao phủ các kiểu độ rộng cố định, `cstring` là `-2`, `vector` là độ dài biến đổi.
- `DynamicOidMap`: học các OID động từ nhà phát hành dựa trên `Type ('Y')` trong luồng nhân bản; hỗ trợ tra cứu hai chiều theo OID hoặc tên kiểu cho `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, và `vector`.
- `encode_datum_text`, `encode_datum_binary`: các số nguyên được ghi qua `itoa` và số thực qua `zmij` trực tiếp vào bộ đệm đầu ra.
- `encode_datum_typed`: phân biệt tiền tố text và cờ `is_cidr` dạng nhị phân giữa `inet` và `cidr` dựa trên kiểu cột; thêm hậu tố dịch chuyển `+00` vào text của `timestamptz`.
- `DecodeBuf`: giải mã dạng text và nhị phân; chuỗi text và byte vay mượn từ đầu vào, trong khi `numeric`, `bytea` đã thoát, `vector`, và `varbit` dạng nhị phân vay mượn từ bộ đệm nội bộ.
- Phủ `bool`, mọi độ rộng số nguyên, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, và `numeric`.
- `pg_lsn` giải mã thành `Uint8` và `varbit` dạng text giải mã thành `Text`; cả hai đều không có biến thể chuyên dụng trong `Datum`.
- `infinity` cho `timestamp` và mảng nhiều chiều nằm ngoài phạm vi biểu diễn được của `Datum`; sẽ trả về lỗi `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: định dạng text và nhị phân cho mảng một chiều, mã hóa từng phần tử theo kiểu đã khai báo.
- `encode_record_binary`, `decode_record_binary`: chuỗi trường nhị phân cho record composite ẩn danh (OID 2249); phần tải dữ liệu của từng trường được giữ nguyên theo kiểu tương ứng, và các mảng như `text[]` có thể lồng nhau.
- `encode_record_array_binary`, `decode_record_array_binary`: chu trình mã hóa–giải mã nhị phân cho mảng `_record` (OID 2287); tiêu đề mảng và độ dài từng phần tử được phân tích thống nhất qua một cấu trúc có kích thước cố định.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: các cấu trúc có kích thước cố định dùng `zerocopy` với `I32`/`U32` big-endian; phần tiền tố của mảng và record composite không còn được cắt thủ công theo offset byte.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: các hằng OID chuẩn cho `record`, `_record`, và `unknown`; tham số `unknown` được ràng buộc dưới dạng text ở cả định dạng text lẫn nhị phân.

### SCRAM và MD5

- `ServerSecret`: phân tích, sinh và xuất `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Cả client lẫn server đều áp dụng SASLprep (RFC 4013) lên mật khẩu trước PBKDF2; nếu không thể chuẩn hóa, sẽ dùng nguyên bộ bytes thô, nhất quán với PostgreSQL.
- `ServerExchange`: bắt tay phía server ba bước; `client_first` trả về `server-first-message`, `client_final` xác minh bằng chứng và trả về `server-final-message`.
- `ClientExchange`: bắt tay phía client; `first`, `final_message`, `verify_server_final`.
- `md5_password`: sinh ra phản hồi `md5(md5(password || user) || salt)` theo định dạng legacy của PostgreSQL.

### Sao chép logic

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), và `HotStandbyFeedback` (`'h'`) trên luồng `CopyBoth`; mã hóa bỏ qua bộ đánh dấu `CopyData` bên ngoài, và `parse` cũng nhận payload tương ứng.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, cùng với các giao dịch streaming v2, `BeginPrepare ('b')`/hai pha v3, và `StreamAbort` mở rộng v4; `Prepare` và `StreamPrepare` chia sẻ cùng một bố cục, cả hai đều bắt đầu bằng `flag`. Từ v2 trở đi, các giao dịch streaming đặt `xid` ngay sau byte đánh dấu `Message`/`Type`/`Relation`, và `parse_in_stream` được cung cấp.
- `PgOutputVersion`: từ `V1` đến `V4`; `StreamAbort` chỉ chứa `xid` và `subxid` ở v2/v3, v4 thêm `abort_lsn` và `abort_time`; mã hóa và giải mã chọn bố cục chặt chẽ theo phiên bản.
- `TupleData`, `TupleValue`, `OldTuple`: vay mượn byte khung không sao chép cho bốn kiểu giá trị cột `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: hiển thị và giải mã dạng hex của `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` và `PG_EPOCH_UNIX_DAY` cung cấp các độ lệch tính từ epoch 2000-01-01.
