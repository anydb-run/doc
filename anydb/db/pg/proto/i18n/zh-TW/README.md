# anydb_pg_proto

純 Rust 編解碼器，支援 PostgreSQL v3 線路協定：包含前端與後端訊息、雙向 SCRAM-SHA-256 握手、與 `anydb_base::Datum` 互操作的文字與二進位格式，以及用於邏輯複製的 `CopyBoth` 與 `pgoutput` v1–v4 編解碼器。

不依賴任何非同步執行時，也不擁有 socket 資源。訊息直接借用所接收的位元組；編碼寫入由呼叫端實作的 `WireBuf`，網路層可將其直接寫入集區化的傳送緩衝區，並就地把四位元組長度回填。封框與合併由網路層負責；本 crate 僅驗證每封的位元組數與參數數量。

對於延伸查詢，`Parse` 的參數 OID、`Bind` 的參數值與格式代碼均以內聯方式儲存至常見容量（8 個參數、2 個格式代碼）；這些列表不會產生逐訊息的堆疊配置。僅當內聯容量超額時才會觸發堆疊配置。

啟動階段支援 v3.0 至 v3.2：`CancelRequest` 與 `BackendKeyData` 的密鑰長度自線路上長度解析，v3.2 可承載 4 至 256 位元組的密鑰。`PG19_PARAMETER_STATUS` 列出伺服器在 PG 19 啟動完成後應回報的標準參數。

## 使用方式

### 訊息與封包

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // 啟動參數借用自 builder；必須保持存活至編碼完成
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query 與 Sync 是兩個相鄰訊息；解析器依序從同一個位元組切片中擷取
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // 延伸整數使用固定 OID 與大端二進位格式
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

完整範例請參見 `examples/wire_round_trip.rs`。

解碼結果會借用輸入位元組，因此在下一次解析前必須先釋放前一個訊息。

### 驗證

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // 在生产環境中，驗證者來自 pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // 固定的 nonce 可確保可重現性；伺服器可改用 ServerExchange::random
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

完整範例請參見 `examples/scram_handshake.rs`。

## API

### 啟動與前端

- `FeStartupPacket`：`StartupMessage`、`SSLRequest`、`GSSENCRequest`、`CancelRequest`；`CancelRequest` 中的 `secret` 為借用切片，長度限制為 4 至 256 位元組。啟動參數提供 `user`、`database`、`options` 及 `application_name` 存取器。
- `PROTOCOL_VERSION_3`、`PROTOCOL_VERSION_3_2`：協定版本編號；`SslRequest { direct }` 標記直接 TLS 連線，其中第一個位元組為 TLS ClientHello。
- `PG19_PARAMETER_STATUS`、`SERVER_VERSION`、`SERVER_VERSION_NUM`、`CLIENT_ENCODING`、`DATE_STYLE`、`TIME_ZONE`：PG 19 啟動協商參數。
- `StartupParamBuilder`：拼接 `name\0value` 參數對；`StartupParam` 借用其位元組迭代器。
- `FeMessage`：`Query`、`Parse`、`Bind`、`Describe`、`Execute`、`Close`、`Sync`、`Flush`、`Terminate`、`CopyData`、`CopyDone`、`CopyFail`、`PasswordMessage`、`SaslInitialResponse`、`SaslResponse`。
- `AuthKind`：決定共用的 `p` 標記是解析為純文字/MD5 密碼還是 SASL 回應。

### 後端

- `BeMessage`：所有 `Authentication*`、`ParameterStatus`、`BackendKeyData`、`ReadyForQuery`、`RowDescription`、`DataRow`、`CommandComplete`、`ParseComplete`、`BindComplete`、`CloseComplete`、`NoData`、`ParameterDescription`、`EmptyQueryResponse`、`NegotiateProtocolVersion`、`ErrorResponse`、`NoticeResponse`、`NotificationResponse`、`CopyInResponse`、`CopyOutResponse`、`CopyBothResponse`、`CopyData`、`CopyDone`、`CopyFail`。
- `ErrorResponse`：完整的 `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` 欄位。
- `SqlState`：五個位元的 SQLSTATE；常見條件提供為關聯常數；包含交易逾時 `25P04`、交易中閒置逾時 `25P03`、鎖定不可用 `55P03`、閒置工作階段逾時 `57P05`、交易失敗 `25P02`、死鎖 `40P01`，以及不允許在進行中交易內操作 `25001`。
- `FieldDescription`：欄位名稱、表 OID、屬性編號、類型 OID、寬度、類型修正值與格式；`new_array` 產出一維陣列欄位，當元素類型沒有陣列 OID 時回傳 `None`。

### 編碼與限制

- `WireBuf`：編碼目標介面；`Vec<u8>` 為預設實作；網路層可為快取傳送緩衝區實作此介面，將訊息直接寫入緩衝區。
- `MAX_FRAME_LEN`：預設每幀上限為 64 MiB；宣告長度超過此上限時將被拒絕。
- `MAX_UNAUTH_FRAME_LEN`：驗證完成前的每幀上限為 16 KiB，防止未驗證連線放大緩衝區使用量。
- `MAX_PARAM_COUNT`、`MAX_FIELD_COUNT`、`MAX_ARRAY_LEN`：參數數量、結果欄位數量與陣列元素數量的上限。
- `MAX_SASL_METHOD`：單一驗證請求中公開的 SASL 機制數量上限。
- `MAX_STARTUP_PACKET_LEN`：啟動封包最大尺寸，與 PostgreSQL 的 10000 位元組一致。

### 類型 OID 與 Datum

- `array_oid`、`element_oid`、`is_array_oid`、`type_len`：標量與陣列 OID 的统一映射，直接重用 `anydb_pg_err::OidMap` 與 `SqlType`，而無需維護重複的陣列 OID 表；`typlen` 涵蓋固定寬度類型，`cstring` 為 `-2`，`vector` 為可變長度。
- `DynamicOidMap`：基於複製串流中的 `Type ('Y')` 從發佈端學習動態 OID；支援依 OID 或類型名稱對 `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128` 及 `vector` 進行雙向查閱。
- `encode_datum_text`、`encode_datum_binary`：整數透過 `itoa` 寫入，浮點數透過 `zmij` 直接寫入輸出緩衝區。
- `encode_datum_typed`：根據欄位型別區分 `inet` 與 `cidr` 的文字前綴及二進位 `is_cidr` 旗標；並在 `timestamptz` 文字後附加 `+00` 位移。
- `DecodeBuf`：文字與二進位解碼；文字與位元組字串借用輸入，而 `numeric`、經轉義的 `bytea`、`vector` 與二進位 `varbit` 則借用內部緩衝區。
- 涵蓋 `bool`、所有整數寬度、`float4`/`float8`、`text`、`bytea`、`uuid`、`timestamp`、`timestamptz`、`date`、`time`、`timetz`、`interval`、`vector`、`jsonb`、`pg_lsn`、`bit`/`varbit`、`inet`/`cidr` 與 `numeric`。
- `pg_lsn` 解碼為 `Uint8`，`varbit` 文字解碼為 `Text`；兩者在 `Datum` 中皆沒有專屬變體。
- `timestamp` 的 `infinity` 與多維陣列超出 `Datum` 可表示的範圍；會回傳 `Unsupported` 錯誤。
- `encode_array_text`、`decode_array_text`、`encode_array_binary`、`decode_array_binary`：一維陣列的文字與二進位格式，依各元素的宣告型別進行編碼。
- `encode_record_binary`、`decode_record_binary`：匿名複合型別 `record`（OID 2249）的二進位欄位序列；欄位酬載依各自型別保持原樣，且 `text[]` 等陣列可巢狀。
- `encode_record_array_binary`、`decode_record_array_binary`：針對 `_record` 陣列（OID 2287）的二進制往返編解碼；陣列標頭與每個元素的長度皆透過固定大小的結構體統一解析。
- `ArrayHead`、`ArrayDimHead`、`RecordHead`、`RecordFieldHead`：使用大端序 `I32`/`U32` 的 `zerocopy` 固定大小結構體；陣列與複合記錄的前綴不再以位元組偏移量手動切分。
- `RECORD_OID`、`RECORD_ARRAY_OID`、`UNKNOWN_OID`：分別對應 `record`、`_record` 與 `unknown` 的標準 OID 常數；`unknown` 參數在文字與二進制格式中均綁定為文字。

### SCRAM 與 MD5

- `ServerSecret`：解析、產生並輸出 `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`。
- 客戶端與伺服器端在執行 PBKDF2 前皆會對密碼套用 SASLprep（RFC 4013）；若無法進行正規化，則回退至原始位元組，與 PostgreSQL 的處理方式一致。
- `ServerExchange`：伺服器端的三步驟握手程序；`client_first` 回傳 `server-first-message`，`client_final` 驗證證明後回傳 `server-final-message`。
- `ClientExchange`：客戶端的握手程序；包含 `first`、`final_message`、`verify_server_final`。
- `md5_password`：產生傳統 PostgreSQL 的 `md5(md5(password || user) || salt)` 回應。

### 邏輯複寫

- `ReplMsg`：`XLogData`（`'w'`）、`PrimaryKeepalive`（`'k'`）、`StandbyStatusUpdate`（`'r'`）與 `HotStandbyFeedback`（`'h'`），皆為 `CopyBoth` 串流上的訊息；編碼時省略外層 `CopyData` 標記，`parse` 同樣僅接收荷載。
- `PgOutputMsg`：`Begin`、`Commit`、`Origin`、`Message ('M')`、`Type`、`Relation`、`Insert`、`Update`、`Delete`、`Truncate`，以及 v2 串流交易、v3 `BeginPrepare ('b')`／兩階段與 v4 擴展的 `StreamAbort`；`Prepare` 與 `StreamPrepare` 共用相同版面結構，皆以 `flag` 開頭。自 v2 起，串流交易將 `xid` 緊接於 `Message`／`Type`／`Relation` 標記位元組之後，並提供 `parse_in_stream`。
- `PgOutputVersion`：`V1` 至 `V4`；`StreamAbort` 在 v2/v3 中僅攜帶 `xid` 與 `subxid`，v4 額外加入 `abort_lsn` 與 `abort_time`；編碼與解碼皆嚴格依版本選擇版面結構。
- `TupleData`、`TupleValue`、`OldTuple`：針對四種欄位值類型 `'n'`、`'u'`、`'t'`、`'b'` 執行零複製借用幀位元組。
- `PgLsn`：`X/YYYYYYYY` 的十六進位顯示與解析；`PG_EPOCH_UNIX_MICRO` 與 `PG_EPOCH_UNIX_DAY` 提供相對於 2000-01-01 紀元的偏移量。
