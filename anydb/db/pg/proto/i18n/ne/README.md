# anydb_pg_proto

PostgreSQL v3 लाइन प्रोटोकलका लागि शुद्ध Rust एन्कोडर–डिकोडर: फ्रन्ट- र ब्याक-एन्ड सन्देश, SCRAM-SHA-256 दुईतर्फी ह्यान्डसेक, `anydb_base::Datum` सँग जोडिएका टेक्स्ट तथा बाइनरी फर्म्याट, र लोजिकल रेप्लिकेसनका लागि आवश्यक `CopyBoth` तथा `pgoutput` v1–v4 एन्कोडिङ–डिकोडिङ।

एसिङ्क्रोनस रनटाइममा निर्भर हुँदैन र socket सम्हाल्दैन। सन्देशहरूले प्राप्त बाइटहरूलाई सिधै बोरो गर्छन्; एन्कोडिङले कलरले कार्यान्वयन गरेको `WireBuf` मा लेख्छ, र नेटवर्क तहले पुल गरिएका सेन्ड ब्लकहरूमा सिधै लेखेर त्यहीँ चार-बाइट लम्बाइ भर्न सक्छ। फ्र्याग्मेन्टेसन र प्याकेट जोडिने समस्या नेटवर्क तहले सम्हाल्छ; यो crate ले केवल प्रत्येक फ्रेमको बाइट सङ्ख्या र प्यारामिटर सङ्ख्या जाँच गर्छ।

एक्सटेन्सन क्वेरीका `Parse` प्यारामिटर OID, `Bind` प्यारामिटर मान र फर्म्याट कोडहरूलाई सामान्य परिमाणभित्र सिधै इनलाइन राखिन्छ (८ वटा प्यारामिटर, २ वटा फर्म्याट कोड); प्रत्येक सन्देशले यी सूचीहरूका लागि छुट्टै हिप मेमोरी आवंटन गर्दैन। इनलाइन क्षमता नाघेपछि मात्र हिपमा फर्किन्छ।

सुरुआती चरणमा v3.0 देखि v3.2 सम्म समर्थन गरिन्छ: `CancelRequest` र `BackendKeyData` का कुञ्जी लम्बाइहरू वास्तविक लम्बाइअनुसार पार्स गरिन्छ; v3.2 ले ४ देखि २५६ बाइटसम्मको कुञ्जी बोक्न सक्छ। `PG19_PARAMETER_STATUS` ले PG 19 सुरु भएपछि फिर्ता गरिनुपर्ने मानक प्यारामिटरहरू दिन्छ।

## प्रयोग

### सन्देश र फ्रेम

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // सुरुआती प्यारामिटरहरूले builder लाई बोरो गर्छन्; एन्कोडिङ पूरा नहुँदासम्म तिनीहरू जीवित रहनुपर्छ
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query र Sync छेउछाउका दुई सन्देश हुन्, र पार्सरले तिनीहरूलाई एउटै बाइट खण्डबाट क्रमशः निकाल्छ
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // एक्सटेन्सन पूर्णाङ्कहरूले निश्चित OID र बिग-एन्डियन बाइनरी फर्म्याट प्रयोग गर्छन्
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

पूर्ण उदाहरण `examples/wire_round_trip.rs` मा हेर्नुहोस्।

डिकोडिङको परिणामले इनपुट बाइटहरूलाई बोरो गर्छ, त्यसैले अर्को पार्सिङ गर्नुअघि अघिल्लो सन्देश फ्याँक्नुपर्छ।

### प्रमाणीकरण

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // वास्तविक परिनियोजनमा verifier pg_authid बाट आउँछ
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // निश्चित nonce ले पुनरुत्पादन सजिलो बनाउँछ; सर्भरले ServerExchange::random प्रयोग गर्न सक्छ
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

पूर्ण उदाहरण `examples/scram_handshake.rs` मा हेर्नुहोस्।

## इन्टरफेस

### सुरुआत र फ्रन्ट-एन्ड

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` को `secret` बोरो गरिएको स्लाइस हो र यसको लम्बाइ ४ देखि २५६ बाइटसम्म सीमित छ। सुरुआती प्यारामिटरहरूले `user`, `database`, `options` र `application_name` एक्सेसरहरू उपलब्ध गराउँछन्।
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: प्रोटोकल संस्करण नम्बरहरू; `SslRequest { direct }` ले पहिलो बाइटदेखि नै TLS ClientHello हुने प्रत्यक्ष TLS कनेक्सन जनाउँछ।
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 सुरुआती सम्झौता प्यारामिटरहरू।
- `StartupParamBuilder`: `name\0value` प्यारामिटर जोडीहरू जोड्छ; `StartupParam` ले यसका बाइट इटरेटरलाई बोरो गर्छ।
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`।
- `AuthKind`: साझा `p` ट्यागलाई प्लेनटेक्स्ट/MD5 पासवर्ड वा SASL प्रतिक्रियाअनुसार पार्स गर्ने विकल्प छनोट गर्छ।

### ब्याक-एन्ड

- `BeMessage`: सबै `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`।
- `ErrorResponse`: पूर्ण `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` फिल्डहरू।
- `SqlState`: पाँच-बाइट SQLSTATE; सामान्य अवस्थाहरू सम्बन्धित स्थिराङ्कहरूमार्फत उपलब्ध गराइन्छन्। यसमा ट्रान्जेक्सन टाइमआउट `25P04`, इडल ट्रान्जेक्सन टाइमआउट `25P03`, लक उपलब्ध नहुने `55P03`, इडल सेसन टाइमआउट `57P05`, असफल ट्रान्जेक्सन `25P02`, डेडलक `40P01` र सक्रिय ट्रान्जेक्सनभित्र निषेधित अपरेसन `25001` समावेश छन्।
- `FieldDescription`: कलम नाम, टेबल OID, एट्रिब्युट नम्बर, टाइप OID, चौडाइ, टाइप मोडिफायर र फर्म्याट; `new_array` ले एक-आयामिक ऐरे कलम बनाउँछ, र तत्त्वको टाइपमा ऐरे OID नभए `None` फिर्ता गर्छ।

### एन्कोडिङ र सीमाहरू

- `WireBuf`: एन्कोडिङ लक्ष्यको इन्टरफेस; `Vec<u8>` डिफल्ट कार्यान्वयन हो। नेटवर्क तहले पुल गरिएका सेन्ड ब्लकहरूका लागि यसलाई कार्यान्वयन गरेर सन्देशहरूलाई सिधै सेन्ड ब्लकमा लेख्न सक्छ।
- `MAX_FRAME_LEN`: डिफल्ट रूपमा प्रत्येक फ्रेमको अधिकतम सीमा 64 MiB; घोषित लम्बाइ यो सीमा नाघेमा अस्वीकार गरिन्छ।
- `MAX_UNAUTH_FRAME_LEN`: प्रमाणीकरण पूरा नहुँदासम्म प्रत्येक फ्रेमको अधिकतम सीमा 16 KiB, ताकि अप्रमाणित कनेक्सनले बफरलाई विस्तार नगरोस्।
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: प्यारामिटर, परिणाम कलम र ऐरे तत्त्वहरूको अधिकतम सङ्ख्या सीमा।
- `MAX_SASL_METHOD`: एउटै प्रमाणीकरण अनुरोधमा सूचित गर्न सकिने SASL मेकानिज्महरूको अधिकतम सङ्ख्या।
- `MAX_STARTUP_PACKET_LEN`：स्टार्टअप प्याकेटको अधिकतम सीमा, PostgreSQL का 10000 बाइटसँग मेल खान्छ।

### प्रकार OID र Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: स्केलर OID र एरे OID को एकीकृत म्याप; `anydb_pg_err::OidMap` र `SqlType` सिधै पुनःप्रयोग गरिन्छ, दोहोरिएको एरे OID तालिका कायम गरिँदैन; `typlen` ले निश्चित-लम्बाइका प्रकारहरूलाई ओभरराइट गर्छ, `cstring` को मान `-2` हुन्छ र `vector` परिवर्तनशील-लम्बाइको हुन्छ।
- `DynamicOidMap`: कपी स्ट्रिमको `Type ('Y')` अनुसार पब्लिसरका गतिशील OID सिक्छ र OID वा प्रकार-नामका आधारमा `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` तथा `vector` लाई दुवै दिशामा खोज्छ।
- `encode_datum_text`, `encode_datum_binary`: पूर्णाङ्क `itoa` र फ्लोटिङ-पोइन्ट `zmij` प्रयोग गरी सिधै आउटपुट बफरमा लेखिन्छन्।
- `encode_datum_typed`: कलमको प्रकारअनुसार `inet` र `cidr` का टेक्स्ट उपसर्ग तथा बाइनरी `is_cidr` फ्ल्याग छुट्याउँछ; `timestamptz` को टेक्स्टमा `+00` अफसेट थपिन्छ।
- `DecodeBuf`: टेक्स्ट र बाइनरी डिकोडिङ गर्छ; टेक्स्ट र बाइटस्ट्रिङले इनपुट उधार लिन्छन्, जबकि `numeric`, एस्केप गरिएको `bytea`, `vector` र बाइनरी `varbit` ले आन्तरिक बफर उधार लिन्छन्।
- `bool`, सबै पूर्णाङ्क-चौडाइ, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` र `numeric` लाई ओभरराइट गर्छ।
- `pg_lsn` लाई `Uint8` मा डिकोड गरिन्छ र `varbit` को टेक्स्टलाई `Text` मा डिकोड गरिन्छ; दुवैका स्वतन्त्र वेरिएन्ट `Datum` मा हुँदैनन्।
- `timestamp` को `infinity` र बहुआयामिक एरे `Datum` को अभिव्यक्ति-दायराभित्र पर्दैनन्, त्यसैले `Unsupported` त्रुटि फर्काइन्छ।
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: एक-आयामिक एरेका टेक्स्ट र बाइनरी प्रारूप; प्रत्येक तत्त्वलाई घोषित प्रकारअनुसार कोड गरिन्छ।
- `encode_record_binary`, `decode_record_binary`: अनामिक कम्पोजिट `record` (OID 2249) को बाइनरी फिल्ड-क्रम; फिल्डका पेलोड आफ्नै प्रकारअनुसार जस्ताको तस्तै कायम रहन्छन् र `text[]` जस्ता एरे नेस्ट गर्न सकिन्छ।
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` एरे (OID 2287) को बाइनरी इन-आउट; एरे हेडर र प्रत्येक तत्त्वको लम्बाइ निश्चित-लम्बाइका संरचनाद्वारा विश्लेषण गरिन्छ।
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` निश्चित-लम्बाइका संरचना, जसले बिग-एन्डियन `I32`/`U32` प्रयोग गर्छन्; एरे र कम्पोजिट रेकर्डका उपसर्ग अब हातैले बाइट-अफसेटका आधारमा स्लाइस गर्नुपर्दैन।
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` र `unknown` का मानक OID स्थिराङ्क; `unknown` प्यारामिटरलाई टेक्स्ट र बाइनरी दुवै प्रारूपमा टेक्स्टकै रूपमा बाइन्ड गरिन्छ।

### SCRAM र MD5

- `ServerSecret`: `SCRAM-SHA-256$<पुनरावृत्ति_संख्या>:<लवण>$<StoredKey>:<ServerKey>` को विश्लेषण, उत्पादन र आउटपुट।
- क्लाइन्ट र सर्भरले PBKDF2 भन्दा अघि पासवर्डमा SASLprep (RFC 4013) लागू गर्छन्; सामान्यीकरण सम्भव नभए मूल बाइटमा फर्किन्छ, जुन PostgreSQL सँग मेल खान्छ।
- `ServerExchange`: सर्भर तर्फको तीन-चरणीय ह्यान्डसेक; `client_first` ले `server-first-message` फिर्ता गर्छ, `client_final` ले प्रमाण सत्यापन गरेर `server-final-message` फिर्ता गर्छ।
- `ClientExchange`: क्लाइन्ट ह्यान्डसेक; `first`, `final_message`, `verify_server_final`।
- `md5_password`: PostgreSQL को पुरानो शैलीको `md5(md5(password || user) || salt)` प्रतिक्रिया उत्पादन गर्छ।

### तार्किक प्रतिलिपि

- `ReplMsg`: `CopyBoth` स्ट्रिममा रहेका `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) र `HotStandbyFeedback` (`'h'`); एन्कोड गर्दा बाहिरी `CopyData` चिन्ह हुँदैन, `parse` ले पनि तिनको पेलोड नै स्वीकार्छ।
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, साथै v2 स्ट्रिमिङ ट्रान्जेक्सन, v3 `BeginPrepare ('b')`/दुई-चरणीय र v4 विस्तारित `StreamAbort`; `Prepare` र `StreamPrepare` को लेआउट एउटै छ, दुवै `flag` बाट सुरु हुन्छन्। v2 देखि स्ट्रिमिङ ट्रान्जेक्सनहरूमा `Message`/`Type`/`Relation` चिन्ह बाइटपछि तुरुन्तै `xid` आउँछ र `parse_in_stream` पनि उपलब्ध छ।
- `PgOutputVersion`: `V1` देखि `V4` सम्म; v2/v3 मा `StreamAbort` मा केवल `xid` र `subxid` हुन्छन्, v4 मा `abort_lsn` र `abort_time` थपिन्छन्; एन्कोडिङ र डिकोडिङमा संस्करणअनुसार लेआउट कडाइकासँग छानिन्छ।
- `TupleData`、`TupleValue`、`OldTuple`：`'n'`、`'u'`、`'t'`、`'b'` चार किसमका कलम मानहरू शून्य-कपीले फ्रेम बाइट उधार लिन्छन्।
- `PgLsn`：`X/YYYYYYYY` हेक्साडेसिमल प्रदर्शन र विश्लेषण; `PG_EPOCH_UNIX_MICRO`、`PG_EPOCH_UNIX_DAY` ले 2000-01-01 युग विस्थापन दिन्छन्।
