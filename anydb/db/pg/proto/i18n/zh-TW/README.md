# anydb_pg_proto

以純 Rust 實作的 PostgreSQL v3 線協議編解碼器：支援前端與後端訊息、雙向 SCRAM-SHA-256 握手、與 `anydb_base::Datum` 互操作的文字及二進位格式，以及用於邏輯複製的 `CopyBoth` 和 `pgoutput` v1–v4 編解碼器。

無異步執行階段依賴，也不持有 socket 的所有權。訊息直接借用收到的位元組；編碼時會寫入由呼叫方實作的 `WireBuf`，網路層可將其直接寫入匯集式傳送緩衝區，並原地回填四位元組長度欄位。封幀與合併由網路層處理；本 crate 僅驗證每個封幀的位元組數與參數數量。

對於擴展查詢，`Parse` 的參數 OID、`Bind` 的參數值與格式代碼會以內聯方式儲存（最多 8 個參數、2 個格式代碼）；這些清單不會針對每則訊息進行堆區配發。只有超出內聯容量時才會觸發堆區配發。

啟動階段支援 v3.0 至 v3.2：`CancelRequest` 與 `BackendKeyData` 的金鑰長度會從線上長度解析得出，v3.2 可容納 4 到 256 位元組的金鑰。`PG19_PARAMETER_STATUS` 列出 PG 19 啟動完成後伺服器應回報的標準參數。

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
  // 啟動參數借用的 builder；編碼完成前必須維持有效
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query 和 Sync 是兩則相鄰的訊息；解析器會從同一個位元組切片中依序擷取
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // 擴展整數使用固定的 OID 與大位元序二進位格式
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

請參閱 `examples/wire_round_trip.rs` 查看完整範例。

解碼結果會借用輸入的位元組，因此在下一次解析之前必須捨棄上一則訊息。

### 驗證

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // 在生產環境中，驗證器來自 pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // 固定的 nonce 可確保結果可重現；伺服器可切換為 ServerExchange::random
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

請參閱 `examples/scram_handshake.rs` 查看完整範例。

## API

### 啟動與前端

- `FeStartupPacket`：`StartupMessage`、`SSLRequest`、`GSSENCRequest`、`CancelRequest`；`CancelRequest` 中的 `secret` 為借用切片，長度限制為 4 至 256 位元組。啟動參數公開了 `user`、`database`、`options` 和 `application_name` 存取器。
- `PROTOCOL_VERSION_3`、`PROTOCOL_VERSION_3_2`：協議版本號碼；`SslRequest { direct }` 標記直接 TLS 連線，其首個位元組為 TLS ClientHello。
- `PG19_PARAMETER_STATUS`、`SERVER_VERSION`、`SERVER_VERSION_NUM`、`CLIENT_ENCODING`、`DATE_STYLE`、`TIME_ZONE`：PG 19 啟動協商參數。
- `StartupParamBuilder`：拼接 `name\0value` 參數對；`StartupParam` 會借用其位元組迭代器。
- `FeMessage`：`Query`、`Parse`、`Bind`、`Describe`、`Execute`、`Close`、`Sync`、`Flush`、`Terminate`、`CopyData`、`CopyDone`、`CopyFail`、`PasswordMessage`、`SaslInitialResponse`、`SaslResponse`。
- `AuthKind`：決定共用的 `p` 標記是解析為純文字/MD5 密碼，還是 SASL 回應。

### 後端

- `BeMessage`：包含所有 `Authentication*`、`ParameterStatus`、`BackendKeyData`、`ReadyForQuery`、`RowDescription`、`DataRow`、`CommandComplete`、`ParseComplete`、`BindComplete`、`CloseComplete`、`NoData`、`ParameterDescription`、`EmptyQueryResponse`、`NegotiateProtocolVersion`、`ErrorResponse`、`NoticeResponse`、`NotificationResponse`、`CopyInResponse`、`CopyOutResponse`、`CopyBothResponse`、`CopyData`、`CopyDone`、`CopyFail`。
- `ErrorResponse`：完整的 `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` 欄位。
- `SqlState`：五位元組 SQLSTATE；常見狀況以關聯常量的形式提供；包括事務超時 `25P04`、閒置事務超時 `25P03`、鎖定不可用 `55P03`、閒置會話超時 `57P05`、事務失敗 `25P02`、死鎖 `40P01`，以及不允許在活動事務中執行的操作 `25001`。
- `FieldDescription`：欄位名稱、表 OID、屬性編號、類型 OID、寬度、類型修飾符與格式；`new_array` 會產生一維陣列欄位，當元素類型沒有陣列 OID 時回傳 `None`。

### 編碼與限制

- `WireBuf`：編碼目標介面；`Vec<u8>` 為預設實作；網路層可為匯集式傳送緩衝區實作此介面，將訊息直接寫入緩衝區。
- `MAX_FRAME_LEN`：每個封幀預設上限為 64 MiB；宣告的長度超過此限制將會被拒絕。
- `MAX_UNAUTH_FRAME_LEN`：完成認證前每個封幀的上限為 16 KiB，用以防止未認證連線濫用緩衝區。
- `MAX_PARAM_COUNT`、`MAX_FIELD_COUNT`、`MAX_ARRAY_LEN`：參數數量、結果欄位數與陣列元素數量的上限。
- `MAX_SASL_METHOD`：單次認證請求中可宣告的 SASL 機制數量上限。
- `MAX_STARTUP_PACKET_LEN`：啟動封包的最大尺寸，與 PostgreSQL 的 10000 位元組一致。

### 類型 OID 與 Datum

- `array_oid`、`element_oid`、`is_array_oid`、`type_len`：標量與陣列 OID 之間的統一映射，直接複用 `anydb_pg_err::OidMap` 和 `SqlType`，無需維護重複的陣列 OID 表格；`typlen` 會覆蓋固定長度類型，`cstring` 為 `-2`，`vector` 為變長。
- `DynamicOidMap`：基於複製流中的 `Type ('Y')` 從發布者學習動態 OID；支援 `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128` 和 `vector` 按 OID 或型別名稱進行雙向查找。
- `encode_datum_text`、`encode_datum_binary`：整數透過 `itoa`、浮點數透過 `zmij` 直接寫入輸出緩衝區。
- `encode_datum_typed`：根據欄位型別區分 `inet` 與 `cidr` 的文本前綴及二進位 `is_cidr` 標誌；為 `timestamptz` 文本追加 `+00` 偏移量。
- `DecodeBuf`：文本與二進位解碼；文本和位元串借用自輸入，而 `numeric`、轉義的 `bytea`、`vector` 及二進位 `varbit` 借用自內部緩衝區。
- 涵蓋 `bool`、所有整數寬度、`float4`/`float8`、`text`、`bytea`、`uuid`、`timestamp`、`timestamptz`、`date`、`time`、`timetz`、`interval`、`vector`、`jsonb`、`pg_lsn`、`bit`/`varbit`、`inet`/`cidr` 及 `numeric`。
- `pg_lsn` 解碼為 `Uint8`，`varbit` 文本解碼為 `Text`；兩者在 `Datum` 中均無專屬變體。
- `timestamp` 的 `infinity` 以及多維陣列超出了 `Datum` 的可表達範圍；將回傳 `Unsupported` 錯誤。
- `encode_array_text`、`decode_array_text`、`encode_array_binary`、`decode_array_binary`：一維陣列的文本與二進位格式，按各元素宣告的型別逐一編碼。
- `encode_record_binary`、`decode_record_binary`：匿名複合型別 `record`（OID 2249）的二進位欄位序列；各欄位負載按其型別原樣保留，`text[]` 等陣列可以巢狀。
- `encode_record_array_binary`、`decode_record_array_binary`：`_record` 陣列（OID 2287）的二進位往返；陣列頭及每個元素的長度均透過固定大小結構體統一解析。
- `ArrayHead`、`ArrayDimHead`、`RecordHead`、`RecordFieldHead`：採用大端 `I32`/`U32` 的 `zerocopy` 固定大小結構體；陣列及複合記錄的前綴不再透過位元組偏移手動切片。
- `RECORD_OID`、`RECORD_ARRAY_OID`、`UNKNOWN_OID`：`record`、`_record` 和 `unknown` 的標準 OID 常數；`unknown` 參數在文本和二進位格式中均綁定為文本。

### SCRAM 與 MD5

- `ServerSecret`：解析、產生並輸出 `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`。
- 用戶端和伺服器端在執行 PBKDF2 前均對密碼應用 SASLprep（RFC 4013）正規化；若無法正規化，則回退為原始位元組，與 PostgreSQL 行為一致。
- `ServerExchange`：三步驟伺服器端握手；`client_first` 回傳 `server-first-message`，`client_final` 驗證證明並回傳 `server-final-message`。
- `ClientExchange`：客戶端的握手程序；包含 `first`、`final_message`、`verify_server_final`。
- `md5_password`：產生舊版 PostgreSQL 的 `md5(md5(password || user) || salt)` 回應。

### 邏輯複寫

- `ReplMsg`：`CopyBoth` 流上的 `XLogData`（`'w'`）、`PrimaryKeepalive`（`'k'`）、`StandbyStatusUpdate`（`'r'`）及 `HotStandbyFeedback`（`'h'`）；編碼時省略外層 `CopyData` 標記，`parse` 同樣接受該負載。
- `PgOutputMsg`：`Begin`、`Commit`、`Origin`、`Message ('M')`、`Type`、`Relation`、`Insert`、`Update`、`Delete`、`Truncate`，以及 v2 流式事務、v3 `BeginPrepare ('b')`/兩階段提交和 v4 擴充的 `StreamAbort`；`Prepare` 與 `StreamPrepare` 共享相同布局，均以 `flag` 開頭。自 v2 起，流式事務將 `xid` 緊隨 `Message`/`Type`/`Relation` 標記位元組之後，並提供 `parse_in_stream`。
- `PgOutputVersion`：`V1` 至 `V4`；`StreamAbort` 在 v2/v3 中僅攜帶 `xid` 和 `subxid`，v4 新增 `abort_lsn` 和 `abort_time`；編碼與解碼嚴格按版本選取布局。
- `TupleData`、`TupleValue`、`OldTuple`：對四種欄值型別 `'n'`、`'u'`、`'t'`、`'b'` 的幀位元組進行零拷貝借用。
- `PgLsn`：`X/YYYYYYYY` 的十六進制顯示與解析；`PG_EPOCH_UNIX_MICRO` 和 `PG_EPOCH_UNIX_DAY` 提供相對於 2000-01-01 紀元的偏移量。
