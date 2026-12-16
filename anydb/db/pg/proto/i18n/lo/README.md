# anydb_pg_proto

ໂຄເດັກ Rust ສະອາດສຳລັບໂປຣໂຕຄອນເວຍ້າວ PostgreSQL v3: ຂໍ້ຄວາມທາງ front-end ແລະ back-end, ການສະແກນ SCRAM-SHA-256 ທິວິເຫນີ, ໂຟມແບບ text ແລະ binary ທີ່ເຮັດວຽກພ້ອມກັບ `anydb_base::Datum`, ແລະ ໂຄເດັກ `CopyBoth` ແລະ `pgoutput` v1–v4 ສຳລັບການລະດຶງລັດທິ.

ບໍ່ມີການຕໍາແໜ່ງ async runtime, ບໍ່ມີການສີກອດ socket. ຂໍ້ຄວາມກຳກັບ byte ທີ່ຮັບໄປໃຊ້ໂດຍກົງ; ການໂຄດເດ໌ຂຽນລົງໃສ່ `WireBuf` ທີ່ caller ຕັ້ງຄ້າ, ເຊິ່ງ network layer ສາມາດຂຽນໄປໃສ່ pooled send buffers ແລະ ເຕີມ four-byte length ໃນຈຸດທີ່ເປັນໄດ້. Framing ແລະ coalescing ເປັນໜ້າທີ່ຂອງ network layer; crate ນີ້ມີພຽງແຕ່ກວດສອບ byte counts ຕໍ່ frame ແລະ ຈຳນວນ parameter.

ສຳລັບ extended queries, OIDs ຂອງ `Parse` parameter, ຄ່າຂອງ `Bind` parameter, ແລະ format codes ຖືກເກັບ inline ຈົນເຖິງຂະໜາດທົ່ວໄປ (8 parameters, 2 format codes); ບໍ່ມີ heap allocation ຕໍ່ message ສຳລັບ lists ເຫຼົ່ານີ້. Heap allocation ເລີ່ມເຮັດວຽກພຽງເມື່ອ inline capacity ແພ້.

ແຖວ startup ສະໜັບສະໜູງ v3.0 ຈົນເຖິງ v3.2: ຄວາມຍາວ key ສຳລັບ `CancelRequest` ແລະ `BackendKeyData` ຖືກ parse ຈາກ on-wire length, ແລະ v3.2 ສາມາດໃຊ້ key ຄວາມຍາວ 4 ຫາ 256 bytes. `PG19_PARAMETER_STATUS` ລິສະຕ standard parameters ທີ່ server ຄວນລາຍງານຫຼັງຈາກ PG 19 startup ສຳເລັດ.

## ວິທີໃຊ້

### ຂໍ້ຄວາມ ແລະ Frames

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Startup params ກຳກັບຈາກ builder; ຕ້ອງຍັງຢູ່ຈົນເຖິງ encoding ສຳເລັດ
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ແລະ Sync ເປັນຂໍ້ຄວາມຢູ່ຕິດກັນ; parser ຍ່າງຂໍ້ຄວາມເຫຼົ່ານີ້ເປັນລຳດັບຈາກ byte slice ເກົ່າ
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Extended integers ໃຊ້ OID ຕິດໝາຍ ແລະ ໂຟມ binary big-endian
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

ເບິ່ງ `examples/wire_round_trip.rs` ສຳລັບຕົວຢ່າງຄົບຖ້ວນ.

ຜົນທີ່ແຍກສະຫຼັບແມ່ນອ້າງອີງຈາກບາຍອິນພຸດ, ດັ່ງນັ້ນຕ້ອງລຶບຂໍ້ຄວາມກ່ອນໜ້ານີ້ກ່ອນວິເຄາະຄັ້ງຕໍ່ໄປ.

### ການຢືນຢັນຕົວຕົນ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ໃນການໃຊ້ງານຈິງ, ຕົວກວດສອບຈະມາຈາກ pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // ຄ່າ nonce ທີ່ກຳນົດຄົງທີ່ຊ່ວຍໃຫ້ສາມາດຜະລິດຜົນຄືນໃໝ່ໄດ້; ເຊີບເວີສາມາດປ່ຽນໄປໃຊ້ ServerExchange::random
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

ເບິ່ງ `examples/scram_handshake.rs` ສຳລັບຕົວຢ່າງຄົບຖ້ວນ.

## API

### ການເລີ່ມຕົ້ນ ແລະ ສ່ວນໜ້າ

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` ໃນ `CancelRequest` ເປັນ slice ທີ່ອ້າງອີງ ແລະ ມີຂອບເຂດຄວາມຍາວ 4 ຫາ 256 ບາຍ. ພາລາມິເຕີການເລີ່ມຕົ້ນມີຕົວເຂົ້າເຖິງ `user`, `database`, `options`, ແລະ `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: ເລກສະບັບຂອງໂປຣໂຕຄອນ; `SslRequest { direct }` ບອກເຖິງການເຊື່ອມຕໍ່ TLS ໂດຍກົງ ເຊິ່ງບາຍຕົວທຳອິດແມ່ນ TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: ພາລາມິເຕີການເຈລະຈາຕອນເລີ່ມຕົ້ນຂອງ PG 19.
- `StartupParamBuilder`: ເຊື່ອມຕໍ່ຄູ່ພາລາມິເຕີ `name\0value`; `StartupParam` ອ້າງອີງໄປຍັງຕົວເຮັດວຽກເຊື່ອມຕໍ່ບາຍຂອງມັນ.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: ເລືອກວ່າຕົວໝາຍ `p` ທີ່ແບ່ງກັນໃຊ້ຈະຖືກວິເຄາະເປັນລະຫັດຜ່ານແບບທຳມະດາ/MD5 ຫຼື ເປັນການຕອບສະໜອງ SASL.

### ສ່ວນຫຼັງ

- `BeMessage`: ທຸກ `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: ໄພ້ສຳທັງໝົດ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE ຄວາມຍາວຫ້າໄບທ; ພາວະທົ່ວໄປມີໃຫ້ໃຊ້ເປັນຄ່າຄົງທີ່ທີ່ເຊື່ອມຕໍ່ກັບກະທານ; ລວມມີເວລາສິ້ນສຸດທຸລະກຳ `25P04`, ເວລາສິ້ນສຸດບໍ່ມີກິດຈະກຳໃນທຸລະກຳ `25P03`, ບໍ່ສາມາດໃຊ້ໂລກໄດ້ `55P03`, ເວລາສິ້ນສຸດຊ່ອງໄປ-ມາບໍ່ມີກິດຈະກຳ `57P05`, ທຸລະກຳຜິດພາດ `25P02`, ຄວາມຄາດເຄີຍ `40P01`, ແລະ ການດຳເນີນການທີ່ບໍ່ອະນຸຍາດໃນທຸລະກຳທີ່ເປີດຢູ່ `25001`.
- `FieldDescription`: ຊື່ຕຳແໜງ, OID ຕາຕະລາງ, ເລກຕົວປະກອບ, OID ປະເພດ, ຄວາມກວ້າງ, ຕົວປັບປ່ຽນປະເພດ, ແລະ ຮູບແບບ; `new_array` ສ້າງຕຳແໜງຄອມບິນຂະໜາດໜຶ່ງມິຕິ, ຍ້ອນຄືນ `None` ເມື່ອປະເພດຕົວກໍ່ສ້າງບໍ່ມີ OID ຂອງຄອມບິນ.

### ການຈັດເຄື່ອນ ແລະ ຈຳກັດ

- `WireBuf`: ໜ້າຕໍ່ຕົ້ນທ້າຍຂອງການຈັດເຄື່ອນ; `Vec<u8>` ແມ່ນການປະຕິບັດຕົ້ນທ້າຍ; ຊັ້ນເນື້ອຕາສາມາດປະຕິບັດໄດ້ສຳລັບບຸເຟຣສົ່ງແບບລະບົບກູ່ ເພື່ອຂຽນເບື້ອງສົບຜົນໂດຍກົງເຂົ້າບຸເຟຣ.
- `MAX_FRAME_LEN`: ຈຳກັດຕໍ່ໆເຟມໆ ທີ່ເປັນຕົ້ນທ້າຍ 64 MiB; ຄວາມຍາວທີ່ອາໄລເຖິງຈຳກັດນີ້ຖືກປະຕິເຫດ.
- `MAX_UNAUTH_FRAME_LEN`: ຈຳກັດຕໍ່ໆເຟມໆ 16 KiB ກ່ອນການຢັ້ງຢືນຜູ້ໃຊ້ສຳເຣັດ, ປ້ອງກັນຊ່ອງໄປ-ມາທີ່ຍັງບໍ່ໄດ້ຢັ້ງຢືນຜູ້ໃຊ້ຈາກການພັດທະນາການໃຊ້ບຸເຟຣ.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ຂອບເຂດເທິງຂອງຈຳນວນພາລາມິເຕີ, ຈຳນວນຕຳແໜງຜົນ, ແລະ ຈຳນວນຕົວກໍ່ສ້າງໃນຄອມບິນ.
- `MAX_SASL_METHOD`: ຂອບເຂດເທິງຂອງຈຳນວນກະລິກກອນ SASL ທີ່ໄດ້ປາກົດໃນການຂໍຢັ້ງຢືນຜູ້ໃຊ້ດຽວ.
- `MAX_STARTUP_PACKET_LEN`: ຂະໜາດເມັດຂໍ້ມູນເປີດຕົ້ນສູງສຸດ, ຕົງກັບ 10000 ໄບທຂອງ PostgreSQL.

### OID ປະເພດ ແລະ ດາຕຳ

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ການແຍກຕ່າງທົ່ວໆ ລະຫວ່າງ OID ສະກາເລີ ແລະ ຄອມບິນ, ໃຊ້ແຖວຈາກ `anydb_pg_err::OidMap` ແລະ `SqlType` ໂດຍກົງ ໂດຍບໍ່ໄດ້ຮັກສາຕາຕະລາງ OID ຄອມບິນຊຶ່ງຊ້ອນ; `typlen` ປົກກຸ້ມປະເພດຄວາມຍາວຄົງທີ່, `cstring` ແມ່ນ `-2`, `vector` ແມ່ນປະເພດຄວາມຍາວປ່ຽນ.
- `DynamicOidMap`: ຮຽນຮູ້ OID ແບບເຄື່ອນໄຫວຈາກຜູ້ແຈ້ງ ຕາມ `Type ('Y')` ໃນຮຸ້ງຊຶ່ງທຳການລາຍງານ; ສະໜັບສະໜູນການຄົ້ນຫາທາງດ້ວຍ OID ຫຼື ຊື່ປະເພດ ສຳລັບ `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, ແລະ `vector`.
- `encode_datum_text`, `encode_datum_binary`: ຕົວເລກຖ້ວນຖືກຂຽນຜ່ານ `itoa` ແລະ ຕົວເລກທົດຜ່ານ `zmij` ໂດຍກົງໄປໃສ່ output buffer.
- `encode_datum_typed`: ປັບແຍກ prefix ຂອງ text ແລະ ໜັງສືໝາຍ `is_cidr` ຂອງ binary ລະຫວ່າງ `inet` ແລະ `cidr` ຕາມປະເພດຂອງ column; ເຕີມ offset `+00` ເຂົ້າໃນ text ຂອງ `timestamptz`.
- `DecodeBuf`: ການ decode text ແລະ binary; text ແລະ byte string ເອີ້ນໃຊ້ຈາກ input, ໃນຂະນະທີ່ `numeric`, `bytea` ທີ່ຖືກ escape, `vector`, ແລະ binary `varbit` ເອີ້ນໃຊ້ຈາກ internal buffer.
- ປົກຄຸມ `bool`, ຕຸ້ມຂອງ integer ທັງໝົດ, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, ແລະ `numeric`.
- `pg_lsn` ຖືກ decode ເປັນ `Uint8` ແລະ text ຂອງ `varbit` ຖືກ decode ເປັນ `Text`; ທັງສອງບໍ່ມີ variant ທີ່ແຍກອອກໄປໃນ `Datum`.
- `infinity` ສຳລັບ `timestamp` ແລະ ຕາລາງຫຼາຍມິຕິ ຢູ່ນອກເຂດທີ່ `Datum` ສາມາດສະແດງໄດ້; ຈະກັບຄືນ error ເປັນ `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ແບບ text ແລະ binary ສຳລັບຕາລາງມິຕິດຽວ, ທີ່ encode ຕົວປະກອບແຕ່ລະຕົວຕາມປະເພດທີ່ກຳນົດໄວ້.
- `encode_record_binary`, `decode_record_binary`: ຕາກອອກ field ເປັນ binary ສຳລັບ composite `record` ທີ່ບໍ່ມີຊື່ (OID 2249); ນິ້ຍບໍ່ຂອງ field ຖືກຮັກສາໄວ້ເປັນເດີມຕາມປະເພດຂອງມັນ, ແລະ ຕາລາງເຊັ່ນ `text[]` ສາມາດແດນຊູໄດ້.
- `encode_record_array_binary`, `decode_record_array_binary`: binary round-trip ສຳລັບຕາລາງ `_record` (OID 2287); ອາກາດຕາລາງ ແລະ ຕຸ້ມຂອງຕົວປະກອບແຕ່ລະຕົວ ຖືກ parse ວ່າງເປັນດຽວກັນຜ່ານ struct ຕຸ້ມກຳນົດ.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: struct ຕຸ້ມກຳນົດຂອງ `zerocopy` ທີ່ໃຊ້ big-endian `I32`/`U32`; ກາງຫຼັກຂອງຕາລາງ ແລະ composite record ບໍ່ໄດ້ຖືກ slice ໂດຍມືຕາມ byte offset ອີກແລ້ວ.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: ຕົວຄົງທີ່ OID ວ່າງສຳລັບ `record`, `_record`, ແລະ `unknown`; ປ່ຽນແປງ `unknown` ຖືກ bind ເປັນ text ໃນທັງແບບ text ແລະ binary.

### SCRAM ແລະ MD5

- `ServerSecret`: parse, ສ້າງ, ແລະ ອອກ `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- ທັງ client ແລະ server ຕັ້ງ SASLprep (RFC 4013) ເຂົ້າກັບ password ກ່ອນ PBKDF2; ຖ້າບໍ່ສາມາດ normalize ໄດ້, ຈະກັບໄປໃຊ້ raw bytes, ລະດັບກັບ PostgreSQL.
- `ServerExchange`: ເຂັມ handshake ທາງ server ລາຍການ 3 ຫ້າວ; `client_first` ກັບຄືນ `server-first-message`, `client_final` ກວດສອບ proof ແລະ ກັບຄືນ `server-final-message`.
- `ClientExchange`: ເຂັມ handshake ທາງ client; `first`, `final_message`, `verify_server_final`.
- `md5_password`: ຜະລິດຄຳຕອບແບບເກົ່າຂອງ PostgreSQL `md5(md5(password || user) || salt)`.

### ການແຈກຢາຍແບບ logic

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), ແລະ `HotStandbyFeedback` (`'h'`) ໃນສຳນວນ `CopyBoth`; ການເລຂາລັກຈະຖອດຕັ້ງ marker ຂອງ `CopyData` ຂ້າງນອກອອກ, ແລະ `parse` ກໍຮັບ payload ເຊັ່ນກັນ.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ກວມເອີຶ້ນ v2 streaming transactions, v3 `BeginPrepare ('b')`/two-phase, ແລະ v4-extended `StreamAbort`; `Prepare` ແລະ `StreamPrepare` ອີ່ມ layout ທຳອິດກັນ, ທັງສອງເລີ່ມດ້ວຍ `flag`. ເລີ່ມຈາກ v2 ຕໍ່ໄປ, streaming transactions ຢູ່ `xid` ຕາມທັນທີຫຼັງ byte marker ຂອງ `Message`/`Type`/`Relation`, ແລະມີ `parse_in_stream` ຖືກຈັດສັນໄວ້.
- `PgOutputVersion`: `V1` ຈົນຫາ `V4`; `StreamAbort` ບຳລຸງສະແດງພຽງ `xid` ແລະ `subxid` ໃນ v2/v3, v4 ເພີ່ມ `abort_lsn` ແລະ `abort_time`; ການເລຂາລັກ ແລະ ການຍອມຮັບຄັດແຍກ layout ຕາມ version ຢ່າງເຂັ້ມງວດ.
- `TupleData`, `TupleValue`, `OldTuple`: ການຊຳກັນ byte ຂອງ frame ໂດຍບໍ່ຕ້ອງສຳເນີ (zero-copy) ສຳລັບຊະນິດຄ່າຄຸນນະສັບ 4 ແຖວ `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: ການສະແດງ ແລະ ການວິເຄາະໃນຮູບແບບ hex ຂອງ `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` ແລະ `PG_EPOCH_UNIX_DAY` ໃຫ້ offset ຈາກ epoch 2000-01-01.
