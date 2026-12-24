# anydb_pg_proto

शुद्ध Rust में PostgreSQL v3 वायर प्रोटोकॉल कोडिक: फ्रंटएंड और बैकएंड संदेशों, द्विदिशीय SCRAM-SHA-256 हांडशेक, `anydb_base::Datum` के साथ परस्पर-कार्यशील पाठ्य और द्विआधारी प्रारूपों, तथा लॉजिकल प्रतिलिपि के लिए `CopyBoth` और `pgoutput` v1–v4 कोडिक का समर्थन।

कोई असिंक रनटाइम निर्भरता नहीं, सॉकेट स्वामित्व नहीं रखता। संदेश प्राप्त बाइट्स का सीधा उधार लेते हैं; एन्कोडिंग कॉलर-निर्मित `WireBuf` में लिखी जाती है, नेटवर्क परत इसे सीधे पूल्ड ट्रांसमिट बफ़र में लिख सकती है और चार-बाइट लेंथ फ़ील्ड को मूल स्थान पर भरा सकती है। फ्रेमिंग और मर्ज नेटवर्क परत द्वारा संभाले जाते हैं; यह crate केवल प्रति-फ्रेम बाइट गिनती और पैरामीटर संख्या की सत्यापना करती है।

विस्तृत क्वेरी के लिए, `Parse` के पैरामीटर OID, `Bind` के पैरामीटर मान और फ़ॉर्मेट कोड सामान्य आकार में इनलाइन रूप से संगृहीत होते हैं (8 पैरामीटर, 2 फ़ॉर्मेट कोड); ये सूचियाँ प्रति-संदेश हीप आवंटन नहीं करतीं। केवल इनलाइन क्षमता से परे जाने पर ही हीप आवंटन प्रेरित होता है।

स्टार्टअप चरण v3.0 से v3.2 तक का समर्थन करता है: `CancelRequest` और `BackendKeyData` की कुंजी लंबाई वायर-ऑन लंबाई से विश्लेषित होती है, v3.2 चार से 256 बाइट की कुंजी ले जा सकती है। `PG19_PARAMETER_STATUS` PG 19 स्टार्टअप पूर्ण होने के बाद सर्वर द्वारा 보고 करने योग्य मानक पैरामीटरों की सूची प्रस्तुत करता है।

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
  // स्टार्टअप पैरामीटर बिल्डर से उधार लिए गए हैं; एन्कोडिंग पूर्ण होने तक जीवित रहना अनिवार्य है
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query और Sync दो संचाई संदेश हैं; पार्सर उसी बाइट स्लाइस से क्रमवार निष्कर्षण करता है
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // विस्तृत पूर्णांक स्थिर OID और बिग-एंडियन द्विआधारी प्रारूप प्रयोग करते हैं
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

पूरा उदाहरण देखने के लिए `examples/wire_round_trip.rs` का संदर्भ लें।

डिकोड परिणाम इनपुट बाइट्स से उधार लिए जाते हैं, अतः अगले पार्स से पूर्व पिछले संदेश का त्याग करना अनिवार्य है।

### प्रमाणीकरण

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // प्रोडक्शन वातावरण में, सत्यापक pg_authid से प्राप्त होते हैं
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // स्थिर nonce पुनरुत्पादन की गारंटी देता है; सर्वर ServerExchange::random पर स्विच कर सकता है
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

पूरा उदाहरण देखने के लिए `examples/scram_handshake.rs` का संदर्भ लें।

## API

### स्टार्टअप और फ्रंट-एंड

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` में `secret` उधार लिया गया स्लाइस है, लंबाई सीमा 4 से 256 बाइट। स्टार्टअप पैरामीटर `user`, `database`, `options` और `application_name` एक्सेसर प्रकट करते हैं।
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: प्रोटोकॉल संस्करण क्रमांक; `SslRequest { direct }` सीधे TLS कनेक्शन का चिह्नित करता है, जिसका प्रथम बाइट TLS ClientHello है।
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 स्टार्टअप नेगोशिएशन पैरामीटर.
- `StartupParamBuilder`: `name\0value` पैरामीटर युग्मों का संयोजन बनाता है; `StartupParam` इसका बाइट आइटेरेटर उधार लेता है।
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: साझा `p` चिह्न को प्लेनटेक्स्ट/MD5 पासवर्ड या SASL प्रतिक्रिया के रूप में विश्लेषित करने की संभावना निर्धारित करता है।

### बैक-एंड

- `BeMessage`: सभी `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` शामिल हैं।
- `ErrorResponse`: पूर्ण `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` फ़ील्ड।
- `SqlState`: पांच-बाइट SQLSTATE; प्रचलित अवस्थाएँ सम्बद्ध स्थिरांक के रूप में उपलब्ध हैं; इनमें ट्रांज़क्शन टाइमआउट `25P04`, आलसी ट्रांज़क्शन टाइमआउट `25P03`, लॉक अनुपलब्ध `55P03`, आलसी सेशन टाइमआउट `57P05`, ट्रांज़क्शन विफलता `25P02`, डेडलॉक `40P01`, तथा सक्रिय ट्रांज़क्शन में प्रतिबंधित क्रियाएँ `25001` शामिल हैं।
- `FieldDescription`: कॉलम नाम, टेबल OID, विशेषण क्रमांक, टाइप OID, चौड़ाई, टाइप संशोधक और प्रारूप; `new_array` एक-मिति सरणी कॉलम उत्पन्न करता है, जब तत्व टाइप की कोई सरणी OID न हो तो `None` लौटाता है।

### Encoding और Limits

- `WireBuf`: एन्कोडिंग लक्ष्य इंटरफ़ेस; `Vec<u8>` मूलच्युर्ण कार्यान्वयन है; नेटवर्क परत पूल्ड ट्रांसमिट बफ़र के लिए इस इंटरफ़ेस को कार्यान्वित कर सकती है, संदेशों को सीधे बफ़र में लिखने के लिए।
- `MAX_FRAME_LEN`: प्रति-फ्रेम मूलच्युर्ण सीमा 64 MiB; इस सीमा से अधिक घोषित लंबाई अस्वीकृत होगी।
- `MAX_UNAUTH_FRAME_LEN`: प्रमाणीकरण पूर्ण होने से पूर्व प्रति-फ्रेम सीमा 16 KiB, अप्रमाणित कनेक्शन द्वारा बफ़र उपयोग के विस्तार की रक्षा करता है।
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: पैरामीटर संख्या, परिणाम कॉलम संख्या और सरणी तत्व संख्या की ऊपरी सीमाएँ।
- `MAX_SASL_METHOD`: एकल प्रमाणीकरण अनुरोध में सूचित SASL क्रियाविधि संख्या की सीमा।
- `MAX_STARTUP_PACKET_LEN`: स्टार्टअप पैकेट की अधिकतम आकृति, PostgreSQL के 10000 बाइट से संगत।

### Type OIDs और Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: अंकगणिक और सरणी OID के बीच एकीकृत मानचित्रण, सीधे `anydb_pg_err::OidMap` और `SqlType` का पुनर् उपयोग, द्रुतव्यापी सरणी OID तालिका बनाए रखने की आवश्यकता नहीं; `typlen` स्थिर-लंबाई प्रकारों को शामिल करता है, `cstring` `-2` है, `vector` चर-लंबाई है।
- `DynamicOidMap`: प्रतिलिपि प्रवाह में `Type ('Y')` के आधार पर प्रकाशक से डायनामिक OID का अध्ययन; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` और `vector` के लिए OID या प्रकार नाम से द्विमार्गीय खोज का समर्थन.
- `encode_datum_text`, `encode_datum_binary`: पूर्णांक `itoa` से और त्रिभंगि `zmij` से सीधे आउटपुट बफ़र में लिखे जाते हैं.
- `encode_datum_typed`: स्तम्भ प्रकार के आधार पर `inet` और `cidr` का पाठ्य प्रीफिक्स तथा द्विआधारी `is_cidr` फ़्लैग में भेद; `timestamptz` पाठ्य में `+00` विचलन जोड़ा जाता है.
- `DecodeBuf`: पाठ्य और द्विआधारी डिकोडिंग; पाठ्य तथा बाइट स्ट्रिंग इनपुट से बॉरो होती हैं, जबकि `numeric`, एस्केप्ड `bytea`, `vector` तथा द्विआधारी `varbit` आंतरिक बफ़र से बॉरो होती हैं.
- `bool`, सभी पूर्णांक चौड़ाई, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` तथा `numeric` को सम्मिलित करता है.
- `pg_lsn` का डिकोड `Uint8` में होता है, `varbit` पाठ्य डिकोड `Text` में; दोनों का `Datum` में कोई समर्पित विकल्प नहीं है.
- `timestamp` का `infinity` तथा बहु-आयामी सरणी `Datum` के अभिव्यक्ति-क्षेत्र से परे हैं; `Unsupported` त्रुटि लौटाई जाएगी.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: एक-आयामी सरणी का पाठ्य तथा द्विआधारी प्रारूप, प्रत्येक तत्व के घोषित प्रकार के अनुसार क्रमशः एन्कोड.
- `encode_record_binary`, `decode_record_binary`: अनाम संयुक्त प्रकार `record` (OID 2249) का द्विआधारी फ़ील्ड अनुक्रम; प्रत्येक फ़ील्ड का पेयलॉड उसके प्रकार के अनुसार अस्तव्यस्त रहता है, `text[]` जैसी सरणीएँ नेस्टेड हो सकती हैं.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` सरणी (OID 2287) का द्विआधारी राउंड-ट्रैव; सरणी शीर्षक तथा प्रत्येक तत्व की लंबाई निश्चित-आकार संरचना के माध्यम से एकसमान रूप से विश्लेषित होती है.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: बड़ी-अंत `I32`/`U32` प्रयोग करने वाली `zerocopy` निश्चित-आकार संरचनाएँ; सरणी तथा संयुक्त रिकॉर्ड के पृथक अब बाइट ऑफ़सेट से मैनुअल स्लाइस नहीं किए जाते.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` तथा `unknown` के मानक OID स्थिरांक; `unknown` पैरामीटर पाठ्य और द्विआधारी दोनों प्रारूपों में पाठ्य के रूप में बंधित होता है.

### SCRAM और MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` का विश्लेषण, निर्माण तथा आउटपुट.
- क्लाइंट और सर्वर दोनों PBKDF2 चालू करने से पूर्व पासवर्ड पर SASLprep (RFC 4013) सामान्यीकरण लागू करते हैं; सामान्यीकरण संभव न होने पर मूल बाइट पर वापसी, जो PostgreSQL के व्यवहार से मेल खाती है.
- `ServerExchange`: तीन-चरण वाला सर्वर-सिड हैंडशेक; `client_first` से `server-first-message` लौटता है, `client_final` प्रमाण की पुष्टि कर `server-final-message` लौटाता है.
- `ClientExchange`: क्लाइंट हैंडशेक; `first`, `final_message`, `verify_server_final`.
- `md5_password`: पुराने PostgreSQL का `md5(md5(password || user) || salt)` प्रतिक्रिया उत्पन्न करता है.

### तार्किक प्रतिकृति

- `ReplMsg`: `CopyBoth` प्रवाह पर `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) तथा `HotStandbyFeedback` (`'h'`); एन्कोडिंग में बाहरी `CopyData` मार्कर की उपेक्षा, `parse` भी इस पेयलॉड को स्वीकार करता है.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, तथा v2 स्ट्रीमिंग लेनदेन, v3 `BeginPrepare ('b')`/दो-चरण लेनदेन और v4 विस्तारित `StreamAbort`; `Prepare` और `StreamPrepare` समान लेआउट साझा करते हैं, दोनों `flag` से प्रारम्भ होते हैं. v2 से, स्ट्रीमिंग लेनदेन `xid` को `Message`/`Type`/`Relation` मार्कर बाइट के तुरंत बाद रखते हैं, और `parse_in_stream` उपलब्ध कराते हैं.
- `PgOutputVersion`: `V1` से `V4`; `StreamAbort` v2/v3 में केवल `xid` और `subxid` वहन करता है, v4 में `abort_lsn` और `abort_time` नवीन; एन्कोडिंग तथा डिकोडिंग कड़े रूप से संस्करण के अनुसार लेआउट चुनते हैं.
- `TupleData`, `TupleValue`, `OldTuple`: चार स्तम्भ मान प्रकार `'n'`, `'u'`, `'t'`, `'b'` के फ्रेम बाइट का शून्य-कॉपी बॉरो.
- `PgLsn`: `X/YYYYYYYY` का सत्रांश प्रदर्शन तथा विश्लेषण; `PG_EPOCH_UNIX_MICRO` तथा `PG_EPOCH_UNIX_DAY` 2000-01-01 युग के सापेक्ष विचलन प्रदान करते हैं.
