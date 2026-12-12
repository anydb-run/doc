# anydb_pg_proto

PostgreSQL v3 நேர்வடிக் கொள்கையின் தூய Rust பதிவு/வெளியேற்றக் கருவி: முன்புற–பின்புறச் செய்திகள், SCRAM-SHA-256 இருதிசை அழைப்பு, `anydb_base::Datum` உடன் இணையும் உரை மற்றும் பைனரி வடிவங்கள், மேலும் தர்க்க நகலெடுப்புக்குத் தேவையான `CopyBoth` மற்றும் `pgoutput` v1–v4 பதிவு/வெளியேற்றங்கள்.

அசிங்க் இயங்குதளத்தைச் சாராதது; socket-ஐ வைத்திருக்காது. செய்திகள் பெறப்பட்ட பைட்டுகளை நேரடியாகக் கடனாகப் பயன்படுத்துகின்றன; பதிவு அழைப்பாளர் செயல்படுத்திய `WireBuf`-க்கு எழுதப்படுகிறது. வலையமைப்பு அடுக்கு நேரடியாகத் திரட்டப்பட்ட அனுப்புத் தொகுதிகளில் எழுதி, அதே இடத்தில் நான்கு-பைட்டு நீளத்தை மீளெழுதலாம். துண்டித்தல் மற்றும் பைட்டு ஒட்டுதல் வலையமைப்பு அடுக்கால் கையாளப்படுகின்றன; இந்த crate ஒற்றை ஃபிரேம் பைட்டு எண்ணிக்கை மற்றும் அளவுரு எண்ணிக்கையை மட்டுமே சரிபார்க்கிறது.

விரிவாக்க வினவலின் `Parse` அளவுரு OID-கள், `Bind` அளவுரு மதிப்புகள் மற்றும் வடிவமைப்பு குறியீடுகள், வழக்கமான அளவுகளுக்கு (8 அளவுருக்கள், 2 வடிவமைப்பு குறியீடுகள்) நேரடியாக உள்ளொடுக்கமாக வைக்கப்படுகின்றன; ஒவ்வொரு செய்திக்கும் இந்தப் பட்டியல்களுக்காகத் தனித்தனியாக ஹீப் நினைவகம் ஒதுக்கப்படவில்லை. உள்ளொடுக்கத் திறனை மீறினாலே ஹீப்பை நாடுகிறது.

தொடக்க நிலையில் v3.0 முதல் v3.2 வரை ஆதரிக்கப்படுகிறது: `CancelRequest` மற்றும் `BackendKeyData` ஆகியவற்றின் சாவி நீளம் இணையத்தில் உள்ள நீளத்தின்படி பகுப்பாய்வு செய்யப்படுகிறது; v3.2-இல் 4 முதல் 256 பைட்டுகள் வரை சாவிகள் இருக்கலாம். `PG19_PARAMETER_STATUS` ஆனது PG 19 தொடக்கம் நிறைவடைந்த பிறகு திருப்பி அனுப்பப்பட வேண்டிய நிலையான அளவுருக்களைக் குறிப்பிடுகிறது.

## பயன்பாடு

### செய்திகள் மற்றும் ஃபிரேம்கள்

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // தொடக்க அளவுருக்கள் builder-ஐக் கடனாகப் பயன்படுத்துகின்றன; குறியாக்கம் நிறைவடையும் வரை அவை உயிருடன் இருக்க வேண்டும்
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // வினவல் மற்றும் Sync ஆகியவை அருகருகே அமைந்த இரண்டு செய்திகள்; பகுப்பாய்வாளர் அவற்றை ஒரே பைட்டுத் துண்டிலிருந்து தொடர்ச்சியாக எடுத்துக்கொள்கிறது
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // விரிவாக்க முழு எண்கள் நிலையான OID மற்றும் பெருமுனை இருபத்துருவியல் வடிவத்தைப் பயன்படுத்துகின்றன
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

முழுமையான எடுத்துக்காட்டு `examples/wire_round_trip.rs`-இல் உள்ளது.

பிரிப்பு முடிவுகள் உள்ளீட்டு பைட்டுகளைக் கடனாகப் பயன்படுத்துவதால், அடுத்த பகுப்பாய்வுக்கு முன் முந்தைய செய்தியைக் கைவிட வேண்டும்.

### அங்கீகாரம்

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // நடைமுறைப் பயன்பாட்டில் verifier ஆனது pg_authid-இலிருந்து பெறப்படுகிறது
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // மீளாக்கத்தை எளிதாக்குவதற்காக நிலையான nonce பயன்படுத்தப்படுகிறது; சேவையகம் ServerExchange::random-ஐப் பயன்படுத்தலாம்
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

முழுமையான எடுத்துக்காட்டு `examples/scram_handshake.rs`-இல் உள்ளது.

## இடைமுகம்

### தொடக்கம் மற்றும் முன்பக்கம்

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-இன் `secret` என்பது கடனாகப் பெறப்பட்ட slice ஆகும், நீள வரம்பு 4 முதல் 256 பைட்டுகள். தொடக்க அளவுருக்கள் `user`, `database`, `options`, `application_name` அணுகலிகளை வழங்குகின்றன.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: நெறிமுறைப் பதிப்பு எண்கள்; `SslRequest { direct }` என்பது முதல் பைட்டே TLS ClientHello ஆக இருக்கும் நேரடி TLS இணைப்பைக் குறிக்கிறது.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 தொடக்கப் பேச்சுவார்த்தை அளவுருக்கள்.
- `StartupParamBuilder`: `name\0value` அளவுரு இணைகளை ஒன்றிணைக்கிறது; `StartupParam` அதன் பைட்டுகளைக் கடனாகப் பயன்படுத்தி தொடர்ச்சியாக முன்னேறுகிறது.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: பகிரப்பட்ட `p` குறியைத் தெளிவுரை/MD5 கடவுச்சொல் அல்லது SASL பதிலாக எதன்படி பகுப்பாய்வு செய்வதைத் தேர்ந்தெடுக்கிறது.

### பின்பக்கம்

- `BeMessage`: அனைத்து `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: முழுமையான `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` புலங்கள்.
- `SqlState`: ஐந்து பைட்டுகளைக் கொண்ட SQLSTATE; பொதுவாகப் பயன்படுத்தப்படும் நிலைமைகள் தொடர்புடைய மாறிகளாக வழங்கப்படுகின்றன; பரிவர்த்தனை நேரவரம்பு `25P04`, வெற்றுப் பரிவர்த்தனை நேரவரம்பு `25P03`, பூட்டு கிடைக்காத நிலை `55P03`, வெற்று இணைப்பு நேரவரம்பு `57P05`, தோல்வியடைந்த பரிவர்த்தனை `25P02`, சிக்கல் நிலை `40P01` மற்றும் செயலிலுள்ள பரிவர்த்தனைக்குள் செயல்பாடுகள் தடைசெய்யப்பட்ட நிலை `25001` ஆகியவை இதில் அடங்கும்.
- `FieldDescription`: கிளைப்பெயர், அட்டவணை OID, பண்பு எண், வகை OID, அகலம், வகை அலங்காரம் மற்றும் வடிவமைப்பு; `new_array` ஒருபரிமாண அணி கிளையை உருவாக்குகிறது; கூறு வகைக்கு அணி OID இல்லையெனில் `None` திருப்பி வழங்கப்படுகிறது.

### குறியாக்கம் மற்றும் வரம்புகள்

- `WireBuf`: குறியாக்க இலக்கு இடைமுகம்; `Vec<u8>` என்பது இயல்புநிலைச் செயலாக்கம்; நெட்வொர்க் அடுக்கு, செய்திகளை நேரடியாக அனுப்புத் தொகுப்புகளில் எழுத, தொகுத்து வைக்கப்பட்ட அனுப்புத் தொகுப்புகளுக்கு இதைச் செயல்படுத்தலாம்.
- `MAX_FRAME_LEN`: இயல்புநிலை ஒற்றை-ஃபிரேம் மேல்வரம்பு 64 MiB; அறிவிக்கப்பட்ட நீளம் இந்த மேல்வரம்பை மீறினால் நிராகரிக்கப்படுகிறது.
- `MAX_UNAUTH_FRAME_LEN`: அங்கீகாரம் நிறைவடையும் முன் ஒற்றை-ஃபிரேம் மேல்வரம்பு 16 KiB; அங்கீகரிக்கப்படாத இணைப்புகள் பஃபரை அளவுக்கு அதிகமாகப் பெரிதாக்குவதைத் தடுக்கிறது.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: அளவுருக்கள், முடிவுக் கிளைகள் மற்றும் அணி கூறுகளின் எண்ணிக்கைக்கான மேல்வரம்புகள்.
- `MAX_SASL_METHOD`: ஒரு அங்கீகாரக் கோரிக்கையில் அறிவிக்கப்படக்கூடிய SASL வழிமுறைகளின் அதிகபட்ச எண்ணிக்கை.
- `MAX_STARTUP_PACKET_LEN` — தொடக்கப் பொட்டலத்தின் அதிகபட்ச நீளம்; PostgreSQL-இன் 10000 பைட்டுகளுடன் பொருத்தமானது.

### வகை OID மற்றும் Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len` — ஸ்கேலர் OID மற்றும் அரே OID ஆகியவற்றுக்கான ஒருங்கிணைந்த பொருத்தம்; `anydb_pg_err::OidMap` மற்றும் `SqlType` ஆகியவற்றை நேரடியாக மறுபயன்படுத்தி, மீண்டும் மீண்டும் வரும் அரே OID அட்டவணையைப் பராமரிக்காது; `typlen` நிலையான அகல வகைகளை மட்டுப்படுத்தும், `cstring`-க்கு `-2`, `vector`-க்கு மாறுபடும் நீளம்.
- `DynamicOidMap` — நகல் ஓட்டத்தில் உள்ள `Type ('Y')` மூலம் வெளியீட்டுப் பக்கத்தின் இயங்கு OID-களைக் கற்றுக்கொண்டு, OID அல்லது வகைப் பெயரை அடிப்படையாகக் கொண்டு `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` மற்றும் `vector` ஆகியவற்றை இருதிசைத் தேடலாகக் கண்டறியும்.
- `encode_datum_text`, `encode_datum_binary` — முழு எண்களை `itoa` மூலமும், மிதவை எண்களை `zmij` மூலமும் நேரடியாக வெளியீட்டு மறைவிடத்தில் எழுதும்.
- `encode_datum_typed` — நெடுந்திணை வகையின்படி `inet` மற்றும் `cidr` ஆகியவற்றின் உரை முன்னொட்டுகளையும், இருபதிவு `is_cidr` குறியீட்டையும் வேறுபடுத்தும்; `timestamptz` உரைக்கு `+00` இடப்பெயர்ச்சியைச் சேர்க்கும்.
- `DecodeBuf` — உரை மற்றும் இருபதிவு விலக்குதல்; உரை மற்றும் பைட் தொடர்கள் உள்ளீட்டைப் பகிரப்படுவனாகப் பயன்படுத்துகின்றன, `numeric`, தப்பிப்புறையாக்கப்பட்ட `bytea`, `vector` மற்றும் இருபதிவு `varbit` ஆகியவை உள் மறைவிடத்தைப் பகிரப்படுவனாகப் பயன்படுத்துகின்றன.
- `bool`, அனைத்து முழு எண் அகலங்கள், `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` மற்றும் `numeric` ஆகியவற்றைப் போக்கெடுக்கும்.
- `pg_lsn`-ஐ `Uint8`-ஆகவும், `varbit` உரையை `Text`-ஆகவும் விலக்கும்; இவ்விரண்டும் `Datum`-இல் தனித்தனி மாறுபாடுகளைக் கொண்டிருக்கவில்லை.
- `timestamp`-இன் `infinity` மற்றும் பலபரிமாண அரேகள் `Datum` வெளிப்பாட்டு வரம்பிற்குள் வராது; `Unsupported` பிழையைத் திருப்பி வழங்கும்.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary` — ஒருபரிமாண அரேகளின் உரை மற்றும் இருபதிவு வடிவங்கள்; ஒவ்வொரு உறுப்பும் அதன் அறிவிக்கப்பட்ட வகையின்படி குறியாக்கப்படும்.
- `encode_record_binary`, `decode_record_binary` — அடையாளமற்ற கலப்பு `record` (OID 2249)-இன் இருபதிவுப் புலத் தொடர்; புலச் சுமைகள் தங்களுடைய வகைகளின்படி அப்படியே பாதுகாக்கப்படும், மேலும் `text[]` போன்ற அரேகளை உள்ளடக்கலாம்.
- `encode_record_array_binary`, `decode_record_array_binary` — `_record` அரே (OID 2287)-இன் இருபதிவு நிகர்போக்கு; அரே தலை மற்றும் ஒவ்வொரு உறுப்பின் நீளமும் நிலையான அகலக் கட்டமைப்பால் ஒரே மாதிரியாகப் பகுப்பாய்வு செய்யப்படும்.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead` — `zerocopy` நிலையான அகலக் கட்டமைப்புகள்; பெருமுனை `I32`/`U32`-ஐப் பயன்படுத்தும். அரே மற்றும் கலப்பு பதிவுகளின் முன்னொட்டுகள் இனி பைட் இடப்பெயர்ச்சியின் அடிப்படையில் கைமுறையாக வெட்டுவதில்லை.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID` — `record`, `_record` மற்றும் `unknown` ஆகியவற்றுக்கான தரப்படுத்தப்பட்ட OID மாறிலிகள்; `unknown` அளவுரு உரை மற்றும் இருபதிவு வடிவங்கள் இரண்டிலும் உரையாகப் பிணைக்கப்படும்.

### SCRAM மற்றும் MD5

- `ServerSecret` — `SCRAM-SHA-256$<iteration_count>:<salt>$<StoredKey>:<ServerKey>`-ஐப் பகுப்பாய்வு செய்து, உருவாக்கி, வெளியிடும்.
- கிளையும் சர்வரும் PBKDF2-க்கு முன்பு கடவுச்சொல்லில் SASLprep (RFC 4013)-ஐப் பயன்படுத்துகின்றன; நியமனமாக்க முடியாதபோது PostgreSQL-ஐப் போலவே அசல் பைட்டுகளுக்குத் திரும்பும்.
- `ServerExchange` — சர்வரின் மூன்று-படி நிலைப்புத்தல்; `client_first`-ஐ `server-first-message` என்று திருப்பி வழங்கும், `client_final` சான்றைச் சரிபார்த்து `server-final-message`-ஐத் திருப்பி வழங்கும்.
- `ClientExchange` — கிளையின் நிலைப்புத்தல்; `first`, `final_message`, `verify_server_final`.
- `md5_password` — PostgreSQL-இன் பழைய `md5(md5(password || user) || salt)` பதிலை உருவாக்கும்.

### தர்க்க ரீதியான நகலெடுத்தல்

- `ReplMsg` — `CopyBoth` ஓட்டத்தில் உள்ள `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) மற்றும் `HotStandbyFeedback` (`'h'`); குறியாக்கும்போது வெளிப்புற `CopyData` குறிப்பு இடம்பெறாது, `parse`-மும் அதன் சுமையை மட்டுமே ஏற்றுக்கொள்ளும்.
- `PgOutputMsg` — `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate` மற்றும் v2 ஓட்டப் பரிவர்த்தனைகள், v3 `BeginPrepare ('b')`/இருபடி நிலை மற்றும் v4 விரிவாக்கமான `StreamAbort`; `Prepare` மற்றும் `StreamPrepare` ஆகியவற்றின் அமைப்பு ஒரே மாதிரியானது, இரண்டுமே `flag`-ஆல் தொடங்கும். v2 முதல் ஓட்டப் பரிவர்த்தனைகள் `Message`/`Type`/`Relation` குறியீட்டுப் பைட்டுகளுக்குப் பின்னால் உடனடியாக `xid`-ஐக் கொண்டிருக்கும்; `parse_in_stream`-மும் வழங்கப்படும்.
- `PgOutputVersion` — `V1` முதல் `V4` வரை; v2/v3-இல் `StreamAbort`-க்கு `xid` மற்றும் `subxid` மட்டுமே இருக்கும், v4-இல் `abort_lsn` மற்றும் `abort_time` கூடுதலாகச் சேர்க்கப்படும்; குறியாக்கமும் விலக்குதலும் பதிப்பின்படி அமைப்பைக் கடுமையாகத் தேர்ந்தெடுக்கும்.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` எனும் நான்கு வகை நெடுகிலை மதிப்புகள் பூஜ்யப்பிரதியில் கேட்வே பைட்டுகளை நகல்பெற்றுப் பயன்படுத்துகின்றன.
- `PgLsn`: `X/YYYYYYYY` பதினாறு-அடிப்படை காட்சிப்படுத்தல் மற்றும் பகுப்பாய்வு; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` ஆகியவை 2000-01-01 காலகணக்குத் தொடக்க இடப்பெயர்ச்சியை வழங்குகின்றன.
