# anydb_pg_proto

ຕົວເຊີດໂຄດ/ແຕກໂຄດໂປຣໂຕຄອລໄວຣ PostgreSQL v3 ທີ່ຂຽນດ້ວຍ Rust ຄົບຖ້ວນ: ແພັກເກັດດ້ານໜ້າ-ດ້ານຫຼັງ, ການຈັບມືສອງທາງ SCRAM-SHA-256, ຮູບແບບຂໍ້ຄວາມ ແລະ ໄບນາຣີທີ່ເຊື່ອມຕໍ່ກັບ `anydb_base::Datum`, ພ້ອມທັງການເຊີດໂຄດ/ແຕກໂຄດ `CopyBoth` ແລະ `pgoutput` v1–v4 ທີ່ຈຳເປັນສຳລັບການສຳເຊີງແບບໂລຈິກ.

ບໍ່ອາໄສ runtime ແບບ asynchronous ແລະ ບໍ່ຖື socket ໄວ້. ແພັກເກັດຈະຢືມບາຍຕ໌ທີ່ໄດ້ຮັບມາໃຊ້ໂດຍກົງ; ການຂຽນໂຄດຈະສົ່ງໄປຍັງ `WireBuf` ທີ່ຜູ້ເອີ້ນໃຊ້ຈັດສ້າງ, ເຊັ່ນນັ້ນຊັ້ນເຄືອຂ່າຍສາມາດຂຽນໂດຍກົງລົງໃນບລັອກສົ່ງຂໍ້ມູນທີ່ຈັດເກັບໄວ້ ແລະ ກັບຄືນເຕີມຄວາມຍາວສີ່ບາຍຕ໌ຢູ່ບ່ອນເດີມ. ການແບ່ງສ່ວນ ແລະ ການຕິດກັນຂອງແພັກເກັດຈະເປັນໜ້າທີ່ຂອງຊັ້ນເຄືອຂ່າຍ; crate ນີ້ຈະກວດສອບພຽງແຕ່ຈຳນວນບາຍຕ໌ຂອງແຕ່ລະເຟຣມ ແລະ ຈຳນວນພາຣາມິເຕີເທົ່ານັ້ນ.

OID ຂອງພາຣາມິເຕີ `Parse`, ຄ່າພາຣາມິເຕີ `Bind` ແລະ ລະຫັດຮູບແບບໃນການສື່ສານຂະຫຍາຍຈະຖືກເກັບໄວ້ໃນ inline ໂດຍກົງພາຍໃນຂະໜາດທີ່ໃຊ້ກັນທົ່ວໄປ (8 ພາຣາມິເຕີ, 2 ລະຫັດຮູບແບບ); ແຕ່ລະຂໍ້ຄວາມຈະບໍ່ຈັດສ້າງໜ່ວຍຄວາມຈຳ heap ແຍກຕ່າງຫາກສຳລັບລິສຕ໌ເຫຼົ່ານີ້; ຈະກັບໄປໃຊ້ heap ກໍຕໍ່ເມື່ອເກີນຄວາມຈຸ inline ເທົ່ານັ້ນ.

ຂັ້ນຕອນເລີ່ມຕົ້ນຮອງຮັບ v3.0 ຫາ v3.2: ຄວາມຍາວຂອງກະລຸ່ມລັບໃນ `CancelRequest` ແລະ `BackendKeyData` ຈະຖືກວິເຄາະຕາມຄວາມຍາວທີ່ໄດ້ຮັບຈາກສາຍ; v3.2 ສາມາດບັນຈຸກະລຸ່ມລັບ 4 ຫາ 256 ບາຍຕ໌. `PG19_PARAMETER_STATUS` ຈະລະບຸພາຣາມິເຕີມາດຕະຖານທີ່ຄວນສົ່ງກັບຫຼັງຈາກການເລີ່ມຕົ້ນ PG 19 ສຳເລັດ.

## ການໃຊ້ງານ

### ແພັກເກັດ ແລະ ເຟຣມ

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // ພາຣາມິເຕີເລີ່ມຕົ້ນຢືມຊີວິດຈາກ builder; ຕ້ອງຮັກສາໃຫ້ຍັງມີຢູ່ຈົນກວ່າການຂຽນໂຄດຈະສຳເລັດ
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ແລະ Sync ເປັນສອງແພັກເກັດທີ່ຢູ່ຕິດກັນ; ຕົວວິເຄາະຈະດຶງອອກມາຕາມລຳດັບຈາກບາຍຕ໌ຊຸດດຽວກັນ
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // ຈຳນວນເຕັມຈະຂະຫຍາຍໃຊ້ OID ຄົງທີ່ ແລະ ຮູບແບບໄບນາຣີ big-endian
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

ຕົວຢ່າງຄົບຖ້ວນເບິ່ງໄດ້ທີ່ `examples/wire_round_trip.rs`.

ຜົນການແຕກໂຄດຈະຢືມບາຍຕ໌ຈາກຂໍ້ມູນເຂົ້າ, ດັ່ງນັ້ນຈຶ່ງຕ້ອງລຶບແພັກເກັດກ່ອນໜ້າຈະວິເຄາະຄັ້ງຕໍ່ໄປ.

### ການຢືນຢັນຕົວຕົນ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ໃນການນຳໃຊ້ຈິງ, verifier ຈະມາຈາກ pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // nonce ຄົງທີ່ຊ່ວຍໃຫ້ສາມາດສ້າງຕົວຢ່າງຄືນໄດ້; ຝັ່ງເຊີບເວີສາມາດປ່ຽນໃຊ້ ServerExchange::random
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

ຕົວຢ່າງຄົບຖ້ວນເບິ່ງໄດ້ທີ່ `examples/scram_handshake.rs`.

## ອິນເຕີເຟດ

### ການເລີ່ມຕົ້ນ ແລະ ດ້ານໜ້າ

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` ຂອງ `CancelRequest` ເປັນ slice ທີ່ຢືມມາ ແລະ ມີຂອບເຂດຄວາມຍາວ 4 ຫາ 256 ບາຍຕ໌. ພາຣາມິເຕີເລີ່ມຕົ້ນມີ accessor ສຳລັບ `user`, `database`, `options` ແລະ `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: ເລກສະບັບໂປຣໂຕຄອລ; `SslRequest { direct }` ບອກວ່າບາຍຕ໌ຕົວທຳອິດແມ່ນ TLS ClientHello ໂດຍກົງ ແລະ ໃຊ້ການເຊື່ອມຕໍ່ TLS ໂດຍກົງ.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: ພາຣາມິເຕີສຳລັບການເຈລະຈາເລີ່ມຕົ້ນຂອງ PG 19.
- `StartupParamBuilder`: ຈັດຕໍ່ຄູ່ພາຣາມິເຕີ `name\0value`; `StartupParam` ຈະຢືມບາຍຕ໌ຂອງມັນສຳລັບການທຳການດັດ.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: ເລືອກວ່າຈະແຕກໂຄດ `p` ທີ່ແບ່ງປັນກັນເປັນລະຫັດຜ່ານຂໍ້ຄວາມທົ່ວໄປ/MD5 ຫຼື ເປັນການຕອບສະໜອງ SASL.

### ດ້ານຫຼັງ

- `BeMessage`: `Authentication*` ທັງໝົດ, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: ມີຄົບທຸກຟີລດ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE ຫ້າບາຍຕ໌; ເງື່ອນໄຂທີ່ໃຊ້ເລື້ອຍໆຈະຖືກຈັດສົ່ງໃນຮູບຂອງຄ່າຄົງທີ່ທີ່ເຊື່ອມໂຍງໄວ້; ລວມມີເວລາລໍຖ້າທຳນຽມລະເມີດ `25P04`, ເວລາລໍຖ້າທຳນຽມ idle `25P03`, ກະດານບໍ່ສາມາດໃຊ້ງານໄດ້ `55P03`, ເວລາລໍຖ້າຊ່ອງສື່ສານ idle `57P05`, ທຳນຽມທີ່ລົ້ມເຫຼວ `25P02`, deadlock `40P01` ແລະ ການຫ້າມດຳເນີນການພາຍໃນທຳນຽມທີ່ຍັງດຳເນີນຢູ່ `25001`.
- `FieldDescription`: ຊື່ຄໍລຳ, OID ຂອງຕາຕະລາງ, ໝາຍເລກສົມບັດ, OID ຂອງປະເພດ, ຄວາມກວ້າງ, ຕົວແຕ່ງປະເພດ ແລະ ຮູບແບບ; `new_array` ຈະສ້າງຄໍລຳແບບອາເຣຍໜຶ່ງມິຕິ, ແລະ ຖ້າປະເພດຂອງສະມາຊິກບໍ່ມີ OID ແບບອາເຣຍຈະສົ່ງຄືນ `None`.

### ການຂຽນໂຄດ ແລະ ຂໍ້ຈຳກັດ

- `WireBuf`: ອິນເຕີເຟດເປົ້າໝາຍສຳລັບການຂຽນໂຄດ; `Vec<u8>` ເປັນການຈັດການໂດຍປົກກະຕິ. ຊັ້ນເຄືອຂ່າຍສາມາດຈັດການມັນໃຫ້ກັບບລັອກສົ່ງຂໍ້ມູນທີ່ຈັດເກັບໄວ້, ເພື່ອໃຫ້ສາມາດຂຽນແພັກເກັດລົງໃນບລັອກສົ່ງໂດຍກົງ.
- `MAX_FRAME_LEN`: ຂອບເຂດສູງສຸດຂອງແຕ່ລະເຟຣມໂດຍປົກກະຕິແມ່ນ 64 MiB; ຄວາມຍາວທີ່ລະບຸເກີນຂອບເຂດນີ້ຈະຖືກປະຕິເສດ.
- `MAX_UNAUTH_FRAME_LEN`: ຂອບເຂດສູງສຸດຂອງແຕ່ລະເຟຣມກ່ອນການຢືນຢັນຕົວຕົນສຳເລັດແມ່ນ 16 KiB, ເພື່ອຫຼີກລ່ຽງການຂະຫຍາຍບັບເຟີສຳລັບການເຊື່ອມຕໍ່ທີ່ຍັງບໍ່ໄດ້ຢືນຢັນຕົວຕົນ.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ຂອບເຂດສູງສຸດຂອງຈຳນວນພາຣາມິເຕີ, ຄໍລຳຜົນລັບ ແລະ ສະມາຊິກອາເຣຍ.
- `MAX_SASL_METHOD`: ຂອບເຂດສູງສຸດຂອງຈຳນວນກົນໄກ SASL ທີ່ສາມາດປະກາດໃນການຢືນຢັນຕົວຕົນໜຶ່ງຄັ້ງ.
- `MAX_STARTUP_PACKET_LEN`: ຂີດຈຳນວນ byte ຂອງແປກເປີດເມນື້, ກົງກັບ 10000 byte ຂອງ PostgreSQL.

### ເຄື່ອງແບບ OID ແລະ Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ການແຍກລະຫວ່າງ OID ສະເກຣແລ່ວກັບ OID ສາມະເຕີດ້ວຍແບບດຽວກັນ, ຊຶ້ນຊ້ຳກົງໄປຈາກ `anydb_pg_err::OidMap` ແລະ `SqlType`, ບໍ່ແກ້ຕາຕະລາງ OID ສາມະເຕີຊ້ຳ; `typlen` ປົກຄຸມແບບຂະໜາດຄົງທີ່, `cstring` ເປັນ `-2`, `vector` ເປັນແບບຂະໜາດປ່ຽນ.
- `DynamicOidMap`: ຮຽນ OID ສະໄລ້ຂອງຝ່າຍຟອກແຈກຈາກ `Type ('Y')` ໃນການໄຟລ໌ຮີເຄັບ, ສອບໄຫຼສອງທາງຕາມ OID ຫຼື ເຄື່ອງແບບສຳລັບ `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ແລະ `vector`.
- `encode_datum_text`, `encode_datum_binary`: ເລກເຕັມໃຊ້ `itoa`, ເລກແຖວເປັນໃຊ້ `zmij`, ຂຽນລົງບັຟເຈີອັກອັງກິດກົງໄປ.
- `encode_datum_typed`: ຫາຍແຕກຕ່າງຕາມເຄື່ອງແບບຖັນຂອງເຕັກສ໌ໃນ `inet` ແລະ `cidr` ແລະ ແອນໄມ້ `is_cidr` ໃນໄຟນາຣີ; `timestamptz` ເຕັກສ໌ເພີ່ມການຫຼັກຂອງ `+00`.
- `DecodeBuf`: ແຍກການເພີ່ມຂອງເຕັກສ໌ ແລະ ໄຟນາຣີ; ເຕັກສ໌ ແລະ ສາຍ byte ໂອນຈາກ input, `numeric`, `bytea` ທີ່ຖືກແຍກການເພີ່ມ, `vector` ແລະ ໄຟນາຣີ `varbit` ໂອນຈາກບັຟເຈີພາຍໃນ.
- ປົກຄຸມ `bool`, ທຸກຂະໜາດເລກເຕັມ, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ແລະ `numeric`.
- `pg_lsn` ແຍກການເພີ່ມເປັນ `Uint8`, `varbit` ເຕັກສ໌ແຍກການເພີ່ມເປັນ `Text`, ທັງສອງບໍ່ມີແບບເພິ່ຍກະຕຶກໃນ `Datum`.
- `timestamp` ຂອງ `infinity` ແລະ ສາມະເຕີຫຼາຍມິຕິບໍ່ຢູ່ໃນຊ່ວງການສະແດງຂອງ `Datum`, ຜ່ອນຄືນຜິດພາດ `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ແບບເຕັກສ໌ ແລະ ໄຟນາຣີຂອງສາມະເຕີມິຕິດຽວ, ເພີ່ມແຖມແຕ່ລະອົງປະກອບຕາມເຄື່ອງແບບທີ່ໄດ້ກຳນົດ.
- `encode_record_binary`, `decode_record_binary`: ເລື່ອນສະໜາມໄຟນາຣີຂອງ `record` ສະນິດແນ່ນອນ (OID 2249), ເອກະສານຂອງສະໜາມຮັກສາຕາມເຄື່ອງແບບຂອງຕົນເອງດັ່ງເດີມ, ສາມາດເຊື່ອມຕໍ່ສາມະເຕີຕ່າງໆ ເຊັ່ນ `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: ໄຟນາຣີຂອງ `_record` ສາມະເຕີ (OID 2287) ຜ່ານທັງສອງທາງ, ຂ້າງໜ້າສາມະເຕີ ແລະ ຂະໜາດຂອງແຕ່ລະອົງປະກອບ ແຍກດ້ວຍໂຄງສ້າງຂະໜາດຄົງທີ່.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: ໂຄງສ້າງຂະໜາດຄົງທີ່ `zerocopy`, ໃຊ້ big-endian `I32`/`U32`, ການເຊື່ອມຕໍ່ຂ້າງໜ້າຂອງສາມະເຕີ ແລະ ລາຍການສະນິດ ບໍ່ແກ້ຕາມການຫຼັກຂອງ byte ດ້ວຍມືອີກຕໍ່ໄປ.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: ຕົວຄົງ OID ປົກກະຕິຂອງ `record`, `_record` ແລະ `unknown`; ລາຍການ `unknown` ລັກສະນະປະຕິບັດຕາມເຕັກສ໌ ບໍ່ວ່າເປັນແບບເຕັກສ໌ ຫຼື ໄຟນາຣີ.

### SCRAM ແລະ MD5

- `ServerSecret`: ແຍກ, ລາຍງານ ແລະ ອອກ `SCRAM-SHA-256$<ຊູກ້ຳ>:<ເຂດ>$<StoredKey>:<ServerKey>`.
- ຝ່າຍໃຊ້ງານ ແລະ ຝ່າຍເຊີບເວີ ຕື່ມ SASLprep (RFC 4013) ໃສ່ລະຫັດຜ່ານ ກ່ອນ PBKDF2; ເມື່ອບໍ່ສາມາດຕັ້ງແບບໄດ້ ເກີນກັບ byte ເດີມ, ກົງກັບ PostgreSQL.
- `ServerExchange`: ການນຳສອບສອງມືສາມຂັ້ນຂອງເຊີບເວີ; `client_first` ຜ່ອນຄືນ `server-first-message`, `client_final` ກວດສອບຜ່ານລົງ ແລະ ຜ່ອນຄືນ `server-final-message`.
- `ClientExchange`: ການນຳສອບສອງມືຂອງໃຊ້ງານ; `first`, `final_message`, `verify_server_final`.
- `md5_password`: ລາຍງານແບບເດີມຂອງ PostgreSQL `md5(md5(password || user) || salt)` ຂອງການຕອບ.

### ການເຄື່ອນໄຫວຮີເຄັບ

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ແລະ `HotStandbyFeedback` (`'h'`) ໃນໄຟລ໌ `CopyBoth`; ເມື່ອເພີ່ມແຖມ ບໍ່ແນ່ນອກກັບລາຍການ `CopyData` ທາງນອກ, `parse` ດ້ວຍຈຳນວນ byte ດຽວກັນ.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ແລະ ການເຕີມແຖມຂອງເສັ້ນທາງເຕີມແຖມຂອງ v2, v3 `BeginPrepare ('b')`/ສອງຂັ້ນ ແລະ v4 ເພີ່ມ `StreamAbort`; `Prepare` ແລະ `StreamPrepare` ມີໂຄງສ້າງຄືກັນ, ທັງສອງເລີ່ມດ້ວຍ `flag`. ຕັ້ງແຕ່ v2 ການເຕີມແຖມຂອງເສັ້ນທາງເຕີມແຖມ `xid` ຕາມຫຼັງ byte ຂອງແປກຂ້າງໃນ `Message`/`Type`/`Relation`, ແລະ ໃຫ້ `parse_in_stream`.
- `PgOutputVersion`: `V1` ຫາ `V4`; `StreamAbort` ໃນ v2/v3 ມີແຕ່ `xid` ແລະ `subxid`, v4 ເພີ່ມ `abort_lsn` ແລະ `abort_time`, ການແຍກ ແລະ ເພີ່ມແຖມ ຕາມໂຄງສ້າງຂອງເວີຊັນຢ່າງແໜ່ນແນ.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` ຄ່າຄໍລຳສີ່ປະເພດ ອ້າງໃຊ້ໄບຕ໌ຂອງຟຣຳແບບແບບ zero-copy.
- `PgLsn`: `X/YYYYYYYY` ການສະແດງຜົນແລະວິເຄາະຮູບແບບຮາດເດຊິມັດ; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` ໃຫ້ຄ່າເລື່ອນຍຸກ 2000-01-01.
