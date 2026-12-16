# anydb_pg_proto

सुद्ध Rust कोडेक, PostgreSQL v3 वायर प्रोटोकॉलसाठी: फ्रंट-एंड आणि बॅक-एंड मेसेजेस, द्विमार्गीत SCRAM-SHA-256 हँडशेक, `anydb_base::Datum` शी एकत्रीकृत करणारे टेक्स्ट आणि बाइनरी फॉरमॅट्स, तसेच लॉजिकल रिप्लिकेशनसाठी `CopyBoth` आणि `pgoutput` v1–v4 कोडेक्स.

असिंक रनटाइम अवलंबित्व नाही, सोकेट मालकी नाही. मेसेजेस मिळालेल्या बाइट्सचा थेट उधारवाप करतात; एन्कोडिंग कॅलर-अप्लाइमंटड `WireBuf` मध्ये लिहिते, ज्याचे नेटवर्क लेयर थेट पूल्ड सेंड बफर्समध्ये लिहिऊ शकतो आणि चार-बाइट लांबी भरावू थेट त्याच जागी करता येते. फ्रेमिंग आणि कोएलेशन नेटवर्क लेयर द्वारे हाताळले जातात; ही क्रेट फक्त प्रति-फ्रेम बाइट मोजमाप आणि पॅरामीटर मोजमाप तपासते.

विस्तारित क्वेरींसाठी, `Parse` पॅरामीटर OIDs, `Bind` पॅरामीटर व्हॅल्यूज, आणि फॉरमॅट कोडेस सामान्य आकारांपर्यंत (८ पॅरामीटर्स, २ फॉरमॅट कोडेस) इनलाइन साठवले जातात; या याद्यांसाठी प्रति-मेसेज हीप अ‍ॅलॉकेशन केले जात नाही. इनलाइन क्षमता ओलांडल्यावरच हीप अ‍ॅलॉकेशन सुरू होते.

स्टार्टअप टप्पा v3.0 ते v3.2 समर्थनित करतो: `CancelRequest` आणि `BackendKeyData` साठी की लांबी वायरवरील लांबीवरून पार्स केली जाते, आणि v3.2 मध्ये 4 ते 256 बाइट्सची की धरता येते. `PG19_PARAMETER_STATUS` मध्ये PG 19 स्टार्टअप पूर्ण झाल्यानंतर सर्व्हरने नोंदवायचे मानक पॅरामीटर्स यादीत आहेत.

## वापर

### मेसेजेस आणि फ्रेम्स

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // स्टार्टअप पॅरामीटर्स बिल्डरकडून उधार घेतले जातात; ते एन्कोडिंग पूर्ण होईल तेवढ्यावरून सजीव राहिले पाहिजेत
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query आणि Sync हे दोन शेजारचे मेसेजेस आहेत; पार्सर त्या समान बाइट स्लाइसमधून क्रमाने काढतो
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // विस्तारित इंटिजर्स निश्चित OID आणि बिग-एंडियन बाइनरी फॉरमॅट वापरतात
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

`examples/wire_round_trip.rs` मध्ये संपूर्ण उदाहरण पाहिले जाऊ शकते.

डिकोड केलेले निकाल इनपुट बायट्सवरून रेफरेंस घेतात, त्यामुळे पुढील पार्स करण्यापूर्वी मागील संदेश टाकून द्यावा लागतो.

### प्रमाणीकरण

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // प्रत्यक्ष वापरात, व्हेरीफायर pg_authid मधून मिळतो
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // स्थिर नॉन्समुळे गोष्टी पुनरुत्पादनीय राहतात; सर्व्हर ServerExchange::random वर बदलू शकतात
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

`examples/scram_handshake.rs` मध्ये संपूर्ण उदाहरण पाहिले जाऊ शकते.

## API

### सुरुवात आणि फ्रंट-एंड

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` मधील `secret` ही रेफरेंस स्वरूपाची स्लाइस असून तिची लांबी मर्यादा 4 ते 256 बायट्स आहे. स्टार्टअप पॅरामीटर्स `user`, `database`, `options`, आणि `application_name` एक्सेसर देतात.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: प्रोटोकॉल आवृत्ती क्रमांक; `SslRequest { direct }` थेट TLS कनेक्शन दर्शविते ज्यात पहिला बायट TLS ClientHello असतो.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 स्टार्टअप नोकरेशन पॅरामीटर्स.
- `StartupParamBuilder`: `name\0value` पॅरामीटर जोड्या एकत्र करतो; `StartupParam` त्याचा बायट इटरेटर रेफरेंसद्वारे वापरतो.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: सामूहिक `p` चिन्ह साध्या/MD5 पॅसवर्ड किंवा SASL उत्तर म्हणून पार्स केले जावे की नाही ते निश्चित करते.

### बॅक-एंड

- `BeMessage`: सर्व `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: संपूर्ण `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` फील्ड्स.
- `SqlState`: पाच-बायटचा SQLSTATE; सामान्य स्थिती संबंधित कॉन्स्टंट्स म्हणून उपलब्ध; त्यात व्यवहार वेळेपुरते `25P04`, निष्क्रिय-व्यवहार वेळेपुरते `25P03`, लॉक उपलब्ध नसणे `55P03`, निष्क्रिय सत्र वेळेपुरते `57P05`, अयशस्वी व्यवहार `25P02`, डेडलॉक `40P01`, आणि सक्रिय व्यवहारात बंद केलेलेली कृती `25001` यांचा समावेश आहे.
- `FieldDescription`: स्तुणा नाव, टेबल OID, गुणसूत्र क्रमांक, प्रकार OID, रुंदी, प्रकार संशोधक आणि स्वरूप; `new_array` एका-विमीय संच स्तुणा तयार करते, घटक प्रकाराकडे संच OID नसेल तेव्हा `None` परतवते.

### एन्कोडिंग आणि मर्यादा

- `WireBuf`: एन्कोडिंग लक्ष्य इन्टरफेस; `Vec<u8>` ही डिफॉल्ट अंमलबजावणी आहे; नेटवर्क स्तरावर ती पूल्ड पाठवण्याच्या बफरसाठी अंमलबजावणी करू शकते, त्यामुळे संदेश थेट बफरमध्ये लिहिता येतात.
- `MAX_FRAME_LEN`: प्रति-फ्रेम डिफॉल्ट मर्यादा 64 MiB; या मर्यादेपेक्षा जास्त जाहीर केलेली लांबी फेटावली जाते.
- `MAX_UNAUTH_FRAME_LEN`: सत्यापन पूर्ण होण्यापूर्वी प्रति-फ्रेम मर्यादा 16 KiB, ज्यामुळे सत्यापित न केलेले कनेक्शन बफर वापारात वाढ निर्माण करू शकत नाहीत.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: पॅरामीटर संख्या, निकाल स्तुणा संख्या आणि संच घटक संख्या यांवरील वरच्या मर्यादा.
- `MAX_SASL_METHOD`: एका सत्यापन विनंतीमध्ये जाहीर केलेल्या SASL यंत्रणांच्या संख्येवरील वरची मर्यादा.
- `MAX_STARTUP_PACKET_LEN`: कमाल स्टार्टअप पॅकेट आकार, जो PostgreSQL च्या 10000 बायट्सशी जुळतो.

### प्रकार OID आणि डेटम

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: स्केलर आणि संच OID मधील एकसंध प्रतिसंबंध, `anydb_pg_err::OidMap` आणि `SqlType` थेट पुन्हा वापरून आणि दुहेरी संच OID तक्ता ठेवण्याशिवाय; `typlen` स्थिर-रुंद प्रकारांसाठी, `cstring` हे `-2`, `vector` चल-रुंद.
- `DynamicOidMap`: प्रकाशककडून रीप्लिकेशन प्रवाहातील `Type ('Y')` वर आधारित डायनॅमिक OID शिकवते; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` आणि `vector` साठी OID किंवा प्रकार नावावरून द्विदिशी शोध पाठीशी घालते.
- `encode_datum_text`, `encode_datum_binary`: पूर्णांक `itoa` द्वारे आणि floats `zmij` द्वारे थेट output buffer मध्ये लिहिले जातात.
- `encode_datum_typed`: column type नुसार `inet` आणि `cidr` मधील text prefix आणि binary `is_cidr` flag वेगळे करतो; `timestamptz` text मध्ये `+00` offset जोडतो.
- `DecodeBuf`: text आणि binary decoding; text आणि byte strings input पासून borrow केल्या जातात, तर `numeric`, escaped `bytea`, `vector`, आणि binary `varbit` internal buffer पासून borrow केल्या जातात.
- `bool`, सर्व integer widths, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, आणि `numeric` समाविष्ट करते.
- `pg_lsn` हे `Uint8` मध्ये decode होते आणि `varbit` text हे `Text` मध्ये decode होते; दोघांनाही `Datum` मध्ये dedicated variant नाही.
- `timestamp` आणि बहुमितीय मॅट्रिक्ससाठी `infinity`; हे `Datum` च्या व्यक्त करणे शक्य सीमांच्या पलीकडे आहे; `Unsupported` त्रुटी परतावली जाते.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: एकमितीय मॅट्रिक्ससाठी मजकूर आणि द्विअंकित प्रारूपे; प्रत्येक घटक त्याच्या जाहिर केलेल्या प्रकारानुसार एन्कोड केला जातो.
- `encode_record_binary`, `decode_record_binary`: अनामिक संयुक्त `record` (OID 2249) साठी द्विअंकित फील्ड क्रम; फील्ड लोड त्यांच्या संबंधित प्रकारांनुसार त्यांच्या स्थितीतच ठेवले जातात, आणि `text[]` सारखे मॅट्रिक्स नेस्ट केले जाऊ शकतात.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` मॅट्रिक्स (OID 2287) साठी द्विअंकित राउंड-ट्रिप; मॅट्रिक्स हेडर आणि प्रत्येक घटकाची लांबणी स्थिर-आकाराच्या struct द्वारे एकसमानरीत्या पार्स केली जाते.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: big-endian `I32`/`U32` वापरणारे `zerocopy` स्थिर-आकाराचे struct; मॅट्रिक्स आणि संयुक्त-record pre-fixes आता बाइट offset द्वारे मॅन्युअली सलाईस केले जात नाहीत.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record`, आणि `unknown` साठी मानक OID स्थिरांक; `unknown` पॅरामीटर्स दोन्ही मजकूर आणि द्विअंकित प्रारूपांमध्ये मजकूर म्हणून बाउंड केले जातात.

### SCRAM आणि MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` चे विश्लेषण, जननीकरण आणि उत्सर्जन.
- क्लायंट आणि सर्वर दोघेही PBKDF2 पूर्वी पॅसवर्डवर SASLprep (RFC 4013) लागू करतात; कोरिगायन शक्य नसल्यास, PostgreSQL सारखेच कच्च्या बाइट्सवर परत जातात.
- `ServerExchange`: तीन-पदरी सर्वर-साइड हँडशेक; `client_first` हे `server-first-message` परतवते, `client_final` हे पुरावा तपासते आणि `server-final-message` परतवते.
- `ClientExchange`: क्लायंट-साइड हँडशेक; `first`, `final_message`, `verify_server_final`.
- `md5_password`: जहाल पोस्टग्रेस `md5(md5(password || user) || salt)` उत्तराची निर्मिती करतो.

### लॉजिकल प्रतिलिपिकरण

- `ReplMsg`: `CopyBoth` प्रवाहावर `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), आणि `HotStandbyFeedback` (`'h'`); कोडिंगमध्ये बाह्य `CopyData` चिन्हाचा विलोप केला जातो, आणि `parse` समानरीत्या भाराचा स्वीकार करतो.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, तसेच v2 प्रवाहाचे व्यवहार, v3 `BeginPrepare ('b')`/द्वि-फेज, आणि v4-विस्तृत `StreamAbort`; `Prepare` आणि `StreamPrepare` यांची रचना समान असून दोन्ही `flag` पासून सुरू होतात. v2 नंतर प्रवाहाच्या व्यवहारांमध्ये `Message`/`Type`/`Relation` चिन्ह बाइटाच्या लगेच नंतर `xid` ठेवले जाते आणि `parse_in_stream` उपलब्ध आहे.
- `PgOutputVersion`: `V1` ते `V4`; `StreamAbort` v2/v3 मध्ये फक्त `xid` आणि `subxid` वाहून नेते, v4 मध्ये `abort_lsn` आणि `abort_time` जोडले जातात; कोडिंग आणि डिकोडिंग प्रत्येक आवृत्तीनुसार रचना कडकपणे निवडतात.
- `TupleData`, `TupleValue`, `OldTuple`: चार कॉलम मूल्य प्रकार `'n'`, `'u'`, `'t'`, `'b'` साठी फ्रेम बाइट्सची शून्य-प्रतिलिपि उधारी.
- `PgLsn`: `X/YYYYYYYY` चे हेक्सडेसिमल प्रदर्शन आणि विश्लेषण; `PG_EPOCH_UNIX_MICRO` आणि `PG_EPOCH_UNIX_DAY` हे २०००-०१-०१ युगापासूनच्या विस्थापनांचे पुरवठा करतात.
