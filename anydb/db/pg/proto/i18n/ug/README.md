# anydb_pg_proto

ئەمەسسىز Rust تىلىدا ئەمەلگە ئاشۇرۇلغان PostgreSQL v3 لىنىيە پروتوكولى كودلاش-كود يېشىش قورالى: ئالدى ۋە ئارقا تەرەپ ئۇچۇرلىرىنى، ئىككى تەرەپلىك SCRAM-SHA-256 قوللاشىشنى، `anydb_base::Datum` بىلەن ئۆزئارا ئىشلىتىلىدىغان تېكىست ۋە ئىككىلىك فورماتلارنى، شۇنداقلا لوگىكىلىق كۆپەيتىشكە ئىشلىتىلىدىغان `CopyBoth` ۋە `pgoutput` v1–v4 كودلاش-كود يېشىش قوراللىرىنى قوللايدۇ.

ئاسىنخرون يۈرۈش مۇھىتىغا بېقىندىلىقى يوق، socket نىڭ ئىگىدارچىلىقىنى ئۆزىگە ئالمايدۇ. ئۇچۇرلار قوبۇل قىلىنغان بايتلارنى بىۋاسىتە قەرز ئالىدۇ؛ كودلاش چاقىرغۇچى ئەمەلگە ئاشۇرغان `WireBuf` غا يېزىلىدۇ، تور قاتلىمى بۇنى بىۋاسىتە توپلاپ ساقلىنىدىغان يوللاش بوفېرىغا يېزىپ، شۇ يەردىكى تۆت بايتلىق ئۇزۇنلۇق مەيدانىنى ئەسلىگە قايتۇرالايدۇ. رامكا ھاسىل قىلىش ۋە بىرلەشتۈرۈشنى تور قاتلىمى بىر تەرەپ قىلىدۇ؛ بۇ crate پەقەت ھەر بىر رامكىنىڭ بايت سانى ۋە پارامېتىر سانىنى تەكشۈرىدۇ.

كېڭەيتىلگەن سۈرۈشتۈرۈشلەر ئۈچۈن، `Parse` نىڭ پارامېتىر OID لىرى، `Bind` نىڭ پارامېتىر قىممەتلىرى ۋە فورمات كودلىرى ئادەتتىكى ئۆلچەم دائىرىسىدە ئىچكى ساقلىنىش شەكلىدە ساقلىنىدۇ (8 پارامېتىر، 2 فورمات كودى)؛ بۇ تىزىملار ھەر بىر ئۇچۇر ئۈچۈن يىغما ساقلىغۇچتا ئورۇن ئاجرىتىلمايدۇ. پەقەت ئىچكى ساقلىنىش سىغىمىدىن ئېشىپ كەتكەندىلا يىغما ساقلىغۇچتا ئورۇن ئاجرىتىلىدۇ.

قوزغىتىش باسقۇچىدا v3.0 دىن v3.2 گىچە بولغان نۇسخىلار قوللىنىلىدۇ: `CancelRequest` ۋە `BackendKeyData` نىڭ ئاچقۇچ ئۇزۇنلۇقى ئۇچۇردىكى ئۇزۇنلۇقتىن تەھلىل قىلىپ چىقىرىلىدۇ؛ v3.2 4 بايتتىن 256 بايتقىچە بولغان ئاچقۇچلارنى توشۇيالايدۇ. `PG19_PARAMETER_STATUS` دا PG 19 قوزغىتىلىپ بولغاندىن كېيىن مۇلازىمەتچىنىڭ دوكلات قىلىشى كېرەك بولغان ئۆلچەملىك پارامېتىرلار كۆرسىتىلگەن.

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
  // قوزغىتىش پارامېتىرلىرى builder دىن قەرز ئېلىنغان؛ كودلاش تاماملانغۇچە ئۇلارنىڭ ياشاش مۇددىتى ساقلىنىشى كېرەك
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ۋە Sync بىر-بىرىگە يېقىن تۇرغان ئىككى ئۇچۇر؛ تەھلىللىگۈچ ئۇلارنى بىرلا بايت كەسكىنىدىن تەرتىپ بويىچە ئايرىپ ئالىدۇ
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // كېڭەيتىلگەن پۈتۈن سانلار مۇقىم OID ۋە چوڭ ئۇچلۇق ئىككىلىك فورماتنى ئىشلىتىدۇ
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

تولۇق مىسالنى كۆرۈش ئۈچۈن `examples/wire_round_trip.rs` غا قاراڭ.

كود يېشىش نەتىجىسى كىرگۈزۈلمە بايتلارنى قەرز ئالىدۇ، شۇڭا كېيىنكى تەھلىلدىن بۇرۇن ئالدىنقى ئۇچۇر تاشلىنىشى كېرەك.

### ئىسپاتلاش

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ئىشلەپچىقىرىش مۇھىتىدا تەكشۈرگۈچ pg_authid دىن كېلىدۇ
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // مۇقىم nonce قايتا ھاسىل قىلىشقا كاپالەتلىك قىلىدۇ؛ مۇلازىمەتچى ServerExchange::random غا ئالماشتۇرالايدۇ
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

تولۇق مىسالنى كۆرۈش ئۈچۈن `examples/scram_handshake.rs` غا قاراڭ.

## API

### قوزغىتىش ۋە ئالدى تەرەپ

- `FeStartupPacket`：`StartupMessage`، `SSLRequest`، `GSSENCRequest`، `CancelRequest`؛ `CancelRequest` دىكى `secret` قەرز ئېلىنغان كەسكەن بولۇپ، ئۇزۇنلۇقى 4 بايتتىن 256 بايتقىچە چەكلەنگەن. قوزغىتىش پارامېتىرلىرى `user`، `database`، `options` ۋە `application_name` ئېرىشىش ئۇسۇللىرىنى تەمىنلەيدۇ.
- `PROTOCOL_VERSION_3`، `PROTOCOL_VERSION_3_2`：پروتوكول نۇسخا نومۇرلىرى؛ `SslRequest { direct }` بىۋاسىتە TLS ئالاقىسىنى بەلگىلەيدۇ، ئۇنىڭ بىرىنچى بايتى TLS ClientHello دۇر.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 قوزغىتىش سۆزلەش پارامېتىرلىرى.
- `StartupParamBuilder`：`name\0value` پارامېتىر جۈپلىرىنى بىرلەشتۈرىدۇ؛ `StartupParam` ئۇنىڭ بايت تەكرارلىغۇچىسىنى قەرز ئالىدۇ.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`：ئورتاق ئىشلىتىلىدىغان `p` بەلگىسىنىڭ تېكىست شەكلىدىكى/MD5 پارول ياكى SASL ئىنكاسى سۈپىتىدە تەھلىل قىلىنىشىنى بەلگىلەيدۇ.

### ئارقا تەرەپ

- `BeMessage`：بارلىق `Authentication*`، `ParameterStatus`، `BackendKeyData`، `ReadyForQuery`، `RowDescription`، `DataRow`، `CommandComplete`، `ParseComplete`، `BindComplete`، `CloseComplete`، `NoData`، `ParameterDescription`، `EmptyQueryResponse`، `NegotiateProtocolVersion`، `ErrorResponse`، `NoticeResponse`، `NotificationResponse`، `CopyInResponse`، `CopyOutResponse`، `CopyBothResponse`، `CopyData`، `CopyDone` ۋە `CopyFail` ئۇچۇرلىرىنى ئۆز ئىچىگە ئالىدۇ.
- `ErrorResponse`：تولۇق `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` مەيدانلىرى.
- `SqlState`：بەش بايتلىق SQLSTATE؛ ئادەتتىكى ئەھۋاللار مۇناسىۋەتلىك تۇراقلىق قىممەت شەكلىدە تەمىنلەنگەن؛ بۇلارغا مۇئامىلە ۋاقتى ئۆتۈپ كەتكەن `25P04`، بوش تۇرغان مۇئامىلە ۋاقتى ئۆتۈپ كەتكەن `25P03`، قۇلۇپ ئىشلىتىشكە بولمايدىغان `55P03`، بوش تۇرغان ئولتۇرۇش ۋاقتى ئۆتۈپ كەتكەن `57P05`، مۇئامىلە مەغلۇب بولغان `25P02`، قاپقان پەيدا بولغان `40P01` ۋە ئاكتىپ مۇئامىلە ئىچىدە مەنئى قىلىنغان ھەرىكەت `25001` كىرىدۇ.
- `FieldDescription`：ئىستون نامى، جەدۋەل OID سى، خاسلىق نومۇرى، تىپ OID سى، كەڭلىكى، تىپ تەڭشەكچىسى ۋە فورماتنى ئۆز ئىچىگە ئالىدۇ؛ `new_array` بىر قاتلاملىق ئۈزلۈك ئىستونىنى ھاسىل قىلىدۇ، ئەگەر ئېلېمېنت تىپىنىڭ ئۈزلۈك OID سى بولمىسا `None` قايتۇرىدۇ.

### كودلاش ۋە چەكلەش

- `WireBuf`：كودلاش نىشانى ئارايى؛ `Vec<u8>` سۈكۈتتىكى ئەمەلگە ئاشۇرۇش شەكلى؛ تور قاتلىمى بۇ ئارايىنى توپلاپ ساقلىنىدىغان يوللاش بوفېرى ئۈچۈن ئەمەلگە ئاشۇرۇپ، ئۇچۇرلارنى بىۋاسىتە بوفېرغا يازالايدۇ.
- `MAX_FRAME_LEN`：ھەر بىر رامكىنىڭ سۈكۈتتىكى ئەڭ يۇقىرى چەككىسى 64 MiB؛ بۇ چەكتىن ئېشىپ كەتكەن ئېلان قىلىنغان ئۇزۇنلۇق رەت قىلىنىدۇ.
- `MAX_UNAUTH_FRAME_LEN`：كىملىك تەكشۈرۈش تاماملانغۇچە ھەر بىر رامكىنىڭ ئەڭ يۇقىرى چەككىسى 16 KiB بولۇپ، كىملىكى تەكشۈرۈلمىگەن ئالاقىلارنىڭ بوفېر ئىشلىتىشىنى كەڭەيتىپ قويۇشىنىڭ ئالدىنى ئالىدۇ.
- `MAX_PARAM_COUNT`، `MAX_FIELD_COUNT`، `MAX_ARRAY_LEN`：پارامېتىر سانى، نەتىجە ئىستونى سانى ۋە ئۈزلۈك ئېلېمېنتى سانىنىڭ ئەڭ يۇقىرى چەكلىرى.
- `MAX_SASL_METHOD`：بىر قېتىملىق كىملىك تەكشۈرۈش ئىلتىماسىدا ئېلان قىلىنىدىغان SASL مېخانىزملىرىنىڭ ئەڭ يۇقىرى سانى.
- `MAX_STARTUP_PACKET_LEN`：قوزغىتىش باكىنىڭ ئەڭ چوڭ كۆلەمى بولۇپ، PostgreSQL نىڭ 10000 بايتلىق چەككىسىگە ماس كېلىدۇ.

### تۈر OID ۋە Datum

- `array_oid`، `element_oid`، `is_array_oid`، `type_len`：سىجىل سان ۋە ئۈزلۈك OID لىرى ئارىسىدىكى بىرلىككە كەلگەن ئەكس ئەتتۈرۈش؛ `anydb_pg_err::OidMap` ۋە `SqlType` نى بىۋاسىتە قايتا ئىشلىتىپ، تەكرار ئۈزلۈك OID جەدۋىلىنى ساقلاش ھاجەتسىز؛ `typlen` مۇقىم ئۇزۇنلۇقتىكى تىپلارنى قاپلايدۇ، `cstring` بولسا `-2`، `vector` بولسا ئۆزگىرىشچان ئۇزۇنلۇقنى كۆرسىتىدۇ.
- `DynamicOidMap`：رېپلىكاتسىيە ئېقىمىدىكى `Type ('Y')` ئاساسىدا تارقىتقۇچىدىن دىنامىك OID لارنى ئۆگىنىدۇ؛ `i8`، `u8`، `u16`، `u32`، `u64`، `i128`، `u128` ۋە `vector` نى OID ياكى تىپ ئاتى بويىچە ئىككى تەرەپلىم ئىزدەشنى قوللايدۇ.
- `encode_datum_text`، `encode_datum_binary`：پۈتۈن سانلار `itoa` ئارقىلىق، ئوتتۇرىچە كەسىرلىك سانلار `zmij` ئارقىلىق بىۋاسىتە چىقىرىش مۇقىم رەقەم ئېلىمىغا يېزىلىدۇ.
- `encode_datum_typed`：سوتقا تىپىغا ئاساسەن `inet` بىلەن `cidr` نىڭ تېكىست ئالدى قىسمى ۋە بىنار `is_cidr` بەلگىسىنى پەرقلايدۇ؛ `timestamptz` تېكىستىگە `+00` ئۆزگىرىش مىقدارىنى قوشىدۇ.
- `DecodeBuf`：تېكىست ۋە بىنار دېكودلاش؛ تېكىست ۋە بىت زەنجىرى كىرىش قىلىمىدىن ئېلىنىدۇ، ئەمما `numeric`، باشقا شەكىلدە كۆرسىتىلگەن `bytea`، `vector` ۋە بىنار `varbit` ئىچكى مۇقىم رەقەم ئېلىمىدىن ئېلىنىدۇ.
- `bool`، بارلىق پۈتۈن سان كېڭلىكلىرى، `float4`/`float8`، `text`، `bytea`، `uuid`، `timestamp`، `timestamptz`، `date`، `time`، `timetz`، `interval`، `vector`، `jsonb`، `pg_lsn`، `bit`/`varbit`، `inet`/`cidr` ۋە `numeric` نى قاپلايدۇ.
- `pg_lsn` `Uint8` گە، `varbit` تېكىست `Text` گە دېكودلىنىدۇ؛ ھەر ئىككىسىنىڭ `Datum` دا ئالاھىدىە تۈرى يوق.
- `timestamp` نىڭ `infinity` قىممىتى ۋە كۆپ ئۆلچەملىك مەڭگۈلۈكلەر `Datum` نىڭ ئىپادىلىيەلىك دائىرىسىدىن ئېشىپ كېتىدۇ؛ `Unsupported` خاتالىق قايتۇرۇلىدۇ.
- `encode_array_text`، `decode_array_text`، `encode_array_binary`، `decode_array_binary`：بىر ئۆلچەملىك مەڭگۈلۈكنىڭ تېكىست ۋە بىنار شەكلى، ھەر بىر ئېلېمېنت ئېلان قىلغان تىپىغا ئاساسەن بىر-بىردىن كودلىنىدۇ.
- `encode_record_binary`، `decode_record_binary`：ئاتسىز مۇرەككەپ تىپ `record` (OID 2249) نىڭ بىنار سوتقا تەرتىپى؛ ھەر بىر سوتقا تۈگۈنچىنىڭ مەزمۇنى ئۆز تىپىغا ئاساسەن ئەسلى شەكلىدە ساقلانغان بولىدۇ، `text[]` قاتارلىق مەڭگۈلۈكلەر ئىچىدە يۇتۇلۇشى مۇمكىن.
- `encode_record_array_binary`، `decode_record_array_binary`：`_record` مەڭگۈلۈك (OID 2287) نىڭ بىنار قайتىش يولى؛ مەڭگۈلۈك باشلىقى ۋە ھەر ئېلېمېنتنىڭ ئۇزۇنلۇقى بىر تەرەپلىم ئۈلچەملىك قۇرۇلمىلار ئارقىلىق بىرلىك پەرقلەندۈرۈلىدۇ.
- `ArrayHead`، `ArrayDimHead`، `RecordHead`، `RecordFieldHead`：چوڭ ئۇچلۇق `I32`/`U32` نى ئىشلىتىدىغان `zerocopy` بىر تەرەپلىم ئۈلچەملىك قۇرۇلمىلار؛ مەڭگۈلۈك ۋە مۇرەككەپ خاتىرىنىڭ ئالدى قىسمى ھېچ قېيىن بىت ئۆزگىرىشى ئارقىلىق قولدا بۆلۈنمەيدۇ.
- `RECORD_OID`، `RECORD_ARRAY_OID`، `UNKNOWN_OID`：`record`، `_record` ۋە `unknown` نىڭ ئۆلچەملىك OID تۇراقلىقلىرى؛ `unknown` پارامېتىر تېكىست ۋە بىنار شەكىللەردەمۇ تېكىست سۈپىتىدە باغلىنىدۇ.

### SCRAM ۋە MD5

- `ServerSecret`：`SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` نى پەرقلەندۈرۈش، ھاسىل قىلىش ۋە چىقىرىش.
- مۇئەسسىپ ۋە مۇرەككەپ تەرەپ PBKDF2 نى ئېلىپ بېرىشتىن بۇرۇن پارولغا SASLprep (RFC 4013) نى نىرملەشنى قوللىنىدۇ؛ نىرملەش مۇمكىن بولمىسا ئەسلى بىتلارغا قايتىدۇ، بۇ PostgreSQL خەرىداتى بىلەن ئۇيغۇن كېلىدۇ.
- `ServerExchange`：ئۈچ قەدەملىك مۇرەككەپ تەرەپ قول تۇتۇش؛ `client_first` `server-first-message` قايتۇرىدۇ، `client_final` ئىسپاتنى دەلىللەپ `server-final-message` قايتۇرىدۇ.
- `ClientExchange`：مۇئەسسىپ قول تۇتۇش؛ `first`، `final_message`، `verify_server_final`.
- `md5_password`：كونا PostgreSQL نىڭ `md5(md5(password || user) || salt)` جاۋابىنى ھاسىل قىلىدۇ.

### لوگىك رېپلىكاسىيە

- `ReplMsg`：`CopyBoth` ئېقىمىدىكى `XLogData` (`'w'`)، `PrimaryKeepalive` (`'k'`)، `StandbyStatusUpdate` (`'r'`) ۋە `HotStandbyFeedback` (`'h'`)؛ كودلاشتا سىرتقى `CopyData` بەلگىسى تاشلىنىدۇ، `parse` مۇ شۇ مەزمۇننى قوبۇل قىلىدۇ.
- `PgOutputMsg`：`Begin`، `Commit`، `Origin`، `Message ('M')`، `Type`، `Relation`، `Insert`، `Update`، `Delete`، `Truncate`، شۇنداقلا v2 ئېقىملىق مۇئامىلىلەر، v3 `BeginPrepare ('b')`/ئىككى باسقۇچلۇق مۇئامىلە ۋە v4 كېڭەيتىمىسى `StreamAbort`؛ `Prepare` بىلەن `StreamPrepare` ئوخشاش تۈزۈمگە ئىگە، ھەر ئىككىسى `flag` بىلەن باشلىنىدۇ. v2 دىن باشلاپ، ئېقىملىق مۇئامىلىلەردە `xid` `Message`/`Type`/`Relation` بەلگى بايىتىنىڭ دەرھال كېيىنىدە ئورنىنى ئالىدۇ، ۋە `parse_in_stream` تەمىنلىنىدۇ.
- `PgOutputVersion`：`V1` دىن `V4` قەدەر؛ `StreamAbort` v2/v3 تە `xid` ۋە `subxid` نىلا ئېلىپ مەن، v4 تە `abort_lsn` ۋە `abort_time` قوشۇلغان؛ كودلاش ۋە دېكودلاش نۇسخىغا قاتتىق ئاساسەن تۈزۈم تاللايدۇ.
- `TupleData`، `TupleValue`، `OldTuple`：تۆرت خىل سوتقا قىممەت تىپى `'n'`، `'u'`، `'t'`، `'b'` نىڭ چۈس تېمپى بىتلىرىنى نۆل كۆچۈرۈش ئارقىلىق ئېلىش.
- `PgLsn`：`X/YYYYYYYY` نىڭ 16 ئاساسلىق كۆرسىتىش ۋە پەرقلەندۈرۈش؛ `PG_EPOCH_UNIX_MICRO` ۋە `PG_EPOCH_UNIX_DAY` 2000-01-01 دەسلەكلىك نۇقتىسىغا نىسبەتەن يىرىكلىك مىقدارلىرىنى بېرىدۇ.
