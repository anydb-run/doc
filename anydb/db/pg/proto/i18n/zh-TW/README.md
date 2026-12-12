# anydb_pg_proto

PostgreSQL v3 線協議的純 Rust 編解碼器：前後端封包、SCRAM-SHA-256 雙向握手、對接 `anydb_base::Datum` 的文本與二進位格式，以及邏輯複製所需的 `CopyBoth` 與 `pgoutput` v1–v4 編解碼。

不依賴非同步執行時，不持有 socket。封包直接借用收到的位元組；編碼寫入由呼叫方實作的 `WireBuf`，網路層可直接寫入池化傳送區塊，並在原位回填四位元組長度。分片與粘包由網路層負責，本 crate 只校驗單幀位元組數與參數數量。

擴展查詢的 `Parse` 參數 OID、`Bind` 參數值與格式碼在常見規模內直接內聯存放（8 個參數、2 個格式碼），每則訊息不為這些清單單獨配置堆記憶體；超出內聯容量時才回退到堆。

啟動階段支援 v3.0 至 v3.2：`CancelRequest` 與 `BackendKeyData` 的金鑰長度按線上長度解析，v3.2 可攜帶 4 至 256 位元組金鑰。`PG19_PARAMETER_STATUS` 提供 PG 19 啟動完成後應回傳的標準參數。

## 使用

### 封包與幀

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // 啟動參數借用 builder，編碼完成前需保持存活
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // 查詢與 Sync 是相鄰的兩個封包，解析器從同一段位元組依次取出
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // 擴展整數使用固定 OID 與大端二進位格式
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

完整範例見 `examples/wire_round_trip.rs`。

解碼結果借用輸入位元組，因此要在下一次解析前捨棄上一則封包。

### 認證

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // 實際部署時 verifier 來自 pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // 固定 nonce 便於重現；伺服器端可改用 ServerExchange::random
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

完整範例見 `examples/scram_handshake.rs`。

## 介面

### 啟動與前端

- `FeStartupPacket`：`StartupMessage`、`SSLRequest`、`GSSENCRequest`、`CancelRequest`；`CancelRequest` 的 `secret` 為借用切片，長度限制為 4 至 256 位元組。啟動參數提供 `user`、`database`、`options`、`application_name` 存取器。
- `PROTOCOL_VERSION_3`、`PROTOCOL_VERSION_3_2`：協定版本號；`SslRequest { direct }` 標記首位元組即為 TLS ClientHello 的直接 TLS 連線。
- `PG19_PARAMETER_STATUS`、`SERVER_VERSION`、`SERVER_VERSION_NUM`、`CLIENT_ENCODING`、`DATE_STYLE`、`TIME_ZONE`：PG 19 啟動協商參數。
- `StartupParamBuilder`：拼接 `name\0value` 參數對；`StartupParam` 借用其位元組迭代。
- `FeMessage`：`Query`、`Parse`、`Bind`、`Describe`、`Execute`、`Close`、`Sync`、`Flush`、`Terminate`、`CopyData`、`CopyDone`、`CopyFail`、`PasswordMessage`、`SaslInitialResponse`、`SaslResponse`。
- `AuthKind`：選擇共享的 `p` 標記，按明文/MD5 密碼或 SASL 回應解析。

### 後端

- `BeMessage`：全部 `Authentication*`、`ParameterStatus`、`BackendKeyData`、`ReadyForQuery`、`RowDescription`、`DataRow`、`CommandComplete`、`ParseComplete`、`BindComplete`、`CloseComplete`、`NoData`、`ParameterDescription`、`EmptyQueryResponse`、`NegotiateProtocolVersion`、`ErrorResponse`、`NoticeResponse`、`NotificationResponse`、`CopyInResponse`、`CopyOutResponse`、`CopyBothResponse`、`CopyData`、`CopyDone`、`CopyFail`。
- `ErrorResponse`：完整 `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` 欄位。
- `SqlState`：五位元組 SQLSTATE，常用條件以關聯常數提供；包含事務超時 `25P04`、閒置事務超時 `25P03`、鎖定不可用 `55P03`、閒置會話超時 `57P05`、失敗事務 `25P02`、死鎖 `40P01` 與活動事務內禁用操作 `25001`。
- `FieldDescription`：欄名、表 OID、屬性號、類型 OID、寬度、類型修飾與格式；`new_array` 產生一維陣列欄，元素類型沒有陣列 OID 時回傳 `None`。

### 編碼與限制

- `WireBuf`：編碼目標介面，`Vec<u8>` 是預設實作；網路層可為池化傳送區塊實作它，從而直接把封包寫入傳送區塊。
- `MAX_FRAME_LEN`：預設單幀上限 64 MiB；宣告的長度超過上限即拒絕。
- `MAX_UNAUTH_FRAME_LEN`：認證完成前的單幀上限 16 KiB，避免未認證連線放大緩衝區。
- `MAX_PARAM_COUNT`、`MAX_FIELD_COUNT`、`MAX_ARRAY_LEN`：參數、結果欄與陣列元素計數上限。
- `MAX_SASL_METHOD`：一次認證請求中通告的 SASL 機制數量上限。
- `MAX_STARTUP_PACKET_LEN`：啟動封包上限，與 PostgreSQL 的 10000 位元組一致。

### 類型 OID 與 Datum

- `array_oid`、`element_oid`、`is_array_oid`、`type_len`：標量 OID 與陣列 OID 的統一映射，直接複用 `anydb_pg_err::OidMap` 與 `SqlType`，不維護重複的陣列 OID 表；`typlen` 涵蓋固定寬度類型，`cstring` 為 `-2`，`vector` 為變長。
- `DynamicOidMap`：依複製流中的 `Type ('Y')` 學習發布端的動態 OID，並可透過 OID 或類型名稱雙向查詢 `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128` 與 `vector`。
- `encode_datum_text`、`encode_datum_binary`：整數使用 `itoa`、浮點數使用 `zmij` 直接寫入輸出緩衝區。
- `encode_datum_typed`：依欄位類型區分 `inet` 與 `cidr` 的文本字首與二進位 `is_cidr` 標誌；`timestamptz` 文本會追加 `+00` 偏移。
- `DecodeBuf`：處理文本與二進位解碼；文本與位元組字串借用輸入，`numeric`、經轉義的 `bytea`、`vector` 與二進位 `varbit` 則借用內部緩衝。
- 涵蓋 `bool`、所有整數寬度、`float4`/`float8`、`text`、`bytea`、`uuid`、`timestamp`、`timestamptz`、`date`、`time`、`timetz`、`interval`、`vector`、`jsonb`、`pg_lsn`、`bit`/`varbit`、`inet`/`cidr` 與 `numeric`。
- `pg_lsn` 解碼為 `Uint8`，`varbit` 文本解碼為 `Text`，兩者在 `Datum` 中沒有獨立變體。
- `timestamp` 的 `infinity` 與多維陣列不在 `Datum` 的表達範圍內，會回傳 `Unsupported` 錯誤。
- `encode_array_text`、`decode_array_text`、`encode_array_binary`、`decode_array_binary`：一維陣列的文本與二進位格式，逐元素依宣告類型編碼。
- `encode_record_binary`、`decode_record_binary`：匿名複合 `record`（OID 2249）的二進位欄位序列，欄位載荷依各自類型原樣保留，可巢狀 `text[]` 等陣列。
- `encode_record_array_binary`、`decode_record_array_binary`：`_record` 陣列（OID 2287）的二進位往返格式，陣列標頭與每個元素的長度一律由定長結構解析。
- `ArrayHead`、`ArrayDimHead`、`RecordHead`、`RecordFieldHead`：`zerocopy` 定長結構，使用大端序 `I32`/`U32`，陣列與複合記錄的前綴不再以手動方式依位元組偏移切片。
- `RECORD_OID`、`RECORD_ARRAY_OID`、`UNKNOWN_OID`：`record`、`_record` 與 `unknown` 的標準 OID 常量；`unknown` 參數在文本與二進位格式下皆依文本綁定。

### SCRAM 與 MD5

- `ServerSecret`：解析、產生與輸出 `SCRAM-SHA-256$<迭代次數>:<鹽值>$<StoredKey>:<ServerKey>`。
- 客戶端與伺服器端在 PBKDF2 之前會對密碼套用 SASLprep（RFC 4013）；無法正規化時則回退至原始位元組，與 PostgreSQL 一致。
- `ServerExchange`：伺服器端三步握手；`client_first` 回傳 `server-first-message`，`client_final` 驗證證明並回傳 `server-final-message`。
- `ClientExchange`：客戶端握手；`first`、`final_message`、`verify_server_final`。
- `md5_password`：產生 PostgreSQL 舊式 `md5(md5(password || user) || salt)` 回應。

### 邏輯複製

- `ReplMsg`：`CopyBoth` 流上的 `XLogData` (`'w'`)、`PrimaryKeepalive` (`'k'`)、`StandbyStatusUpdate` (`'r'`) 與 `HotStandbyFeedback` (`'h'`)；編碼時不帶外層的 `CopyData` 標記，`parse` 同樣只接收其載荷。
- `PgOutputMsg`：`Begin`、`Commit`、`Origin`、`Message ('M')`、`Type`、`Relation`、`Insert`、`Update`、`Delete`、`Truncate`，以及 v2 流式交易、v3 `BeginPrepare ('b')`/兩階段與 v4 擴充的 `StreamAbort`；`Prepare` 與 `StreamPrepare` 佈局一致，均以 `flag` 開頭。自 v2 起，流式交易在 `Message`/`Type`/`Relation` 標記位元組之後緊接 `xid`，並提供 `parse_in_stream`。
- `PgOutputVersion`：`V1` 至 `V4`；`StreamAbort` 在 v2/v3 只有 `xid` 與 `subxid`，v4 則追加 `abort_lsn` 與 `abort_time`，編解碼嚴格依版本選擇對應佈局。
- `TupleData`、`TupleValue`、`OldTuple`：`'n'`、`'u'`、`'t'`、`'b'` 四種欄值以零複製方式借用幀位元組。
- `PgLsn`：`X/YYYYYYYY` 的十六進位顯示與解析；`PG_EPOCH_UNIX_MICRO`、`PG_EPOCH_UNIX_DAY` 提供 2000-01-01 紀元的偏移量。
