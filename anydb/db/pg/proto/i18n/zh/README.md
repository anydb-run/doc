# anydb_pg_proto

PostgreSQL v3 线协议的纯 Rust 编解码器：前后端报文、SCRAM-SHA-256 双向握手、对接 `anydb_base::Datum` 的文本与二进制格式，以及逻辑复制所需的 `CopyBoth` 与 `pgoutput` v1–v4 编解码。

不依赖异步运行时，不持有 socket。报文直接借用收到的字节；编码写入调用方实现的 `WireBuf`，网络层可直接写入池化发送块并在原地回填四字节长度。分片与粘包由网络层负责，本 crate 只校验单帧字节数与参数数量。

扩展查询的 `Parse` 参数 OID、`Bind` 参数值与格式码在常见规模内直接内联存放（8 个参数、2 个格式码），每条消息不为这些列表单独分配堆内存；超出内联容量时才回退到堆。

启动阶段支持 v3.0 至 v3.2：`CancelRequest` 与 `BackendKeyData` 的密钥长度按线上长度解析，v3.2 可携带 4 至 256 字节密钥。`PG19_PARAMETER_STATUS` 给出 PG 19 启动完成后应回传的标准参数。

## 使用

### 报文与帧

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // 启动参数借用 builder，编码完成前需保持存活
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // 查询与 Sync 是相邻的两个报文，解析器从同一段字节依次取出
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // 扩展整数使用固定 OID 与大端二进制格式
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

完整示例见 `examples/wire_round_trip.rs`。

解码结果借用输入字节，因此要在下一次解析前丢弃上一条报文。

### 认证

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // 实际部署时 verifier 来自 pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // 固定 nonce 便于复现；服务端可改用 ServerExchange::random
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

完整示例见 `examples/scram_handshake.rs`。

## 接口

### 启动与前端

- `FeStartupPacket`：`StartupMessage`、`SSLRequest`、`GSSENCRequest`、`CancelRequest`；`CancelRequest` 的 `secret` 为借用切片，长度限制为 4 至 256 字节。启动参数提供 `user`、`database`、`options`、`application_name` 访问器。
- `PROTOCOL_VERSION_3`、`PROTOCOL_VERSION_3_2`：协议版本号；`SslRequest { direct }` 标记首字节即 TLS ClientHello 的直接 TLS 连接。
- `PG19_PARAMETER_STATUS`、`SERVER_VERSION`、`SERVER_VERSION_NUM`、`CLIENT_ENCODING`、`DATE_STYLE`、`TIME_ZONE`：PG 19 启动协商参数。
- `StartupParamBuilder`：拼接 `name\0value` 参数对；`StartupParam` 借用其字节迭代。
- `FeMessage`：`Query`、`Parse`、`Bind`、`Describe`、`Execute`、`Close`、`Sync`、`Flush`、`Terminate`、`CopyData`、`CopyDone`、`CopyFail`、`PasswordMessage`、`SaslInitialResponse`、`SaslResponse`。
- `AuthKind`：选择共享的 `p` 标记按明文/MD5 密码还是 SASL 响应解析。

### 后端

- `BeMessage`：全部 `Authentication*`、`ParameterStatus`、`BackendKeyData`、`ReadyForQuery`、`RowDescription`、`DataRow`、`CommandComplete`、`ParseComplete`、`BindComplete`、`CloseComplete`、`NoData`、`ParameterDescription`、`EmptyQueryResponse`、`NegotiateProtocolVersion`、`ErrorResponse`、`NoticeResponse`、`NotificationResponse`、`CopyInResponse`、`CopyOutResponse`、`CopyBothResponse`、`CopyData`、`CopyDone`、`CopyFail`。
- `ErrorResponse`：完整 `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` 字段。
- `SqlState`：五字节 SQLSTATE，常用条件以关联常量提供；包含事务超时 `25P04`、空闲事务超时 `25P03`、锁不可用 `55P03`、空闲会话超时 `57P05`、失败事务 `25P02`、死锁 `40P01` 与活动事务内禁用操作 `25001`。
- `FieldDescription`：列名、表 OID、属性号、类型 OID、宽度、类型修饰与格式；`new_array` 生成一维数组列，元素类型没有数组 OID 时返回 `None`。

### 编码与限制

- `WireBuf`：编码目标接口，`Vec<u8>` 是默认实现；网络层可为池化发送块实现它，从而直接把报文写入发送块。
- `MAX_FRAME_LEN`：默认单帧上限 64 MiB；声明的长度超过上限即拒绝。
- `MAX_UNAUTH_FRAME_LEN`：认证完成前的单帧上限 16 KiB，避免未认证连接放大缓冲区。
- `MAX_PARAM_COUNT`、`MAX_FIELD_COUNT`、`MAX_ARRAY_LEN`：参数、结果列与数组元素计数上限。
- `MAX_SASL_METHOD`：一次认证请求中通告的 SASL 机制数量上限。
- `MAX_STARTUP_PACKET_LEN`：启动包上限，与 PostgreSQL 的 10000 字节一致。

### 类型 OID 与 Datum

- `array_oid`、`element_oid`、`is_array_oid`、`type_len`：标量 OID 与数组 OID 的统一映射，直接复用 `anydb_pg_err::OidMap` 与 `SqlType`，不维护重复的数组 OID 表；`typlen` 覆盖定宽类型，`cstring` 为 `-2`，`vector` 为变长。
- `DynamicOidMap`：按复制流中的 `Type ('Y')` 学习发布端动态 OID，按 OID 或类型名双向查询 `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128` 与 `vector`。
- `encode_datum_text`、`encode_datum_binary`：整数用 `itoa`、浮点用 `zmij` 直接写入输出缓冲区。
- `encode_datum_typed`：按列类型区分 `inet` 与 `cidr` 的文本前缀与二进制 `is_cidr` 标志；`timestamptz` 文本追加 `+00` 偏移。
- `DecodeBuf`：文本与二进制解码；文本和字节串借用输入，`numeric`、转义后的 `bytea`、`vector` 与二进制 `varbit` 借用内部缓冲。
- 覆盖 `bool`、全部整数宽度、`float4`/`float8`、`text`、`bytea`、`uuid`、`timestamp`、`timestamptz`、`date`、`time`、`timetz`、`interval`、`vector`、`jsonb`、`pg_lsn`、`bit`/`varbit`、`inet`/`cidr` 与 `numeric`。
- `pg_lsn` 解码为 `Uint8`，`varbit` 文本解码为 `Text`，二者在 `Datum` 中没有独立变体。
- `timestamp` 的 `infinity` 与多维数组不在 `Datum` 表达范围内，返回 `Unsupported` 错误。
- `encode_array_text`、`decode_array_text`、`encode_array_binary`、`decode_array_binary`：一维数组的文本与二进制格式，逐元素按声明类型编码。
- `encode_record_binary`、`decode_record_binary`：匿名复合 `record`（OID 2249）的二进制字段序列，字段载荷按各自类型原样保留，可嵌套 `text[]` 等数组。
- `encode_record_array_binary`、`decode_record_array_binary`：`_record` 数组（OID 2287）的二进制往返，数组头与每个元素长度统一由定长结构解析。
- `ArrayHead`、`ArrayDimHead`、`RecordHead`、`RecordFieldHead`：`zerocopy` 定长结构，使用大端 `I32`/`U32`，数组与复合记录的前缀不再手工按字节偏移切片。
- `RECORD_OID`、`RECORD_ARRAY_OID`、`UNKNOWN_OID`：`record`、`_record` 与 `unknown` 的标准 OID 常量；`unknown` 参数在文本与二进制格式下都按文本绑定。

### SCRAM 与 MD5

- `ServerSecret`：解析、生成与输出 `SCRAM-SHA-256$<迭代数>:<盐>$<StoredKey>:<ServerKey>`。
- 客户端与服务端在 PBKDF2 前对密码应用 SASLprep（RFC 4013）；不可规范化时回退原始字节，与 PostgreSQL 一致。
- `ServerExchange`：服务端三步握手；`client_first` 返回 `server-first-message`，`client_final` 验证证明并返回 `server-final-message`。
- `ClientExchange`：客户端握手；`first`、`final_message`、`verify_server_final`。
- `md5_password`：生成 PostgreSQL 旧式 `md5(md5(password || user) || salt)` 响应。

### 逻辑复制

- `ReplMsg`：`CopyBoth` 流上的 `XLogData` (`'w'`)、`PrimaryKeepalive` (`'k'`)、`StandbyStatusUpdate` (`'r'`) 与 `HotStandbyFeedback` (`'h'`)；编码时不带外层 `CopyData` 标记，`parse` 同样接收其载荷。
- `PgOutputMsg`：`Begin`、`Commit`、`Origin`、`Message ('M')`、`Type`、`Relation`、`Insert`、`Update`、`Delete`、`Truncate`，以及 v2 流式事务、v3 `BeginPrepare ('b')`/两阶段与 v4 扩展 `StreamAbort`；`Prepare` 与 `StreamPrepare` 布局一致，均以 `flag` 开头。v2 起流式事务在 `Message`/`Type`/`Relation` 标记字节之后紧跟 `xid`，并提供 `parse_in_stream`。
- `PgOutputVersion`：`V1` 至 `V4`；`StreamAbort` 在 v2/v3 只有 `xid` 与 `subxid`，v4 追加 `abort_lsn` 与 `abort_time`，编解码严格按版本选择布局。
- `TupleData`、`TupleValue`、`OldTuple`：`'n'`、`'u'`、`'t'`、`'b'` 四种列值零拷贝借用帧字节。
- `PgLsn`：`X/YYYYYYYY` 十六进制显示与解析；`PG_EPOCH_UNIX_MICRO`、`PG_EPOCH_UNIX_DAY` 给出 2000-01-01 纪元偏移。
