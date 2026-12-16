# anydb_pg_proto

PostgreSQL v3 వైర్ ప్రోటోకాల్ కోసం ప్యూర్ రస్ట్ కోడెక్: ఫ్రంట్-ఎండ్ మరియు బ్యాక్-ఎండ్ సందేశాలు, ద్విదిశాత్మక SCRAM-SHA-256 హ్యాండ్‌షేక్, `anydb_base::Datum`తో పరస్పర క్రియాశీలమైన టెక్స్ట్ మరియు బైనరీ ఫార్మాట్‌లు, అలాగే లాజికల్ రెప్లికేషన్ కోసం `CopyBoth` మరియు `pgoutput` v1–v4 కోడెక్‌లు.

అసింక్రనస్ రన్‌టైమ్ అవసరం లేదు, సాకెట్ యాజమాన్యం కూడా లేదు. సందేశాలు అందుకున్న బైట్‌లను నేరుగా బోరో చేస్తాయి; ఎన్‌కోడింగ్ ప్రక్రియ కాలర్ అమలు చేసిన `WireBuf`కు రాస్తుంది, దాన్ని నెట్‌వర్క్ లేయర్ నేరుగా పూల్ చేసిన సెండ్ బఫర్‌లకు రాసి, నాలుగు-బైట్ పొడవును అక్కడికక్కడే నింపగలదు. ఫ్రేమింగ్ మరియు కోలెసింగ్‌ను నెట్‌వర్క్ లేయర్ నిర్వహిస్తుంది; ఈ క్రేట్ ప్రతి ఫ్రేమ్‌లోని బైట్ సంఖ్యలు మరియు పారామీటర్ సంఖ్యలను మాత్రమే ధృవీకరిస్తుంది.

విస్తృత క్వెరీల కోసం, `Parse` పారామీటర్ OIDs, `Bind` పారామీటర్ విలువలు మరియు ఫార్మాట్ కోడ్‌లు సాధారణ పరిమాణాల వరకు (8 పారామీటర్లు, 2 ఫార్మాట్ కోడ్‌లు) ఇన్‌లైన్‌లో నిల్వ చేయబడతాయి; ఈ జాబితాల కోసం ప్రతి సందేశానికి హీప్ అలోకేషన్ జరగదు. ఇన్‌లైన్ సామర్థ్యాన్ని దాటినప్పుడు మాత్రమే హీప్ అలోకేషన్ ప్రారంభమవుతుంది.

స్టార్ట్‌అప్ దశ v3.0 నుండి v3.2 వరకు మద్దతు ఇస్తుంది: `CancelRequest` మరియు `BackendKeyData` కోసం కీ పొడవును వైర్‌పై ఉన్న పొడవు నుండి పార్స్ చేస్తారు; v3.2లో 4 నుండి 256 బైట్‌ల వరకు కీలు ఉండగలవు. `PG19_PARAMETER_STATUS`లో PG 19 స్టార్ట్‌అప్ పూర్తయిన తర్వాత సర్వర్ నివేదించాల్సిన ప్రామాణిక పారామీటర్లు జాబితా చేయబడతాయి.

## వినియోగం

### సందేశాలు మరియు ఫ్రేమ్‌లు

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // స్టార్ట్‌అప్ పారామీటర్లు బిల్డర్ నుండి బోరో చేస్తాయి; ఎన్‌కోడింగ్ పూర్తయే వరకు అవి జీవంతు ఉండాలి
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query మరియు Sync అనేవి పక్కపక్కన ఉన్న రెండు సందేశాలు; పార్సర్ వాటిని ఒకే బైట్ స్లైస్ నుండి వరుసగా సంగ్రహిస్తుంది
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // విస్తృత పూర్ణాంకాలు స్థిర OID మరియు బిగ్-ఎండియన్ బైనరీ ఫార్మాట్‌ను ఉపయోగిస్తాయి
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

`examples/wire_round_trip.rs` లో పూర్తి ఉదాహరణ చూడండి.

డీకోడ్ అయిన ఫలితాలు ఇన్‌పుట్ బైట్‌లను బోరో చేస్తాయి, కాబట్టి తదుపరి పార్స్ చేయడానికి ముందు మునుపటి మెసేజ్‌ను విడుదల చేయాలి.

### ఓథరేషన్

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ఉత్పత్తిలో, వారిఫైయర్ pg_authid నుండి వస్తుంది
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // స్థిర నాన్స్ విషయాలు పునర్నిర్మాణ సాధ్యం చేస్తుంది; సర్వర్లు ServerExchange::random కి మార్చుకోవచ్చు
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

`examples/scram_handshake.rs` లో పూర్తి ఉదాహరణ చూడండి.

## API

### స్టార్టప్ మరియు ఫ్రంట్-ఎండ్

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` లోని `secret` ఒక బోరోడ్ స్లైస్, దీని పొడవు పరిమితి 4 నుండి 256 బైట్‌లు. స్టార్టప్ పారామిటర్లు `user`, `database`, `options`, మరియు `application_name` యాక్సెసర్లను అందిస్తాయి.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: ప్రోటోకాల్ వెర్షన్ నంబర్లు; `SslRequest { direct }` మొదటి బైట్ TLS ClientHello అయిన సమయంలో ప్రత్యక్ష TLS కనెక్షన్‌ను గుర్తించుతుంది.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 స్టార్టప్ నెగోషీయేషన్ పారామిటర్లు.
- `StartupParamBuilder`: `name\0value` పారామిటర్ జంటలను కలిపి తయారు చేస్తుంది; `StartupParam` దీని బైట్ ఇటరేటర్‌ను బోరో చేస్తుంది.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: భాగవహించే `p` మార్కర్‌ను సాధారణ/MD5 పాస్‌వర్డ్‌గా లేదా SASL రెస్పాన్స్‌గా పార్స్ చేయాలో ఎంచుకోవడానికి ఉపయోగిస్తుంది.

### బ్యాక్-ఎండ్

- `BeMessage`: all `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: పూర్తి `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ఫీల్డ్‌లు.
- `SqlState`: ఐదు బైట్ల SQLSTATE; సాధారణ పరిస్థితులు అనుబంధిత స్థిరాంకాలుగా అందుబాటులో ఉన్నాయి; ఇందులో ట్రాన్సాక్షన్ టైమ్‌అవుట్ `25P04`, ఐడిల్-ఇన్-ట్రాన్సాక్షన్ టైమ్‌అవుట్ `25P03`, లాక్ అందుబాటులో లేకపోవడం `55P03`, ఐడిల్ సెషన్ టైమ్‌అవుట్ `57P05`, విఫలమైన ట్రాన్సాక్షన్ `25P02`, డెడ్‌లాక్ `40P01`, మరియు యాక్టివ్ ట్రాన్సాక్షన్‌లో ఆపరేషన్ అనుమతించబడకపోవడం `25001` ఉన్నాయి.
- `FieldDescription`: కాలమ్ పేరు, టేబుల్ OID, అట్రిబ్యూట్ సంఖ్య, టైప్ OID, వెడల్పు, టైప్ మాడిఫైయర్ మరియు ఫార్మాట్; `new_array` ఒక-డైమెన్షనల్ అరే కాలమ్‌ను ఉత్పత్తి చేస్తుంది, ఎలిమెంట్ టైప్‌కు అరే OID లేకపోతే `None`ను తిరిగి ఇస్తుంది.

### ఎన్‌కోడింగ్ మరియు పరిమితులు

- `WireBuf`: ఎన్‌కోడింగ్ లక్ష్య ఇంటర్‌ఫేస్; `Vec<u8>` డిఫాల్ట్ అమలు; నెట్‌వర్క్ లేయర్ పూల్ చేసిన సెండ్ బఫర్‌ల కోసం దీన్ని అమలు చేసి, సందేశాలను నేరుగా బఫర్‌లో రాయవచ్చు.
- `MAX_FRAME_LEN`: ఫ్రేమ్‌కు డిఫాల్ట్ పరిమితి 64 MiB; ఈ పరిమితిని మించిన డిక్లేర్డ్ పొడవు తిరస్కరించబడుతుంది.
- `MAX_UNAUTH_FRAME_LEN`: ప్రామాణీకరణ పూర్తయ్యే ముందు ఫ్రేమ్‌కు 16 KiB పరిమితి, ఇది ప్రామాణీకరించని కనెక్షన్‌లు బఫర్ వినియోగాన్ని పెంచకుండా నిరోధిస్తుంది.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: పారామీటర్ సంఖ్య, ఫలిత కాలమ్ సంఖ్య మరియు అరే ఎలిమెంట్ సంఖ్యలపై గరిష్ఠ పరిమితులు.
- `MAX_SASL_METHOD`: ఒకే ప్రామాణీకరణ అభ్యర్థనలో ప్రకటించబడే SASL మెకానిజమ్‌ల సంఖ్యపై గరిష్ఠ పరిమితి.
- `MAX_STARTUP_PACKET_LEN`: స్టార్టప్ ప్యాకెట్ గరిష్ఠ పరిమాణం, PostgreSQL యొక్క 10000 బైట్లకు సరిపోతుంది.

### టైప్ OIDలు మరియు Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: స్కేలార్ మరియు అరే OIDల మధ్య ఏకీకృత మ్యాపింగ్, డూప్లికేట్ అరే OID పట్టికను నిర్వహించకుండా `anydb_pg_err::OidMap` మరియు `SqlType`ను నేరుగా తిరిగి ఉపయోగిస్తుంది; `typlen` స్థిర-వెడల్పు టైప్‌లను కవర్ చేస్తుంది, `cstring` `-2`, `vector` వేరియబుల్-లెంగ్త్.
- `DynamicOidMap`: రెప్లికేషన్ స్ట్రీమ్‌లోని `Type ('Y')` ఆధారంగా పబ్లిషర్ నుండి డైనమిక్ OIDలను నేర్చుకుంటుంది; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` మరియు `vector` కోసం OID లేదా టైప్ పేరు ద్వారా ద్విదిశాత్మక లుకప్‌ను మద్దతు ఇస్తుంది.
- `encode_datum_text`, `encode_datum_binary`: పూర్ణాంకాలు `itoa` ద్వారా, దశాంశ సంఖ్యలు `zmij` ద్వారా నేరుగా ఆపట్ బఫర్‌లో వ్రాయబడతాయి.
- `encode_datum_typed`: కాలమ్ రకం ఆధారంగా `inet` మరియు `cidr` మధ్య టెక్స్ట్ ప్రీఫిక్స్‌ను, బైనరీ `is_cidr` ఫ్లాగ్‌ను వేర్బేరు చేస్తుంది; `timestamptz` టెక్స్ట్‌కు `+00` ఆఫ్‌సెట్‌ను జోడిస్తుంది.
- `DecodeBuf`: టెక్స్ట్ మరియు బైనరీ డీకోడింగ్; టెక్స్ట్ మరియు బైట్ స్ట్రింగ్‌లు ఇన్‌పుట్ నుండి రీఫరెన్స్ తీసుకుంటాయి, అయితే `numeric`, ఎస్కేప్డ్ `bytea`, `vector`, మరియు బైనరీ `varbit` అంతర్గత బఫర్ నుండి రీఫరెన్స్ తీసుకుంటాయి.
- `bool`, అన్ని పూర్ణాంక వెడల్పాలు, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, మరియు `numeric` ని కవర్ చేస్తుంది.
- `pg_lsn` `Uint8` గా డీకోడ్ అవుతుంది, `varbit` టెక్స్ట్ `Text` గా డీకోడ్ అవుతుంది; `Datum` లో వీటికి ప్రత్యేక వేరియంట్‌లు లేవు.
- `timestamp` కు `infinity` మరియు మల్టిడైమెన్షనల్ ఏరే య్లు `Datum` యొక్క వ్యక్తపరచగల పరిధికి మించి ఉంటాయి; `Unsupported` ఎరర్ రెటర్న్ అవుతుంది.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ఒక-డైమెన్షన్ ఏరే య్లకు టెక్స్ట్ మరియు బైనరీ ఫార్మాట్‌లు; ప్రతి ఎలెమెంట్‌ను దాని ప్రకటించిన రకం ప్రకారం ఎన్‌కోడ్ చేస్తాయి.
- `encode_record_binary`, `decode_record_binary`: అనామక కంపోసిట్ `record` (OID 2249) కు బైనరీ ఫీల్డ్ సీక్వెన్స్; ఫీల్డ్ పేలోడ్‌లను వాటి అనుగుణ రకాల ప్రకారం అలాగే ఉంచబడతాయి, `text[]` వంటి ఏరే య్లు నెస్టెడ్ అవ్వవచ్చు.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` ఏరే య్లకు (OID 2287) బైనరీ రౌండ్-ట్రిప్; ఏరే య్ హెడ్డర్ మరియు ప్రతి ఎలెమెంట్ పొడవును ఫిక్స్డ్-సైజ్ స్ట్రక్ట్ ద్వారా ఏకరూపంగా పార్స్ చేయబడుతుంది.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: బిగ్-ఎండియన్ `I32`/`U32` వినియోగించే `zerocopy` ఫిక్స్డ్-సైజ్ స్ట్రక్ట్‌లు; ఏరే య్ మరియు కంపోసిట్-రెకార్డ్ ప్రీఫిక్స్‌లు ఇకపై బైట్ ఆఫ్‌సెట్ ద్వారా మేనువల్గా సైస్ అవ్వవు.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record`, మరియు `unknown` కు ప్రమాణ OID సథిరాంకాలు; `unknown` పరామితవులను టెక్స్ట్ మరియు బైనరీ ఫార్మాట్‌ల రెండింటిలోనూ టెక్స్ట్‌గా బైండ్ చేయబడతాయి.

### SCRAM మరియు MD5

- `ServerSecret`: పార్స్, జనరేట్ చేసి `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` ని అందిస్తుంది.
- క్లయింట్ మరియు సర్వర్ రెండూ PBKDF2 ముందు పాస్‌వర్డ్‌కు SASLprep (RFC 4013) అప్లై చేస్తాయి; నార్మలైజేషన్ సాధ్యం కానప్పుడు, PostgreSQL‌తో సహిజంగా ఉండేలా రా బైట్‌లకు ఫాల్‌బ్యాక్ అవుతుంది.
- `ServerExchange`: మూడు దశల సర్వర్-సైడ్ హ్యాండ్‌షేక్; `client_first` `server-first-message`ను రెటర్న్ చేస్తుంది, `client_final` ప్రూఫ్‌ను వెరిఫై చేసి `server-final-message`ను రెటర్న్ చేస్తుంది.
- `ClientExchange`: క్లయింట్-సైడ్ హ్యాండ్‌షేక్; `first`, `final_message`, `verify_server_final`.
- `md5_password`: పాత PostgreSQL `md5(md5(password || user) || salt)` ప్రతిస్పందనను ఉత్పత్తి చేస్తుంది.

### లాజికల్ రిప్లికేషన్

- `ReplMsg`: `CopyBoth` స్ట్రీమ్‌పై `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), `HotStandbyFeedback` (`'h'`); ఎన్‌క్రిపింగ్ బాహ్య `CopyData` మార్కర్‌ను వదిలైంది, `parse` అలాగే పెయిన్‌లాడ్‌ను అంగీకరిస్తుంది.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, తోపాటు v2 స్ట్రీమింగ్ ట్రాన్స్‌ాక్షన్స్, v3 `BeginPrepare ('b')`/టూ-ఫేజ్, మరియు v4- విస్తృతీకరించిన `StreamAbort`; `Prepare` మరియు `StreamPrepare` ఒకే లేఅవుట్‌ను పంచుకుంటాయి, రెండూ `flag` తో ప్రారంభం అవుతాయి. v2 నుండి, స్ట్రీమింగ్ ట్రాన్స్‌ాక్షన్స్ `Message`/`Type`/`Relation` మార్కర్ బైట్ తర్వాత వెంటనే `xid` ను సెట్ చేస్తాయి, మరియు `parse_in_stream` అందించబడింది.
- `PgOutputVersion`: `V1` నుండి `V4` వరకు; `StreamAbort` v2/v3 లో కేవలం `xid` మరియు `subxid` ను మోస్తుంది, v4 లో `abort_lsn` మరియు `abort_time` జోడించబడ్డాయి; ఎన్‌క్రిపింగ్ మరియు డీకోడింగ్ ప్రతి వేరిషన్‌కు లేఅవుట్‌ను ఖచ్చితంగా ఎంచుకుంటాయి.
- `TupleData`, `TupleValue`, `OldTuple`: నాలుగు కాలమ్ విలువ రకాలు `'n'`, `'u'`, `'t'`, `'b'` కు ఫ్రేమ్ బైట్‌ల zero-copy బారోయింగ్.
- `PgLsn`: `X/YYYYYYYY` యొక్క హెక్సాడెసిమల్ డిస్‌ప్లే మరియు పార్సింగ్; `PG_EPOCH_UNIX_MICRO` మరియు `PG_EPOCH_UNIX_DAY` 2000-01-01 ఈపాక్‌నుండి ఆఫ్‌సెట్‌లను అందిస్తాయి.
