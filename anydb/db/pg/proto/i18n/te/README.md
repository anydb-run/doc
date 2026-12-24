# anydb_pg_proto

పూర్తిగా Rust లో నిర్మించిన PostgreSQL v3 వైర్ ప్రోటోకాల్ ఎన్కోడ్-డీకాడ్ ఎన్జిన్: ఫ్రంట్‌ఎండ్ మరియు బ్యాక్‌ఎండ్ మెసేజీలు, రెండు దిశల SCRAM-SHA-256 హ్యాండ్‌షేక్, `anydb_base::Datum` తో పరస్పర కార్యనిర్వహణకు టెక్స్ట్ మరియు బైనరీ ఫార్మాట్లు, అలాగే లాజికల్ రిప్లికేషన్‌కు `CopyBoth` మరియు `pgoutput` v1–v4 ఎన్కోడ్-డీకాడ్ ఎన్జిన్లు.

ఎసింక్ రันటైమ్ ఆధారాలే లేవు, సాకెట్ ఓనర్‌షిప్ ధరించదు. మెసేజీలు నేరుగా స్వీకరించిన బైటాలను బోరో చేస్తాయి; ఎన్కోడింగ్ కాలింగ్‌సైడ్ నిర్వహించిన `WireBuf` లో రాయబడుతుంది, నెట్‌వర్క్ లేయర్ దానిని నేరుగా పూలింగ్ సెండ్ బఫర్‌లోకి రాసి నాలుగు-బైట్ లెంగ్త్ ఫీల్డ్‌ను ఇనిప్లేస్‌గా నింపవచ్చు. ఫ్రేమింగ్ మరియు మర్జ్ లేయర్ నెట్‌వర్క్ లేయర్ వల్ల నిర్వహించబడుతుంది; ఈ crate ప్రతి ఫ్రేమ్‌లోని బైట్ల సంఖ్య మరియు పరామితుల సంఖ్యను మాత్రమే పరిశీలిస్తుంది.

ఎక్స్‌టెండెడ్ క్వెరీల కోసం, `Parse` పరామితి OIDs, `Bind` పరామితి విలువలు మరియు ఫార్మాట్ కోడ్‌లు సాధారణ పరిమాణాల్లో ఇన్లైన్‌గా నిల్వ చేయబడతాయి (8 పరామితులు, 2 ఫార్మాట్ కోడ్‌లు); ఈ జాబితాలు ప్రతి మెసేజ్‌కు హీప్ అలొకేషన్ చేయబడవు. ఇన్లైన్ కెపాసిటీని అతీతంగా చేసినప్పుడు మాత్రమే హీప్ అలొకేషన్ ప్రేరేపించబడుతుంది.

స్టార్టప్ దశ v3.0 నుండి v3.2 వరకు మద్దతిస్తుంది: `CancelRequest` మరియు `BackendKeyData` కీ లెంగ్త్‌లను వైర్ పొడవు నుండి విశ్లేషించబడుతాయి, v3.2 4 నుండి 256 బైట్ల కీలను వహించవచ్చు. `PG19_PARAMETER_STATUS` లో PG 19 స్టార్టప్ పూర్తయిన తర్వాత సర్వర్ ప్రామాణిక పరామితులను నివేదించాల్సినవి జాబితా చేయబడిాయి.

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
  // స్టార్టప్ పరామితులు బిల్డర్ నుండి బోరో చేయబడతాయి; ఎన్కోడింగ్ పూర్తయ్యే వరకు జీవించేలా ఉండాలి
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query మరియు Sync రెండు పక్కపక్కనే ఉన్న మెసేజీలు; పార్సర్ ఒకే బైట్ స్లాష్ నుండి క్రమానుగతంగా పొందుతుంది
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // ఎక్స్‌టెండెడ్ ఇంట్లు ఫిక్స్డ్ OID మరియు బీగ్-ఎండియన్ బైనరీ ఫార్మాట్‌ను ఉపయోగిస్తాయి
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

పూర్తి ఉదాహరణ కోసం `examples/wire_round_trip.rs` ని చూడండి.

డీకోడ్ ఫలితాలు ఇన్‌పుట్ బైటాల నుండి బోరో చేయబడతాయి, కాబట్టి తదుపరి పార్సింగ్‌లోకి ముందుగా మునుపటి మెసేజ్‌ను వదులుకోవాలి.

### ఓథరేషన్

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ప్రొడక్షన్ పరిసరాలలో, వెరిఫైయర్ pg_authid నుండి వస్తుంది
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // ఫిక్స్డ్ నాన్స్ పునరుత్పత్తిని హామీ ఇస్తుంది; సర్వర్ దీన్ని ServerExchange::random గా మార్చుకోవచ్చు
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

పూర్తి ఉదాహరణ కోసం `examples/scram_handshake.rs` ని చూడండి.

## API

### స్టార్టప్ మరియు ఫ్రంట్-ఎండ్

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` లోని `secret` బోరో స్లాష్, పొడవు పరిమితి 4 నుండి 256 బైట్లు. స్టార్టప్ పరామితులు `user`, `database`, `options` మరియు `application_name` అక్సెసర్లను ప్రదర్శిస్తాయి.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: ప్రోటోకాల్ వెర్షన్ నంబర్లు; `SslRequest { direct }` నేరుని TLS కనెక్షన్‌ను గుర్తించు, దాని మొదటి బైట్ TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 స్టార్టప్ నెగోషీయేషన్ పారామిటర్లు.
- `StartupParamBuilder`: `name\0value` పరామితి జంటలను కలపడం; `StartupParam` దాని బైట్ ఇటరేటర్‌ను బోరో చేస్తుంది.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: షేర్డ్ `p` ఫ్లాగ్ క్లెయర్‌టెక్స్ట్/MD5 పాస్‌వర్డ్‌గా లేక SASL రెస్పాన్స్‌గా విశ్లేషించబడాలా అని నిర్ణయించు.

### బ్యాక్-ఎండ్

- `BeMessage`: అన్ని `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` లను అమ్మేస్తుంది.
- `ErrorResponse`: పూర్తి `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ఫీల్డ్లు.
- `SqlState`: ఐదు-బైట్ SQLSTATE; సాధారణ షరతులు అసోసియేటెడ్ కన్‌స్టెంట్‌లుగా అందించబడతాయి; వాటిలో ట్రాన్‌జాక్షన్ టైమావుట్ `25P04`, ఐడిల్ ట్రాన్‌జాక్షన్ టైమావుట్ `25P03`, లాక్ అన్‌అవెయిలబుల్ `55P03`, ఐడిల్ సెషన్ టైమావుట్ `57P05`, ట్రాన్‌జాక్షన్ ఫెయిల్‌యర్ `25P02`, డెడ్‌లాక్ `40P01`, మరియు యాక్టివ్ ట్రాన్‌జాక్షన్‌లో నిషేధించిన ఆపరేషన్‌లు `25001` అండు.
- `FieldDescription`: కాలం పేరు, టేబుల్ OID, ప్రాపర్టీ నంబర్, టైప్ OID, వెడల్పు, టైప్ మోడిఫైయర్ మరియు ఫార్మాట్; `new_array` ఒక-డైమెన్షన్ అరే కాలమ్‌ను సృష్టు చేస్తుంది, ఎలిమెంట్ టైప్‌కు అరే OID లేనప్పుడు `None` తిరిగి వస్తుంది.

### ఎన్‌కోడింగ్ మరియు పరిమితులు

- `WireBuf`: ఎన్కోడింగ్ టార్గెట్ ఇంటర్‌ఫేస్; `Vec<u8>` డీఫాల్ట్ ఇంప్లిమెంటేషన్; నెట్‌వర్క్ లేయర్ పూలింగ్ సెండ్ బఫర్ కోసం ఈ ఇంటర్‌ఫేస్‌ను ఇంప్లిమెంట్ చేసి, మెసేజీలను నేరుగా బఫర్‌లోకి రాయవచ్చు.
- `MAX_FRAME_LEN`: ప్రతి ఫ్రేమ్ డీఫాల్ట్ పరిమితి 64 MiB; ప్రకటించిన లెంగ్త్ ఈ పరిమితిని అతీతంగా చేస్తే ఖంధింపబడుతుంది.
- `MAX_UNAUTH_FRAME_LEN`: ఆథెంటికేషన్ పూర్తయ్యే ముందు ప్రతి ఫ్రేమ్ పరిమితి 16 KiB, ఆథెంటికేట్‌కాని కనెక్షన్లు బఫర్ ఉపయోగాన్ని పెంచకుండా చూస్తుంది.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: పరామితుల సంఖ్య, ఫలితం కాలమ్ల సంఖ్య మరియు అరే ఎలిమెంట్ల సంఖ్య పరిమితులు.
- `MAX_SASL_METHOD`: ఒకసారి ఆథెంటికేషన్ రిక్వెస్ట్‌లో ప్రకటించిన SASL మెకానిజంల సంఖ్య పరిమితి.
- `MAX_STARTUP_PACKET_LEN`: స్టార్టప్ ప్యాకెట్ గరిష్ట పరిమాణం, PostgreSQL 10000 బైట్లతో సమర్థనీయం.

### టైప్ OIDలు మరియు Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: స్క్యాలార్ మరియు అరే OIDల మధ్య యూనిఫైడ్ మ్యాపింగ్, నేరుగా `anydb_pg_err::OidMap` మరియు `SqlType` ని పునర్‌వినియోగం చేస్తుంది, పునరావృత అరే OID టేబుల్‌ను నిర్వహించాల్సిన అవసరం లేదు; `typlen` ఫిక్స్డ్-లెంగ్త్ టైపులను కవర్ చేస్తుంది, `cstring` అవి `-2`, `vector` వరియబుల్-లెంగ్త్.
- `DynamicOidMap`: రిప్లికేషన్ స్ట్రీమ్‌లోని `Type ('Y')` ద్వారా పబ్లిషర్ నుండి డైనమిక్ OIDలను నేర్చుకుంటుంది; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` మరియు `vector` లకు OID లేదా టైప్ పేరు ద్వారా రెండు దిశలలో లుక్‌అప్ మద్దతు ఉంది.
- `encode_datum_text`, `encode_datum_binary`: ఇంటిజర్లు `itoa` ద్వారా, ఫ్లోటింగ్-పాయింట్ విలువలు `zmij` ద్వారా అవుట్‌పుట్ బఫర్‌లో నేరుగా రాయబడతాయి.
- `encode_datum_typed`: కాలమ్ టైప్ ఆధారంగా `inet` మరియు `cidr` యొక్క టెక్స్ట్ ప్రిఫిక్స్‌లు 및 బైనరీ `is_cidr` ఫ్లాగ్‌ను వేరు చేస్తుంది; `timestamptz` టెక్స్ట్‌కు `+00` టైమ్‌జోన్ ఆఫ్‌సెట్‌ను అతికిస్తుంది.
- `DecodeBuf`: టెక్స్ట్ మరియు బైనరీ డీకోడింగ్; టెక్స్ట్ మరియు బైట్ స్ట్రింగ్‌లు ఇన్‌పుట్ నుండి బరోర్‌గా తీసుకుంటాయి, కానీ `numeric`, ఎస్కేప్ చేయబడిన `bytea`, `vector` మరియు బైనరీ `varbit` అంతర్గత బఫర్ నుండి బరోర్‌గా తీసుకుంటాయి.
- `bool`, అన్ని ఇంటిజర్ విడతలు, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` మరియు `numeric` లను కవర్ చేస్తుంది.
- `pg_lsn` ను `Uint8` గా డీకోడ్ చేస్తుంది, `varbit` టెక్స్ట్‌ను `Text` గా డీకోడ్ చేస్తుంది; రెండూ `Datum` లో ప్రత్యేక వేరియంట్‌లు లేవు.
- `timestamp` యొక్క `infinity` మరియు మల్టీ-డైమెన్షనల్ యారేలు `Datum` ప్రేరక్షణ పరిధిని మించిపోతాయి; `Unsupported` ఎర్రర్ పర్యవసానం వస్తుంది.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ఒక-డైమెన్షన్ యారేల టెక్స్ట్ మరియు బైనరీ ఫార్మట్‌లు; ప్రతి ఎలిమెంట్ దాని ప్రకటించిన టైప్ ప్రకారం వరుసగా ఎన్కోడ్ చేయబడుతుంది.
- `encode_record_binary`, `decode_record_binary`: అనామక కంపౌండ్ టైప్ `record` (OID 2249) యొక్క బైనరీ ఫీల్డ్ శ్రేణి; ప్రతి ఫీల్డ్ పేలోడ్ దాని టైప్ ప్రకారం అస్పర్శితంగా ఉంటుంది, `text[]` వంటి యారేలు నెస్టెడ్ అవుతాయి.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` యారే (OID 2287) యొక్క బైనరీ రాండ్‌ట్రిప్; యారే హెడ్ మరియు ప్రతి ఎలిమెంట్ పొడవులు ఫిక్స్డ్-సైజ్ స్ట్రక్చర్‌ల ద్వారా యూనిఫైండ్ పార్సింగ్‌కు విషయమవుతాయి.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: పెద్ద-ఎండ్ `I32`/`U32` `zerocopy` ఫిక్స్డ్-సైజ్ స్ట్రక్చర్లు; యారేలు మరియు కంపౌండ్ రికార్డుల ప్రీఫిక్స్‌లను ఇకపై బైట్ ఆఫ్‌సెట్‌ల ద్వారా మ్యాన్యువల్‌గా స్లైస్ చేయాల్సిన అవసరం లేదు.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` మరియు `unknown` యొక్క స్టాండర్డ్ OID కాంస్‌టెంట్లు; `unknown` ప్యారామిటర్ టెక్స్ట్ మరియు బైనరీ ఫార్మట్‌ల రెండూలోనూ టెక్స్ట్‌కు బైండ్ అవుతుంది.

### SCRAM మరియు MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` ను పార్స్, జనరేట్, అవుట్‌పుట్ చేస్తుంది.
- క్లయింట్ మరియు సర్వర్, PBKDF2 అమలు చేయడానికి ముందు పాస్‌వర్డ్‌కు SASLprep (RFC 4013) నార్మలైజేషన్‌ను అన్వయిస్తాయి; నార్మలైజ్ చేయలేకపోతే మూల బైట్‌లకు తిరిగిపోతాయి, PostgreSQL వ్యావహారికత్వానికి అనుగుణంగా.
- `ServerExchange`: మూడు దశల సర్వర్ హ్యాండ్‌షేక్; `client_first` → `server-first-message` తిరిగి ఇస్తుంది, `client_final` ప్రూఫ్‌ను వెరిఫై చేసి `server-final-message` తిరిగి ఇస్తుంది.
- `ClientExchange`: క్లయింట్-సైడ్ హ్యాండ్‌షేక్; `first`, `final_message`, `verify_server_final`.
- `md5_password`: పాత PostgreSQL యొక్క `md5(md5(password || user) || salt)` రెస్పాన్స్‌ను జనరేట్ చేస్తుంది.

### లాజికల్ రిప్లికేషన్

- `ReplMsg`: `CopyBoth` స్ట్రీమ్‌పై `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), `HotStandbyFeedback` (`'h'`); ఎన్కోడింగ్‌లో బాహ్య `CopyData` మార్కర్‌ను వదిలివేస్తుంది, `parse` కూడా ఆ పేలోడ్‌ను స్వీకరిస్తుంది.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, అలాగే v2 స్ట్రీమింగ్ ట్రాన్‌సాక్షన్లు, v3 `BeginPrepare ('b')`/టూ-ఫేజ్ కమిట్, v4 ఎక్స్టెన్షన్‌లో `StreamAbort`; `Prepare` మరియు `StreamPrepare` సమానమైన లేఅవుట్‌ను పంచుకుంటాయి, రెండూ `flag` తో ప్రారంభమవుతాయి. v2 నుండి, స్ట్రీమింగ్ ట్రాన్‌సాక్షన్లు `xid` ను `Message`/`Type`/`Relation` మార్కర్ బైట్‌ల వెంటనే అందిస్తాయి, `parse_in_stream` కూడా అందుబాటులో ఉంటుంది.
- `PgOutputVersion`: `V1` నుండి `V4`; `StreamAbort` v2/v3 లో `xid` మరియు `subxid` మాత్రమే కలిగి ఉంటుంది, v4 లో `abort_lsn` మరియు `abort_time` జోడించబడ్డాయి; ఎన్కోడింగ్ మరియు డీకోడింగ్ ఖచ్చితంగా వెర్షన్ ప్రకారం లేఅవుట్‌ను ఎంచుకుంటాయి.
- `TupleData`, `TupleValue`, `OldTuple`: నాలుగు కాలమ్ విలువ టైప్‌ల `'n'`, `'u'`, `'t'`, `'b'` ఫ్రేమ్ బైట్‌లను జీరో-కాపీ బరోర్‌గా తీసుకుంటాయి.
- `PgLsn`: `X/YYYYYYYY` హెక్సాడెసిమల్ డిస్‌ప్లెయ్ మరియు పార్సింగ్; `PG_EPOCH_UNIX_MICRO` మరియు `PG_EPOCH_UNIX_DAY` 2000-01-01 ఎపాక్స్‌కు సంబంధించిన ఆఫ్‌సెట్‌లను అందిస్తాయి.
