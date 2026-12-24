# anydb_pg_proto

पूर्ण रूपमा Rust मा कार्यान्वयन गरिएको PostgreSQL v3 वायर प्रोटोकल एन्कोडर/डिकोडर: यसले फ्रन्टएन्ड र ब्याकएन्ड सन्देशहरू, द्विदुर्बितीय SCRAM-SHA-256 ह्यान्डसेक, `anydb_base::Datum` सँग अन्तरक्रिया गर्ने टेक्स्ट तथा बाइनरी प्रारूपहरू, र लोजिकल रेप्लिकेसनका लागि `CopyBoth` तथा `pgoutput` v1–v4 एन्कोडर/डिकोडरहरूलाई समर्थन गर्छ।

एसिङ्क्रोनस रनटाइम निर्भरता छैन, सॉकेटको स्वामित्व समेत राखिँदैन। सन्देशहरूले प्राप्त बाइटहरूलाई सिधै बोरो गर्छन्; एन्कोडिङका लागि लेखाइ कलरले कार्यान्वयन गरेको `WireBuf` मा गरिन्छ, जसलाई नेटवर्क लेयरले सिधै पुल गरिएको सेन्ड बफरमा लेखेर त्यहीँ चार-बाइट लम्बाइ फिल्ड भर्न सक्छ। फ्रेमिङ र मर्जिङ नेटवर्क लेयरले सम्हाल्छ; यो क्रेटले प्रत्येक फ्रेमको बाइट सङ्ख्या र प्यारामिटरहरूको सङ्ख्या मात्र जाँच गर्छ।

एक्सटेन्डेड क्वेरीहरूका लागि `Parse` का प्यारामिटर OID, `Bind` का प्यारामिटर मान र फर्म्याट कोडहरू सामान्य आकारभित्र इनलाइन रूपमा सङ्ग्रहित गरिन्छन् (८ वटा प्यारामिटर र २ वटा फर्म्याट कोड); प्रत्येक सन्देशका लागि यी सूचीहरूमा हिप एलोकेसन गरिँदैन। इनलाइन क्षमता नाघेपछि मात्र हिप एलोकेसन सक्रिय हुन्छ।

स्टार्टअप चरणमा v3.0 देखि v3.2 सम्मको समर्थन छ: `CancelRequest` र `BackendKeyData` का कुञ्जी लम्बाइ अनलाइन लम्बाइबाट पार्स गरिन्छ; v3.2 ले ४ देखि २५६ बाइटसम्मका कुञ्जी समावेश गर्न सक्छ। `PG19_PARAMETER_STATUS` ले PG 19 स्टार्टअप पूरा भएपछि सर्भरले रिपोर्ट गर्नुपर्ने मानक प्यारामिटरहरू सूचीबद्ध गर्छ।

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
  // स्टार्टअप प्यारामिटरहरू बिल्डरबाट बोरो गरिएका हुन्; एन्कोडिङ पूरा नहुँदासम्म यी जीवित रहनुपर्छ
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query र Sync दुई छेउछाउका सन्देश हुन्; पार्सरले उनीहरूलाई एउटै बाइट स्लाइसबाट क्रमशः निकाल्छ
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // एक्सटेन्डेड पूर्णाङ्कहरूले निश्चित OID र बिग-एन्डियन बाइनरी प्रारूप प्रयोग गर्छन्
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

पूर्ण उदाहरणका लागि `examples/wire_round_trip.rs` हेर्नुहोस्।

डिकोडिङका परिणामहरू इनपुट बाइटहरूबाट बोरो गरिएका हुन्छन्, त्यसैले अर्को पार्सिङ गर्नुअघि अघिल्लो सन्देश हटाउनुपर्छ।

### प्रमाणीकरण

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // उत्पादन वातावरणमा भेरिफायर `pg_authid` बाट आउँछ
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // निश्चित nonce ले पुनरुत्पादनशीलता सुनिश्चित गर्छ; सर्भरले ServerExchange::random मा स्विच गर्न सक्छ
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

पूर्ण उदाहरणका लागि `examples/scram_handshake.rs` हेर्नुहोस्।

## API

### स्टार्टअप र फ्रन्ट-एन्ड

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` को `secret` बोरो गरिएको स्लाइस हो, जसको लम्बाइ ४ देखि २५६ बाइटसम्म सीमित छ। स्टार्टअप प्यारामिटरहरूले `user`, `database`, `options` र `application_name` एक्सेसरहरू उपलब्ध गराउँछन्।
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: प्रोटोकल संस्करण नम्बरहरू; `SslRequest { direct }` ले प्रत्यक्ष TLS कनेक्सन जनाउँछ, जसको पहिलो बाइट TLS ClientHello हुन्छ।
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 स्टार्टअप म्यानेजमेन्ट प्यारामिटरहरू।
- `StartupParamBuilder`: `name\0value` प्यारामिटर जोडीहरूलाई जोड्छ; `StartupParam` ले यसको बाइट इटरेटर बोरो गर्छ।
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`।
- `AuthKind`: साझा `p` ट्यागलाई प्लेनटेक्स्ट/MD5 पासवर्ड वा SASL प्रतिक्रियाका रूपमा पार्स गर्ने निर्धारण गर्छ।

### ब्याक-एन्ड

- `BeMessage`: सबै `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` समावेश गर्छ।
- `ErrorResponse`: पूर्ण `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` फिल्डहरू।
- `SqlState`: पाँच-बाइट SQLSTATE; सामान्य अवस्थाहरू सम्बन्धित स्थिराङ्कहरूका रूपमा उपलब्ध छन्; यसमा ट्रान्जेक्सन टाइमआउट `25P04`, इन्‌एक्टिभ ट्रान्जेक्सन टाइमआउट `25P03`, लक उपलब्ध नहुनु `55P03`, इन्‌एक्टिभ सेसन टाइमआउट `57P05`, ट्रान्जेक्सन विफलता `25P02`, डेडलक `40P01`, र सक्रिय ट्रान्जेक्सनभित्र निषेधित कारबाही `25001` समावेश छन्।
- `FieldDescription`: कलम नाम, टेबल OID, एट्रिब्युट नम्बर, टाइप OID, चौडाइ, टाइप मोडिफायर र फर्म्याट; `new_array` ले एक-आयामी ऐरे कलम उत्पन्न गर्छ, र तत्त्वको टाइपसँग ऐरे OID नभए `None` फर्काउँछ।

### Encoding र Limits

- `WireBuf`: एन्कोडिङ लक्ष्य इन्टरफेस; `Vec<u8>` डिफल्ट कार्यान्वयन हो; नेटवर्क लेयरले पुल गरिएको सेन्ड बफरका लागि यो इन्टरफेस कार्यान्वयन गरेर सन्देशहरूलाई सिधै बफरमा लेख्न सक्छ।
- `MAX_FRAME_LEN`: प्रत्येक फ्रेमको डिफल्ट अधिकतम सीमा 64 MiB; यस सीमाभन्दा बढी घोषित गरिएको लम्बाइ अस्वीकार गरिन्छ।
- `MAX_UNAUTH_FRAME_LEN`: प्रमाणीकरण पूरा नहुँदासम्म प्रत्येक फ्रेमको अधिकतम सीमा 16 KiB, जसले अनप्रमाणित कनेक्सनलाई बफर प्रयोग ठूलो मात्रामा बढाउनबाट रोक्छ।
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: प्यारामिटरहरूको सङ्ख्या, परिणामी कलमहरूको सङ्ख्या र ऐरे तत्त्वहरूको सङ्ख्याका अधिकतम सीमाहरू।
- `MAX_SASL_METHOD`: एउटै प्रमाणीकरण अनुरोधमा सूचित गर्न सकिने SASL मेकानिज्महरूको अधिकतम सङ्ख्या।
- `MAX_STARTUP_PACKET_LEN`: स्टार्टअप प्याकेटको अधिकतम आकार, जुन PostgreSQL को 10000 बाइटसँग मेल खान्छ।

### Type OIDs र Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: स्केलर र ऐरे OID हरूबीचको एकीकृत म्यापिङ; `anydb_pg_err::OidMap` र `SqlType` लाई सिधै पुनःप्रयोग गरिन्छ, जसले दोहोरिएका ऐरे OID तालिकाहरू राख्नुपर्ने आवश्यकता हटाउँछ; `typlen` ले निश्चित-लम्बाइका टाइपहरूलाई ओभरराइड गर्छ, `cstring` को मान `-2` हो र `vector` परिवर्तनशील-लम्बाइको हो।
- `DynamicOidMap`: प्रतिलिपि प्रवाहमै रहेको `Type ('Y')` बाट प्रकाशकले गतिशील OID सिक्ने गर्छ; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` र `vector` लाई OID वा प्रकारको नामअनुसार दुईतर्फी खोज गर्न सकिन्छ।
- `encode_datum_text`, `encode_datum_binary`: पूर्णाङ्कहरू `itoa` मार्फत र फ्लोटिङ-पोइन्टहरू `zmij` मार्फत सिधै आउटपुट बफरमा लेखिन्छन्।
- `encode_datum_typed`: स्तम्भको प्रकारअनुसार `inet` र `cidr` का पाठ्य उपसर्ग तथा बाइनरी `is_cidr` फ्ल्याग छुट्याउँछ; `timestamptz` पाठमा `+00` अफसेट थप्छ।
- `DecodeBuf`: पाठ्य र बाइनरी डिकोडिङ गर्छ; पाठ्य र बाइट-स्ट्रिङ इनपुटबाट उधार लिइन्छन्, जबकि `numeric`, एस्केप गरिएको `bytea`, `vector` र बाइनरी `varbit` आन्तरिक बफरबाट उधार लिइन्छन्।
- `bool`, सबै पूर्णाङ्क चौडाइहरू, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` र `numeric` लाई समेट्छ।
- `pg_lsn` लाई `Uint8` मा डिकोड गरिन्छ र `varbit` पाठ्यलाई `Text` मा डिकोड गरिन्छ; दुवैका लागि `Datum` मा कुनै समर्पित भेरियन्ट छैन।
- `timestamp` को `infinity` तथा बहुआयामिक सरणीहरू `Datum` को अभिव्यक्ति-सीमाभन्दा बाहिर पर्छन्; यसले `Unsupported` त्रुटि फिर्ता गर्नेछ।
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: एकआयामिक सरणीका पाठ्य र बाइनरी प्रारूपहरू हुन्, जसले प्रत्येक तत्त्वलाई त्यसको घोषित प्रकारअनुसार क्रमशः एन्कोड गर्छन्।
- `encode_record_binary`, `decode_record_binary`: अनाम कम्पोजिट प्रकार `record` (OID 2249) का बाइनरी फिल्डहरूको अनुक्रम; प्रत्येक फिल्डको पेलोडलाई त्यसको प्रकारअनुसार ज्यूँकै त्यूँ राखिन्छ, र `text[]` जस्ता सरणीहरू नेस्ट गर्न सकिन्छ।
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` सरणी (OID 2287) का बाइनरी इन–आउट; सरणीको हेडर र प्रत्येक तत्त्वको लम्बाइलाई निश्चित-आकारका स्ट्रक्चरहरूद्वारा एकीकृत रूपमा विश्लेषण गरिन्छ।
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: बिग-एन्डियन `I32`/`U32` प्रयोग गर्ने `zerocopy` निश्चित-आकारका स्ट्रक्चरहरू; सरणी र कम्पोजिट रेकर्डका प्रिफिक्स अब बाइट अफसेटद्वारा म्यानुअल रूपमा स्लाइस गरिन्न।
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` र `unknown` का मानक OID स्थिराङ्कहरू; `unknown` प्यारामिटरलाई पाठ्य र बाइनरी दुवै प्रारूपमा पाठ्यसँग बाँधिन्छ।

### SCRAM र MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` लाई विश्लेषण, उत्पन्न र आउटपुट गर्छ।
- क्लाइन्ट र सर्भर दुवैले PBKDF2 चलाउनुअघि पासवर्डमा SASLprep (RFC 4013) नर्मलाइजेसन लागू गर्छन्; नर्मलाइज गर्न नसकिए मूल बाइटमा फर्किन्छ, जुन PostgreSQL को व्यवहारसँग मेल खान्छ।
- `ServerExchange`: तीन-चरणीय सर्भर ह्यान्डसेक; `client_first` ले `server-first-message` फिर्ता गर्छ, र `client_final` ले प्रमाण सत्यापन गरेर `server-final-message` फिर्ता गर्छ।
- `ClientExchange`: क्लाइन्ट-साइड ह्यान्डशेक; `first`, `final_message`, `verify_server_final`।
- `md5_password`: पुरानो PostgreSQL को `md5(md5(password || user) || salt)` प्रतिक्रिया उत्पन्न गर्छ।

### लॉजिकल रिप्लिकेसन

- `ReplMsg`: `CopyBoth` प्रवाहमा `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) र `HotStandbyFeedback` (`'h'`); एन्कोडिङका क्रममा बाहिरी `CopyData` ट्याग हटाइन्छ, र `parse` ले पनि यही पेलोड स्वीकार गर्छ।
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, साथै v2 स्ट्रिम्ड ट्रान्जेक्सन, v3 का `BeginPrepare ('b')`/दुई-चरणीय कमिट र v4 मा थपिएको `StreamAbort`; `Prepare` र `StreamPrepare` ले एउटै लेआउट साझा गर्छन् र दुवै `flag` बाट सुरु हुन्छन्। v2 देखि स्ट्रिम्ड ट्रान्जेक्सनले `xid` लाई `Message`/`Type`/`Relation` ट्याग बाइटपछि सिधै राख्छ र `parse_in_stream` पनि उपलब्ध गराउँछ।
- `PgOutputVersion`: `V1` देखि `V4` सम्म; v2/v3 मा `StreamAbort` ले केवल `xid` र `subxid` बोक्छ, जबकि v4 मा `abort_lsn` र `abort_time` थपिएका छन्; एन्कोडिङ र डिकोडिङले संस्करणअनुसार लेआउट कडाइका साथ छान्छ।
- `TupleData`, `TupleValue`, `OldTuple`: चारवटा स्तम्भ-मान प्रकार `'n'`, `'u'`, `'t'` र `'b'` का फ्रेम बाइटहरूलाई ज्यूँकै त्यूँ उधार लिन्छ।
- `PgLsn`: `X/YYYYYYYY` को हेक्साडेसिमल प्रदर्शन र विश्लेषण गर्छ; `PG_EPOCH_UNIX_MICRO` र `PG_EPOCH_UNIX_DAY` ले 2000-01-01 युगसँग तुलना गरिएका अफसेटहरू उपलब्ध गराउँछन्।
