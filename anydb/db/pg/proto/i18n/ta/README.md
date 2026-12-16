# anydb_pg_proto

PostgreSQL v3 வயர் புரோட்டோக்கோளுக்கான தூய Rust கோடெக்: முன்பிரிவும் பின்பிரிவும் செய்திகள், இருபுற SCRAM-SHA-256 கைகூடல், `anydb_base::Datum`-உடன் இணைபுரிந்து பணிபுரியும் உரை மற்றும் இருவிளைவூட்டல் வடிவங்கள், கருப்பொருள் நகலெழுத்தலுக்கான `CopyBoth` மற்றும் `pgoutput` v1–v4 கோடெக்ஸ்.

சமச்சீர் இயக்கநேர நம்பிக்கை இல்லை, சாக்கெட் உரிமை இல்லை. செய்திகள் பெறப்பட்ட நிரலை நேரடியாக அடுத்தும் (borrow) பயன்படுத்துகின்றன; ஆக்கம் அருள்நிறைவேற்றிய `WireBuf`-இல் எழுதுகிறது, வலை அடுக்குநிலை இதை நேரடியாக குவிப்பு அனுப்புதல் குவிவரங்களில் எழுதி, நான்கு-பைட் நீளத்தை இடத்தில் மீட்டெடுக்கலாம். கட்டுப்பாடு (framing) மற்றும் இணைத்தல் (coalescing) வலை அடுக்குநிலையால் கையாவிக்கப்படுகிறது; இந்த முகவுரை ஒவ்வொரு கட்டமும் பைட் எண்ணிக்கைகளையும் அளவுரு எண்ணிக்கைகளையும் மட்டும் சரிபார்க்கிறது.

பெரிதளவூட்டல் (extended) வினவல்களுக்கு, `Parse` அளவுரு OIDகள், `Bind` அளவுரு மதிப்புகள், மற்றும் வடிவக் குறியீடுகள் பொதுவான அளவுகள் வரை (8 அளவுருக்கள், 2 வடிவக் குறியீடுகள்) நேரடியாக (inline) சேமிக்கப்படுகின்றன; இந்தப் பட்டிகளுக்கான ஒவ்வொரு செய்தியாக திசைமுறை (heap) ஒதுக்கீடு செய்யப்படுவதில்லை. நேரடியான திறன் (inline capacity) மீறினால் மட்டுமே திசைமுறை ஒதுக்கீடு நிகழ்கிறது.

தொடக்கக் கட்டம் v3.0 முதல் v3.2 வரை ஆதரிக்கிறது: `CancelRequest` மற்றும் `BackendKeyData`-இன் சாவி நீளம் வயர்-இல் இருந்து (on-wire length) கணக்கிடப்படுகிறது, மேலும் v3.2 4 முதல் 256 பைட் வரை சாவிக்களை சுமக்கக்கூடியது. `PG19_PARAMETER_STATUS` PG 19 தொடக்கம் முடிவடைந்த பிறகு சேவையகம் அறிவிக்க வேண்டிய வழக்கமான அளவுருக்களைப் பட்டியலிடுகிறது.

## பயன்பாடு

### செய்திகள் மற்றும் கட்டங்கள்

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // தொடக்க அளவுருக்கள் உருவாக்கியிலிருந்து (builder) அடுத்தும் பயன்படுத்தப்படுகின்றன; ஆக்கம் முடிவதற்கு முன் அவை வாழ்க்கைநேரத்தில் இருக்க வேண்டும்
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query மற்றும் Sync அருகருகிலுள்ள இரு செய்திகள்; கருவொச்சி (parser) ஒரே நிரல் பகுதியில் (byte slice) தொடர்ச்சியாக அவற்றை நீக்குகிறது
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // நீளமான முழு எண்கள் நிலையான OID-ஐ மற்றும் பெரிய-முனை (big-endian) இருவிளைவூட்டல் வடிவத்தைப் பயன்படுத்துகின்றன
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

`examples/wire_round_trip.rs` ஆகிய முழுமையான எடுத்துக்காட்டைக் காணவும்.

புவிடம் செய்யப்பட்ட முடிவுகள் உள்ளீட்டுப் பைட்‌களை மேற்கோளாகப் பயன்படுத்துவதால், அடுத்த புவிடப்படுத்தலை முன்செய்யுமிடையே முந்தைய செய்தியை அகற்ற வேண்டும்.

### அங்கீகாரம்

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // உற்பத்தியில், சரிபார்ப்பு கருவி pg_authid இலிருந்து பெறப்படுகிறது
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // நிலையான nonce செயல்முறையை மீள்பணியாக்கத்தக்கதாக வைத்திருக்கிறது; சர்வர் ServerExchange::random இல் மாற்றலாம்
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

`examples/scram_handshake.rs` ஆகிய முழுமையான எடுத்துக்காட்டைக் காணவும்.

## API

### துவக்கம் மற்றும் முன்பக்கம்

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-இல் உள்ள `secret` என்பது 4 முதல் 256 பைட் வரையிலான நீள அளவீட்டு வரம்புடன் கூடிய ஒரு மேற்கோள் துண்டு. துவக்க அளவீடுகள் `user`, `database`, `options`, மற்றும் `application_name` அணுகிகளை வெளிப்படுத்துகின்றன.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: நெறிமறைப்பு பதிப்பு எண்கள்; `SslRequest { direct }` முதல் பைட் TLS ClientHello ஆகும் நேரடி TLS இணைப்பை அடையாளப்படுத்துகிறது.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 துவக்க உடன்பாட்டு அளவீடுகள்.
- `StartupParamBuilder`: `name\0value` அளவீட்டு ஜோடிகளை இணைக்கிறது; `StartupParam` அதன் பைட் தொடர்நெட்டியை மேற்கோளாகப் பயன்படுத்துகிறது.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: பகிரப்பட்ட `p` குறியீடு ஒரு அடிப்படை/MD5 கடவுச்சொல்லாகவா அல்லது SASL பதிலாகவா புவிடப்படுத்தப்பட வேண்டும் என்பதைத் தேர்ந்தெடுக்கிறது.

### பின்பக்கம்

- `BeMessage`: அனைத்து `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` செய்தி வகைகளும்.
- `ErrorResponse`: முழு `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` புலங்களும்.
- `SqlState`: ஐந்தெழுத்து SQLSTATE; பொதுவான நிலைகள் தொடர்புடைய மாறிலிகளாக கிடைக்கின்றன; பரிமாற்ற நேர வரம்பு மீறல் `25P04`, பரிமாற்றத்தில் இயக்குநிலை நேர வரம்பு மீறல் `25P03`, திறன் இல்லாமை `55P03`, இயக்குநிலை அமர்வு நேர வரம்பு மீறல் `57P05`, தோல்வியடைந்த பரிமாற்றம் `25P02`, மரணசக்தி `40P01`, மற்றும் செயலில் உள்ள பரிமாற்றத்தில் செயல்நடத்தை தடைப்படுத்தப்பட்டது `25001` உட்பட.
- `FieldDescription`: நெடுவரிசை பெயர், சட்டகம் OID, தகுதல் எண், வகை OID, அகலம், வகை திருத்தி, மற்றும் வடிவம்; `new_array` ஒரு-அளவு அணி நெடுவரிசையை உருவாக்குகிறது, உருளை வகைக்கு அணி OID இல்லையெனில் `None` திருப்புகிறது.

### மூடியல் மற்றும் வரம்புகள்

- `WireBuf`: மூடியல் இலக்கு இடைமுகம்; `Vec<u8>` இன்மையல் செயல்முறையீடு; வலய அடுக்கு திரட்டிய அனுப்புநர் ஊகங்களுக்காக இதை செயல்முறைப்படுத்தி செய்திகளை நேரடியாக ஊகத்தில் எழுத முடியும்.
- `MAX_FRAME_LEN`: ஒரு ஃப்ரேமைக்கான இயல்புநிலை வரம்பு 64 MiB; இந்த வரம்பை மீறும் தோக்கப்பட்ட நீளம் நிராகரிக்கப்படும்.
- `MAX_UNAUTH_FRAME_LEN`: அங்கீகாரம் முழுமையாகும் முன் ஒரு ஃப்ரேமைக்கான 16 KiB வரம்பு, அங்கீகாரமில்லாத இணைப்புகள் ஊக பயன்பாட்டை பெரிதாக்குவதை தடுக்கிறது.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: அளவீட்டு எண்ணிக்கை, முடிவு நெடுவரிசை எண்ணிக்கை, மற்றும் அணி உருளை எண்ணிக்கைக்கான மேல் வரம்புகள்.
- `MAX_SASL_METHOD`: ஒரு அங்கீகார கோரிக்கையில் அறிவிக்கப்படும் SASL வழிமுறைகளின் எண்ணிக்கைக்கான மேல் வரம்பு.
- `MAX_STARTUP_PACKET_LEN`: அதிகபட்சம் தொடக்க தொகுதி அளவு, PostgreSQL-இன் 10000 பைட்டுகளுக்கு இணைந்துள்ளது.

### வகை OIDs மற்றும் Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: தளர்வு மற்றும் அணி OIDs இடையே இணைந்த ஒத்திப்பாடு, நகல் அணி OID அட்டவணையை பராமரிக்காமல் `anydb_pg_err::OidMap` மற்றும் `SqlType` ஐ நேரடியாக மீள்பயன்படுத்துகிறது; `typlen` நிலையான அகல வகைகளை உள்ளடக்கியது, `cstring` `-2`, `vector` மாறுபடும் நீளம்.
- `DynamicOidMap`: நகல் ஓட்டத்தில் `Type ('Y')` அடிப்படையில் வெளியீட்டாளரிடமிருந்து இயக்குநிலை OIDs கற்றுக்கொள்கிறது; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, மற்றும் `vector` க்கு OID அல்லது வகை பெயரால் இரு திசை குறிப்பு ஆதரவு.
- `encode_datum_text`, `encode_datum_binary`: முழுஎண்கள் `itoa` மூலமும், தசம எண்முகப்பு எண்கள் `zmij` மூலமும் வெளியீட்டு முன்காப்பில் நேரடியாக எழுதப்படுகின்றன.
- `encode_datum_typed`: அலகு வகையின் அடிப்படையில், `inet` மற்றும் `cidr` ஆகியவற்றுக்கு இடையே நகலிய முன்னொட்டு மற்றும் இரும `is_cidr` குறியீடு வேறுபடுத்தப்படுகிறது; `timestamptz` நகலியத்திற்கு `+00` இடைவெளி சேர்க்கப்படுகிறது.
- `DecodeBuf`: நகலிய மற்றும் இரும டெக்காடிங்; நகலிய மற்றும் உட்காட்சி வரிசைகள் உள்ளீட்டிலிருந்து கடன்பெறுகின்றன, `numeric`, தவிர்க்கப்பட்ட `bytea`, `vector`, மற்றும் இரும `varbit` உள் முன்காப்பிலிருந்து கடன்பெறுகின்றன.
- `bool`, அனைத்து முழுஎண் அகலங்களும், `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, மற்றும் `numeric` ஆகியவற்றை உள்ளடக்குகிறது.
- `pg_lsn` `Uint8` ஆகவும், `varbit` நகலியம் `Text` ஆகவும் டெக்காட் செய்யப்படுகிறது; இரண்டிற்கும் `Datum`-ல் தனிப்பட்ட வகை இல்லை.
- `timestamp`-க்கு `infinity` மற்றும் பன்முக வரிசைகள் `Datum`-ன் வெளிப்படுத்தக்கூடிய வரம்பை மீறுகின்றன; `Unsupported` பிழை திருப்பித் தரப்படுகிறது.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ஒரு-பரிமாண வரிசைகளுக்கான நகலிய மற்றும் இரும வடிவங்கள், ஒவ்வொரு கூறையும் அதன் அறிவிக்கப்பட்ட வகைக்கு ஏற்ப குறியீட்டுப்படுத்துகிறது.
- `encode_record_binary`, `decode_record_binary`: பெயர்சொல்லப்படாத கலப்பு வகை `record` (OID 2249)-க்கான இரும புலவரிசை; புலப்பொருட்கள் அவற்றின் தனித்தனி வகைகளின்படி மாற்றமின்றி வைக்கப்படுகின்றன, `text[]` போன்ற வரிசைகள் தழுவப்படலாம்.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` வரிசைகளுக்கான (OID 2287) இருமச் சுற்றுப்பயணம்; வரிசை தலைப்பும் ஒவ்வொரு கூறு அளவும் நிலையான அளவு கட்டமைப்பு மூலம் ஒருங்கிணைந்த முறையில் பகுப்பாய்வு செய்யப்படுகின்றன.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: big-endian `I32`/`U32`-ஐப் பயன்படுத்தும் `zerocopy` நிலையான அளவு கட்டமைப்புகள்; வரிசை மற்றும் கலப்பு-வகை முன்னொட்டுகள் இனி உண்மையளவு வெட்டு மூலம் கைமுறையாக வெட்டப்படவில்லை.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record`, மற்றும் `unknown`-க்கான தர OID மாறிலிகள்; `unknown` அளவுருக்கள் நகலிய மற்றும் இரும வடிவங்களிபும் நகலியமாக இணைக்கப்படுகின்றன.

### SCRAM and MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`-ஐ பகுப்பாய்வு, உருவாக்கம், மற்றும் வெளியீடு.
- வாடிக்கையாளரும் சேவையாளரும் PBKDF2-க்கு முன் கடவுச்சொல்லுக்கு SASLprep (RFC 4013)-ஐ நிறைவேற்றுகின்றனர்; சீரமைப்பு சாத்தியமில்லையெனில் உட்காட்சி எண்வரிசைகளுக்கு மாற்றாகவும், PostgreSQL-உடன் ஒத்த முறையில் செயல்படுகிறது.
- `ServerExchange`: மூன்று-படி சேவையாளர் பக்க கைமாற்று; `client_first` `server-first-message`-ஐ திருப்பித் தருகிறது, `client_final` சாட்சியத்தை உறுதிப்படுத்தி `server-final-message`-ஐ திருப்பித் தருகிறது.
- `ClientExchange`: வாடிக்கையாளர் பக்க கைமாற்று; `first`, `final_message`, `verify_server_final`.
- `md5_password`: பாரம்பரிய PostgreSQL `md5(md5(password || user) || salt)` விடையை உருவாக்குகிறது.

### மனோபூர்வ நகல்

- `ReplMsg`: `CopyBoth` ஸ்ட்ரீமில் `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), மற்றும் `HotStandbyFeedback` (`'h'`); குறியாக்கம் வெளி `CopyData` குறியீட்டை விட்டுவிடுகிறது, மேலும் `parse` தரவுகூடத்தை ஒரேபடி ஏற்கிறது.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, மேலும் v2 ஸ்ட்ரீமிங் பரிமாற்றங்கள், v3 `BeginPrepare ('b')`/இரட்டை-நிலை, மற்றும் v4-விரிவாக்கம் `StreamAbort`; `Prepare` மற்றும் `StreamPrepare` ஒரே அமைப்பைப் பகிர்ந்து கொள்கின்றன, இரண்டும் `flag` இலிருந்து தொடங்குகின்றன. v2 முதல், ஸ்ட்ரீமிங் பரிமாற்றங்கள் `xid` ஐ `Message`/`Type`/`Relation` குறிப்பு எண்மையின் உடனடியாகப் பின்னே வைக்கின்றன, மேலும் `parse_in_stream` வழங்கப்படுகிறது.
- `PgOutputVersion`: `V1` முதல் `V4` வரை; `StreamAbort` v2/v3 இல் `xid` மற்றும் `subxid` மட்டுமே கொண்டு செல்கிறது, v4 இல் `abort_lsn` மற்றும் `abort_time` சேர்க்கப்படுகிறது; குறியாக்கமும் தகவல்புலக்கமும் பதிப்புக்கேற்ப அமைப்பை கடுமையாகத் தேர்வுசெய்கின்றன.
- `TupleData`, `TupleValue`, `OldTuple`: நான்கு நெடுகில மதிப்பு வகைகள் `'n'`, `'u'`, `'t'`, `'b'` களுக்கான பகுதிப்பக்கங்கள் மீதான நூலில்லை-நகல் கொள்முதல்.
- `PgLsn`: `X/YYYYYYYY` ஐ அறக்குறியாக்கத்தில் தாக்கல் செய்வதும் புலவிடுப்பதும்; `PG_EPOCH_UNIX_MICRO` மற்றும் `PG_EPOCH_UNIX_DAY` 2000-01-01 தொடக்கக்காலத்திலிருந்து இடப்பெயர்ச்சிகளை வழங்குகின்றன.
