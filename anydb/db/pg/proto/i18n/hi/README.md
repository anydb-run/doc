# anydb_pg_proto

PostgreSQL v3 वायर प्रोटोकॉल के लिए शुद्ध Rust कोडिक: फ्रंट-एंड और बैक-एंड संदेश, SCRAM-SHA-256 द्विदिशीय हैंडशेक, `anydb_base::Datum` से जुड़े टेक्स्ट और बाइनरी प्रारूप, तथा लॉजिकल रीप्लिकेशन के लिए आवश्यक `CopyBoth` और `pgoutput` v1–v4 कोडिक।

किसी एसिंक्रोनस रनटाइम पर निर्भरता नहीं, सॉकेट धारण नहीं। संदेश प्राप्त बाइट्स को सीधे उधार लेते हैं; एन्कोडिंग कॉलर द्वारा लागू `WireBuf` में लिखी जाती है, नेटवर्क लेयर सीधे पूल किए गए सेंड ब्लॉक में लिख सकती है और उसी स्थान पर चार-बाइट लंबाई भर सकती है। फ्रैगमेंटेशन और पैकेट चिपकाव नेटवर्क लेयर संभालती है; यह क्रेट केवल एकल-फ़्रेम बाइट संख्या और पैरामीटर संख्या की सत्यापन करती है।

एक्सटेंडेड क्वेरी के `Parse` पैरामीटर OID, `Bind` पैरामीटर मान और फ़ॉर्मेट कोड सामान्य पैमाने पर सीधे इनलाइन संग्रहीत किए जाते हैं (8 पैरामीटर, 2 फ़ॉर्मेट कोड); प्रत्येक संदेश इन सूचियों के लिए अलग से हीप मेमोरी आवंटित नहीं करता; केवल इनलाइन क्षमता से परे जाने पर ही हीप पर फ़ॉलबैक होता है।

स्टार्टअप चरण में v3.0 से v3.2 तक का समर्थन: `CancelRequest` और `BackendKeyData` की कुंजी लंबाई वायर लंबाई के अनुसार पार्स की जाती है; v3.2 में 4 से 256 बाइट की कुंजी हो सकती है। `PG19_PARAMETER_STATUS` PG 19 के स्टार्टअप पूर्ण होने के बाद वापस भेजे जाने वाले मानक पैरामीटर प्रदान करता है।

## उपयोग

### संदेश और फ़्रेम

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // स्टार्टअप पैरामीटर बिल्डर को उधार लेते हैं; एन्कोडिंग पूर्ण होने तक उन्हें सजीव रखना आवश्यक है
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // क्वेरी और Sync पड़ोसी दो संदेश हैं; पार्सर उन्हें उसी बाइट खंड से क्रमिक रूप से निकालता है
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // एक्सटेंडेड पूर्णांक स्थिर OID और बिग-एंडियन बाइनरी फ़ॉर्मेट का उपयोग करते हैं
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

पूर्ण उदाहरण `examples/wire_round_trip.rs` में देखें।

डिकोडिंग परिणाम इनपुट बाइट्स को उधार लेता है, इसलिए अगली पार्सिंग से पहले पिछले संदेश को छोड़ देना आवश्यक है।

### प्रमाणीकरण

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // वास्तविक डिप्लॉइमेंट में वेरिफ़ायर pg_authid से आता है
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // स्थिर nonce पुनरुत्पादन को सुगम बनाता है; सर्वर `ServerExchange::random` का उपयोग कर सकता है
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

पूर्ण उदाहरण `examples/scram_handshake.rs` में देखें।

## इंटरफ़ेस

### स्टार्टअप और फ्रंट-एंड

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` का `secret` एक उधार लिया हुआ स्लाइस है, लंबाई सीमा 4 से 256 बाइट। स्टार्टअप पैरामीटर `user`, `database`, `options`, `application_name` एक्सेसर प्रदान करते हैं।
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: प्रोटोकॉल संस्करण संख्याएँ; `SslRequest { direct }` पहली बाइट ही TLS ClientHello होने पर सीधे TLS कनेक्शन चिह्नित करता है।
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 स्टार्टअप वार्ता पैरामीटर।
- `StartupParamBuilder`: `name\0value` पैरामीटर जोड़े जोड़ता है; `StartupParam` इसके बाइट इटरेशन को उधार लेता है।
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`।
- `AuthKind`: साझा `p` टैग को प्लेन-टेक्स्ट/MD5 पासवर्ड या SASL प्रतिक्रिया के रूप में पार्स करने का चयन करता है।

### बैक-एंड

- `BeMessage`: सभी `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`।
- `ErrorResponse`: पूर्ण `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` फ़ील्ड।
- `SqlState`: पाँच-बाइट SQLSTATE; सामान्य स्थितियाँ संबंधित स्थिरांकों के रूप में उपलब्ध हैं; इसमें ट्रांज़ैक्शन टाइमआउट `25P04`, निष्क्रिय ट्रांज़ैक्शन टाइमआउट `25P03`, लॉक अनुपलब्ध `55P03`, निष्क्रिय सेशन टाइमआउट `57P05`, विफल ट्रांज़ैक्शन `25P02`, डेडलॉक `40P01` और सक्रिय ट्रांज़ैक्शन में निषिद्ध ऑपरेशन `25001` शामिल हैं।
- `FieldDescription`: कॉलम नाम, टेबल OID, एट्रिब्यूट नंबर, टाइप OID, चौड़ाई, टाइप मोडिफ़ायर और फ़ॉर्मेट; `new_array` एक-आयामी ऐरे कॉलम बनाता है; जब तत्व टाइप का कोई ऐरे OID न हो तो `None` लौटाता है।

### एन्कोडिंग और सीमाएँ

- `WireBuf`: एन्कोडिंग लक्ष्य इंटरफ़ेस; `Vec<u8>` डिफ़ॉल्ट कार्यान्वयन है; नेटवर्क लेयर इसे पूल किए गए सेंड ब्लॉक के लिए लागू कर सकती है, जिससे संदेश सीधे सेंड ब्लॉक में लिखे जा सकें।
- `MAX_FRAME_LEN`: डिफ़ॉल्ट रूप से एकल-फ़्रेम अधिकतम सीमा 64 MiB; घोषित लंबाई सीमा से अधिक होने पर अस्वीकार कर दी जाती है।
- `MAX_UNAUTH_FRAME_LEN`: प्रमाणीकरण पूर्ण होने से पहले एकल-फ़्रेम अधिकतम सीमा 16 KiB, ताकि अप्रमाणित कनेक्शन बफ़र को विस्तृत न करें।
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: पैरामीटर, परिणाम कॉलम और ऐरे तत्वों की गणना की सीमा।
- `MAX_SASL_METHOD`: एक प्रमाणीकरण अनुरोध में घोषित SASL मशीनरी की अधिकतम संख्या।
- `MAX_STARTUP_PACKET_LEN`: स्टार्टअप पैकेट का अधिकतम आकार, जो PostgreSQL के 10000 बाइट्स के अनुरूप है।

### प्रकार OID और Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: स्केलर OID और ऐरे OID का एकीकृत मैपिंग; सीधे `anydb_pg_err::OidMap` और `SqlType` का पुनः-उपयोग करता है, दोहराए गए ऐरे OID तालिकाओं का पालन नहीं करता; `typlen` निश्चित-चौड़ाई प्रकारों को कवर करता है, `cstring` के लिए `-2`, `vector` के लिए परिवर्तनशील लंबाई।
- `DynamicOidMap`: कॉपी स्ट्रीम में `Type ('Y')` के आधार पर पब्लिशर-साइड के डायनामिक OID को सीखता है, और OID या प्रकार नाम के आधार पर `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` तथा `vector` के लिए द्विदिश खोज करता है।
- `encode_datum_text`, `encode_datum_binary`: पूर्णांकों को `itoa` और फ्लोटिंग-पॉइंट को `zmij` का उपयोग करके सीधे आउटपुट बफ़र में लिखता है।
- `encode_datum_typed`: कॉलम प्रकार के आधार पर `inet` और `cidr` के टेक्स्ट उपसर्ग तथा बाइनरी `is_cidr` फ़्लैग के बीच अंतर करता है; `timestamptz` के टेक्स्ट में `+00` ऑफ़सेट जोड़ता है।
- `DecodeBuf`: टेक्स्ट और बाइनरी डिकोडिंग; टेक्स्ट और बाइट स्ट्रिंग इनपुट को लोन करती है, जबकि `numeric`, एस्केप किया हुआ `bytea`, `vector` और बाइनरी `varbit` आंतरिक बफ़र को लोन करते हैं।
- `bool`, सभी पूर्णांक चौड़ाइयाँ, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` और `numeric` को कवर करता है।
- `pg_lsn` को `Uint8` में डिकोड किया जाता है, और `varbit` के टेक्स्ट को `Text` में डिकोड किया जाता है; इन दोनों का `Datum` में कोई स्वतंत्र रूप नहीं है।
- `timestamp` का `infinity` और बहु-आयामी ऐरे `Datum` की अभिव्यक्ति सीमा में नहीं आते, इसलिए `Unsupported` त्रुटि लौटाई जाती है।
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: एक-आयामी ऐरे के टेक्स्ट और बाइनरी प्रारूप; प्रत्येक तत्व को उसके घोषित प्रकार के अनुसार एन्कोड किया जाता है।
- `encode_record_binary`, `decode_record_binary`: अनाम कंपोजिट `record` (OID 2249) का बाइनरी फ़ील्ड अनुक्रम; फ़ील्ड पेलोड को उनके संबंधित प्रकारों के अनुसार यथावत रखा जाता है, और इसमें `text[]` जैसे ऐरे नेस्ट किए जा सकते हैं।
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` ऐरे (OID 2287) का बाइनरी राउंड-ट्रिप; ऐरे हेडर और प्रत्येक तत्व की लंबाई को निश्चित-लंबाई वाली संरचनाएँ पार्स करती हैं।
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` निश्चित-लंबाई वाली संरचनाएँ, जिन्हें बिग-एंडियन `I32`/`U32` का उपयोग करता है; ऐरे और कंपोजिट रिकॉर्ड के उपसर्गों को अब मैन्युअल रूप से बाइट ऑफ़सेट के आधार पर स्लाइस नहीं किया जाता।
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` और `unknown` के मानक OID स्थिरांक; `unknown` पैरामीटर को टेक्स्ट और बाइनरी दोनों प्रारूपों में टेक्स्ट के रूप में बाइंड किया जाता है।

### SCRAM और MD5

- `ServerSecret`: `SCRAM-SHA-256$<इटरेशन_संख्या>:<सोल्ट>$<StoredKey>:<ServerKey>` को पार्स, उत्पन्न और आउटपुट करता है।
- क्लाइंट और सर्वर PBKDF2 से पहले पासवर्ड पर SASLprep (RFC 4013) लागू करते हैं; यदि सामान्यीकरण संभव न हो, तो मूल बाइट्स पर वापस आ जाते हैं, जो PostgreSQL से मेल खाता है।
- `ServerExchange`: सर्वर-साइड का तीन-चरणीय हैंडशेक; `client_first` से `server-first-message` लौटाता है, और `client_final` प्रमाण को सत्यापित करके `server-final-message` लौटाता है।
- `ClientExchange`: क्लाइंट-साइड हैंडशेक; `first`, `final_message`, `verify_server_final`।
- `md5_password`: PostgreSQL के पुराने ढंग का `md5(md5(password || user) || salt)` रिस्पॉन्स उत्पन्न करता है।

### लॉजिकल रेप्लिकेशन

- `ReplMsg`: `CopyBoth` स्ट्रीम पर `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) और `HotStandbyFeedback` (`'h'`); एन्कोडिंग के समय बाहरी `CopyData` मार्कर शामिल नहीं किया जाता, और `parse` भी केवल पेलोड प्राप्त करता है।
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, साथ ही v2 स्ट्रीमिंग ट्रांज़ेक्शन, v3 `BeginPrepare ('b')`/दो-चरणीय प्रक्रिया और v4 एक्सटेंशन `StreamAbort`; `Prepare` और `StreamPrepare` का लेआउट समान है, दोनों `flag` से शुरू होते हैं। v2 से स्ट्रीमिंग ट्रांज़ेक्शन, `Message`/`Type`/`Relation` मार्कर बाइट्स के ठीक बाद `xid` रखते हैं, और `parse_in_stream` भी प्रदान करते हैं।
- `PgOutputVersion`: `V1` से `V4` तक; v2/v3 में `StreamAbort` में केवल `xid` और `subxid` होते हैं, जबकि v4 में `abort_lsn` और `abort_time` भी जोड़े जाते हैं; एन्कोडिंग और डिकोडिंग लेआउट का चयन संस्करण के अनुसार सख़्ती से किया जाता है।
- `TupleData`、`TupleValue`、`OldTuple`：`'n'`、`'u'`、`'t'`、`'b'` चार प्रकार के कॉलम मानों के लिए ज़ीरो-कॉपी फ़्रेम बाइट बوروइंग।
- `PgLsn`：`X/YYYYYYYY` हेक्साडेसिमल प्रदर्शन और पार्सिंग; `PG_EPOCH_UNIX_MICRO`、`PG_EPOCH_UNIX_DAY` 2000-01-01 युग का ऑफ़सेट देते हैं।
