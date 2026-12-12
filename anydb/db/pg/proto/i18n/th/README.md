# anydb_pg_proto

ตัวเข้ารหัส/ถอดรหัสโปรโตคอลลวด PostgreSQL v3 ที่เขียนด้วย Rust ล้วน: แพ็กเก็ตฝั่งไคลเอนต์และเซิร์ฟเวอร์, การจับมือสองทิศทางแบบ SCRAM-SHA-256, รูปแบบข้อความและไบนารีที่เชื่อมต่อกับ `anydb_base::Datum` รวมถึงการเข้ารหัส/ถอดรหัส `CopyBoth` และ `pgoutput` v1–v4 ที่จำเป็นสำหรับการสำเนาเชิงตรรกะ

ไม่พึ่งพา runtime แบบ asynchrone และไม่ได้ถือครอง socket แพ็กเก็ตจะยืมไบต์ที่ได้รับมาโดยตรง ส่วนการเข้ารหัสจะเขียนลงใน `WireBuf` ที่ผู้เรียกใช้กำหนด, ชั้นเครือข่ายสามารถเขียนลงบล็อกส่งข้อมูลแบบ pooled ได้โดยตรงและเขียนคืนความยาวสี่ไบต์ ณ ตำแหน่งเดิม การตัดแบ่งเฟรมและแพ็กเก็ตติดกันเป็นหน้าที่ของชั้นเครือข่าย crate นี้ตรวจสอบเพียงจำนวนไบต์ต่อเฟรมและจำนวนพารามิเตอร์เท่านั้น

สำหรับคำสั่งขยาย OID ของพารามิเตอร์ใน `Parse` ค่าพารามิเตอร์และรหัสรูปแบบใน `Bind` จะถูกเก็บแบบ inline โดยตรงในขนาดที่ใช้บ่อย (พารามิเตอร์ 8 ตัวและรหัสรูปแบบ 2 ตัว) โดยแต่ละข้อความจะไม่จัดสรรหน่วยความจำ heap แยกสำหรับรายการเหล่านี้ และจะกลับไปใช้ heap ก็ต่อเมื่อเกินความจุ inline เท่านั้น

ขั้นตอนนี้รองรับ v3.0 ถึง v3.2: ความยาวคีย์ของ `CancelRequest` และ `BackendKeyData` จะถูกวิเคราะห์ตามความยาวที่ระบุในสายสัญญาณ โดย v3.2 สามารถพกคีย์ขนาด 4 ถึง 256 ไบต์ได้ `PG19_PARAMETER_STATUS` ระบุพารามิเตอร์มาตรฐานที่ควรส่งกลับเมื่อ PG 19 เริ่มทำงานเสร็จ

## การใช้งาน

### แพ็กเก็ตและเฟรม

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // พารามิเตอร์เริ่มต้นยืม builder ต้องให้ builder อยู่รอดจนกว่าการเข้ารหัสจะเสร็จ
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query และ Sync เป็นแพ็กเก็ตสองตัวที่อยู่ติดกัน ตัวแยกส่วนจะดึงจากชุดไบต์เดียวกันตามลำดับ
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // จำนวนเต็มขยายใช้ OID คงที่และรูปแบบไบนารีแบบ big-endian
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

ดูตัวอย่างฉบับเต็มได้ที่ `examples/wire_round_trip.rs`

ผลการถอดรหัสนั้นยืมไบต์จากอินพุต ดังนั้นต้องทำลายแพ็กเก็ตก่อนหน้าก่อนจะแยกส่วนครั้งถัดไป

### การยืนยันตัวตน

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ในการใช้งานจริง verifier จะมาจาก pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // ใช้ nonce คงที่เพื่อให้ทำซ้ำได้ง่าย; ฝั่งเซิร์ฟเวอร์สามารถเปลี่ยนไปใช้ ServerExchange::random ได้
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

ดูตัวอย่างฉบับเต็มได้ที่ `examples/scram_handshake.rs`

## อินเทอร์เฟซ

### การเริ่มต้นและฝั่งไคลเอนต์

- `FeStartupPacket`: ประกอบด้วย `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` ของ `CancelRequest` เป็น slice แบบยืม ความยาวจำกัดที่ 4 ถึง 256 ไบต์ พารามิเตอร์เริ่มต้นมี accessor สำหรับ `user`, `database`, `options`, `application_name`
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: หมายเลขเวอร์ชันโปรโตคอล; `SslRequest { direct }` ระบุการเชื่อมต่อ TLS โดยตรงที่ไบต์แรกคือ TLS ClientHello
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: พารามิเตอร์เจรจาเริ่มต้นของ PG 19
- `StartupParamBuilder`: ประกอบคู่พารามิเตอร์ `name\0value`; `StartupParam` ยืมไบต์เพื่อวนซ้ำ
- `FeMessage`: ประกอบด้วย `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`
- `AuthKind`: เลือกว่าจะแยกส่วนแท็ก `p` ที่แชร์ตามรหัสผ่านแบบ plain/MD5 หรือตามการตอบกลับของ SASL

### ฝั่งเซิร์ฟเวอร์

- `BeMessage`: `Authentication*` ทุกตัว, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`
- `ErrorResponse`: ครบทุกฟิลด์ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`
- `SqlState`: SQLSTATE ห้าไบต์ โดยเงื่อนไขที่ใช้บ่อยมีอยู่ในรูปค่าคงที่ที่เกี่ยวข้อง; ครอบคลุมหมดเวลาธุรกรรม `25P04`, หมดเวลาธุรกรรมว่าง `25P03`, ล็อกไม่พร้อมใช้ `55P03`, หมดเวลาเซสชันว่าง `57P05`, ธุรกรรมล้มเหลว `25P02`, deadlock `40P01` และปฏิบัติการที่ไม่ได้รับอนุญาตภายในธุรกรรม `25001`
- `FieldDescription`: ชื่อคอลัมน์, OID ตาราง, หมายเลขแอตทริบิวต์, OID ประเภท, ความกว้าง, ตัวปรับประเภท และรูปแบบ; `new_array` สร้างคอลัมน์อาร์เรย์หนึ่งมิติ และคืน `None` หากประเภทสมาชิกไม่มี OID ของอาร์เรย์

### การเข้ารหัสและข้อจำกัด

- `WireBuf`: อินเทอร์เฟซเป้าหมายการเข้ารหัส โดย `Vec<u8>` เป็นค่าเริ่มต้น; ชั้นเครือข่ายสามารถนำไปใช้กับบล็อกส่งข้อมูลแบบ pooled เพื่อเขียนแพ็กเก็ตลงบล็อกส่งได้โดยตรง
- `MAX_FRAME_LEN`: ขีดจำกัดเฟรมเดียวโดยค่าเริ่มต้น 64 MiB; หากความยาวที่ระบุเกินขีดจำกัดจะปฏิเสธ
- `MAX_UNAUTH_FRAME_LEN`: ขีดจำกัดเฟรมเดียวก่อนยืนยันตัวตนเสร็จ 16 KiB เพื่อไม่ให้การเชื่อมต่อที่ยังไม่ยืนยันตัวตนขยายบัฟเฟอร์
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ขีดจำกัดจำนวนพารามิเตอร์ คอลัมน์ผลลัพธ์ และสมาชิกอาร์เรย์
- `MAX_SASL_METHOD`: ขีดจำกัดจำนวนกลไก SASL ที่ประกาศในการร้องขอการยืนยันตัวตนครั้งเดียว
- `MAX_STARTUP_PACKET_LEN`：ขีดจำกัดขนาดสูงสุดของแพ็กเกจเริ่มต้น สอดคล้องกับ 10000 ไบต์ของ PostgreSQL。

### ประเภท OID และ Datum

- `array_oid`、`element_oid`、`is_array_oid`、`type_len`：การแมปแบบรวมศูนย์ระหว่าง OID สเกลาร์และ OID แบบอาร์เรย์ โดยนำ `anydb_pg_err::OidMap` และ `SqlType` กลับมาใช้ใหม่โดยตรง ไม่ต้องรักษาตาราง OID แบบอาร์เรย์ที่ซ้ำซ้อนไว้；`typlen` ครอบคลุมประเภทความกว้างคงที่，`cstring` คือ `-2` และ `vector` เป็นแบบความยาวแปรผัน。
- `DynamicOidMap`：เรียนรู้ OID แบบไดนามิกของฝั่งผู้เผยแพร่จาก `Type ('Y')` ในสตรีมการคัดลอก และค้นหาแบบสองทิศทางตาม OID หรือชื่อประเภทสำหรับ `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128` และ `vector`。
- `encode_datum_text`、`encode_datum_binary`：จำนวนเต็มใช้ `itoa` และจำนวนทศนิยมใช้ `zmij` เขียนลงบัฟเฟอร์เอาต์พุตโดยตรง。
- `encode_datum_typed`：แยกแยะคำนำหน้าข้อความและแฟล็ก `is_cidr` ในรูปแบบไบนารีสำหรับ `inet` และ `cidr` ตามประเภทของคอลัมน์；`timestamptz` ในรูปแบบข้อความจะเพิ่มออฟเซ็ต `+00`。
- `DecodeBuf`：การถอดรหัสรูปแบบข้อความและไบนารี；ข้อความและสตริงไบต์จะยืมข้อมูลจากอินพุต ส่วน `numeric`、`bytea` ที่ผ่านการ escape、`vector` และ `varbit` แบบไบนารีจะยืมบัฟเฟอร์ภายใน。
- ครอบคลุม `bool`、ความกว้างจำนวนเต็มทั้งหมด、`float4`/`float8`、`text`、`bytea`、`uuid`、`timestamp`、`timestamptz`、`date`、`time`、`timetz`、`interval`、`vector`、`jsonb`、`pg_lsn`、`bit`/`varbit`、`inet`/`cidr` และ `numeric`。
- `pg_lsn` ถอดรหัสเป็น `Uint8` ส่วน `varbit` ในรูปแบบข้อความถอดรหัสเป็น `Text` โดยทั้งสองประเภทไม่มีรูปแบบแยกต่างหากใน `Datum`。
- `infinity` ของ `timestamp` และอาร์เรย์หลายมิติอยู่นอกขอบเขตที่ `Datum` รองรับ จึงคืนค่าข้อผิดพลาด `Unsupported`。
- `encode_array_text`、`decode_array_text`、`encode_array_binary`、`decode_array_binary`：รูปแบบข้อความและไบนารีสำหรับอาร์เรย์หนึ่งมิติ โดยเข้ารหัสทีละสมาชิกตามประเภทที่ประกาศไว้。
- `encode_record_binary`、`decode_record_binary`：ลำดับฟิลด์แบบไบนารีสำหรับ `record` คอมโพสิตแบบไม่ระบุชื่อ (OID 2249) โดยข้อมูลของแต่ละฟิลด์ถูกรักษาไว้ตามประเภทเดิม และสามารถซ้อนอาร์เรย์อย่าง `text[]` ได้。
- `encode_record_array_binary`、`decode_record_array_binary`：การแปลงไปกลับแบบไบนารีสำหรับอาร์เรย์ `_record` (OID 2287) โดยส่วนหัวของอาร์เรย์และความยาวของแต่ละสมาชิกถูกวิเคราะห์ด้วยโครงสร้างความยาวคงที่แบบเดียวกัน。
- `ArrayHead`、`ArrayDimHead`、`RecordHead`、`RecordFieldHead`：โครงสร้างความยาวคงที่แบบ `zerocopy` ที่ใช้ `I32`/`U32` แบบ big-endian ทำให้ส่วนหัวของอาร์เรย์และเรคคอร์ดคอมโพสิตไม่ต้องหั่นตามออฟเซ็ตไบต์ด้วยตนเองอีกต่อไป。
- `RECORD_OID`、`RECORD_ARRAY_OID`、`UNKNOWN_OID`：ค่าคงที่ OID มาตรฐานสำหรับ `record`、`_record` และ `unknown`；พารามิเตอร์ `unknown` จะถูกผูกเป็นข้อความทั้งในรูปแบบข้อความและไบนารี。

### SCRAM และ MD5

- `ServerSecret`：วิเคราะห์ สร้าง และแสดงผล `SCRAM-SHA-256$<จำนวนรอบ>:<เกลือ>$<StoredKey>:<ServerKey>`。
- ไคลเอนต์และเซิร์ฟเวอร์จะใช้ SASLprep (RFC 4013) กับรหัสผ่านก่อนทำ PBKDF2；หากไม่สามารถปรับให้เป็นมาตรฐานได้จะกลับไปใช้ไบต์ดั้งเดิม ซึ่งสอดคล้องกับ PostgreSQL。
- `ServerExchange`：การจับมือสามขั้นตอนของเซิร์ฟเวอร์；`client_first` จะคืนค่า `server-first-message` ส่วน `client_final` จะตรวจสอบการพิสูจน์และคืนค่า `server-final-message`。
- `ClientExchange`：การจับมือของไคลเอนต์；`first`、`final_message`、`verify_server_final`。
- `md5_password`：สร้างการตอบสนองรูปแบบเก่าของ PostgreSQL คือ `md5(md5(password || user) || salt)`。

### การคัดลอกเชิงตรรกะ

- `ReplMsg`：`XLogData` (`'w'`)、`PrimaryKeepalive` (`'k'`)、`StandbyStatusUpdate` (`'r'`) และ `HotStandbyFeedback` (`'h'`) บนสตรีม `CopyBoth`；ตอนเข้ารหัสจะไม่มีแท็ก `CopyData` ครอบอยู่ และ `parse` ก็รับเพียงส่วนข้อมูลเช่นกัน。
- `PgOutputMsg`：`Begin`、`Commit`、`Origin`、`Message ('M')`、`Type`、`Relation`、`Insert`、`Update`、`Delete`、`Truncate` รวมถึงธุรกรรมแบบสตรีมของ v2、`BeginPrepare ('b')`/การเตรียมสองขั้นตอนของ v3 และ `StreamAbort` ส่วนขยายของ v4；`Prepare` และ `StreamPrepare` มีโครงสร้างเหมือนกัน โดยเริ่มต้นด้วย `flag` ทั้งคู่ ตั้งแต่ v2 เป็นต้นไป ธุรกรรมแบบสตรีมจะตามมาด้วย `xid` ทันทีหลังจากไบต์แท็ก `Message`/`Type`/`Relation` และมี `parse_in_stream` ให้ใช้งาน。
- `PgOutputVersion`：`V1` ถึง `V4`；`StreamAbort` ใน v2/v3 มีเพียง `xid` และ `subxid` ส่วน v4 จะเพิ่ม `abort_lsn` และ `abort_time` เข้ามา การเข้ารหัสและถอดรหัสจะเลือกโครงสร้างตามเวอร์ชันอย่างเคร่งครัด。
- `TupleData`、`TupleValue`、`OldTuple`：ค่าคอลัมน์สี่ประเภท `'n'`、`'u'`、`'t'`、`'b'` ใช้การยืมไบต์เฟรมแบบ zero-copy。
- `PgLsn`：การแสดงผลและวิเคราะห์รูปแบบเลขฐานสิบหก `X/YYYYYYYY`；`PG_EPOCH_UNIX_MICRO`、`PG_EPOCH_UNIX_DAY` ระบุค่าออฟเซ็ตยุค 2000-01-01。
