# anydb_pg_proto

शुद्ध Rust कोडेक जो PostgreSQL v3 वायर प्रोटोकॉल के लिए है: फ्रंट-एंड और बैक-एंड संदेश, द्वि-दिशक SCRAM-SHA-256 हैंडशेक, `anydb_base::Datum` के साथ परस्पर-कार्यात्मक टेक्स्ट और बाइनरी प्रारूप, तथा तार्किक प्रतिलिपि के लिए `CopyBoth` और `pgoutput` v1–v4 कोडेक।

कोई async runtime निर्भरता नहीं, कोई socket स्वामित्व नहीं। संदेश प्राप्त बाइट्स को सीधे उधार लेते हैं; एन्कोडिंग caller-अनुपालित `WireBuf` में लेखन करती है, जिसे नेटवर्क परत pooled send buffers में सीधे लिख सकती है और चार-बाइट लंबाई को in place भर सकती है। फ्रेमिंग और coalescing नेटवर्क परत द्वारा संभाले जाते हैं; यह crate केवल per-frame बाइट गणना और पैरामीटर गणना की सत्यापन करता है।

विस्तारित क्वेरी के लिए, `Parse` पैरामीटर OIDs, `Bind` पैरामीटर मान, और format codes inline आम आकारों (8 पैरामीटर, 2 format codes) तक संग्रहीत किए जाते हैं; इन सूचियों के लिए per-message heap allocation नहीं होता। Heap allocation तभी सक्रिय होता है जब inline क्षमता की पार जाते हैं।

Startup चरण v3.0 से v3.2 तक समर्थित करता है: `CancelRequest` और `BackendKeyData` की की लंबाई on-wire लंबाई से parse की जाती है, और v3.2 4 से 256 बाइट्स की कुलियाँ ले सकता है। `PG19_PARAMETER_STATUS` उन मानक पैरामीटरों की सूची दर्शाता है जिन्हें PG 19 startup पूर्ण होने के बाद server की रिपोर्ट करनी चाहिए।

## उपयोग

### संदेश और फ्रेम

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Startup पैरामीटर builder से उधार लेते हैं; उन्हें encoding पूर्ण होने तक सजीव रहना चाहिए
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query और Sync दो पड़ोसी संदेश हैं; parser उन्हें एक ही byte slice से क्रमबद्ध रूप से निकालता है
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Extended integers एक fixed OID और big-endian binary format का उपयोग करते हैं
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

संपूर्ण उदाहरण के लिए `examples/wire_round_trip.rs` देखें.

डिकोड किए गए परिणाम इनपुट बाइट्स से बॉरो करते हैं, इसलिए अगली बार पार्स करने से पहले पिछले संदेश को ड्रॉप करना होगा.

### प्रमाणीकरण

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // प्रोडक्शन में, वेरिफ़ायर pg_authid से आता है
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // स्थिर नॉन्स से प्रक्रिया पुनरुत्पाद्य रहती है; सर्वर ServerExchange::random पर स्विच कर सकते हैं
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

संपूर्ण उदाहरण के लिए `examples/scram_handshake.rs` देखें.

## एपीआई

### स्टार्टअप और फ्रंट-एंड

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` में `secret` एक बॉरो किया गया स्लाइस है, जिसकी लंबाई 4 से 256 बाइट्स तक सीमित है. स्टार्टअप पैरामीटर `user`, `database`, `options`, और `application_name` एक्सेसर उपलब्ध कराते हैं.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: प्रोटोकॉल संस्करण संख्याएँ; `SslRequest { direct }` किसी सीधे TLS कनेक्शन को चिह्नित करता है, जिसमें पहला बाइट TLS ClientHello होता है.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 स्टार्टअप नेगोशिएशन पैरामीटर.
- `StartupParamBuilder`: `name\0value` पैरामीटर युग्मों को संयोजित करता है; `StartupParam` अपने बाइट इटरेटर को बॉरो करता है.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: यह निर्धारित करता है कि साझा `p` मार्कर को सादे/MD5 पासवर्ड के रूप में पार्स किया जाए या SASL प्रतिक्रिया के रूप में.

### बैक-एंड

- `BeMessage`: सभी `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`।
- `ErrorResponse`: पूर्ण `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` फ़ील्ड।
- `SqlState`: पाँच-बाइट SQLSTATE; सामान्य स्थितियाँ associated constants के रूप में उपलब्ध हैं; इसमें transaction timeout `25P04`, idle-in-transaction timeout `25P03`, lock not available `55P03`, idle session timeout `57P05`, failed transaction `25P02`, deadlock `40P01`, और active transaction में operation disallowed `25001` शामिल हैं।
- `FieldDescription`: column name, table OID, attribute number, type OID, width, type modifier, और format; `new_array` एक-विमीय array column उत्पन्न करता है, और जब element type का कोई array OID नहीं होता तो `None` लौटाता है।

### Encoding और Limits

- `WireBuf`: encoding target interface; `Vec<u8>` default implementation है; network layer pooled send buffers के लिए इसे implement कर सकती है ताकि messages सीधे buffer में लिखे जा सकें।
- `MAX_FRAME_LEN`: प्रति-frame default limit 64 MiB; इस limit से अधिक घोषित length reject कर दी जाती है।
- `MAX_UNAUTH_FRAME_LEN`: authentication पूर्ण होने से पहले प्रति-frame limit 16 KiB, जिससे unauthenticated connections buffer usage का amplification न कर सकें।
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parameter count, result column count, और array element count की upper limits।
- `MAX_SASL_METHOD`: एक authentication request में advertised SASL mechanisms की संख्या की upper limit।
- `MAX_STARTUP_PACKET_LEN`: Maximum startup packet size, जो PostgreSQL के 10000 bytes से मेल खाती है।

### Type OIDs और Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: scalar और array OIDs के बीच unified mapping, `anydb_pg_err::OidMap` और `SqlType` को सीधे reuse करते हुए बिना कोई duplicate array OID table बनाए; `typlen` fixed-width types को cover करता है, `cstring` `-2` है, `vector` variable-length है।
- `DynamicOidMap`: replication stream में `Type ('Y')` के आधार पर publisher से dynamic OIDs को सीखता है; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, और `vector` के लिए OID या type name दोनों से bidirectional lookup का समर्थन करता है।
- `encode_datum_text`, `encode_datum_binary`: integers `itoa` के माध्यम से और floats `zmij` के माध्यम से सीधे output buffer में लिखे जाते हैं।
- `encode_datum_typed`: column type के आधार पर `inet` और `cidr` के बीच text prefix और binary `is_cidr` flag में अंतर करता है; `timestamptz` text में `+00` offset जोड़ता है।
- `DecodeBuf`: text और binary decoding; text और byte strings input से borrow करते हैं, जबकि `numeric`, escaped `bytea`, `vector`, और binary `varbit` एक internal buffer से borrow करते हैं।
- `bool`, सभी integer widths, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, और `numeric` को कवर करता है।
- `pg_lsn` `Uint8` में decode होता है और `varbit` text `Text` में decode होता है; इनमें से किसी का भी `Datum` में कोई dedicated variant नहीं है।
- `timestamp` के लिए `infinity` और multidimensional arrays, `Datum` की representable range से बाहर हैं; एक `Unsupported` error return किया जाता है।
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: one-dimensional arrays के लिए text और binary formats, प्रत्येक element को उसके declared type के अनुसार encode करना।
- `encode_record_binary`, `decode_record_binary`: anonymous composite `record` (OID 2249) के लिए binary field sequence; field payloads अपने-अपने types के अनुसार as-is रखे जाते हैं, और `text[]` जैसे arrays nested हो सकते हैं।
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` arrays (OID 2287) के लिए binary round-trip; array header और प्रत्येक element length एक fixed-size struct के माध्यम से uniformly parse किए जाते हैं।
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: big-endian `I32`/`U32` का उपयोग करने वाले `zerocopy` fixed-size structs; array और composite-record prefixes अब byte offset से manually slice नहीं किए जाते।
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record`, और `unknown` के लिए standard OID constants; `unknown` parameters text और binary दोनों formats में text के रूप में bound किए जाते हैं।

### SCRAM और MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` को parse, generate, और emit करना।
- client और server दोनों PBKDF2 से पहले password पर SASLprep (RFC 4013) लागू करते हैं; यदि normalization संभव नहीं है, तो raw bytes पर fall back किया जाता है, PostgreSQL से संगत।
- `ServerExchange`: तीन-चरण server-side handshake; `client_first` से `server-first-message` return होता है, `client_final` proof verify करता है और `server-final-message` return करता है।
- `ClientExchange`: client-side handshake; `first`, `final_message`, `verify_server_final`।
- `md5_password`: पारंपरिक PostgreSQL `md5(md5(password || user) || salt)` प्रतिक्रिया उत्पन्न करता है।

### तार्किक प्रतिकृति

- `ReplMsg`: `CopyBoth` प्रवाह पर `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), और `HotStandbyFeedback` (`'h'`); एन्कोडिंग बाहरी `CopyData` चिह्न को छोड़ देती है, और `parse` इसी प्रकार पेलोड को स्वीकार करता है।
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, साथ ही v2 स्ट्रीमिंग लेनदेन, v3 `BeginPrepare ('b')`/दो-चरण, और v4-विस्तारित `StreamAbort`; `Prepare` और `StreamPrepare` एक ही लेआउट साझा करते हैं, दोनों `flag` से आरंभ होते हैं। v2 से आगे, स्ट्रीमिंग लेनदेन `Message`/`Type`/`Relation` चिह्न बाइट के तुरंत बाद `xid` रखते हैं, और `parse_in_stream` उपलब्ध कराया गया है।
- `PgOutputVersion`: `V1` से `V4` तक; v2/v3 में `StreamAbort` में केवल `xid` और `subxid` होते हैं, v4 में `abort_lsn` और `abort_time` जोड़े जाते हैं; एन्कोडिंग और डिकोडिंग संस्करण के अनुसार लेआउट की कड़ी चयन करती है।
- `TupleData`, `TupleValue`, `OldTuple`: चार स्तंभ मान प्रकारों `'n'`, `'u'`, `'t'`, `'b'` के लिए फ्रेम बाइट्स का शून्य-कॉपी उधार लेना।
- `PgLsn`: `X/YYYYYYYY` का हेक्साडेसिमल प्रदर्शन और विश्लेषण; `PG_EPOCH_UNIX_MICRO` और `PG_EPOCH_UNIX_DAY` 2000-01-01 इपॉक से विचलन प्रदान करते हैं।
