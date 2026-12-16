# anydb_pg_proto

โคเดก Pure Rust สำหรับโปรโตคอลสาย v3 ของ PostgreSQL: ข้อความฝั่ง front-end และ back-end, handshake แบบสองทางด้วย SCRAM-SHA-256, รูปแบบ text และ binary ที่ทำงานร่วมกับ `anydb_base::Datum` ได้, รวมถึงโคเดก `CopyBoth` และ `pgoutput` v1–v4 สำหรับ logical replication

ไม่มีการพึ่งพา async runtime และไม่ครอบครอง socket ข้อความจะ borrow ไบนต์ที่รับเข้ามาโดยตรง; การ encode จะเขียนลง `WireBuf` ที่ caller กำหนดให้ ซึ่ง network layer สามารถเขียนลง pooled send buffers โดยตรงแล้วเติมค่าความยาว 4 ไบนต์ที่ตำแหน่งเดิมได้ Framing และ coalescing เป็นหน้าที่ของ network layer; crate นี้ตรวจสอบเฉพาะจำนวนไบต์ต่อเฟรมและจำนวนพารามิเตอร์

สำหรับ extended queries, OIDs ของพารามิเตอร์ใน `Parse`, ค่าพารามิเตอร์ใน `Bind`, และ format codes จะถูกเก็บแบบ inline สำหรับขนาดทั่วไป (8 พารามิเตอร์, 2 format codes); ไม่มีการจัดสรร heap ต่อข้อความสำหรับลิสต์เหล่านี้ การ จัดสรร heap จะเริ่มใช้เฉพาะเมื่อเกิน inline capacity

เฟส startup รองรับตั้งแต่ v3.0 ถึง v3.2: ความยาว key สำหรับ `CancelRequest` และ `BackendKeyData` จะถูก parse จากความยาวบนสาย และ v3.2 รองรับ key ขนาด 4 ถึง 256 ไบนต์ `PG19_PARAMETER_STATUS` เป็นรายการพารามิเตอร์มาตรฐานที่เซิร์ฟเวอร์ควรรายงานหลังการ startup ของ PG 19 เสร็จสิ้น

## วิธีใช้งาน

### ข้อความและเฟรม

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Startup params borrow จาก builder; ต้องอยู่ยาวจนกว่าการ encode จะเสร็จ
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query และ Sync เป็นข้อความสองตัวที่อยู่ติดกัน; parser จะดึงออกทีละตัวจาก byte slice เดียวกัน
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Extended integers ใช้ OID คงที่และรูปแบบ big-endian binary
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

ดู `examples/wire_round_trip.rs` สำหรับตัวอย่างฉบับเต็ม

ผลลัพธ์ที่ถอดรหัสจะอ้างอิง (borrow) จากไบต์อินพุต ดังนั้นต้องทำลายข้อความก่อนหน้าก่อนจะถอดรหัสข้อความถัดไป

### การรับรองความถูกต้อง

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ในระบบจริง ตัวตรวจสอบจะมาจาก pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // ค่า nonce คงที่ทำให้ผลลัพธ์ซ้ำได้; เซิร์ฟเวอร์สามารถเปลี่ยนไปใช้ ServerExchange::random ได้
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

ดู `examples/scram_handshake.rs` สำหรับตัวอย่างฉบับเต็ม

## API

### การเริ่มต้นและส่วนหน้า

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; ค่า `secret` ใน `CancelRequest` คือสไลซ์แบบอ้างอิง (borrowed) ที่มีขนาดจำกัด 4 ถึง 256 ไบต์ พารามิเตอร์เริ่มต้นเปิดให้ผู้ใช้งานเข้าถึง `user`, `database`, `options`, และ `application_name`
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: หมายเลขเวอร์ชันโปรโตคอล; `SslRequest { direct }` บ่งบอกการเชื่อมต่อ TLS โดยตรงซึ่งไบต์แรกคือ TLS ClientHello
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: พารามิเตอร์การเจรจาขั้นต้นของ PG 19
- `StartupParamBuilder`: ต่อพารามิเตอร์คู่ `name\0value` เข้าด้วยกัน; `StartupParam` จะอ้างอิง (borrow) ไอเทอเรเตอร์ไบต์ของมัน
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: ระบุว่าการตีความเครื่องหมาย `p` ร่วมกันว่าเป็นรหัสผ่านแบบ plain/MD5 หรือเป็นข้อความตอบกลับ SASL

### ส่วนหลัง

- `BeMessage`: ทุกประเภท ได้แก่ `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: ครบทุกฟิลด์ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE ความยาว 5 ไบต์; เงื่อนไขทั่วไปมีให้ใช้เป็น associated constants; ได้แก่ transaction timeout `25P04`, idle-in-transaction timeout `25P03`, lock ไม่พร้อมใช้งาน `55P03`, idle session timeout `57P05`, transaction ล้มเหลว `25P02`, deadlock `40P01` และ operation ที่ไม่ได้รับอนุญาตใน transaction ที่กำลังทำงาน `25001`.
- `FieldDescription`: ชื่อคอลัมน์, table OID, หมายเลข attribute, type OID, ความกว้าง, type modifier และ format; `new_array` สร้างคอลัมน์ array มิติเดียว และคืนค่า `None` เมื่อ element type ไม่มี array OID

### การเข้ารหัสและขีดจำกัด

- `WireBuf`: อินเทอร์เฟซเป้าหมายสำหรับการเข้ารหัส; `Vec<u8>` เป็น implementation ค่าเริ่มต้น; network layer สามารถ implement สำหรับ pooled send buffers เพื่อเขียนข้อความลง buffer โดยตรง
- `MAX_FRAME_LEN`: ขีดจำกัดสูงสุดต่อ frame โดยค่าเริ่มต้นคือ 64 MiB; ความยาวที่ประกาศเกินขีดจำกัดนี้จะถูกปฏิเสธ
- `MAX_UNAUTH_FRAME_LEN`: ขีดจำกัดต่อ frame ที่ 16 KiB ก่อนที่ authentication จะเสร็จสิ้น เพื่อป้องกันไม่ให้ connection ที่ยังไม่ได้ยืนยันตัวตนขยายการใช้งาน buffer
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ขีดจำกัดสูงสุดของจำนวน parameter, จำนวนคอลัมน์ผลลัพธ์ และจำนวนสมาชิก array
- `MAX_SASL_METHOD`: ขีดจำกัดสูงสุดของจำนวนกลไก SASL ที่ประกาศในคำขอ authentication ครั้งเดียว
- `MAX_STARTUP_PACKET_LEN`: ขนาด startup packet สูงสุด สอดคล้องกับ PostgreSQL ที่ 10000 ไบต์

### Type OIDs และ Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: การ map รวมระหว่าง scalar และ array OIDs โดยเรียกใช้ `anydb_pg_err::OidMap` และ `SqlType` โดยตรงโดยไม่ต้องดูแลตาราง array OID ซ้ำซ้อน; `typlen` ครอบคลุมประเภทความกว้างคงที่ `cstring` คือ `-2` และ `vector` คือความยาวไม่คงที่
- `DynamicOidMap`: เรียนรู้ dynamic OIDs จาก publisher โดยอาศัย `Type ('Y')` ใน replication stream; รองรับการค้นหาสองทิศทางตาม OID หรือชื่อ type สำหรับ `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` และ `vector`.
- `encode_datum_text`, `encode_datum_binary`: ค่าจำนวนเต็มถูกเขียนผ่าน `itoa` และค่าทศนิยมถูกเขียนผ่าน `zmij` ลงในบัฟเฟอร์ข้อมูลออกโดยตรง
- `encode_datum_typed`: แยกความแตกต่างของ text prefix และ binary flag `is_cidr` ระหว่าง `inet` กับ `cidr` ตามชนิดคอลัมน์; เพิ่มออฟเซ็ต `+00` ต่อท้ายข้อความของ `timestamptz`
- `DecodeBuf`: การถอดรหัสทั้งรูปแบบ text และ binary; text และ byte string ยืมจาก input ส่วน `numeric`, `bytea` แบบ escaped, `vector`, และ `varbit` แบบ binary ยืมจากบัฟเฟอร์ภายใน
- ครอบคลุม `bool`, ความกว้างของจำนวนเต็มทั้งหมด, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, และ `numeric`
- `pg_lsn` ถอดรหัสเป็น `Uint8` และ `varbit` แบบ text ถอดรหัสเป็น `Text`; ทั้งสองชนิดไม่มี variant โดยเฉพาะใน `Datum`
- `infinity` ของ `timestamp` และอาร์เรย์หลายมิติอยู่เกินขอบเขตที่ `Datum` สามารถแสดงได้; จะคืนค่า error ประเภท `Unsupported`
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: รูปแบบ text และ binary สำหรับอาร์เรย์หนึ่งมิติ โดยเข้ารหัสแต่ละองค์ประกอบตามชนิดที่ประกาศไว้
- `encode_record_binary`, `decode_record_binary`: ลำดับฟิลด์แบบ binary สำหรับ composite `record` ที่ไม่ระบุชื่อ (OID 2249); payload ของแต่ละฟิลด์จะเก็บตามชนิดต้นฉบับ และอาร์เรย์เช่น `text[]` สามารถถูกซ้อนได้
- `encode_record_array_binary`, `decode_record_array_binary`: การ round-trip แบบ binary สำหรับอาร์เรย์ `_record` (OID 2287); header ของอาร์เรย์และขนาดของแต่ละองค์ประกอบจะถูก parse แบบเดียวกันผ่าน struct ขนาดคงที่
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: struct ขนาดคงที่แบบ `zerocopy` ที่ใช้ big-endian `I32`/`U32`; prefix ของอาร์เรย์และ composite record ไม่ต้อง slice ด้วย byte offset แบบ دستیอีกต่อไป
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: ค่าคงที่ OID มาตรฐานสำหรับ `record`, `_record`, และ `unknown`; พารามิเตอร์ `unknown` จะถูก bind เป็น text ทั้งในรูปแบบ text และ binary

### SCRAM และ MD5

- `ServerSecret`: วิเคราะห์ สร้าง และ output `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`
- ทั้ง client และ server ใช้ SASLprep (RFC 4013) กับ password ก่อนนำไปเข้า PBKDF2; หากไม่สามารถ normalize ได้ ให้ fallback ไปที่ raw bytes ตามแนวทางของ PostgreSQL
- `ServerExchange`: handshake ฝั่ง server สามขั้นตอน; `client_first` คืนค่า `server-first-message`, `client_final` ตรวจสอบ proof แล้วคืนค่า `server-final-message`
- `ClientExchange`: handshake ฝั่ง client; `first`, `final_message`, `verify_server_final`
- `md5_password`: สร้างค่า response ของ PostgreSQL แบบ legacy `md5(md5(password || user) || salt)`.

### การทำสำเนาเชิงตรรกะ

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), และ `HotStandbyFeedback` (`'h'`) บนสตรีม `CopyBoth`; การ encode จะละเว้น marker `CopyData` ชั้นนอก และ `parse` ก็ยอมรับ payload เช่นกัน.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate` รวมถึง streaming transactions ใน v2, `BeginPrepare ('b')`/two-phase ใน v3 และ `StreamAbort` แบบขยายใน v4; `Prepare` และ `StreamPrepare` ใช้ layout เดียวกัน โดยทั้งคู่เริ่มต้นด้วย `flag`. ตั้งแต่ v2 เป็นต้นไป streaming transactions จะวาง `xid` ต่อจาก byte marker ของ `Message`/`Type`/`Relation` ทันที และมี `parse_in_stream` ให้ใช้.
- `PgOutputVersion`: ตั้งแต่ `V1` ถึง `V4`; `StreamAbort` มีเฉพาะ `xid` และ `subxid` ใน v2/v3, v4 เพิ่ม `abort_lsn` และ `abort_time`; การ encode และ decode จะเลือกใช้ layout ตาม version อย่างเคร่งครัด.
- `TupleData`, `TupleValue`, `OldTuple`: การยืม byte ของ frame แบบ zero-copy สำหรับค่าคอลัมน์ 4 ประเภท `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: การแสดงและวิเคราะห์ค่า `X/YYYYYYYY` แบบ hexadecimal; `PG_EPOCH_UNIX_MICRO` และ `PG_EPOCH_UNIX_DAY` ให้ค่า offset จาก epoch 2000-01-01.
