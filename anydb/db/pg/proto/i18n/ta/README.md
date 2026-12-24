# anydb_pg_proto

தூய Rust-இல் உருவாக்கப்பட்ட PostgreSQL v3 வயர் புரோட்டோகால் என்கோடர்/டிகோடர்: முன்பக்க மற்றும் பின்பக்க செய்திகள், இருதிசை SCRAM-SHA-256 கைகுலுக்கல், `anydb_base::Datum` உடன் இடைவினைபுரியும் உரை மற்றும் பைனரி வடிவங்கள், மேலும் தர்க்கபூர்வ நகலெடுப்புக்கான `CopyBoth` மற்றும் `pgoutput` v1–v4 என்கோடர்கள் ஆகியவற்றை ஆதரிக்கிறது.

அசிங்க்ரனஸ் ரன்டைம் சார்புகள் இல்லை; socket-ன் உரிமையை வைத்திருக்காது. பெறப்பட்ட பைட்டுகளைச் செய்திகள் நேரடியாகக் கடனாகப் பயன்படுத்துகின்றன; குறியாக்கம் அழைப்பாளர் செயல்படுத்திய `WireBuf`-க்கு எழுதப்படுகிறது, வலைப்புல அடுக்கு அதை நேரடியாகப் பூல் செய்யப்பட்ட அனுப்புதல் பஃபருக்கு எழுதி, நான்கு-பைட் நீளப் புலத்தை அங்கேயே நிரப்பலாம். ஃபிரேமிங் மற்றும் ஒருங்கிணைப்பு வலைப்புல அடுக்கால் கையாளப்படுகிறது; இந்த crate ஒவ்வொரு ஃபிரேமின் பைட் எண்ணிக்கையையும் அளவுருக்களின் எண்ணிக்கையையும் மட்டுமே சரிபார்க்கிறது.

விரிவாக்கப்பட்ட வினவல்களுக்கு, `Parse`-இன் அளவுரு OID-கள், `Bind`-இன் அளவுரு மதிப்புகள் மற்றும் வடிவக் குறியீடுகள் பொதுவான அளவுகளுக்குள் உள்ளக முறையில் சேமிக்கப்படுகின்றன (8 அளவுருக்கள், 2 வடிவக் குறியீடுகள்); ஒவ்வொரு செய்திக்கும் இந்தப் பட்டியல்களுக்கு heap-இல் இடம் ஒதுக்கப்படுவதில்லை. உள்ளக வசதியை மீறும்போது மட்டுமே heap ஒதுக்கீடு தூண்டப்படும்.

தொடக்க நிலையில் v3.0 முதல் v3.2 வரை ஆதரிக்கப்படுகிறது: `CancelRequest` மற்றும் `BackendKeyData` ஆகியவற்றின் சாவி நீளம் ஆன்லைன் நீளத்திலிருந்து பகுப்பாய்வு செய்யப்படுகிறது, v3.2-இல் 4 முதல் 256 பைட்டுகள் வரையிலான சாவிகளைச் சுமக்க முடியும். `PG19_PARAMETER_STATUS` என்பது PG 19 தொடக்கம் நிறைவடைந்த பிறகு சர்வர் அறிவிக்க வேண்டிய நிலையான அளவுருக்களைப் பட்டியலிடுகிறது.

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
  // தொடக்க அளவுருக்கள் builder-இலிருந்து கடனாகப் பெறப்படுகின்றன; குறியாக்கம் முடியும் வரை அவை நிலைத்திருக்க வேண்டும்
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query மற்றும் Sync என்பவை அடுத்தடுத்த இரண்டு செய்திகள்; பகுப்பாய்வாளர் ஒரே பைட் துண்டிலிருந்து அவற்றைத் தொடர்ச்சியாகப் பெறுகிறது
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // விரிவாக்கப்பட்ட முழு எண்கள் நிலையான OID மற்றும் பெருமுனைப் பைனரி வடிவத்தைப் பயன்படுத்துகின்றன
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

முழுமையான எடுத்துக்காட்டுக்கு `examples/wire_round_trip.rs`-ஐப் பார்க்கவும்.

டிகோடிங் முடிவுகள் உள்ளீட்டு பைட்டுகளிலிருந்து கடனாகப் பெறப்படுவதால், அடுத்த பகுப்பாய்வுக்கு முன் முந்தைய செய்தியைக் கைவிட வேண்டும்.

### அங்கீகாரம்

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // உற்பத்திச் சூழலில், சரிபார்ப்பாளர் pg_authid-இலிருந்து பெறப்படுகிறது
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // நிலையான nonce மறுஉருவாக்கத்தக்க தன்மையை உறுதிசெய்கிறது; சர்வர் ServerExchange::random-க்கு மாறலாம்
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

முழுமையான எடுத்துக்காட்டுக்கு `examples/scram_handshake.rs`-ஐப் பார்க்கவும்.

## API

### துவக்கம் மற்றும் முன்பக்கம்

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest` ஆகியவற்றைக் கொண்டுள்ளது; `CancelRequest`-இலுள்ள `secret` கடனாகப் பெறப்பட்ட துண்டாகும், அதன் நீளம் 4 முதல் 256 பைட்டுகளுக்கு மட்டுமே வரையறுக்கப்பட்டுள்ளது. தொடக்க அளவுருக்கள் `user`, `database`, `options` மற்றும் `application_name` அணுகல் வழிமுறைகளை வழங்குகின்றன.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: புரோட்டோகால் பதிப்பு எண்கள்; `SslRequest { direct }` நேரடி TLS இணைப்பைக் குறிக்கிறது, அதன் முதல் பைட் TLS ClientHello ஆகும்.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 துவக்க உடன்பாட்டு அளவீடுகள்.
- `StartupParamBuilder`: `name\0value` அளவுரு இணைகளை ஒன்றிணைக்கிறது; `StartupParam` அதன் பைட் இடைவெளியாளரை கடனாகப் பயன்படுத்துகிறது.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: பகிரப்பட்ட `p` குறியீடு வெளிப்படையான/MD5 கடவுச்சொல்லாகவோ அல்லது SASL பதிலாகவோ பகுப்பாய்வு செய்யப்படுவதைத் தீர்மானிக்கிறது.

### பின்பக்கம்

- `BeMessage`: அனைத்து `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` ஆகியவற்றைக் கொண்டுள்ளது.
- `ErrorResponse`: முழுமையான `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` புலங்கள்.
- `SqlState`: ஐந்து-பைட் SQLSTATE; பொதுவான நிலைமைகள் தொடர்புடைய மாறிகளாக வழங்கப்படுகின்றன; பரிவர்த்தனை காலமீடு `25P04`, இயக்கமற்ற பரிவர்த்தனை காலமீடு `25P03`, பூட்டம் கிடைக்காத நிலை `55P03`, இயக்கமற்ற உரையாடல் காலமீடு `57P05`, பரிவர்த்தனை தோல்வி `25P02`, சிக்கல் `40P01`, மேலும் செயலிலுள்ள பரிவர்த்தனையில் தடைசெய்யப்பட்ட செயல்பாடு `25001` ஆகியவை அடங்கும்.
- `FieldDescription`: நிரல் பெயர், அட்டவணை OID, பண்பு எண், வகை OID, அகலம், வகை மாற்றியமைப்பு மற்றும் வடிவம்; `new_array` ஒருபரிமாண அணி நிரலை உருவாக்குகிறது, உறுப்பு வகைக்கு அணி OID இல்லையெனில் `None`-ஐத் திருப்பி வழங்குகிறது.

### மூடியல் மற்றும் வரம்புகள்

- `WireBuf`: குறியாக்க இலக்கு இடைமுகம்; `Vec<u8>` இதன் இயல்புநிலை செயல்பாடு; வலைப்புல அடுக்கு பூல் செய்யப்பட்ட அனுப்புதல் பஃபருக்காக இந்த இடைமுகத்தைச் செயல்படுத்தி, செய்திகளை நேரடியாகப் பஃபருக்கு எழுதலாம்.
- `MAX_FRAME_LEN`: ஒவ்வொரு ஃபிரேமுக்கும் இயல்புநிலை மேல்வரம்பு 64 MiB; இதை மீறும் அறிவிக்கப்பட்ட நீளம் நிராகரிக்கப்படும்.
- `MAX_UNAUTH_FRAME_LEN`: அங்கீகாரம் நிறைவடையும் முன் ஒவ்வொரு ஃபிரேமுக்கும் மேல்வரம்பு 16 KiB, இது அங்கீகரிக்கப்படாத இணைப்புகள் பஃபர் பயன்பாட்டை அதிகரிப்பதைத் தடுக்கிறது.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: அளவுருக்களின் எண்ணிக்கை, முடிவு நிரல்களின் எண்ணிக்கை மற்றும் அணி உறுப்புகளின் எண்ணிக்கை ஆகியவற்றின் மேல்வரம்புகள்.
- `MAX_SASL_METHOD`: ஒரே அங்கீகாரக் கோரிக்கையில் அறிவிக்கப்படும் SASL வழிமுறைகளின் அதிகபட்ச எண்ணிக்கை.
- `MAX_STARTUP_PACKET_LEN`: தொடக்கப் பொட்டலத்தின் அதிகபட்ச அளவு; PostgreSQL-இன் 10000 பைட்டுகளுடன் ஒத்துப்போகிறது.

### வகை OIDs மற்றும் Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ஸ்கேலர் மற்றும் அணி OID-களுக்கு இடையிலான ஒருங்கிணைந்த பொருத்தம்; `anydb_pg_err::OidMap` மற்றும் `SqlType` ஆகியவற்றை நேரடியாக மறுபயன்படுத்துவதால், மீடலாத அணி OID அட்டவணைகளைப் பராமரிக்க வேண்டியதில்லை; `typlen` நிலையான நீளமுள்ள வகைகளைக் குறிக்கிறது, `cstring`-க்கு `-2`, `vector`-க்கு மாறுநீளம்.
- `DynamicOidMap`: பிரதிபலிப்பு ஸ்ட்ரீமில் உள்ள `Type ('Y')` அடிப்படையில் வெளியீட்டாளரிடமிருந்து டைனமிக் OID-களைக் கற்கிறது; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` மற்றும் `vector` ஆகியவற்றை OID அல்லது வகைப் பெயரின் அடிப்படையில் இரு வழித் தேடலுக்கு ஆதரிக்கிறது。
- `encode_datum_text`, `encode_datum_binary`: முழு எண்கள் `itoa` வழியாகவும், மிதவை எண்கள் `zmij` வழியாகவும் நேரடியாக வெளியீட்டு இடையகத்தில் எழுதப்படுகின்றன。
- `encode_datum_typed`: நிரல் வகையின் அடிப்படையில் `inet` மற்றும் `cidr` ஆகியவற்றின் உரை முன்னொட்டையும் பைனரி `is_cidr` கொடியையும் வேறுபடுத்துகிறது; `timestamptz` உரையுடன் `+00` ஆஃப்செட்டைச் சேர்க்கிறது。
- `DecodeBuf`: உரை மற்றும் பைனரி டிகோடிங்; உரையும் பைட் சரமும் உள்ளீட்டிலிருந்து கடன் வாங்கப்படுகின்றன, அதேசமயம் `numeric`, தப்பிக்கப்பட்ட `bytea`, `vector` மற்றும் பைனரி `varbit` ஆகியவை உள் இடையகத்திலிருந்து கடன் வாங்கப்படுகின்றன。
- `bool`, அனைத்து முழு எண் அகலங்கள், `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` மற்றும் `numeric` ஆகியவற்றை உள்ளடக்குகிறது。
- `pg_lsn` என்பது `Uint8` ஆக டிகோட் செய்யப்படுகிறது, `varbit` உரை `Text` ஆக டிகோட் செய்யப்படுகிறது; இரண்டுக்கும் `Datum` இல் சிறப்பு வகை இல்லை.
- `timestamp` இன் `infinity` மற்றும் பல பரிமாண வரிசைகள் `Datum` இன் வெளிப்படுத்தக்கூடிய வரம்பை மீறுகின்றன; `Unsupported` பிழை திரும்பும்.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ஒரு பரிமாண வரிசையின் உரை மற்றும் பைனரி வடிவங்கள், ஒவ்வொரு உறுப்பின் அறிவிக்கப்பட்ட வகையின்படி ஒவ்வொன்றாகக் குறியாக்கம் செய்யப்படுகின்றன.
- `encode_record_binary`, `decode_record_binary`: அநாமதேய கூட்டு வகை `record` (OID 2249) இன் பைனரி புல வரிசை; ஒவ்வொரு புலத்தின் பேலோடும் அதன் வகையின்படி அப்படியே வைக்கப்படும், `text[]` போன்ற வரிசைகள் உள்ளமைக்கப்படலாம்.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` வரிசையின் (OID 2287) பைனரி சுற்றுப்பயணம்; வரிசைத் தலைப்பு மற்றும் ஒவ்வொரு உறுப்பின் நீளமும் நிலையான அளவு கட்டமைப்பு மூலம் ஒரே சீராகப் பாகுபடுத்தப்படும்.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: பெரிய-எண்டியன் `I32`/`U32` கொண்ட `zerocopy` நிலையான அளவு கட்டமைப்புகள்; வரிசைகள் மற்றும் கூட்டு பதிவுகளின் முன்னொட்டுகள் இனி பைட் ஆஃப்செட் மூலம் கைமுறையாக வெட்டப்படுவதில்லை.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` மற்றும் `unknown` ஆகியவற்றின் நிலையான OID மாறிலிகள்; `unknown` அளவுரு உரை மற்றும் பைனரி வடிவங்கள் இரண்டிலும் உரையாகவே பிணைக்கப்படுகிறது.

### SCRAM and MD5

- `ServerSecret`：`SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` ஐ பகுப்பாய்வு செய்து, உருவாக்கி வெளியிடவும்。
- வாடிக்கையாளர் மற்றும் சேவையகம் இரண்டும் PBKDF2 ஐச் செயல்படுத்துவதற்கு முன் கடவுச்சொல்லுக்கு SASLprep（RFC 4013） இயல்பாக்கத்தைப் பயன்படுத்துகின்றன; இயல்பாக்க முடியாவிட்டால், PostgreSQL நடத்தையுடன் ஒத்துப்போகும் வகையில் அசல் பைட்டுகளுக்குத் திரும்புகின்றன。
- `ServerExchange`：மூன்று-படி சேவையக கைப்பிடித்தல்; `client_first` `server-first-message` ஐத் திருப்பித் தருகிறது, `client_final` சான்றைச் சரிபார்த்து `server-final-message` ஐத் திருப்பித் தருகிறது。
- `ClientExchange`: வாடிக்கையாளர் பக்க கைமாற்று; `first`, `final_message`, `verify_server_final`.
- `md5_password`: பழைய PostgreSQL-இன் `md5(md5(password || user) || salt)` பதிலை உருவாக்குகிறது.

### மனோபூர்வ நகல்

- `ReplMsg`: `CopyBoth` ஸ்ட்ரீமில் உள்ள `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) மற்றும் `HotStandbyFeedback` (`'h'`) ஆகியவை; குறியாக்கும்போது வெளிப்புற `CopyData` குறிப்பு விலக்கப்படுகிறது, `parse`-மும் இதே சுமையை ஏற்கிறது.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate` ஆகியவை; மேலும் v2 ஸ்ட்ரீம் பரிவர்த்தனைகள், v3-இன் `BeginPrepare ('b')`/இருபடி கட்ட பரிவர்த்தனைகள் மற்றும் v4-இல் சேர்க்கப்பட்ட `StreamAbort` ஆகியவையும் அடங்கும்; `Prepare` மற்றும் `StreamPrepare` ஒரே அமைப்பைப் பகிர்ந்துகொள்கின்றன, இரண்டுமே `flag`-ஆல் தொடங்குகின்றன. v2 முதல், ஸ்ட்ரீம் பரிவர்த்தனைகள் `xid`-ஐ `Message`/`Type`/`Relation` குறிப்பு பைட்டுகளுக்குப் பிறகு நேரடியாக வைக்கின்றன; `parse_in_stream`-மும் வழங்கப்படுகிறது.
- `PgOutputVersion`: `V1` முதல் `V4` வரை; v2/v3-இல் `StreamAbort` `xid` மற்றும் `subxid` ஆகியவற்றை மட்டுமே கொண்டிருக்கும், v4-இல் `abort_lsn` மற்றும் `abort_time` புதிதாகச் சேர்க்கப்பட்டுள்ளன; குறியாக்கமும் விலக்கியமும் பதிப்புக்கேற்ப அமைப்பைத் துல்லியமாகத் தேர்ந்தெடுக்கின்றன.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` ஆகிய நான்கு நிலை மதிப்பு வகைகளின் ஃபிரேம் பைட்டுகளைப் புதிதாக நகலெடுக்காமல் கடனாகப் பயன்படுத்துகின்றன.
- `PgLsn`: `X/YYYYYYYY` என்ற பதினாறு அடிப்படைக் காட்சியும் பகுப்பாய்வும்; `PG_EPOCH_UNIX_MICRO` மற்றும் `PG_EPOCH_UNIX_DAY` ஆகியவை 2000-01-01 காலகணக்குத் தொடக்கத்தை வைத்தான இடைவெளிகளை வழங்குகின்றன.
