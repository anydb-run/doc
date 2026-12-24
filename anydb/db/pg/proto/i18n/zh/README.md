# anydb_pg_proto

纯 Rust 实现的 PostgreSQL v3 线协议编解码器：支持前端与后端消息、双向 SCRAM-SHA-256 握手、与 `anydb_base::Datum` 互操作的文本及二进制格式，以及用于逻辑复制的 `CopyBoth` 和 `pgoutput` v1–v4 编解码器。

无异步运行时依赖，不持有 socket 所有权。消息直接借用接收到的字节；编码写入调用方实现的 `WireBuf`，网络层可将其直接写入池化发送缓冲区并原地回填四字节长度字段。帧化与合并由网络层处理；本 crate 仅校验每帧的字节数与参数数量。

对于扩展查询，`Parse` 的参数 OID、`Bind` 的参数值及格式代码按常见尺寸以内联方式存储（8 个参数、2 个格式代码）；这些列表不会为每条消息进行堆分配。仅当超出内联容量时才触发堆分配。

启动阶段支持 v3.0 至 v3.2：`CancelRequest` 与 `BackendKeyData` 的密钥长度从线上长度解析得出，v3.2 可承载 4 到 256 字节的密钥。`PG19_PARAMETER_STATUS` 列出了 PG 19 启动完成后服务器应报告的标准参数。

## 用法

### 消息与帧

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // 启动参数借用自 builder；在编码完成前必须保持存活
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query 和 Sync 是两条相邻消息；解析器从同一字节切片中顺序提取
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // 扩展整数使用固定 OID 和大端二进制格式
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

请参阅 `examples/wire_round_trip.rs` 查看完整示例。

解码结果借用自输入字节，因此在下一次解析之前必须丢弃前一条消息。

### 认证

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // 在生产环境中，验证器来自 pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // 固定的 nonce 保证可复现性；服务器可切换为 ServerExchange::random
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

请参阅 `examples/scram_handshake.rs` 查看完整示例。

## 接口

### 启动与前端

- `FeStartupPacket`：`StartupMessage`、`SSLRequest`、`GSSENCRequest`、`CancelRequest`；`CancelRequest` 中的 `secret` 为借用切片，长度限制为 4 至 256 字节。启动参数暴露了 `user`、`database`、`options` 和 `application_name` 访问器。
- `PROTOCOL_VERSION_3`、`PROTOCOL_VERSION_3_2`：协议版本号；`SslRequest { direct }` 标记直接 TLS 连接，其首字节为 TLS ClientHello。
- `PG19_PARAMETER_STATUS`、`SERVER_VERSION`、`SERVER_VERSION_NUM`、`CLIENT_ENCODING`、`DATE_STYLE`、`TIME_ZONE`：PG 19 启动协商参数。
- `StartupParamBuilder`：拼接 `name\0value` 参数对；`StartupParam` 借用其字节迭代器。
- `FeMessage`：`Query`、`Parse`、`Bind`、`Describe`、`Execute`、`Close`、`Sync`、`Flush`、`Terminate`、`CopyData`、`CopyDone`、`CopyFail`、`PasswordMessage`、`SaslInitialResponse`、`SaslResponse`。
- `AuthKind`：决定共享的 `p` 标记是解析为明文/MD5 密码还是 SASL 响应。

### 后端

- `BeMessage`：包含所有 `Authentication*`、`ParameterStatus`、`BackendKeyData`、`ReadyForQuery`、`RowDescription`、`DataRow`、`CommandComplete`、`ParseComplete`、`BindComplete`、`CloseComplete`、`NoData`、`ParameterDescription`、`EmptyQueryResponse`、`NegotiateProtocolVersion`、`ErrorResponse`、`NoticeResponse`、`NotificationResponse`、`CopyInResponse`、`CopyOutResponse`、`CopyBothResponse`、`CopyData`、`CopyDone`、`CopyFail`。
- `ErrorResponse`：完整的 `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` 字段。
- `SqlState`：五字节 SQLSTATE；常见条件以关联常量形式提供；包括事务超时 `25P04`、空闲事务超时 `25P03`、锁不可用 `55P03`、空闲会话超时 `57P05`、事务失败 `25P02`、死锁 `40P01`，以及活跃事务中禁止的操作 `25001`。
- `FieldDescription`：列名、表 OID、属性编号、类型 OID、宽度、类型修饰符和格式；`new_array` 生成一维数组列，当元素类型没有数组 OID 时返回 `None`。

### 编码与限制

- `WireBuf`：编码目标接口；`Vec<u8>` 为默认实现；网络层可为池化发送缓冲区实现该接口，将消息直接写入缓冲区。
- `MAX_FRAME_LEN`：每帧默认上限 64 MiB；声明长度超过此限制将被拒绝。
- `MAX_UNAUTH_FRAME_LEN`：认证完成前的每帧上限 16 KiB，防止未认证连接放大缓冲区使用。
- `MAX_PARAM_COUNT`、`MAX_FIELD_COUNT`、`MAX_ARRAY_LEN`：参数数量、结果列数和数组元素数量的上限。
- `MAX_SASL_METHOD`：单次认证请求中通告的 SASL 机制数量上限。
- `MAX_STARTUP_PACKET_LEN`：启动包最大尺寸，与 PostgreSQL 的 10000 字节一致。

### 类型标识与数据值

二进制字段的文本模式使用 [pg_bytea](https://crates.io/crates/pg_bytea)。普通输入借用原字节，转义输入复用解码缓冲区。二进制模式直接传递原字节。

二进制十进制数使用 [pg_numeric_wire](https://crates.io/crates/pg_numeric_wire)。常用数值直接传递整数系数和标度，大数保留十进制精度。若显示标度以外还有非零数字，解码会报错。列长度、数据库类型转换和协议错误由本库处理。

- 固定类型的 OID、反向查询、数组 OID 和列宽直接调用 `anydb_base::OidMap` 的 `oid`、`from_oid`、`array_oid` 和 `type_len`。`OidMap::element_type` 返回数组元素类型，包含匿名复合类型数组 `_record`。
- `DynamicOidMap` 从复制流的 `Type` 消息学习发布端的扩展类型，也可按名称查询 OID。同一 OID 从数组改为标量后，旧的元素类型随即失效。
- `encode_datum_text`、`encode_datum_binary`：整数通过 `itoa`、浮点数通过 `zmij` 直接写入输出缓冲区。
- `encode_datum_typed`：根据列类型区分 `inet` 与 `cidr` 的文本前缀及二进制 `is_cidr` 标志；为 `timestamptz` 文本追加 `+00` 偏移量。
- `DecodeBuf`：文本与二进制解码；文本和字节串借用自输入，而 `numeric`、转义的 `bytea`、`vector` 及二进制 `varbit` 借用自内部缓冲区。
- 涵盖 `bool`、所有整数宽度、`float4`/`float8`、`text`、`bytea`、`uuid`、`timestamp`、`timestamptz`、`date`、`time`、`timetz`、`interval`、`vector`、`jsonb`、`pg_lsn`、`bit`/`varbit`、`inet`/`cidr` 及 `numeric`。
- `pg_lsn` 解码为 `Uint8`，`varbit` 文本解码为 `Text`；两者在 `Datum` 中均无专属变体。
- `timestamp` 的 `infinity` 以及多维数组超出了 `Datum` 的可表达范围；将返回 `Unsupported` 错误。
- `encode_array_text`、`decode_array_text`、`encode_array_binary`、`decode_array_binary`：一维数组的文本与二进制格式，按各元素声明的类型逐一编码。
- `encode_record_binary`、`decode_record_binary`：匿名复合类型 `record`（OID 2249）的二进制字段序列；各字段载荷按其类型原样保留，`text[]` 等数组可以嵌套。
- `encode_record_array_binary`、`decode_record_array_binary`：`_record` 数组（OID 2287）的二进制往返；数组头及每个元素的长度均通过固定大小结构体统一解析。
- `ArrayHead`、`ArrayDimHead`、`RecordHead`、`RecordFieldHead`：采用大端 `I32`/`U32` 的 `zerocopy` 固定大小结构体；数组及复合记录的前缀不再通过字节偏移手动切片。
- `RECORD_OID`、`RECORD_ARRAY_OID`、`UNKNOWN_OID`：`record`、`_record` 和 `unknown` 的标准 OID 常量；`unknown` 参数在文本和二进制格式中均绑定为文本。

### SCRAM 与 MD5

- `ServerSecret`：解析、生成并输出 `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`。
- 客户端和服务端在执行 PBKDF2 前均对密码应用 SASLprep（RFC 4013）归一化；若无法归一化，则回退为原始字节，与 PostgreSQL 行为一致。
- `ServerExchange`：三步服务端握手；`client_first` 返回 `server-first-message`，`client_final` 验证证明并返回 `server-final-message`。
- `ClientExchange`：客户端握手；`first`、`final_message`、`verify_server_final`。
- `md5_password`：生成旧版 PostgreSQL 的 `md5(md5(password || user) || salt)` 响应。

### 逻辑复制

- `ReplMsg`：`CopyBoth` 流上的 `XLogData`（`'w'`）、`PrimaryKeepalive`（`'k'`）、`StandbyStatusUpdate`（`'r'`）及 `HotStandbyFeedback`（`'h'`）；编码时省略外层 `CopyData` 标记，`parse` 同样接受该载荷。
- `PgOutputMsg`：`Begin`、`Commit`、`Origin`、`Message ('M')`、`Type`、`Relation`、`Insert`、`Update`、`Delete`、`Truncate`，以及 v2 流式事务、v3 `BeginPrepare ('b')`/两阶段提交和 v4 扩展的 `StreamAbort`；`Prepare` 与 `StreamPrepare` 共享相同布局，均以 `flag` 开头。自 v2 起，流式事务将 `xid` 紧随 `Message`/`Type`/`Relation` 标记字节之后，并提供 `parse_in_stream`。
- `PgOutputVersion`：`V1` 至 `V4`；`StreamAbort` 在 v2/v3 中仅携带 `xid` 和 `subxid`，v4 新增 `abort_lsn` 和 `abort_time`；编码与解码严格按版本选取布局。
- `TupleData`、`TupleValue`、`OldTuple`：对四种列值类型 `'n'`、`'u'`、`'t'`、`'b'` 的帧字节进行零拷贝借用。
- `PgLsn`：`X/YYYYYYYY` 的十六进制显示与解析；`PG_EPOCH_UNIX_MICRO` 和 `PG_EPOCH_UNIX_DAY` 提供相对于 2000-01-01 纪元的偏移量。
