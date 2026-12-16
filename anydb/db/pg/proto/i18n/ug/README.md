# anydb_pg_proto

ساپّا Rust تىلىدىكى PostgreSQL v3 سىم پروتوكولى ئۈچۈن كودېكر: ئالدى ۋە كەينى قىسىم ئۇچۇرلىرى، ئىككى يۆنىلىشلىك SCRAM-SHA-256 قول سۆلەش، `anydb_base::Datum` بىلەن ھەمكارلىشىدىغان تېكىست ۋە ئىككىلىك فورماتلار، شۇنداقلا لوگىك كۆچۈرۈش ئۈچۈن `CopyBoth` ۋە `pgoutput` v1–v4 كودېرلىرى.

ئاسىڭكرون رۇنتىمغا باغلىق ئەمەس، socket ئىگىلىك ھوقۇقى يوق. ئۇچۇرلار قوبۇل قىلىنغان بېيتلارنى بىۋاسىتە باشقىنىدۇ؛ كودلاش چاقىرغۇچى تەرىپىدىن ئەمەلگە ئاشۇرۇلغان `WireBuf` غا يېزىلىدۇ، تارماق قاتلىمى بۇنى بىۋاسىتە كۆپ ئورۇنلۇق يوللىماق بۇفېرلىرىغا يازىپ، تۆت بېيتلۇق ئۇزۇنلۇقنى ئورنىدىلا تولدۇرالايدۇ. فرېملاش ۋە بىرلەشتۈرۈش تارماق قاتلىمى تەرىپىدىن بېكىتىلىدۇ؛ بۇ crate پەقەت ھەر فرېم ئۈچۈن بېيت سانى ۋە پارامېتر سانىنى تەكشۈرىدۇ.

كېڭەيتىلگەن سوراشلار ئۈچۈن `Parse` پارامېتر OIDلىرى، `Bind` پارامېتر قىممەتلىرى ۋە فورمات كودلىرى ئادەتتىكى چوڭلۇقلىرىغىچە (8 پارامېتر، 2 فورمات كودى) ئىچكى (inline) ساقلىنىدۇ؛ بۇ تىزىملىقلار ئۈچۈن ھەر ئۇچۇر ئۈچۈن heap دىن ئورۇن ئايرىش قىلىنمايدۇ. Heap دىن ئورۇن ئايرىش پەقەت ئىچكى سىغىم ئېشىلغاندا ئىشكە تۇشۇلىدۇ.

باشلىنىش باسقۇچى v3.0 دىن v3.2 غىچە قوللايدۇ: `CancelRequest` ۋە `BackendKeyData` ئۈچۈن ئاچقۇچ ئۇزۇنلۇقى سىمدىكى ئۇزۇنلۇقتىن پارسىلىنىدۇ، ۋە v3.2 4 دىن 256 بېيتلىق ئاچقۇچلارنى يۈرۈشكە مۇناسىپ كېلىدۇ. `PG19_PARAMETER_STATUS` PG 19 باشلىنىشى تاماملانغاندىن كېيىن مۇزۇدۇر تەرىپى قىلدۇرۇشى كېرەك بولغان ئاستانە پارامېترلارنى تىزىپ بايرايدۇ.

## ئىشلىتىش

### ئۇچۇرلار ۋە فرېملار

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // باشلىنىش پارامېتەرلىرى باشلىغۇچىدىن باشقىنىدۇ؛ كودلاش تاماملىنىغۇچە ھايات بولۇشى كېرەك
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ۋە Sync بولسا ئىككى قوشنا ئۇچۇر؛ تەھلىلگۈچ ئۇلارنى شۇ خۇددە بۇت تولقۇندىن تەرتىپ بويىچە ئايرىپ چىقىرىدۇ
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // كېڭەيتىلگەن پۈتۈن سانلار تۇراقلىق OID ۋە چوڭ-تۇتاش بىنار فېرماتنى ئىشلىتىدۇ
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

پۈتۈن مىسال ئۈچۈن `examples/wire_round_trip.rs` نى كۆرۈڭ.

ئېچىپ چىقىرىلغان نەتىجىلەر كىرگۈزۈلمە بايتلاردىن قەرز ئالىدۇ، شۇڭا كېيىنكى پارسىلاشتىن بۇرۇن ئالدىنقى ئۇچۇر تاشلىنىشى كېرەك.

### ئىسپاتلاش

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ئىشلەپچىقىرىش مۇھىتىدا تەكشۈرگۈچى pg_authid دىن كېلىدۇ
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // مۇقىم nonce ئىشنى قايتا ھاسىل قىلىشقا مۇمكىن قىلىدۇ؛ مۇلازىمېتىرلار ServerExchange::random غا ئۆتەلەيدۇ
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

پۈتۈن مىسال ئۈچۈن `examples/scram_handshake.rs` نى كۆرۈڭ.

## API

### قوزغىتىش ۋە ئالدى تەرەپ

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` دىكى `secret` ئۇزۇنلۇقى 4 تىن 256 بايتقىچە بولغان قەرز ئېلىنغان بۆلەكتۇر. قوزغىتىش پارامېتىرلىرى `user`, `database`, `options` ۋە `application_name` ئېرىشىش ئۇسۇللىرىنى تەمىنلەيدۇ.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: پروتوكول نۇسخا نومۇرلىرى؛ `SslRequest { direct }` بىۋاسىتە TLS ئالاقىسىنى بەلگىلەيدۇ، بۇنىڭدا تۇنجى بايت TLS ClientHello بولىدۇ.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 قوزغىتىش سۆزلەش پارامېتىرلىرى.
- `StartupParamBuilder`: `name\0value` پارامېتىر جۈپلىرىنى بىرلەشتۈرىدۇ؛ `StartupParam` ئۇنىڭ بايت ئىتېراتورىدىن قەرز ئالىدۇ.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: ئورتاق `p` بەلگىسىنىڭ ئاددىي/MD5 پارول ياكى SASL ئىنكاسى سۈپىتىدە پارسلەندىكىنى تاللايدۇ.

### ئارقا تەرەپ

- `BeMessage`: بارلىق `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: تولۇق `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` مەيدانلىرىنى ئۆز ئىچىگە ئالىدۇ.
- `SqlState`: بەش خەتلىك SQLSTATE؛ كەڭ تارقالغان ھاللار باغلانغان تۇراقلىق قىممەتلەر سۈپىتىدە ئېلان قىلىنغان؛ مۇناسىۋەت ۋاقتىدىن ئاشتىغان `25P04`، ئاكتىپ ئەمەس مۇناسىۋەت ۋاقتىدىن ئاشتىغان `25P03`، قۇلۇپ مەۋجۇت ئەمەس `55P03`، ئاكتىپ ئەمەس سېسس ۋاقتىدىن ئاشتىغان `57P05`، مەغلۇپ بولغان مۇناسىۋەت `25P02`، dead lock `40P01`، ۋە ئاكتىپ مۇناسىۋەت ئىچىدە رۇخسەت قىلىنمىغان ئامىل `25001` قاتارلىقلارنى ئۆز ئىچىگە ئالىدۇ.
- `FieldDescription`: ستۇن ئاتاسى، جەدۋەل OID، ئATRىبۇت نومۇرى، تۈر OID، كەڭلىك، تۈر تەڭشەگۈچى، ۋە فورمات؛ `new_array` بىر ئۆلچەملىك ئايماق ستۇنى ھاسىل قىلىدۇ، ئېلېمېنت تۈرىنىڭ ئايماق OID يوق بولسا `None` قايتۇرىدۇ.

### كودلاش ۋە چەكلەش

- `WireBuf`: كودلاش نىشانى ئۇچۇرلىشى؛ `Vec<u8>` ئاساسىي ئىجرا قىلىش؛ تور قاتلام بۇ ئۇچۇرلىشنى يىغىنچاقلىنغان ئەۋەشۈش بۈففەرلىرى ئۈچۈن ئىجرا قىلىپ، خاتىرىنى بىۋاسىتە بۈففەرگە يازالايدۇ.
- `MAX_FRAME_LEN`: ھەر كادر بويىچە ئاساسىي چەك 64 MiB؛ بۇ چەكتىن ئېشىپ مەلۇم قىلىنغان ئۇزۇنلۇق رەت قىلىنىدۇ.
- `MAX_UNAUTH_FRAME_LEN`: ئىسپاتلاش تاماملانغۇچە ھەر كادر بويىچە 16 KiB چەك؛ ئىسپاتلاشسىز بۇلۇقنىڭ بۈففەر ئىشلىتىلىشىنى كۆپەيتىشىنىڭ ئالدىنى ئالىدۇ.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: پارامېتىر سانى، نەتىجە ستۇن سانى، ۋە ئايماق ئېلېمېنت سانى ئۈستى چەكلىرى.
- `MAX_SASL_METHOD`: بىر ئىسپاتلاش تەلەپىدە ئېلان قىلىنغان SASL ئەسلىھە سانىنىڭ ئۈستى چەكى.
- `MAX_STARTUP_PACKET_LEN`: ئەڭ چوڭ قوزغىغۇچ پاكېت چوڭلۇقى، PostgreSQL نىڭ 10000 بايتى بىلەن ماس كېلىدۇ.

### تۈر OID ۋە Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: سكالار ۋە ئايماق OID لار ئوتتۇرىسىدىكى بىرلىك خەرىتىلىك، بىۋاسىتە `anydb_pg_err::OidMap` ۋە `SqlType` نى قايتا ئىشلىتىپ ئايماق OID جەدۋىلىنى قايتا ساقلاشنى تەلەپ قىلمايدۇ؛ `typlen` مۇقىم كەڭلىكتىكى تۈرلەرنى قاپلايدۇ، `cstring` بولسا `-2`، `vector` بولسا ئۆزگەرگۈچى ئۇزۇنلۇقلۇق.
- `DynamicOidMap`: نەشرچىدىن كەلگەن تەكرارلاش ئېقىمىدىكى `Type ('Y')` بويىچە دينامىك OID لارنى ئۆگىنىدۇ؛ `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, ۋە `vector` ئۈچۈن OID ياكى تۈر ئاتاسى بويىچە ئىككى تەرەپلىك ئىزدىشىشنى قوللايدۇ.
- `encode_datum_text`, `encode_datum_binary`: پۈتۈن سانلار `itoa` ئارقىلىق، ھەقىقىي سانلار `zmij` ئارقىلىق بىۋاسىتە چىقىش بۇفرىغا يېزىلىدۇ.
- `encode_datum_typed`: ئۇتۇن تىپىغا ئاساسەن `inet` بىلەن `cidr` ئارىسىدىكى تېكىست ئالدى قېسىم ۋە بىنار `is_cidr` بەلگىسىنى پەرقلەندۈرىدۇ؛ `timestamptz` تېكىستىگە `+00` ئۆرۈش قوشىدۇ.
- `DecodeBuf`: تېكىست ۋە بىنار كودنى يېشىش؛ تېكىست ۋە ۋۇت تىزىملىكلىرى كىرىم مەنبەسىدىن ئېلىنىدۇ، ئەمما `numeric`، ئېچىلغان `bytea`، `vector` ۋە بىنار `varbit` ئىچكى بۇفردىن ئېلىنىدۇ.
- `bool`، بارلىق پۈتۈن سان كەڭلىكلىرى، `float4`/`float8`، `text`، `bytea`، `uuid`، `timestamp`، `timestamptz`، `date`، `time`، `timetz`، `interval`، `vector`، `jsonb`، `pg_lsn`، `bit`/`varbit`، `inet`/`cidr` ۋە `numeric` لىرىنى قاپلايدۇ.
- `pg_lsn` `Uint8` كۆرۈنمىسىگە كودنى يېشىلىدۇ، `varbit` تېكىستى `Text` كۆرۈنمىسىگە كودنى يېشىلىدۇ؛ بۇ ئىككىسىنىڭ ھەرى `Datum` دا مەخسۇس كۆرۈنمىسى يوق.
- `timestamp` ئۈچۈن `infinity` ۋە كۆپ ئۆلچەملىك مەلھۇملار `Datum` نىڭ ئىپادىلەش دائىرىسىدىن سىرتتا؛ `Unsupported` خاتالىق قايتۇرۇلىدۇ.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: بىر ئۆلچەملىك مەلھۇملار ئۈچۈن تېكىست ۋە بىنار فورماتلار، ھەر بىر ئېلېمېنت ئىلان قىلىنغان تىپىغا قاراپ كودلىنىدۇ.
- `encode_record_binary`, `decode_record_binary`: ئىسىمسىز بىرىكمە `record` (OID 2249) ئۈچۈن بىنار مەيدان تىزىملىمى؛ مەيدان مەزمۇنلىرى ئۈستىتىلگەن تىپىغا ئاساسەن شۇ ھالەتتە ساقلىنىدۇ، ۋە `text[]` قاتارلىق مەلھۇملار ئىچىدە-ئىچىدە ئىشلىتىلىشى مۇمكىن.
- `encode_record_array_binary`، `decode_record_array_binary`: `_record` massivليري ئۈچۈن ئىككىلىك قايتۇرما يول (OID 2287)؛ massiv بېشى ۋە ھەر بىر ئېلېمېنتنىڭ ئۇزۇنلۇقى تۇراقلىق چوڭلۇقتىكى struktura ئارقىلىق بىردەك ھالدا ئانالىز قىلىنىدۇ.
- `ArrayHead`، `ArrayDimHead`، `RecordHead`، `RecordFieldHead`: زۇر-ئاخىر تەرتىپلىك `I32`/`U32` ئىشلىتىدىغان `zerocopy` تۇراقلىق چوڭلۇقتىكى struktura؛ massiv ۋە بىرىكمە-جىزم بېشى يەنە قول بىلەن بايت ئورنىدا بوشىتىلمايدۇ.
- `RECORD_OID`، `RECORD_ARRAY_OID`، `UNKNOWN_OID`: `record`، `_record` ۋە `unknown` ئۈچۈن ستاندارت OID تۇراقلىق قىممەتلەر؛ `unknown` پارامېتىرلىرى تېكىست ۋە ئىككىلىك فورماتلاردا تېكىست سۈپىتىدە باغلانىدۇ.

### SCRAM ۋە MD5

- `ServerSecret`: تەھلىل قىلىش، ھاسىل قىلىش ۋە `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` فورماتىدا چىقىرىش.
- مۇشتەرى ۋە سېرۋېر ھەر ئىككىسى PBKDF2 دىن بۇرۇن شۇپارغا SASLprep (RFC 4013) نى قوللىنىدۇ؛ نورماللاشتۇرۇش مۇمكىن بولمىسا، خام بايتلارغا قايتىدۇ، بۇ PostgreSQL بىلەن بىخىل.
- `ServerExchange`: مۇلازىمېتىر تەرىپىدىكى ئۈچ باسقۇچلۇق قول ئېلىشىش؛ `client_first` `server-first-message` نى قايتۇرىدۇ، `client_final` ئىسپاتنى دەلىللەيدۇ ۋە `server-final-message` نى قايتۇرىدۇ.
- `ClientExchange`: müshkelchi taraptiñ kol chushush; `first`, `final_message`, `verify_server_final`.
- `md5_password`: قەدىمكى PostgreSQL `md5(md5(password || user) || salt)` جاۋابىنى بېرىدۇ.

### لوگىك رېپلىكاسىيە

- `ReplMsg`: `CopyBoth` تومىدىكى `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), ۋە `HotStandbyFeedback` (`'h'`); كودلاشتا سىرتقى `CopyData` بەلگىسى قويىۋېتىلىدۇ، `parse` مۇ يۈكنى قوبۇل قىلىدۇ.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, شۇنداقلا v2 توم ھەرىكىتلىرى، v3 `BeginPrepare ('b')`/ئىككى باسقۇچلۇق، ۋە v4 كېڭەيتىلگەن `StreamAbort`; `Prepare` ۋە `StreamPrepare` ئوخشاش تۈزۈلۈشنى ئورتاق ئىشلەيدۇ، ھەر ئىككىسى `flag` بىلەن باشلىنىدۇ. v2 دىن باشلاپ، توم ھەرىكىتلىرى `Message`/`Type`/`Relation` بەلگە بېتىنىڭ بىۋاسىتە ئارقىسىغا `xid` نى ئورلاشتۇرىدۇ، ۋە `parse_in_stream` تەمىنلىنىدۇ.
- `PgOutputVersion`: `V1` دىن `V4` گىچە; `StreamAbort` v2/v3 تە پەقەت `xid` ۋە `subxid` نى ئۆزىگە ئالىدۇ، v4 تە `abort_lsn` ۋە `abort_time` قوشۇلغان; كودلاش ۋە دېكودلاش ھەر نەشر ئۈچۈن تۈزۈلۈشنى قاتتىق تاللايدۇ.
- `TupleData`, `TupleValue`, `OldTuple`: تۆت خىل بويۇنچە قىممەت تىپى `'n'`, `'u'`, `'t'`, `'b'` ئۈچۈن نۆل-كۆچۈرۈش ئارقىلىق كارچەك بېيتلىرىنى ئېلىش.
- `PgLsn`: `X/YYYYYYYY` نىڭ ئون ئالتەلىك سىستېمادا كۆرسىتىش ۋە پارسلەش; `PG_EPOCH_UNIX_MICRO` ۋە `PG_EPOCH_UNIX_DAY` 2000-01-01 باشلىنىش نۇقتىسىدىن ئايرىمچىلىقلارنى تەمىنلايدۇ.
