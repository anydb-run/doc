# anydb_pg_proto

PostgreSQL v3 वायर्स प्रोटोकॉलसाठी शुद्ध Rust एन्कोडर-डिकोडर: फ्रंट-एंड आणि बॅक-एंड संदेश, SCRAM-SHA-256 द्विदिश हँडशेक, `anydb_base::Datum` शी जोडलेले मजकूर व द्विआधारी स्वरूपे, तसेच लॉजिकल रेप्लिकेशनसाठी आवश्यक `CopyBoth` आणि `pgoutput` v1–v4 एन्कोडिंग-डिकोडिंग.

अॅसिंक्रोनस रनटाइमवर अवलंबून नाही आणि socket धारण करत नाही. संदेश थेट प्राप्त झालेल्या बाइट्सचे उधार घेतात; एन्कोडिंग कॉलरने अंमलबजावणी केलेल्या `WireBuf` मध्ये लिहिले जाते, नेटवर्क स्तर थेट पूल केलेल्या पाठवणी-ब्लॉकमध्ये लिहू शकतो आणि त्याच जागी चार-बाइट लांबी भरून काढू शकतो. फ्रॅगमेंटेशन आणि पॅकेट जोडणीची जबाबदारी नेटवर्क स्तराची असते; हे crate केवळ एका फ्रेममधील बाइट्सची संख्या आणि पॅरामीटर्सची संख्या तपासते.

विस्तारित क्वेरीचे `Parse` पॅरामीटर OID, `Bind` पॅरामीटर मूल्ये आणि फॉरमॅट कोड सामान्य प्रमाणात थेट इनलाइन संग्रहित केले जातात (8 पॅरामीटर, 2 फॉरमॅट कोड); प्रत्येक संदेश या सूच्यांसाठी स्वतंत्रपणे हीप मेमरी वाटप करत नाही; इनलाइन क्षमता ओलांडल्यासच हीपवर परतले जाते.

सुरुवातीच्या टप्प्यात v3.0 ते v3.2 समर्थित आहे: `CancelRequest` आणि `BackendKeyData` मधील कीची लांबी वायरमधील लांबीनुसार विश्लेषित केली जाते; v3.2 मध्ये 4 ते 256 बाइट्सची की असू शकते. `PG19_PARAMETER_STATUS` मध्ये PG 19 सुरुवात पूर्ण झाल्यानंतर परत पाठवले जाणारे मानक पॅरामीटर दिले जातात.

## वापर

### संदेश आणि फ्रेम

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // सुरुवातीचे पॅरामीटर builder चे उधार घेतात; एन्कोडिंग पूर्ण होईपर्यंत ते जिवंत राहिले पाहिजेत
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query आणि Sync हे एकामागोमाग एक असलेले दोन संदेश असून, पार्सर ते एकाच बाइट्सच्या खंडातून क्रमाने वाचतो
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // विस्तारित पूर्णांक स्थिर OID आणि बिग-एंडियन द्विआधारी स्वरूप वापरतात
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

पूर्ण उदाहरणासाठी `examples/wire_round_trip.rs` पाहा.

डिकोडिंगचा निष्कर्ष इनपुट बाइट्सचे उधार घेत असल्यामुळे, पुढील पार्सिंगपूर्वी मागील संदेश ड्रॉप केला पाहिजे.

### प्रमाणीकरण

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // प्रत्यक्ष तैनातीत verifier हा pg_authid मधून मिळतो
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // पुनरुत्पादन सोपे करण्यासाठी स्थिर nonce वापरले आहे; सर्व्हर ServerExchange::random वापरू शकते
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

पूर्ण उदाहरणासाठी `examples/scram_handshake.rs` पाहा.

## इंटरफेस

### सुरुवात आणि फ्रंट-एंड

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` मधील `secret` हा उधार घेतलेला स्लाइस असून, त्याची लांबी 4 ते 256 बाइट्समध्ये मर्यादित आहे. सुरुवातीच्या पॅरामीटर्ससाठी `user`, `database`, `options` आणि `application_name` अॅक्सेसर उपलब्ध आहेत.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: प्रोटोकॉल आवृत्ती क्रमांक; `SslRequest { direct }` हे चिन्ह दर्शवते की पहिलाच बाइट TLS ClientHello असलेला थेट TLS कनेक्शन आहे.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 सुरुवातीच्या वाटाघाटींतील पॅरामीटर्स.
- `StartupParamBuilder`: `name\0value` पॅरामीटर जोड्या जोडतो; `StartupParam` त्याच्या बाइट्सचा इटरेटर उधार घेतो.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: सामायिक `p` टॅगचे प्लेन-टेक्स्ट/MD5 पासवर्ड किंवा SASL प्रतिसाद यापैकी कुठे विश्लेषण करायचे ते निवडतो.

### बॅक-एंड

- `BeMessage`: सर्व `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: पूर्ण `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` फील्ड्स.
- `SqlState`: पाच-बाइट SQLSTATE; सामान्यतः वापरल्या जाणाऱ्या परिस्थितींसाठी संबंधित स्थिरांक दिले आहेत. यात ट्रान्झॅक्शन टाइमआउट `25P04`, इनएक्टिव्ह ट्रान्झॅक्शन टाइमआउट `25P03`, लॉक अनुपलब्ध `55P03`, इनएक्टिव्ह सेशन टाइमआउट `57P05`, अपयशी ट्रान्झॅक्शन `25P02`, डेडलॉक `40P01` आणि सक्रिय ट्रान्झॅक्शनमध्ये निषिद्ध क्रिया `25001` यांचा समावेश आहे.
- `FieldDescription`: कॉलम नाव, टेबल OID, अॅट्रिब्यूट नंबर, टाइप OID, रुंदी, टाइप मॉडिफायर आणि फॉरमॅट; `new_array` एकमितीय अॅरे कॉलम तयार करते. घटक टाइपचा अॅरे OID नसल्यास `None` परत मिळतो.

### एन्कोडिंग आणि मर्यादा

- `WireBuf`: एन्कोडिंग लक्ष्यासाठी इंटरफेस; `Vec<u8>` ही डीफॉल्ट अंमलबजावणी आहे. नेटवर्क स्तर पूल केलेल्या पाठवणी-ब्लॉकसाठी याची अंमलबजावणी करू शकतो, ज्यामुळे संदेश थेट पाठवणी-ब्लॉकमध्ये लिहिता येतात.
- `MAX_FRAME_LEN`: डीफॉल्ट एका फ्रेमची कमाल मर्यादा 64 MiB; घोषित लांबी ही मर्यादा ओलांडल्यास ती नाकारली जाते.
- `MAX_UNAUTH_FRAME_LEN`: प्रमाणीकरण पूर्ण होईपर्यंत एका फ्रेमची कमाल मर्यादा 16 KiB; यामुळे अप्रमाणित कनेक्शन बफर विस्तारवू शकत नाही.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: पॅरामीटर्स, परिणामी कॉलम आणि अॅरे घटकांच्या संख्येच्या कमाल मर्यादा.
- `MAX_SASL_METHOD`: एका प्रमाणीकरण विनंतीत सूचित केल्या जाऊ शकणाऱ्या SASL मेकॅनिझम्सची कमाल संख्या.
- `MAX_STARTUP_PACKET_LEN`: स्टार्टअप पॅकेटची कमाल लांबी, PostgreSQL मधील 10000 बाइटशी जुळते.

### प्रकार OID आणि Datum

- `array_oid`、`element_oid`、`is_array_oid`、`type_len`: स्केलर OID आणि अ‍ॅरे OID यांचा एकसंगतीनेच मॅपिंग; `anydb_pg_err::OidMap` आणि `SqlType` थेट पुनःवापरले जातात, पुनरावृत्ती होणारी अ‍ॅरे OID सूची राखण्याची गरज नाही; `typlen` स्थिर-रुंदीच्या प्रकारांचे प्रतिनिधित्व करते, `cstring` साठी `-2`, `vector` साठी बदलती लांबी.
- `DynamicOidMap`: कॉपी स्ट्रीममधील `Type ('Y')` वरून प्रकाशकाच्या गतिशील OID शिकविते, OID किंवा प्रकाराच्या नावानुसार `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128` आणि `vector` यांची द्विदिशात्मक शोध घेते.
- `encode_datum_text`、`encode_datum_binary`: पूर्णांक `itoa` वापरून आणि उभार-अंक `zmij` वापरून थेट आउटपुट बफरमध्ये लिहिले जातात.
- `encode_datum_typed`: स्तंभाच्या प्रकारानुसार `inet` आणि `cidr` यांचे टेक्स्ट उपसर्ग तसेच बाइनरी `is_cidr` फ्लॅग वेगळे करते; `timestamptz` च्या टेक्स्टमध्ये `+00` ऑफसेट जोडले जाते.
- `DecodeBuf`: टेक्स्ट आणि बाइनरी डिकोडिंग; टेक्स्ट आणि बाइट-स्ट्रिंग इनपुटचा संदर्भ घेतात, तर `numeric`, एस्केप केलेला `bytea`, `vector` आणि बाइनरी `varbit` अंतर्गत बफरचा संदर्भ घेतात.
- `bool`, सर्व पूर्णांक रुंदी, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` आणि `numeric` यांचे समावेश असते.
- `pg_lsn` हे `Uint8` मध्ये डिकोड होते, `varbit` चे टेक्स्ट `Text` मध्ये डिकोड होते; या दोघांचेही `Datum` मध्ये स्वतंत्र व्हेरिएंट नाहीत.
- `timestamp` मधील `infinity` आणि बहुमितीय अ‍ॅरे `Datum` च्या अभिव्यक्तीच्या दायरेत नाहीत, `Unsupported` त्रुटी परत होते.
- `encode_array_text`、`decode_array_text`、`encode_array_binary`、`decode_array_binary`: एकमितीय अ‍ॅरेचे टेक्स्ट आणि बाइनरी स्वरूप; प्रत्येक घटक घोषित प्रकारानुसार कोड केला जातो.
- `encode_record_binary`、`decode_record_binary`: अनामिक संयुक्त `record` (OID 2249) ची बाइनरी फील्ड-अनुक्रमणिका; प्रत्येक फील्डचा पेलोड त्याच्या स्वतःच्या प्रकारानुसार जसाच्या तसा राखला जातो आणि `text[]` सारखे अ‍ॅरे अंतर्निहित केले जाऊ शकतात.
- `encode_record_array_binary`、`decode_record_array_binary`: `_record` अ‍ॅरे (OID 2287) चे बाइनरी इनकोड-डिकोडिंग; अ‍ॅरेचा हेडर आणि प्रत्येक घटकाची लांबी स्थिर-लांबीच्या संरचनेद्वारे विश्लेषित केली जाते.
- `ArrayHead`、`ArrayDimHead`、`RecordHead`、`RecordFieldHead`: `zerocopy` स्थिर-लांबीच्या संरचना; मोठ्या-एंडियन `I32`/`U32` वापरतात, त्यामुळे अ‍ॅरे आणि संयुक्त रेकॉर्डचे उपसर्ग आता हाताने बाइट-ऑफसेटवरून कापण्याची गरज नाही.
- `RECORD_OID`、`RECORD_ARRAY_OID`、`UNKNOWN_OID`: `record`、`_record` आणि `unknown` यांचे मानक OID स्थिरांक; `unknown` पॅरामीटर टेक्स्ट आणि बाइनरी स्वरूपांमध्ये दोन्ही टेक्स्ट बाइंडिंगनुसारच हाताळला जातो.

### SCRAM आणि MD5

- `ServerSecret`: `SCRAM-SHA-256$<इटरेशन_संख्या>:<लवण>$<StoredKey>:<ServerKey>` याचे विश्लेषण, निर्मिती आणि आउटपुट करते.
- क्लायंट आणि सर्व्हर PBKDF2 पूर्वी संकेतशब्दावर SASLprep (RFC 4013) लागू करतात; नॉर्मलाइझ करता न आल्यास PostgreSQL प्रमाणेच मूळ बाइट्सवर परतले जाते.
- `ServerExchange`: सर्व्हरचे तीन-टप्प्यांचे हँडशेक; `client_first` हा `server-first-message` परत करतो आणि `client_final` पुरावा सत्यापित करून `server-final-message` परत करतो.
- `ClientExchange`: क्लायंटचे हँडशेक; `first`、`final_message`、`verify_server_final`.
- `md5_password`: PostgreSQL चे जुने `md5(md5(password || user) || salt)` प्रतिसाद तयार करते.

### लॉजिकल रेप्लिकेशन

- `ReplMsg`: `CopyBoth` स्ट्रीमवरील `XLogData` (`'w'`)、`PrimaryKeepalive` (`'k'`)、`StandbyStatusUpdate` (`'r'`) आणि `HotStandbyFeedback` (`'h'`); इनकोडिंग करताना बाह्य `CopyData` टॅग समाविष्ट केला जात नाही आणि `parse` देखील त्याचा पेलोड स्वीकारते.
- `PgOutputMsg`: `Begin`、`Commit`、`Origin`、`Message ('M')`、`Type`、`Relation`、`Insert`、`Update`、`Delete`、`Truncate`, तसेच v2 स्ट्रीम्ड ट्रान्झॅक्शन, v3 `BeginPrepare ('b')`/द्वि-टप्पी आणि v4 विस्तारित `StreamAbort`; `Prepare` आणि `StreamPrepare` यांची लेआउट समान असून दोन्ही `flag` ने सुरू होतात. v2 पासून स्ट्रीम्ड ट्रान्झॅक्शनच्या `Message`/`Type`/`Relation` टॅग बाइटनंतर थेट `xid` येते आणि `parse_in_stream` देखील उपलब्ध आहे.
- `PgOutputVersion`: `V1` ते `V4`; v2/v3 मध्ये `StreamAbort` मध्ये केवळ `xid` आणि `subxid` असतात, तर v4 मध्ये `abort_lsn` आणि `abort_time` जोडले जातात; इनकोडिंग-डिकोडिंगमध्ये लेआउट आवृत्तीनुसार काटेकोरपणे निवडले जाते.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` या चार कॉलम-व्हॅल्यू प्रकारांचे ज़ीरो-कॉपीने फ्रेम बाइट्स उधार घेणे.
- `PgLsn`: `X/YYYYYYYY` हेक्साडेसिमल डिसप्ले व पार्सिंग; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` यातून 2000-01-01 इपॉक ऑफसेट मिळतो.
