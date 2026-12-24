# anydb_pg_proto

codec ຂອງ PostgreSQL v3 ທີ່ປະກອບດ້ວຍ Rust ດຽວ: ຕ້ອງຕານຂໍ້ຄວາມຕາເວັນອອກແລະຕາເວັນຕົກ, ການຮ່ວມມື SCRAM-SHA-256 ທັງສອງທາງ, ແບບ text ແລະ binary ທີ່ເຮັດວຽກຮ່ວມກັບ `anydb_base::Datum`, ລວມທັງ codec ຂອງ `CopyBoth` ແລະ `pgoutput` v1–v4 ສຳລັບ logical replication.

ບໍ່ຕ້ອງຕ້ອງການ async runtime, ບໍ່ເກັບ socket ເປັນຂອງຕົນເອງ. ຂໍ້ຄວາມໃຊ້ borrow byte ຈາກ input ໂດຍກົງ; ການ encode ຂຽນສູ່ `WireBuf` ທີ່ caller ລົງທົດ, network layer ສາມາດຂຽນສູ່ send buffer ທີ່ pooled ໄດ້ໂດຍກົງ ແລະ ຕັ້ງ length field 4 byte ໃນທີ່ນັ້ນ. ການ frame ແລະ ການເກັບກຸມ ຖືກ handle ໂດຍ network layer; crate ນີ້ພຽງປະກອບວ່າ byte count ແລະ param count ໃນ frame ແຕ່ລະໂຕຖືກຕ້ອງ.

ສຳລັບ extended query, parameter OID ຂອງ `Parse`, parameter ຂໍ້ມູນ ແລະ format code ຂອງ `Bind` ຖືກເກັບໃນ inline ທີ່ common size (8 ຂໍ້ມູນ, 2 format code); ສະຖານວຽງເຫຼົ່ານີ້ບໍ່ເຮັດ heap allocation ສຳລັບຂໍ້ຄວາມແຕ່ລະໂຕ. ນຳໃຊ້ heap allocation ກໍ່ແຕ່ເມື່ອເກີນ inline capacity.

ຂັ້ນຕອນ start ຕ້ອງຕານ v3.0 ຫາ v3.2: ຄວາມຍາວຂອງ key ຂອງ `CancelRequest` ແລະ `BackendKeyData` ຖືກ parse ຈາກ length ທີ່ເຄືອຂ່າຍ, v3.2 ສາມາດມຸງ key ຕັ້ງແຕ່ 4 ຫາ 256 byte. `PG19_PARAMETER_STATUS` ລາຍເຖິງ parameter ທາງ standard ທີ່ server ຕ້ອງ report ຫຼັງ start ສຳເລັດ.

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
  // ຂໍ້ມູນ start ໃຊ້ borrow ຈາກ builder; ຕ້ອງຍັງສູງຊີວິດພຽ່ງຈົນ encode ສຳເລັດ
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ແລະ Sync ເປັນຂໍ້ຄວາມ 2 ໂຕທີ່ຢູ່ໃກ້ກັນ; parser ຕັດເອົາຈາກ byte slice ເດືອດຽວໂດຍລຳດັບ
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // extended integer ໃຊ້ fixed OID ແລະ big-endian binary format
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

ເບິ່ງ `examples/wire_round_trip.rs` ເພື່ອເຫັນ sample ທັບແບບ.

ຜົນຂອງ decode ໃຊ້ borrow ຈາກ input byte, ດັ່ງນັ້ນຕ້ອງ drop ຂໍ້ຄວາມກ່ອນໜ້າ ຕໍ່ໄປກ່ອນ parse ຂໍ້ຄວາມຕໍ່ໄປ.

### ການຢືນຢັນຕົວຕົນ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ໃນ production, validator ມາຈາກ pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // nonce ທີ່ fixed ຊ່ວຍໃຫ້ reproducibility; server ສາມາດປ່ຽນເປັນ `ServerExchange::random`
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

ເບິ່ງ `examples/scram_handshake.rs` ເພື່ອເຫັນ sample ທັບແບບ.

## API

### ການເລີ່ມຕົ້ນ ແລະ ສ່ວນໜ້າ

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` ໃນ `CancelRequest` ເປັນ borrowed slice, ຄວາມຍາວຂອບ 4 ຫາ 256 byte. ຂໍ້ມູນ start ໃຫ້ເຂົ້າເຖິງ accessors ຂອງ `user`, `database`, `options` ແລະ `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: ເລກ protocol version; `SslRequest { direct }` ສະແດງ direct TLS connection, byte ດຽວທຳອິດແມ່ນ TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: ພາລາມິເຕີການເຈລະຈາຕອນເລີ່ມຕົ້ນຂອງ PG 19.
- `StartupParamBuilder`: ລວມ `name\0value` parameter pairs; `StartupParam` ໃຊ້ borrow ຈາກ byte iterator.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: ກຳນົດວ່າ shared `p` flag ຖືກ parse ເປັນ plaintext/MD5 password ຫຼື SASL response.

### ສ່ວນຫຼັງ

- `BeMessage`: ລວມ `Authentication*` ທັງໝົດ, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: ແຜ່ນ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ທັງໝົດ.
- `SqlState`: 5-byte SQLSTATE; ເງື່ອນໄຂ common ໃຫ້ເປັນ associated constants; ລວມ transaction timeout `25P04`, idle-in-transaction timeout `25P03`, lock not available `55P03`, idle session timeout `57P05`, transaction failure `25P02`, deadlock `40P01`, ແລະ operation ທີ່ບໍ່ອະນຸຍາດໃນ transaction ທີ່ active `25001`.
- `FieldDescription`: ຊື່ column, table OID, attribute number, type OID, width, type modifier ແລະ format; `new_array` ປູງ 1-D array column, ຜູກ `None` ເມື່ອ element type ບໍ່ມີ array OID.

### ການຈັດເຄື່ອນ ແລະ ຈຳກັດ

- `WireBuf`: interface ສຳລັບ encode target; `Vec<u8>` ເປັນ default impl; network layer ສາມາດ implement interface ນີ້ສຳລັບ pooled send buffer, ຂຽນຂໍ້ຄວາມໄປສູ່ buffer ໂດຍກົງ.
- `MAX_FRAME_LEN`: frame limit ດ້ວຍ 64 MiB ໂດຍ default; declared length ທີ່ເກີນ limit ນີ້ຈະຖືກ reject.
- `MAX_UNAUTH_FRAME_LEN`: frame limit ກ່ອນ auth ສຳເລັດ 16 KiB, ປ້ອງກັນ buffer amplification ຈາກ unauthenticated connections.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: upper limits ສຳລັບ param count, result column count ແລະ array element count.
- `MAX_SASL_METHOD`: upper limit ຂອງ SASL mechanism count ທີ່ announce ໃນ single auth request.
- `MAX_STARTUP_PACKET_LEN`: max size ຂອງ startup packet, ຄອບຮູບກັບ 10000 byte ຂອງ PostgreSQL.

### OID ປະເພດ ແລະ ດາຕຳ

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: unified mapping ລະຫວ່າງ scalar ແລະ array OID, ໃຊ້ `anydb_pg_err::OidMap` ແລະ `SqlType` ໂດຍກົງ ເຊັ່ນທີ່ມີ, ບໍ່ຕ້ອງ look ຫາ array OID table ທີ່ repeat; `typlen` ປິກ fixed-length types, `cstring` ເປັນ `-2`, `vector` ເປັນ variable-length.
- `DynamicOidMap`: ຮຽນ OID ດຽງໄປມາຈາກຜູ້ແຈກຈັກ ໂດຍອີງໃສ່ `Type ('Y')` ໃນກຳລັງເຊື່ອມສຳຜັດ; ສະໜັບສຸນການຊອກຫາສອງທາງໂດຍ OID ຫຼື ຊື່ເລື່ອມດູ່ ສຳລັບ `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ແລະ `vector`.
- `encode_datum_text`, `encode_datum_binary`: ເລກເຕັມຂຽນຕົກລົງບຸຟເຣອອກຜົນທັນທີທາງຜ່ານ `itoa`, ເລກປັດສ່ວນຂຽນຕົກທາງຜ່ານ `zmij`.
- `encode_datum_typed`: ຫາຍຈາກເລື່ອມດູ່ຂອງຫົວ ເພື່ອແຍກຕົ້ນທັງຫມາດ text ຂອງ `inet` ແລະ `cidr` ແລະ ຕົວໝາຍ `is_cidr` ໃນ binary; ຕົກ `+00` ແຜ່ນໄປ `timestamptz` ໃນ text.
- `DecodeBuf`: ການກຳຈັດຄື້ນຂໍ້ມູນ text ແລະ binary; ຂໍ້ມູນ text ແລະ ເຊັກຍະຕູ້ ໃຊ້ຈາກຂໍ້ມູນຖ້ຽວ, ແຕ່ `numeric`, `bytea` ທີ່ escape, `vector` ແລະ `varbit` ໃນ binary ໃຊ້ຈາກບຸຟເຣໃນ.
- ເອົາໃນ `bool`, ຫວ່າງຂອງເລກເຕັມທັງໝົດ, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ແລະ `numeric`.
- `pg_lsn` ກຳຈັດຄື້ນເປັນ `Uint8`, `varbit` text ກຳຈັດຄື້ນເປັນ `Text`; ທັງສອງບໍ່ມີ variant ເອກະຊົນໃນ `Datum`.
- `infinity` ຂອງ `timestamp` ແລະ ຕູ້ຫຼາຍມິຕິ ຕົກໃນເຂດທີ່ `Datum` ບໍ່ສາມາດບອກໄດ້; ຈະກັກຄື້ນຜິດ `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ຮູບແບບ text ແລະ binary ຂອງຕູ້ໂຕດຽວ, ລະໂຫຍດເລື່ອມດູ່ຂອງແຕ່ລະສ່ວນຕາມເລື່ອມດູ່ທີ່ກຳນົດໄວ້.
- `encode_record_binary`, `decode_record_binary`: ຄື້ນຂອງໂຄງຂາດ binary ຂອງເລື່ອມດູ່ປະສົບທີ່ບໍ່ມີຊື່ `record` (OID 2249); ຂໍ້ມູນຂອງແຕ່ລະໂຄງຂາດຖືກຮັກສາເປັນເລື່ອມດູ່ຂອງມັນ, ຕູ້ຄື `text[]` ສາມາດແທັບໄວ້ໄດ້.
- `encode_record_array_binary`, `decode_record_array_binary`: ການກັກຄື້ນ ແລະ ກຳຈັດຄື້ນ binary ຂອງຕູ້ `_record` (OID 2287); ຕົ້ນຕູ້ ແລະ ຄວາມຍາວຂອງແຕ່ລະສ່ວນຖືກກຳຈັດຄື້ນດຶງດຣ່ວງຜ່ານໂຄງຂາດຂະໜາດກຳນົດ.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: ໂຄງຂາດຂະໜາດກຳນົດ `zerocopy` ທີ່ໃຊ້ `I32`/`U32` ທີ່ເປັນ big-endian; ຕົ້ນຕູ້ ແລະ ເລື່ອມດູ່ປະສົບບໍ່ໃຊ້ການຕັດໂດຍມືຜ່ານ byte offset ອີກ.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: ຕົວຄ່າ OID ມາດຕະຖານຂອງ `record`, `_record` ແລະ `unknown`; ຂໍ້ມູນຖ້ຽວ `unknown` ຖືກຮັບໃຈໄປເປັນ text ທັງໃນ text ແລະ binary.

### SCRAM ແລະ MD5

- `ServerSecret`: ກຳຈັດຄື້ນ, ສ້າງ ແລະ ອອກປ່້າ `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- ທັງພາກລຸກ ແລະ ພາກເຊີໄບ້ ຕ້ອງເອີ່ມໃຊ້ SASLprep (RFC 4013) ແກ້ກາງຂໍ້ມູນຫຼັງລຸກ ກ່ອນເຮັດ PBKDF2; ຖ້າກຳຈັດບໍ່ໄດ້ ຈະຢຸດໃຊ້ byte ເດີມ, ດຶງດຣ່ວງກັບພຶດຕິກຳຂອງ PostgreSQL.
- `ServerExchange`: ການນັບຊຶ່ງຜ່ານພາກເຊີໄບ້ສາມຂັ້ນ; `client_first` ກັກຄື້ນ `server-first-message`, `client_final` ກວດກາເຫມາຍໜັງ ແລະ ກັກຄື້ນ `server-final-message`.
- `ClientExchange`: ເຂັມ handshake ທາງ client; `first`, `final_message`, `verify_server_final`.
- `md5_password`: ສ້າງການຕອບ `md5(md5(password || user) || salt)` ຂອງ PostgreSQL ຄືນ.

### ການແຈກຢາຍແບບ logic

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ແລະ `HotStandbyFeedback` (`'h'`) ໃນກຳລັງ `CopyBoth`; ເວລາລະໂຫຍດ ຈະປັດປ່ອບຕົ້ນນອກ `CopyData`, `parse` ກໍຮັບໄດ້ໃນຮູບແບບນີ້.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ວ່າງວັດເກີນ v2, `BeginPrepare ('b')`/ຂັ້ນຕອນ 2 ແລະ `StreamAbort` ທີ່ຂະຫຍາຍໃນ v4; `Prepare` ແລະ `StreamPrepare` ແບບດຶງດຣ່ວງກັນ ຕ້ອງຕົ້ນດ້ວຍ `flag`. ຕັ້ງແຕ່ v2 ວ່າງວັດເກີນ ຈະໃສ່ `xid` ນຳໄປ `Message`/`Type`/`Relation` ແລະ ໃຫ້ `parse_in_stream`.
- `PgOutputVersion`: `V1` ຮອດ `V4`; `StreamAbort` ໃນ v2/v3 ພາມ `xid` ແລະ `subxid` ເທົ່ານັ້ນ, v4 ເພີ່ມ `abort_lsn` ແລະ `abort_time`; ການລະຫັດ ແລະ ການກຳຈັດລະຫັດ ແຕ່ງໃຊ້ layout ຕາມ version ໂດຍຄ່ຽງຄານ.
- `TupleData`, `TupleValue`, `OldTuple`: ກຳຈັດຄື້ນ byte ຂອງເມື່ອງຄ່າສາມລັ້ຍ `'n'`, `'u'`, `'t'`, `'b'` ໂດຍບໍ່ຕ້ອງ copy.
- `PgLsn`: ສະແດງ ແລະ ກຳຈັດຄື້ນເລກໂຊກເຊັສ `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` ແລະ `PG_EPOCH_UNIX_DAY` ໃຫ້ offset ຈາກ epoch 2000-01-01.
