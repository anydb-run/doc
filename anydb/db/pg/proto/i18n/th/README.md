# anydb_pg_proto

ตัวเข้ารหัส-ถอดรหัสโปรโตคอลสาย PostgreSQL v3 ที่พัฒนาด้วย Rust ล้วน: รองรับข้อความฝั่ง front-end และ back-end, การจับมือ SCRAM-SHA-256 สองทาง, รูปแบบข้อความและไบนารีที่ทำงานร่วมกับ `anydb_base::Datum`, รวมถึงตัวเข้ารหัส-ถอดรหัส `CopyBoth` และ `pgoutput` v1–v4 สำหรับ logical replication

ไม่ขึ้นกับ async runtime และไม่ถือ ownership ของ socket ข้อความใช้การอ้างอิง (borrow) ไบต์ที่รับมาโดยตรง; การเข้ารหัสจะเขียนลง `WireBuf` ที่ผู้เรียกใช้กำหนด ชั้นเครือข่ายสามารถเขียนลง send buffer แบบ pool ได้โดยตรงและเติมฟิลด์ความยาว 4 ไบต์ในตำแหน่งเดิม การแบ่งเฟรมและรวมข้อความจัดการโดยชั้นเครือข่าย; crate นี้ตรวจสอบเพียงจำนวนไบต์และจำนวนพารามิเตอร์ต่อเฟรมเท่านั้น

สำหรับ extended query, OID ของพารามิเตอร์ใน `Parse`, ค่าพารามิเตอร์และ format code ใน `Bind` ถูกเก็บแบบ inline สำหรับขนาดทั่วไป (8 พารามิเตอร์, 2 format code); รายการเหล่านี้จะไม่ทำ heap allocation ต่อข้อความ Heap allocation จะเกิดขึ้นเฉพาะเมื่อเกินขีดจำกัด inline

ระยะ startup รองรับ v3.0 ถึง v3.2: ความยาว key ของ `CancelRequest` และ `BackendKeyData` ได้จากการวิเคราะห์ความยาวบนสาย v3.2 รองรับ key ขนาด 4 ถึง 256 ไบต์ `PG19_PARAMETER_STATUS` ระบุพารามิเตอร์มาตรฐานที่เซิร์ฟเวอร์ต้องรายงานหลัง startup ของ PG 19 เสร็จสมบูรณ์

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
  // พารามิเตอร์ startup ถูก borrow จาก builder ต้องคงอยู่จนกว่าการเข้ารหัสจะเสร็จ
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query และ Sync เป็นข้อความสองชุดที่อยู่ติดกัน ตัววิเคราะห์จะดึงออกจาก slice ไบต์เดียวกันแบบเรียงลำดับ
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // extended integer ใช้ OID ถาวรและรูปแบบไบนารี big-endian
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

ดู `examples/wire_round_trip.rs` สำหรับตัวอย่างเต็ม

ผลการถอดรหัสใช้การอ้างอิง (borrow) จากไบต์อินพุต ดังนั้นต้องทิ้งข้อความก่อนหน้าก่อนการวิเคราะห์ครั้งถัดไป

### การรับรองความถูกต้อง

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ในระบบจริง verifier มาจาก pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // nonce แบบคงที่ให้ผลซ้ำได้ เซิร์ฟเวอร์สามารถสลับเป็น ServerExchange::random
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

ดู `examples/scram_handshake.rs` สำหรับตัวอย่างเต็ม

## API

### การเริ่มต้นและส่วนหน้า

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` ใน `CancelRequest` เป็น borrowed slice จำกัดความยาว 4 ถึง 256 ไบต์ พารามิเตอร์ startup เปิด accessor สำหรับ `user`, `database`, `options` และ `application_name`
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: หมายเลขเวอร์ชันโปรโตคอล; `SslRequest { direct }` ระบุว่าเป็นการเชื่อมต่อ TLS โดยตรง ซึ่งไบต์แรกเป็น TLS ClientHello
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: พารามิเตอร์การเจรจาขั้นต้นของ PG 19
- `StartupParamBuilder`: ประกอบคู่พารามิเตอร์ `name\0value`; `StartupParam` ใช้การอ้างอิง (borrow) จากตัววน (iterator) ของไบต์
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: กำหนดว่าเครื่องหมาย `p` ร่วมจะถูกวิเคราะห์เป็นรหัสผ่าน plain/MD5 หรือ SASL response

### ส่วนหลัง

- `BeMessage`: รวม `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`
- `ErrorResponse`: ฟิลด์ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ครบถ้วน
- `SqlState`: SQLSTATE 5 ไบต์; เงื่อนไขที่พบบ่อยให้ในรูป associated constant; ได้แก่ transaction timeout `25P04`, idle-in-transaction timeout `25P03`, lock not available `55P03`, idle-in-session timeout `57P05`, transaction failed `25P02`, deadlock `40P01` และการดำเนินการที่ห้ามในระหว่าง active transaction `25001`
- `FieldDescription`: ชื่อคอลัมน์, table OID, attribute number, type OID, ความกว้าง, type modifier และ format; `new_array` สร้างคอลัมน์อาร์เรย์หนึ่งมิติ คืน `None` เมื่อ type ของสมาชิกไม่มี array OID

### การเข้ารหัสและขีดจำกัด

- `WireBuf`: อินเทอร์เฟซเป้าหมายของการเข้ารหัส; `Vec<u8>` เป็นค่าเริ่มต้น ชั้นเครือข่ายสามารถ implement อินเทอร์เฟซนี้เพื่อเขียนข้อความลง send buffer แบบ pool โดยตรง
- `MAX_FRAME_LEN`: ขีดจำกัดสูงสุดต่อเฟรมโดยค่าเริ่มต้น 64 MiB; หากความยาวที่ประกาศเกินขีดจำกัดนี้จะถูกปฏิเสธ
- `MAX_UNAUTH_FRAME_LEN`: ขีดจำกัดสูงสุดต่อเฟรมก่อน authentication เสร็จ 16 KiB เพื่อป้องกันไม่ให้ connection ที่ยังไม่ได้ยืนยันตัวตนขยายการใช้ buffer
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ขีดจำกัดจำนวนพารามิเตอร์, จำนวนคอลัมน์ผลลัพธ์, และจำนวนสมาชิกในอาร์เรย์
- `MAX_SASL_METHOD`: ขีดจำกัดจำนวนกลไก SASL ที่ประกาศต่อ authentication request หนึ่งครั้ง
- `MAX_STARTUP_PACKET_LEN`: ขนาดสูงสุดของ startup packet สอดคล้องกับ PostgreSQL ที่ 10000 ไบต์

### Type OIDs และ Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: การแมปแบบรวมระหว่าง scalar และ array OID ใช้ `anydb_pg_err::OidMap` และ `SqlType` โดยตรง ไม่จำเป็นต้องดูแลตาราง array OID แบบซ้ำ; `typlen` ครอบคลุมแบบ fixed-length, `cstring` มีค่า `-2`, `vector` เป็นแบบ variable-length
- `DynamicOidMap`: เรียนรู้ OID แบบไดนามิกจากผู้เผยแพร่ผ่าน `Type ('Y')` ในสตรีมรีพลิกเคชัน; รองรับ `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` และ `vector` สำหรับค้นหาแบบสองทิศทางด้วย OID หรือชื่อประเภท
- `encode_datum_text`, `encode_datum_binary`: ตัวเลขเต็มเขียนลงบัฟเฟอร์เอาต์พุตโดยตรงผ่าน `itoa` ตัวเลขทศนิยมผ่าน `zmij`
- `encode_datum_typed`: แยกแยะคำหน้าแบบข้อความของ `inet` กับ `cidr` และแฟลก `is_cidr` แบบไบนารีตามประเภทคอลัมน์; เพิ่มออฟเซต `+00` ต่อท้ายข้อความ `timestamptz`
- `DecodeBuf`: การถอดรหัสข้อความและไบนารี; ตัวอักษรและสตริงไบต์ถูกยืมจากอินพุต ส่วน `numeric`, `bytea` ที่ถูก escape, `vector` และ `varbit` แบบไบนารีถูกยืมจากบัฟเฟอร์ภายใน
- ครอบคลุม `bool`, ความกว้างตัวเต็มทั้งหมด, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` และ `numeric`
- `pg_lsn` ถอดรหัสเป็น `Uint8`, ข้อความ `varbit` ถอดรหัสเป็น `Text`; ทั้งสองไม่มีตัวแปรเฉพาะใน `Datum`
- `infinity` ของ `timestamp` และอาร์เรย์หลายมิติเกินขอบเขตที่ `Datum` จะแสดงได้; จะคืนค่า `Unsupported` error
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: รูปแบบข้อความและไบนารีของอาร์เรย์หนึ่งมิติ, เข้ารหัสแต่ละองค์ประกอบตามประเภทที่ประกาศไว้
- `encode_record_binary`, `decode_record_binary`: ลำดับฟิลด์ไบนารีของคอมโพสิตชนิดไม่ระบุชื่อ `record` (OID 2249); เพย์โหลดของฟิลด์แต่ละตัวถูกเก็บตามประเภทของมัน อาร์เรย์อย่าง `text[]` สามารถวางซ้อนได้
- `encode_record_array_binary`, `decode_record_array_binary`: การวนรอบแบบไบนารีของอาร์เรย์ `_record` (OID 2287); หัวอาร์เรย์และความยาวของแต่ละองค์ประกอบถูกวิเคราะห์ด้วยโครงสร้างขนาดคงที่
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: โครงสร้างขนาดคงที่แบบ `zerocopy` ใช้ `I32`/`U32` แบบ big-endian; คำนำหน้าของอาร์เรย์และคอมโพสิตเรคคอร์ดไม่ถูกตัดด้วยไบต์ออฟเซตแบบมืออีกต่อไป
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: ค่าคงที่ OID มาตรฐานสำหรับ `record`, `_record` และ `unknown`; พารามิเตอร์ `unknown` ถูกจับคู่เป็นข้อความในทั้งรูปแบบข้อความและไบนารี

### SCRAM และ MD5

- `ServerSecret`: วิเคราะห์ สร้าง และส่งออก `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`
- ทั้งไคลเอนต์และเซิร์ฟเวอร์ใช้ SASLprep (RFC 4013) ทำนอร์มไลซ์รหัสผ่านก่อนดำเนินการ PBKDF2; หากไม่สามารถนอร์มไลซ์ได้ จะกลับไปใช้ไบต์เดิม ตามพฤติกรรมของ PostgreSQL
- `ServerExchange`: การจับมือสามขั้นตอนฝั่งเซิร์ฟเวอร์; `client_first` คืนค่า `server-first-message`, `client_final` ยืนยันหลักฐานและคืนค่า `server-final-message`
- `ClientExchange`: handshake ฝั่ง client; `first`, `final_message`, `verify_server_final`
- `md5_password`: สร้างการตอบสนอง `md5(md5(password || user) || salt)` ของ PostgreSQL รุ่นเก่า

### การทำสำเนาเชิงตรรกะ

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) และ `HotStandbyFeedback` (`'h'`) บนสตรีม `CopyBoth`; การเข้ารหัสละเว้นมาร์กเกอร์ `CopyData` ชั้นนอก, `parse` ก็ยอมรับเพย์โหลดนี้ด้วย
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, รวมถึงทรานแซกชันแบบสตรีมมิง v2, `BeginPrepare ('b')`/สองเฟสคอมมิต v3 และ `StreamAbort` ที่ขยายใน v4; `Prepare` และ `StreamPrepare` ใช้เลย์เอาต์เดียวกัน ทั้งสองขึ้นต้นด้วย `flag` ตั้งแต่ v2 ทรานแซกชันแบบสตรีมมิงวาง `xid` ติดกับมาร์กเกอร์ไบต์ `Message`/`Type`/`Relation` และให้มี `parse_in_stream`
- `PgOutputVersion`: `V1` ถึง `V4`; `StreamAbort` ใน v2/v3 มีเฉพาะ `xid` และ `subxid`, v4 เพิ่ม `abort_lsn` และ `abort_time`; การเข้ารหัสและถอดรหัสเลือกเลย์เอาต์ตามเวอร์ชันอย่างเคร่งครัด
- `TupleData`, `TupleValue`, `OldTuple`: การยืมแบบ zero-copy ของเฟรมไบต์สำหรับประเภทค่าคอลัมน์ทั้งสี่ `'n'`, `'u'`, `'t'`, `'b'`
- `PgLsn`: การแสดงและวิเคราะห์ฐานสิบหกของ `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` และ `PG_EPOCH_UNIX_DAY` ให้ออฟเซตสัมพัทธ์จากจุดเริ่ม 2000-01-01
