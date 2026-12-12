# anydb_pg_proto

PostgreSQL v3 ప్రోటోకాల్‌కు సంబంధించిన పూర్తి Rust ఎన్‌కోడర్-డీకోడర్: ఫ్రంట్‌ఎండ్-బ్యాక్‌ఎండ్ సందేశాలు, SCRAM-SHA-256 ద్విదిశ హ్యాండ్‌షేక్, `anydb_base::Datum`తో అనుసంధానమయ్యే టెక్స్ట్ మరియు బైనరీ ఫార్మాట్‌లు, అలాగే లాజికల్ రెప్లికేషన్‌కు అవసరమైన `CopyBoth` మరియు `pgoutput` v1–v4 ఎన్‌కోడింగ్-డీకోడింగ్.

అసింక్రనస్ రన్‌టైమ్‌పై ఆధారపడదు, socketను కలిగి ఉండదు. సందేశాలు అందుకున్న బైట్‌లను నేరుగా అరువుగా తీసుకుంటాయి; ఎన్‌కోడింగ్ అవుట్‌పుట్‌ను కాల్ చేసేవారు అమలు చేసిన `WireBuf`లోకి రాస్తారు. నెట్‌వర్క్ పొర పూల్ చేసిన పంపిణీ బ్లాక్‌లకు నేరుగా రాసి, అదే స్థానంలో నాలుగు-బైట్ పొడవును తిరిగి నింపగలదు. ఫ్రాగ్‌మెంటేషన్ మరియు ప్యాకెట్-స్టిక్కింగ్‌ను నెట్‌వర్క్ పొర చూసుకుంటుంది; ఈ crate ఒక్క ఫ్రేమ్‌లోని బైట్‌ల సంఖ్యను, పారామీటర్ల సంఖ్యను మాత్రమే ధృవీకరిస్తుంది.

ఎక్స్‌టెన్షన్ క్వెరీల `Parse` పారామీటర్ OIDలు, `Bind` పారామీటర్ విలువలు మరియు ఫార్మాట్ కోడ్‌లు సాధారణ పరిమాణాల్లో నేరుగా ఇన్‌లైన్‌లో నిల్వ చేయబడతాయి (8 పారామీటర్లు, 2 ఫార్మాట్ కోడ్‌లు). ప్రతి సందేశం ఈ జాబితాల కోసం వేరుగా హీప్ మెమరీని కేటాయించదు; ఇన్‌లైన్ సామర్థ్యాన్ని దాటినప్పుడు మాత్రమే హీప్‌కు తిరిగి వెళ్తుంది.

ప్రారంభ దశలో v3.0 నుండి v3.2 వరకు మద్దతు ఉంటుంది: `CancelRequest` మరియు `BackendKeyData`ల కీ పొడవును ఆన్‌లైన్‌లోని పొడవు ప్రకారం పార్స్ చేస్తారు; v3.2లో 4 నుండి 256 బైట్‌ల కీని కలిగి ఉండవచ్చు. `PG19_PARAMETER_STATUS` PG 19 ప్రారంభం పూర్తయిన తర్వాత తిరిగి పంపాల్సిన ప్రామాణిక పారామీటర్లను అందిస్తుంది.

## ఉపయోగం

### సందేశాలు మరియు ఫ్రేమ్‌లు

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // ప్రారంభ పారామీటర్లు builderను అరువుగా తీసుకుంటాయి; ఎన్‌కోడింగ్ పూర్తయ్యే వరకు అవి బతికి ఉండాలి
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query మరియు Sync పక్కపక్కన ఉన్న రెండు సందేశాలు; పార్సర్ అవి ఒకే బైట్ స్లైస్ నుండి వరుసగా తీసుకుంటుంది
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // ఎక్స్‌టెన్షన్ పూర్ణాంకాలు స్థిర OID మరియు బిగ్-ఎండియన్ బైనరీ ఫార్మాట్‌ను ఉపయోగిస్తాయి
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

పూర్తి ఉదాహరణకు `examples/wire_round_trip.rs` చూడండి.

డీకోడింగ్ ఫలితం ఇన్‌పుట్ బైట్‌లను అరువుగా తీసుకుంటుంది; అందువల్ల తదుపరి పార్సింగ్‌కు ముందు గత సందేశాన్ని విడుదల చేయాలి.

### ధృవీకరణ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // వాస్తవ అమలులో verifier pg_authid నుండి వస్తుంది
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // స్థిర nonce పునరుత్పాదనను సులభతరం చేస్తుంది; సర్వర్ `ServerExchange::random`కు మారవచ్చు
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

పూర్తి ఉదాహరణకు `examples/scram_handshake.rs` చూడండి.

## ఇంటర్‌ఫేస్‌లు

### ప్రారంభం మరియు ఫ్రంట్‌ఎండ్

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`లోని `secret` అరువుగా తీసుకున్న స్లైస్, దాని పొడవు 4 నుండి 256 బైట్‌ల మధ్య ఉండాలి. ప్రారంభ పారామీటర్లు `user`, `database`, `options`, `application_name` యాక్సెసర్‌లను అందిస్తాయి.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: ప్రోటోకాల్ వెర్షన్ సంఖ్యలు; `SslRequest { direct }` మొదటి బైట్‌నుంచే TLS ClientHello ఉండే నేరుగా TLS కనెక్షన్‌ను సూచిస్తుంది.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 ప్రారంభ సమన్వయ పారామీటర్లు.
- `StartupParamBuilder`: `name\0value` పారామీటర్ జతలను కలిపి తయారు చేస్తుంది; `StartupParam` దాని బైట్ ఇటరేషన్‌ను అరువుగా తీసుకుంటుంది.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: పంచుకున్న `p` ట్యాగ్‌ను ప్లెయిన్‌టెక్స్ట్/MD5 పాస్‌వర్డ్‌గా లేదా SASL రెస్పాన్స్‌గా ఎలా పార్స్ చేయాలో ఎంచుకుంటుంది.

### బ్యాక్‌ఎండ్

- `BeMessage`: అన్ని `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: పూర్తి `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ఫీల్డ్‌లు.
- `SqlState`: ఐదు-అక్షరాల SQLSTATE; సాధారణంగా ఉపయోగించే పరిస్థితులను సంబంధిత కాన్స్టెంట్‌ల ద్వారా అందిస్తారు; ట్రాన్సాక్షన్ టైమ్‌అవుట్ `25P04`, ఖాళీ ట్రాన్సాక్షన్ టైమ్‌అవుట్ `25P03`, లాక్ అందుబాటులో లేదు `55P03`, ఖాళీ సెషన్ టైమ్‌అవుట్ `57P05`, విఫలమైన ట్రాన్సాక్షన్ `25P02`, డెడ్‌లాక్ `40P01`, మరియు చురుకైన ట్రాన్సాక్షన్‌లో నిషేధించిన ఆపరేషన్ `25001` ఇందులో ఉన్నాయి.
- `FieldDescription`: కాలమ్ పేరు, టేబుల్ OID, అట్రిబ్యూట్ నంబర్, టైప్ OID, వెడల్పు, టైప్ మాడైఫైయర్ మరియు ఫార్మాట్; `new_array` ఒక-డైమెన్షన్ అరే కాలమ్‌ను సృష్టిస్తుంది; ఎలిమెంట్ టైప్‌కు అరే OID లేకపోతే `None`ను తిరిగి ఇస్తుంది.

### ఎన్‌కోడింగ్ మరియు పరిమితులు

- `WireBuf`: ఎన్‌కోడింగ్ లక్ష్య ఇంటర్‌ఫేస్; `Vec<u8>` డీఫాల్ట్ అమలు; నెట్‌వర్క్ పొర పూల్ చేసిన పంపిణీ బ్లాక్‌లకు దీన్ని అమలు చేసి, సందేశాలను నేరుగా పంపిణీ బ్లాక్‌లలోకి రాయవచ్చు.
- `MAX_FRAME_LEN`: డీఫాల్ట్‌గా ఒక్క ఫ్రేమ్‌కు గరిష్ఠ పరిమితి 64 MiB; ప్రకటించిన పొడవు ఈ పరిమితిని దాటినప్పుడు తిరస్కరించబడుతుంది.
- `MAX_UNAUTH_FRAME_LEN`: ధృవీకరణ పూర్తయ్యే ముందు ఒక్క ఫ్రేమ్‌కు గరిష్ఠ పరిమితి 16 KiB; ధృవీకరించని కనెక్షన్‌లు బఫర్‌ను అతిగా విస్తరించకుండా చేస్తుంది.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: పారామీటర్లు, ఫలిత కాలమ్‌లు మరియు అరే ఎలిమెంట్‌ల సంఖ్యా పరిమితులు.
- `MAX_SASL_METHOD`: ఒకే ధృవీకరణ అభ్యర్థనలో ప్రకటించగల SASL మెకానిజమ్‌ల గరిష్ఠ సంఖ్య.
- `MAX_STARTUP_PACKET_LEN`: ప్రారంభ ప్యాకెట్‌కు గరిష్ఠ పరిమితి; PostgreSQLలోని 10000 బైట్‌లకు అనుగుణంగా ఉంటుంది.

### రకం OID మరియు Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: స్కేలర్ OIDలు మరియు అరే OIDలకు ఏకీకృత మ్యాపింగ్; `anydb_pg_err::OidMap` మరియు `SqlType`ను నేరుగా పునఃఉపయోగిస్తుంది, పునరావృత అరే OID పట్టికను నిర్వహించదు; `typlen` స్థిర-వెడల్పు రకాలను కవర్ చేస్తుంది, `cstring` కోసం `-2`, `vector` కోసం వేరియబుల్-వెడల్పుగా ఉంటుంది.
- `DynamicOidMap`: కాపీ స్ట్రీమ్‌లోని `Type ('Y')` ఆధారంగా పబ్లిషర్‌ యొక్క డైనమిక్ OIDలను నేర్చుకుంటుంది; OID లేదా రకం పేరు ఆధారంగా `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` మరియు `vector`లను ద్విదిశగా క్వెరీ చేస్తుంది.
- `encode_datum_text`, `encode_datum_binary`: పూర్ణాంకాలను `itoa`తో, ఫ్లోటింగ్-పాయింట్‌లను `zmij`తో నేరుగా అవుట్‌పుట్ బఫర్‌లోకి రాస్తుంది.
- `encode_datum_typed`: కాలమ్ రకం ఆధారంగా `inet` మరియు `cidr` యొక్క టెక్స్ట్ ప్రీఫిక్స్‌లు, అలాగే బైనరీ `is_cidr` ఫ్లాగ్‌ను వేరు చేస్తుంది; `timestamptz` టెక్స్ట్‌కు `+00` ఆఫ్‌సెట్‌ను జోడిస్తుంది.
- `DecodeBuf`: టెక్స్ట్ మరియు బైనరీ డీకోడింగ్; టెక్స్ట్ మరియు బైట్‌స్ట్రింగ్‌లు ఇన్‌పుట్‌ను బోర్రో చేస్తాయి, `numeric`, ఎస్కేప్ చేసిన `bytea`, `vector` మరియు బైనరీ `varbit`లు అంతర్గత బఫర్‌ను బోర్రో చేస్తాయి.
- `bool`, అన్ని పూర్ణాంక వెడల్పులు, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` మరియు `numeric`లను కవర్ చేస్తుంది.
- `pg_lsn`ను `Uint8`గా డీకోడ్ చేస్తుంది; `varbit` టెక్స్ట్‌ను `Text`గా డీకోడ్ చేస్తుంది; ఈ రెండింటికీ `Datum`లో స్వతంత్ర వేరియంట్‌లు లేవు.
- `timestamp`లోని `infinity` మరియు బహు-మితీయ అరేలు `Datum` వ్యక్తీకరణ పరిధిలోకి రావు; `Unsupported` తప్పును తిరిగి ఇస్తుంది.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ఏక-మితీయ అరేల టెక్స్ట్ మరియు బైనరీ ఫార్మాట్‌లు; ప్రతి ఎలిమెంట్‌ను దాని ప్రకటించిన రకం ప్రకారం కోడ్ చేస్తాయి.
- `encode_record_binary`, `decode_record_binary`: నామరహిత కంపౌండ్ `record` (OID 2249) యొక్క బైనరీ ఫీల్డ్ క్రమం; ఫీల్డ్ పేలోడ్‌లను వాటి స్వంత రకాల ప్రకారం అలాగే నిలుపుతుంది, `text[]` వంటి అరేలను నెస్ట్ చేయవచ్చు.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` అరే (OID 2287) యొక్క బైనరీ రౌండ్-ట్రిప్; అరే హెడర్ మరియు ప్రతి ఎలిమెంట్ పొడవును స్థిర-వెడల్పు స్ట్రక్చర్ ద్వారా విశ్లేషిస్తుంది.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` స్థిర-వెడల్పు స్ట్రక్చర్‌లు; బిగ్-ఎండియన్ `I32`/`U32`లను ఉపయోగిస్తాయి; అరే మరియు కంపౌండ్ రికార్డ్ ప్రీఫిక్స్‌లను ఇకపై మాన్యువల్‌గా బైట్ ఆఫ్‌సెట్‌ల ఆధారంగా స్లైస్ చేయాల్సిన అవసరం లేదు.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` మరియు `unknown`ల ప్రామాణిక OID కాన్స్టెంట్‌లు; `unknown` పారామీటర్‌ను టెక్స్ట్ మరియు బైనరీ ఫార్మాట్‌లు రెండింటిలోనూ టెక్స్ట్‌గా బైండ్ చేస్తాయి.

### SCRAM మరియు MD5

- `ServerSecret`: `SCRAM-SHA-256$<iteration_count>:<salt>$<StoredKey>:<ServerKey>`ను పార్స్ చేస్తుంది, రూపొందిస్తుంది మరియు అవుట్‌పుట్ చేస్తుంది.
- క్లయింట్ మరియు సర్వర్ PBKDF2కు ముందు పాస్‌వర్డ్‌పై SASLprep (RFC 4013)ను అన్వయిస్తాయి; నార్మలైజ్ చేయలేనప్పుడు PostgreSQLతో అనుగుణంగా మూల బైట్‌లకు వెనక్కి మారుతుంది.
- `ServerExchange`: సర్వర్‌ యొక్క మూడు-దశల హ్యాండ్‌షేక్; `client_first` `server-first-message`ను తిరిగి ఇస్తుంది, `client_final` ప్రూఫ్‌ను ధృవీకరించి `server-final-message`ను తిరిగి ఇస్తుంది.
- `ClientExchange`: క్లయింట్ హ్యాండ్‌షేక్; `first`, `final_message`, `verify_server_final`.
- `md5_password`: PostgreSQL పాత శైలి `md5(md5(password || user) || salt)` రెస్పాన్స్‌ను రూపొందిస్తుంది.

### లాజికల్ రెప్లికేషన్

- `ReplMsg`: `CopyBoth` స్ట్రీమ్‌పై `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) మరియు `HotStandbyFeedback` (`'h'`); ఎన్‌కోడింగ్ సమయంలో బాహ్య `CopyData` ట్యాగ్ ఉండదు, `parse` కూడా దాని పేలోడ్‌ను స్వీకరిస్తుంది.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, అలాగే v2 స్ట్రీమింగ్ ట్రాన్సాక్షన్‌లు, v3 `BeginPrepare ('b')`/రెండు-దశల ప్రిపేరేషన్ మరియు v4 విస్తరణ `StreamAbort`; `Prepare` మరియు `StreamPrepare` లేఅవుట్‌లు ఒకేలా ఉంటాయి, రెండూ `flag`తో ప్రారంభమవుతాయి. v2 నుండి స్ట్రీమింగ్ ట్రాన్సాక్షన్‌లు `Message`/`Type`/`Relation` ట్యాగ్ బైట్‌ల వెంటనే `xid`ను అందిస్తాయి, అలాగే `parse_in_stream`ను కూడా అందిస్తాయి.
- `PgOutputVersion`: `V1` నుండి `V4` వరకు; v2/v3లో `StreamAbort`కు `xid` మరియు `subxid` మాత్రమే ఉంటాయి, v4లో `abort_lsn` మరియు `abort_time`లు జోడించబడతాయి; ఎన్‌కోడింగ్ మరియు డీకోడింగ్‌లు వెర్షన్‌ను బట్టి లేఅవుట్‌ను కఠినంగా ఎంచుకుంటాయి.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` అనే నాలుగు రకాల కాలమ్ విలువల శూన్య-కాపీ అప్పు ఫ్రేమ్ బైట్‌లు.
- `PgLsn`: `X/YYYYYYYY` హెక్సాడెసిమల్ ప్రదర్శన మరియు విశ్లేషణ; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` అనేవి 2000-01-01 యుగపు ఆఫ్‌సెట్‌లను సూచిస్తాయి.
