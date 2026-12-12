# anydb_pg_proto

PostgreSQL v3 سىزىق پروتوكولى ئۈچۈن ساپ Rust كودلاش-كود يېشىش ماتورى: ئالدى-ئارقا تەرەپ ئۇچۇرلىرى، SCRAM-SHA-256 قوش تەرەپلىك قول تۇتۇش، `anydb_base::Datum` بىلەن ماسلاشقان تېكىست ۋە ئىككىلىك فورماتلار، شۇنداقلا لوگىكىلىق كۆچۈرۈشكە كېرەكلىك `CopyBoth` ۋە `pgoutput` v1–v4 نىڭ كودلاش-كود يېشىشى.

ئاسىنخرون يۈرۈش مۇھىتىغا تايانمايدۇ، socket ساقلىمايدۇ. ئۇچۇرلار قوبۇل قىلىنغان بايتلارنى بىۋاسىتە قەرز ئالىدۇ؛ كودلاش نەتىجىسى چاقىرغۇچى ئەمەلگە ئاشۇرغان `WireBuf` غا يېزىلىدۇ، تور قاتلىمى بولسا ئۇنى بىۋاسىتە پۇللۇق يوللانما بۆلەكلىرىگە يېزىپ، شۇ ئورنىدا تۆت بايتلىق ئۇزۇنلۇقنى تولدۇرالايدۇ. پارچىلاش ۋە باغلىنىپ قالغان بايتلارنى تور قاتلىمى باشقۇرىدۇ، بۇ crate پەقەت بىر رامكىدىكى بايت سانى ۋە پارامېتىر سانىنى تەكشۈرىدۇ.

كېڭەيتىلگەن سۈرۈشتۈرۈشنىڭ `Parse` پارامېتىر OID لىرى، `Bind` پارامېتىر قىممەتلىرى ۋە فورمات كودلىرى ئادەتتىكى مىقياس ئىچىدە بىۋاسىتە ئىچكى ساقلىغۇچقا يەرلەشتۈرۈلىدۇ (8 پارامېتىر، 2 فورمات كودى)، ھەر بىر ئۇچۇر بۇ تىزىملار ئۈچۈن ئايرىم يىغما ئىچكى ساقلىغۇچ ئاجرىتىپ بەرمەيدۇ؛ پەقەت ئىچكى ساقلىغۇچ سىغىمىدىن ئېشىپ كەتكەندىلا يىغما ئىچكى ساقلىغۇچقا قايتىدۇ.

قوزغىتىش باسقۇچىدا v3.0 دىن v3.2 گىچە بولغان نۇسخىلار قوللىنىلىدۇ: `CancelRequest` ۋە `BackendKeyData` نىڭ ئاچقۇچ ئۇزۇنلۇقى ئەمەلىي تور ئۇزۇنلۇقى بويىچە يېشىلىدۇ، v3.2 بولسا 4 دىن 256 بايتقىچە بولغان ئاچقۇچنى توشۇيالايدۇ. `PG19_PARAMETER_STATUS` PG 19 قوزغىتىش پۈتكەندىن كېيىن قايتۇرۇلۇشى كېرەك بولغان ئۆلچەملىك پارامېتىرلارنى بېرىدۇ.

## ئىشلىتىش

### ئۇچۇر ۋە رامكا

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // قوزغىتىش پارامېتىرلىرى builder دىن قەرز ئالىدۇ، كودلاش پۈتمىگۈچە ئۇلارنى ساقلاپ تۇرۇش كېرەك
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // سۈرۈشتۈرۈش ۋە Sync قوش يېنىدىكى ئىككى ئۇچۇر بولۇپ، يېشىشچى ئۇلارنى بىرلا بايت ئۈزۈندىن ئارقا-ئارقىدىن ئالىدۇ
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

تولۇق مىسالنى `examples/wire_round_trip.rs` دىن كۆرۈڭ.

كود يېشىش نەتىجىسى كىرگۈزۈلمە بايتلارنى قەرز ئالىدۇ، شۇڭا كېيىنكى قېتىم يېشىشتىن بۇرۇن ئالدىنقى ئۇچۇرنى تاشلىۋېتىش كېرەك.

### كىملىك تەكشۈرۈش

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ئەمەلىي ئورۇنلاشتۇرۇشتا verifier `pg_authid` دىن كېلىدۇ
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // مۇقىم nonce قايتا ھاسىل قىلىشنى ئاسانلاشتۇرىدۇ؛ مۇلازىمەتچى تەرەپ ئۇنى `ServerExchange::random` بىلەن ئالماشتۇرالايدۇ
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

تولۇق مىسالنى `examples/scram_handshake.rs` دىن كۆرۈڭ.

## ئارايۈز

### قوزغىتىش ۋە ئالدى تەرەپ

- `FeStartupPacket`: `StartupMessage`、`SSLRequest`、`GSSENCRequest`、`CancelRequest`؛ `CancelRequest` نىڭ `secret` قىسمى قەرز ئېلىنغان كېسىك بولۇپ، ئۇزۇنلۇقى 4 دىن 256 بايتقىچە چەكلەنگەن. قوزغىتىش پارامېتىرلىرى `user`、`database`、`options`、`application_name` ئېرىشىش ئۇسۇللىرىنى تەمىنلەيدۇ.
- `PROTOCOL_VERSION_3`、`PROTOCOL_VERSION_3_2`: پروتوكول نۇسخا نومۇرلىرى؛ `SslRequest { direct }` بىرىنچى بايتتىنلا TLS ClientHello باشلىنىدىغان بىۋاسىتە TLS ئۇلىنىشىنى بەلگىلەيدۇ.
- `PG19_PARAMETER_STATUS`、`SERVER_VERSION`、`SERVER_VERSION_NUM`、`CLIENT_ENCODING`、`DATE_STYLE`、`TIME_ZONE`: PG 19 قوزغىتىش سۆزلەش پارامېتىرلىرى.
- `StartupParamBuilder`: `name\0value` پارامېتىر جۈپلىرىنى بىرلەشتۈرىدۇ؛ `StartupParam` ئۇنىڭ بايت تەكرارلىغۇچىسىدىن قەرز ئالىدۇ.
- `FeMessage`: `Query`、`Parse`、`Bind`、`Describe`、`Execute`、`Close`、`Sync`、`Flush`、`Terminate`、`CopyData`、`CopyDone`、`CopyFail`、`PasswordMessage`、`SaslInitialResponse`、`SaslResponse`.
- `AuthKind`: ئورتاق ئىشلىتىلىدىغان `p` بەلگىسىنىڭ تېكىستلىك/MD5 پارول ياكى SASL ئىنكاسى بويىچە يېشىلىشىنى تاللايدۇ.

### ئارقا تەرەپ

- `BeMessage`: بارلىق `Authentication*`、`ParameterStatus`、`BackendKeyData`、`ReadyForQuery`、`RowDescription`、`DataRow`、`CommandComplete`、`ParseComplete`、`BindComplete`、`CloseComplete`、`NoData`、`ParameterDescription`、`EmptyQueryResponse`、`NegotiateProtocolVersion`、`ErrorResponse`、`NoticeResponse`、`NotificationResponse`、`CopyInResponse`、`CopyOutResponse`、`CopyBothResponse`、`CopyData`、`CopyDone`、`CopyFail`.
- `ErrorResponse`: تولۇق `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` مەيدانلىرى.
- `SqlState`: بەش بايتلىق SQLSTATE؛ دائىم ئۇچرايدىغان ئەھۋاللار مۇناسىۋەتلىك تۇراقلىق قىممەتلەر ئارقىلىق بېرىلگەن؛ ئۇلار ئىچىدە مۇئامىلە ۋاقتى ئۆتۈپ كېتىش `25P04`、بوش مۇئامىلە ۋاقتى ئۆتۈپ كېتىش `25P03`、قۇلۇپ ئىشلىتىشكە بولماسلىق `55P03`、بوش ئولتۇرۇش ۋاقتى ئۆتۈپ كېتىش `57P05`、مەغلۇب بولغان مۇئامىلە `25P02`、قىستاش ئۆلۈم `40P01` ۋە پائال مۇئامىلە ئىچىدە مەشغۇلاتنىڭ چەكلەنمەسلىكى `25001` بار.
- `FieldDescription`: ئىستون نامى، جەدۋەل OID، خاسلىق نومۇرى، تىپ OID، كەڭلىك، تىپ تەڭشەكلىرى ۋە فورمات؛ `new_array` بىر قاتلاملىق ئۈزۈندىن ئىستون ھاسىل قىلىدۇ، ئېلېمېنت تىپىنىڭ ئۈزۈندىن OID سى بولمىسا `None` قايتۇرىدۇ.

### كودلاش ۋە چەكلىمىلەر

- `WireBuf`: كودلاش نىشانى ئارايۈزى؛ `Vec<u8>` سۈكۈتتىكى ئەمەلگە ئاشۇرۇش؛ تور قاتلىمى بولسا ئۇنى پۇللۇق يوللانما بۆلەكلىرى ئۈچۈن ئەمەلگە ئاشۇرۇپ، ئۇچۇرلارنى بىۋاسىتە يوللانما بۆلەكلىرىگە يېزىشقا بولىدۇ.
- `MAX_FRAME_LEN`: سۈكۈتتىكى بىر رامكىنىڭ يۇقىرى چېكى 64 MiB؛ بېكىتىلگەن ئۇزۇنلۇق بۇ چېكتىن ئېشىپ كەتسە رەت قىلىنىدۇ.
- `MAX_UNAUTH_FRAME_LEN`: كىملىك تەكشۈرۈش پۈتكەنگىچە بولغان بىر رامكىنىڭ يۇقىرى چېكى 16 KiB؛ بۇ كىملىكى تەكشۈرۈلمىگەن ئۇلىنىشلارنىڭ بوفېر كۆلەمىنى زورايىتىشىنىڭ ئالدىنى ئالىدۇ.
- `MAX_PARAM_COUNT`、`MAX_FIELD_COUNT`、`MAX_ARRAY_LEN`: پارامېتىر، نەتىجە ئىستونى ۋە ئۈزۈندىن ئېلېمېنت سانىنىڭ يۇقىرى چېكلىرى.
- `MAX_SASL_METHOD`: بىر قېتىملىق كىملىك تەكشۈرۈش تەلەپىدە ئېلان قىلىنىدىغان SASL مېخانىزملىرىنىڭ يۇقىرى چېكى.
- `MAX_STARTUP_PACKET_LEN`：قوزغىتىش پاكېتىنىڭ ئەڭ چوڭ ئۇزۇنلۇقى، PostgreSQL نىڭ 10000 بايتلىق چەكلىمىسى بىلەن ئوخشاش.

### تىپ OID ى ۋە Datum

- `array_oid`、`element_oid`、`is_array_oid`、`type_len`：سكالار OID بىلەن ئاررىپا OID نىڭ بىرلىك خالىتى، بىۋاسىتە `anydb_pg_err::OidMap` ۋە `SqlType` نى قايتا ئىشلىتىدۇ، تەكرارلانغان ئاررىپا OID جەدۋىلى ساقلىمايدۇ؛`typlen` مۇقىم كەڭلىكتىكى تىپلارنى قاپلايدۇ،`cstring` بولسا `-2`،`vector` بولسا ئۆزگىرىشچان ئۇزۇنلۇقتا.
- `DynamicOidMap`：كۆچۈرۈش ئېقىمىدىكى `Type ('Y')` ئارقىلىق نەشر قىلىغۇچى تەرەپنىڭ ھەرىكەتچان OID لىرىنى ئۆگىنىدۇ، OID ياكى تىپ نامى ئارقىلىق `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128` ۋە `vector` نى ئىككى يۆنىلىشتە سۈرۈشتۈرەلەيدۇ.
- `encode_datum_text`、`encode_datum_binary`：پۈتۈن سانلار `itoa`، ھەسسىلىك سانلار `zmij` ئارقىلىق بىۋاسىتە چىقىرىش بوفېرىغا يازىلىدۇ.
- `encode_datum_typed`：ئىستون تىپىغا قاراپ `inet` بىلەن `cidr` نىڭ تېكىست ئالدى قوشۇمچىسى ۋە ئىككىلىك `is_cidr` بەلگىسىنى پەرقلەندۈرىدۇ؛`timestamptz` تېكىستىگە `+00` يۆتكىلىش قوشۇلىدۇ.
- `DecodeBuf`：تېكىست ۋە ئىككىلىك كودنى ئايرىپ ئوقۇيدۇ؛ تېكىست ۋە بايت قاتارى كىرگۈزۈلمىدىن قەرز ئالىدۇ،`numeric`、قاچىلانغان `bytea`、`vector` ۋە ئىككىلىك `varbit` بولسا ئىچكى بوفېردىن قەرز ئالىدۇ.
- `bool`، بارلىق پۈتۈن سان كەڭلىكلىرى،`float4`/`float8`،`text`，`bytea`،`uuid`،`timestamp`،`timestamptz`،`date`，`time`،`timetz`،`interval`،`vector`،`jsonb`،`pg_lsn`，`bit`/`varbit`،`inet`/`cidr` ۋە `numeric` نى قاپلايدۇ.
- `pg_lsn` بولسا `Uint8` قىلىپ ئايرىپ ئوقۇلىدۇ،`varbit` تېكىستى بولسا `Text` قىلىپ ئايرىپ ئوقۇلىدۇ؛ بۇ ئىككىسىنىڭ `Datum` دا مۇستەقىل ۋارىيانتى يوق.
- `timestamp` نىڭ `infinity` قىممىتى ۋە كۆپ ئۆلچەملىك ئاررىپا `Datum` نىڭ ئىپادىلىنىش دائىرىسىگە كىرمەيدۇ،`Unsupported` خاتالىقى قايتۇرۇلىدۇ.
- `encode_array_text`、`decode_array_text`、`encode_array_binary`、`decode_array_binary`：بىر ئۆلچەملىك ئاررىپانىڭ تېكىست ۋە ئىككىلىك فورماتلىرى، ھەر بىر ئېلېمېنت ئېلان قىلىنغان تىپى بويىچە كودلىنىدۇ.
- `encode_record_binary`、`decode_record_binary`：نامسىز مۇرەككەپ `record` (OID 2249) نىڭ ئىككىلىك مەيدان تەرتىپى، مەيدان يۈكلىرى ئۆز تىپى بويىچە ئەسلى ھالىتىدە ساقلىنىدۇ،`text[]` قاتارلىق ئاررىپىلارنى قوشۇمچە قاتلاشقا بولىدۇ.
- `encode_record_array_binary`、`decode_record_array_binary`：`_record` ئاررىپاسى (OID 2287) نىڭ ئىككىلىك يوللاش-قايتۇرۇشى، ئاررىپا باشلىقى ۋە ھەر بىر ئېلېمېنتنىڭ ئۇزۇنلۇقى مۇقىم ئۇزۇنلۇقتىكى قۇرۇلما ئارقىلىق بىرلىكتە ئايرىپ ئوقۇلىدۇ.
- `ArrayHead`、`ArrayDimHead`、`RecordHead`、`RecordFieldHead`：`zerocopy` مۇقىم ئۇزۇنلۇقتىكى قۇرۇلمىلار، چوڭ ئۇچلۇق `I32`/`U32` ئىشلىتىلىدۇ، ئاررىپا ۋە مۇرەككەپ رېكورتلارنىڭ ئالدى قوشۇمچىلىرى ئەمدى قولدا بايت يۆتكىلىشىگە قاراپ كېسىلمەيدۇ.
- `RECORD_OID`、`RECORD_ARRAY_OID`、`UNKNOWN_OID`：`record`、`_record` ۋە `unknown` نىڭ ئۆلچەملىك OID تۇراقلىق قىممەتلىرى؛`unknown` پارامېتىرى تېكىست ۋە ئىككىلىك فورماتتا ھەر ئىككىسىدە تېكىست قىلىپ باغلىنىدۇ.

### SCRAM ۋە MD5

- `ServerSecret`：`SCRAM-SHA-256$<تەكرارلاش سانى>:<تۇز>$<StoredKey>:<ServerKey>` نى ئايرىپ ئوقۇيدۇ، ھاسىل قىلىدۇ ۋە چىقىرىدۇ.
- مۇشېرى ۋە مۇلازىمېتەر PBKDF2 دىن بۇرۇن پارولغا SASLprep (RFC 4013) قوللىنىدۇ؛ نورماللاشتۇرغىلى بولمىسا PostgreSQL بىلەن بىردەك ئەسلى بايتقا قايتىدۇ.
- `ServerExchange`：مۇلازىمېتەر تەرەپنىڭ ئۈچ باسقۇچلۇق قول پۇتلاشتۇرۇشى؛`client_first` بولسا `server-first-message` نى قايتۇرىدۇ،`client_final` بولسا ئىسپاتنى تەكشۈرۈپ `server-final-message` نى قايتۇرىدۇ.
- `ClientExchange`：مۇشېرى تەرەپنىڭ قول پۇتلاشتۇرۇشى؛`first`、`final_message`、`verify_server_final`.
- `md5_password`：PostgreSQL نىڭ كونا ئۇسۇلدىكى `md5(md5(password || user) || salt)` ئىنكاسىنى ھاسىل قىلىدۇ.

### لوگىكىلىق كۆچۈرۈش

- `ReplMsg`：`CopyBoth` ئېقىمىدىكى `XLogData` (`'w'`)、`PrimaryKeepalive` (`'k'`)、`StandbyStatusUpdate` (`'r'`) ۋە `HotStandbyFeedback` (`'h'`)؛ كودلاشتا سىرتقى `CopyData` بەلگىسى قوشۇلمايدۇ،`parse` مۇ ئوخشاش ھالدا ئۇنىڭ يۈكىنى قوبۇل قىلىدۇ.
- `PgOutputMsg`：`Begin`、`Commit`、`Origin`、`Message ('M')`、`Type`、`Relation`、`Insert`、`Update`、`Delete`、`Truncate`، شۇنداقلا v2 ئېقىملىق سودا، v3 `BeginPrepare ('b')`/ئىككى باسقۇچلۇق ۋە v4 كېڭەيتىلگەن `StreamAbort`؛`Prepare` بىلەن `StreamPrepare` نىڭ تۈزۈلمىسى بىردەك بولۇپ، ھەر ئىككىسى `flag` دىن باشلىنىدۇ. v2 دىن باشلاپ ئېقىملىق سودا `Message`/`Type`/`Relation` بەلگە بايتلىرىدىن كېيىن بىۋاسىتە `xid` نى كەلتۈرۈپ چىقىرىدۇ ھەمدە `parse_in_stream` نى تەمىنلەيدۇ.
- `PgOutputVersion`：`V1` دىن `V4` گىچە؛`StreamAbort` v2/v3 دا پەقەت `xid` ۋە `subxid` غا ئىگە، v4 دا بولسا `abort_lsn` ۋە `abort_time` قوشۇلىدۇ، كودلاش ۋە ئايرىپ ئوقۇش قاتتىق ۋەرسىيەگە قاراپ تۈزۈلمە تاللايدۇ.
- `TupleData`، `TupleValue`، `OldTuple` : `'n'`، `'u'`، `'t'`، `'b'` تۆۋ خىل ئىستون قىممىتى نۆل كۆچۈرمە ئارقىلىق رامكا بايتلىرىدىن قارىز ئالىدۇ.
- `PgLsn` : `X/YYYYYYYY` ئون ئالتەلىك كۆرسىتىش ۋە تەھلىل قىلىش؛ `PG_EPOCH_UNIX_MICRO`، `PG_EPOCH_UNIX_DAY` 2000-01-01 ئېپوخا باشلىنىشىدىن ھېسابلانغان يىراقلىقنى بېرىدۇ.
