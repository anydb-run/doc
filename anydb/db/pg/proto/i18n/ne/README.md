# anydb_pg_proto

PostgreSQL v3 वायर प्रोटोकोलको लागि शुद्ध Rust कोडिक: फ्रन्ट-एन्ड र ब्याक-एन्ड सन्देशहरू, द्विदिगमण SCRAM-SHA-256 ह्यान्डसिक, `anydb_base::Datum` सँग सहक्रिया गर्ने पाठ्य र द्विमानक रूपहरू, तथा तार्किक प्रतिकृतिको लागि `CopyBoth` र `pgoutput` v1–v4 कोडिकहरू।

कुनै async रनटाइम निर्भरता छैन, कुनै सकेट स्वतन्त्रता छैन। सन्देशहरू प्राप्त बाइटहरूलाई सीधे उधारो लिन्छन्; एन्कोडिङ ले कॉलर-अनुसार प्रयुक्त `WireBuf` मा लेख्छ, जसलाई नेटवर्क स्तरले सीधे पुल भए पठाउने बफरहरूमा लेख्न र चार-बाइट लम्बाइलाई ठाउँमै पछि भरन सक्छ। फ्रेमिङ र संश्लेषण नेटवर्क स्तरले सम्भाल्छ; यो crate ले प्रत्येक फ्रेमको बाइट गणना र प्यारामिटर गणना मात्र प्रमाणीकरण गर्छ।

विस्तारित प्रश्नहरूको लागि, `Parse` प्यारामिटर OIDs, `Bind` प्यारामिटर मानहरू, र फरम्याट कोडहरू सामान्य साइजसम्म (8 प्यारामिटर, 2 फरम्याट कोड) इनलाइन भण्डारण गरिन्छ; यी सूचीहरूको लागि प्रति-सन्देश हीप अलोकेशन गरिँदैन। इनलाइन क्षमता नाघ्दा मात्र हीप अलोकेशन हुन्छ।

स्टार्टअप चरणले v3.0 देखि v3.2 सम्म समर्थन गर्छ: `CancelRequest` र `BackendKeyData` को लागि की लम्बाइ वायर-मा लम्बाइबाट विश्लेषण गरिन्छ, र v3.2 ले 4 देखि 256 बाइटसम्मका कीहरू बोक्न सक्छ। `PG19_PARAMETER_STATUS` मा PG 19 स्टार्टअप पुरा भएपछि सर्भरले रिपोर्ट गर्नुपर्ने मानक प्यारामिटरहरूको सूची छ।

## प्रयोग

### सन्देशहरू र फ्रेमहरू

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // स्टार्टअप प्यारामिटरहरू बिल्डरबाट उधारो लिन्छन्; एन्कोडिङ सम्पन्न हुन्जेलसम्म तिनीहरू जीवित रहनुपर्छ
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query र Sync दुई सँगसँगै सन्देशहरू हुन्; पार्सरले उही बाइट स्ल्यासबाट तिनीहरूलाई क्रमशः निकाल्छ
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // विस्तारित पूर्णांकहरूले एक निश्चित OID र big-endian बाइनरी प्रारूप प्रयोग गर्छन्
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

`examples/wire_round_trip.rs` मा पूर्ण उदाहरण हेर्नुहोस्।

डिकोड गरिएका नतिजाहरू इनपुट बाइटहरूबाट उधारै हुन्छन्, त्यसैले अर्को विश्लेषण अघि अघिल्लो सन्देश हटाउन आवश्यक पर्छ।

### प्रमाणीकरण

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // उत्पादनमा, भेरिफायर pg_authid बाट आउँछ
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // स्थिर नोन्सले कुराहरू पुनः उत्पादनयोग्य राख्छ; सर्भरहरूले ServerExchange::random मा सरेर जान सक्छन्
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

`examples/scram_handshake.rs` मा पूर्ण उदाहरण हेर्नुहोस्।

## एपीआई

### स्टार्टअप र फ्रन्ट-एन्ड

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` मा `secret` उधारै स्लाइस हो जसको लम्बाइ सीमा 4 देखि 256 बाइटसम्म हुन्छ। स्टार्टअप प्यारामिटरहरूले `user`, `database`, `options`, र `application_name` एक्सेसरहरू प्रदान गर्छन्।
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: प्रोटोकल भर्जन नम्बरहरू; `SslRequest { direct }` सिधो TLS कनेक्सन संकेत गर्छ जहाँ पहिलो बाइट TLS ClientHello हुन्छ।
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 स्टार्टअप म्यानेजमेन्ट प्यारामिटरहरू।
- `StartupParamBuilder`: `name\0value` प्यारामिटर जोडीहरू जोड्छ; `StartupParam` आफ्नो बाइट इटेरेटर उधारै राख्छ।
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`।
- `AuthKind`: साझा `p` मार्कर साधारण/MD5 पासवर्ड वा SASL प्रतिक्रियाको रूपमा विश्लेषण गरिन्छ भन्ने चयन गर्छ।

### ब्याक-एन्ड

- `BeMessage`: सम्पूर्ण `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`।
- `ErrorResponse`: सम्पूर्ण `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` फिल्डहरू।
- `SqlState`: पाँच-बिट SQLSTATE; सामान्य अवस्थाहरू सम्बन्धित स्थिरांकको रूपमा उपलब्ध छन्; transaction timeout `25P04`, idle-in-transaction timeout `25P03`, lock नउपलब्ध `55P03`, idle session timeout `57P05`, असफल transaction `25P02`, deadlock `40P01`, र सक्रिय transaction मा सञ्चालन प्रतिबन्धित `25001` समावेश छन्।
- `FieldDescription`: कलम नाम, टेबल OID, attribute संख्या, type OID, चौडाइ, type modifier, र format; `new_array` ले एक-आयामिक array column उत्पन्न गर्छ, element type मा array OID नभएको अवस्थामा `None` फर्काउँछ।

### Encoding र Limits

- `WireBuf`: encoding लक्ष्य interface; `Vec<u8>` डिफाल्ट implementation हो; network layer ले pooled send buffer को लागि यस implement गर्न सक्छ ताकि message सिधै buffer मा लेखन गरि सकियोस्।
- `MAX_FRAME_LEN`: डिफाल्ट per-frame सीमा 64 MiB; यस सीमाभन्दा बढी घोषित length अस्वीकार गरिन्छ।
- `MAX_UNAUTH_FRAME_LEN`: authentication पूरा हुनुअघि 16 KiB per-frame सीमा, जसले unauthenticated connection ले buffer उपयोग बढाउनबाट रोक्छ।
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parameter संख्या, परिणाम कलम संख्या, र array element संख्यामाथिका अधिकतम सीमाहरू।
- `MAX_SASL_METHOD`: एउटै authentication request मा घोषित SASL mechanism संख्याको अधिकतम सीमा।
- `MAX_STARTUP_PACKET_LEN`: अधिकतम startup packet आकार, जुन PostgreSQL को 10000 bytes सँग मेल खान्छ।

### Type OIDs र Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: scalar र array OID बीच एकीकृत mapping, `anydb_pg_err::OidMap` र `SqlType` लाई सिधै पुनःप्रयोग गर्दै duplicate array OID table maintain नगरी; `typlen` ले fixed-width types मा लागू हुन्छ, `cstring` को मान `-2` हो, `vector` variable-length हो।
- `DynamicOidMap`: replication stream मा `Type ('Y')` को आधारमा publisher बाट dynamic OID सिक्छ; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, र `vector` को लागि OID वा type name द्वारा द्विदिशीय lookup समर्थन गर्छ।
- `encode_datum_text`, `encode_datum_binary`: पूर्णसङ्ख्याहरू `itoa` मार्फत र तारमात्राहरू `zmij` मार्फत सिधै आउटपुट बफरमा लेखिन्छन्।
- `encode_datum_typed`: स्तम्भ प्रकारको आधारमा `inet` र `cidr` बीच टेक्स्ट प्रीफिक्स र बिनरी `is_cidr` प्रतीक फरक पार्छ; `timestamptz` टेक्स्टमा `+00` अफसेट जोडिन्छ।
- `DecodeBuf`: टेक्स्ट र बिनरी डिकोडिङ; टेक्स्ट र बाइट स्ट्रिङहरू इनपुटबाट उधारो लिन्छन्, जबकि `numeric`, एस्केप्ड `bytea`, `vector`, र बिनरी `varbit` आन्तरिक बफरबाट उधारो लिन्छन्।
- `bool`, सबै इन्टिजर चौडाइहरू, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, र `numeric` समेटिएका छन्।
- `pg_lsn` ले `Uint8` मा डिकोड गर्छ र `varbit` टेक्स्ट `Text` मा डिकोड गर्छ; `Datum` मा यी दुवैको लागि समर्पित भेरिएन्ट छैन।
- `timestamp` को लागि `infinity` र बहुआयामी एरेहरू `Datum` को प्रकट गर्न सकिने दायरा बाहिर छन्; `Unsupported` त्रुटि फर्काइन्छ।
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: एक-आयामी एरेहरूको लागि टेक्स्ट र बिनरी फरम्याट, प्रत्येक तत्त्व आफ्नो घोषित प्रकार अनुसार एन्कोड हुन्छ।
- `encode_record_binary`, `decode_record_binary`: एनानामस कम्पोसिट `record` (OID 2249) को बिनरी फिल्ड शृंखला; फिल्ड पेडलोडहरू आफ्नो सम्बन्धित प्रकार अनुसार बदलिन दिइँदैन, र `text[]` जस्ता एरेहरू नेस्टेड हुन सक्छन्।
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` एरेहरू (OID 2287) को बिनरी राउन्ड-ट्रिप; एरे हेडर र प्रत्येक तत्त्वको लम्बाइ एउटा फिक्स्ड-साइज स्ट्रक्चर् मार्फत एकरूपतापूर्वक पार्स गरिन्छ।
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: बिक-एन्डियन `I32`/`U32` प्रयोग गर्ने `zerocopy` फिक्स्ड-साइज स्ट्रक्चरहरू; एरे र कम्पोसिट-रेकर्ड प्रिफिक्सहरू अहिले म्यानुअली बाइट अफसेटबाट स्लाइस गरिँदैनन्।
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record`, र `unknown` को लागि मानक OID स्थिरांकहरू; `unknown` प्यारामिटरहरू टेक्स्ट र बिनरी दुवै फरम्याटमा टेक्स्टको रूपमा बाइन्ड गरिन्छन्।

### SCRAM र MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` पार्स, जनराइज, र उत्पन्न गर्ने।
- क्लाइन्ट र सर्भर दुवैले PBKDF2 अघि पासवर्डमा SASLprep (RFC 4013) लागू गर्छन्; सामान्यीकरण सम्भव नभए, कच्चा बाइटहरूमा फर्किन्छ, जसले PostgreSQL सँग सुसंगतता कायम राख्छ।
- `ServerExchange`: तीन-चरणको सर्भर-साइड ह्यान्डशेक; `client_first` ले `server-first-message` फर्काउँछ, `client_final` ले प्रुफ प्रमाणित गरी `server-final-message` फर्काउँछ।
- `ClientExchange`: क्लाइन्ट-साइड ह्यान्डशेक; `first`, `final_message`, `verify_server_final`।
- `md5_password`: पुरानो (legacy) PostgreSQL `md5(md5(password || user) || salt)` प्रतिक्रिया उत्पादन गर्छ।

### लॉजिकल रिप्लिकेसन

- `ReplMsg`: `CopyBoth` स्ट्रिममा `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), र `HotStandbyFeedback` (`'h'`); एन्कोडिङले बाह्य `CopyData` मार्कर छोड्छ, र `parse` ले समान रूपमा पेयलोड स्वीकार गर्छ।
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, साथै v2 स्ट्रिमिङ लेनसक्शन, v3 `BeginPrepare ('b')`/टु-फेज, र v4-विस्तृत `StreamAbort`; `Prepare` र `StreamPrepare` एउटै लेआउट साझा गर्छन्, दुवै `flag` बाट सुरु हुन्छन्। v2 पछि, स्ट्रिमिङ लेनसक्शनले `Message`/`Type`/`Relation` मार्कर बइट तुरुन्तै पछि `xid` राख्छन्, र `parse_in_stream` उपलब्ध गराइएको छ।
- `PgOutputVersion`: `V1` देखि `V4` सम्म; `StreamAbort` ले v2/v3 मा केवल `xid` र `subxid` बोकेको हुन्छ, v4 ले `abort_lsn` र `abort_time` थप्छ; एन्कोडिङ र डिकोडिङले बर्सन अनुसार लेआउट कडाइकायन छनौट गर्छन्।
- `TupleData`, `TupleValue`, `OldTuple`: चार कलम मान प्रकारहरू `'n'`, `'u'`, `'t'`, `'b'` को लागि फ्रेम बाइटहरूको जरो-कपी (zero-copy) उधारो।
- `PgLsn`: `X/YYYYYYYY` को सहासद्वितीय (hexadecimal) प्रदर्शन र पार्सिङ; `PG_EPOCH_UNIX_MICRO` र `PG_EPOCH_UNIX_DAY` ले 2000-01-01 इपोखबाट ऑफसेटहरू प्रदान गर्छन्।
