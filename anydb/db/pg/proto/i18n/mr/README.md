# anydb_pg_proto

पूर्णपणे Rust मध्ये कार्यान्वित PostgreSQL v3 वायर प्रोटोकॉल एन्कोडर-डिकोडर: फ्रंटएंड व बॅकएंड संदेश, द्विदिशी SCRAM-SHA-256 हँडशेक, `anydb_base::Datum` शी परस्परसंवाद करणारे टेक्स्ट व बाइनरी स्वरूप, तसेच लॉजिकल रेप्लिकेशनसाठी `CopyBoth` व `pgoutput`

असिंक्रोनस runtime वरील अवलंबितता नाही; socket मालिकी धरलेली नाही. संदेश थेट प्राप्त झालेल्या bytes पासून borrow होतात; encoding call करणाऱ्याने implement केलेल्या `WireBuf` मध्ये लिहिणे होते, network layer त्याला थेट pooled send buffer मध्ये लिहून in-place 4-byte length field fill करू शकतो. Framing व merging network layer हाताळतो; ही crate फक्त प्रत्येक frame च्या byte count व parameter count तपासते.

Extended query साठी, `Parse` च्या parameter OID, `Bind` च्या parameter values व format codes सामान्य size मध्ये inline पद्धतीने store होतात (8 parameters, 2 format codes); या lists साठी प्रत्येक संदेशासाठी heap allocation होत नाही. फक्त inline capacity वाढल्यावरच heap allocation trigger होते.

Startup phase मध्ये v3.0 ते v3.2 समर्थित: `CancelRequest` व `BackendKeyData` मधील key length wire-via length parse होतो, v3.2 मध्ये 4 ते 256 bytes ची key धारण करता येते. `PG19_PARAMETER_STATUS` मध्ये PG 19 startup पूर्ण झाल्यावर server ला report करावे अशी standard parameters नमूद आहेत.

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
  // Startup parameters builder पासून borrow होतात; encoding पूर्ण होईपर्यंत ते alive ठेवणे आवश्यक आहे
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query व Sync या दोन लगनजुळ संदेश आहेत; parser त्यांना त्याच byte slice मधून क्रमाने extract करतो
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Extended integers fixed OID व big-endian binary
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

`examples/wire_round_trip.rs` येथे पूर्ण उदाहरण पहा.

डिकोड केलेले निकाल प्रवेश बायटांवरून उभारले जातात, त्यामुळे पुढील विश्लेषणापूर्वी पूर्वीच्या संदेशाचा उभा मार्ग निश्चितपणे रद्द करावा लागतो.

### प्रमाणीकरण

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // उत्पादन वातावरणात, पडताळपत्रक pg_authid मधून मिळते
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // निश्चित nonce पुनरुत्पादनीयता सुनिश्चित करते; सर्व्हर ServerExchange::random वर बदलू शकतो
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

`examples/scram_handshake.rs` येथे पूर्ण उदाहरण पहा.

## API

### सुरुवात आणि फ्रंट-एंड

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` मधील `secret` हे उभारलेला स्लाइस असून, त्याची लांबी 4 ते 256 बायट्स मर्यादित आहे. स्टार्टअप पैरामीट्स `user`, `database`, `options` आणि `application_name` एक्सेसर प्रकट करतात.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: प्रोटोकॉल आवृत्ती क्रमांक; `SslRequest { direct }` थेट TLS कनेक्शन चिन्हांवित करते, ज्याचा पहिला बायट TLS ClientHello असतो.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 स्टार्टअप नोकरेशन पॅरामीटर्स.
- `StartupParamBuilder`: `name\0value` पैरामीट जोडी जोडते; `StartupParam` त्याचा बायट इटरेटर उभारतो.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: सामायिक `p` टॅग क्लिअरटेक्स्ट/MD5 पासवर्ड किंवा SASL प्रतिसाद म्हणून विश्लेषित केला जातो हे ठरवतो.

### बॅक-एंड

- `BeMessage`: सर्व `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` समाविष्ट असतात.
- `ErrorResponse`: पूर्ण `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` फील्ड्स.
- `SqlState`: पाच-बायट SQLSTATE; सामान्य अट संबंधित स्थिरांकांच्या स्वरूपात दिल्या जातात; ज्यामध्ये व्यवहार सत्रकाल `25P04`, निष्क्रिय व्यवहार सत्रकाल `25P03`, तोंडी उपलब्ध नाही `55P03`, निष्क्रिय सत्र सत्रकाल `57P05`, व्यवहार अयशस्वी `25P02`, डेडलॉक `40P01`, आणि सक्रिय व्यवहारात बंद केलेली क्रिया `25001` समाविष्ट आहेत.
- `FieldDescription`: रूपावहार नाव, टेबल OID, गुणधर्म क्रमांक, प्रकार OID, रुंदी, प्रकार सुशोभितकर्ता आणि फॉरमॅट; `new_array` एक-पॅरामीटर मालिका रूपावहार तयार करते, जेव्हा घटक प्रकाराची मालिका OID नसते तेव्हा `None` परतते.

### एन्कोडिंग आणि मर्यादा

- `WireBuf`: कोडिंग लक्ष्य इन्टरफेस; `Vec<u8>` मूलभूत अमलचालन आहे; नेटवर्क स्तर पूल केलेल्या प्रेषण बफरसाठी
- `MAX_FRAME_LEN`: प्रत्येक फ्रेमची मूर्तिमान कमाल मर्यादा ६४ MiB; जाहीर केलेली लांबी ही मर्यादा ओलांडल्यास ती फेटाळली जाते.
- `MAX_UNAUTH_FRAME_LEN`: प्रमाणीकरण पूर्ण होण्यापूर्वी प्रत्येक फ्रेमची कमाल मर्यादा १६ KiB, प्रमाणीकरण न केलेल्या कनेक्शनद्वारे बफर वापरात वाढ होऊ न देण्यासाठी.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: पॅरामीटर संख्या, निकालातील स्तंभ संख्या आणि एरे घटक संख्या यांच्या कमाल मर्यादा.
- `MAX_SASL_METHOD`: एका प्रमाणीकरण विनंतीमध्ये जाहीर केलेल्या SASL यंत्रणांची कमाल संख्या.
- `MAX_STARTUP_PACKET_LEN`: स्टार्टअप पॅकेटचा कमाल आकार, PostgreSQL च्या १०००० बाइट्सशी जुळणारा.

### प्रकार OID आणि डेटम

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: स्केलर आणि एरे OID यांमधील एकसिर नकाशा, `anydb_pg_err::OidMap` आणि `SqlType` चा थेट पुनर्वापर, दुहेरी एरे OID तक्ता जपण्याची गरज नाही; `typlen` स्थिर लांबीच्या प्रकारांना व्यापतो, `cstring` हा `-2` असतो, `vector` हा चल लांबीचा असतो.
- `DynamicOidMap`: प्रतिकृती प्रवाहातील `Type ('Y')` चा वापर करून प्रकाशकापासून डायनॅमिक OID शिकवतो; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` आणि `vector` यांना OID किंवा प्रकार-नाव नुसार द्विदिशील शोध समर्थित करतो।
- `encode_datum_text`, `encode_datum_binary`: पूर्णांक `itoa` द्वारे, अपूर्णांक `zmij` द्वारे थेट output buffer मध्ये लिहिले जातात।
- `encode_datum_typed`: कॉलम प्रकारानुसार `inet` आणि `cidr` यांच्या text prefix आणि binary `is_cidr` flag विभाजन करते; `timestamptz` text ला `+00` offset जोडला जातो।
- `DecodeBuf`: text आणि binary decoding; text आणि byte sequences input मधून borrow होतात, तर `numeric`, escape केलेले `bytea`, `vector` आणि binary `varbit` internal buffer मधून borrow होतात।
- `bool`, सर्व integer widths, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`
- `pg_lsn` हे `Uint8` म्हणून डिकोड होते, `varbit` टेक्स्ट `Text` म्हणून डिकोड होते; `Datum` मध्ये या दोहोंचाही कोणताही स्वतंत्र व्हेरिएंट नाही.
- `timestamp` चा `infinity` आणि बहु-मितीय अ‍ॅरे हे `Datum` शी व्यक्त करता येणार्या मर्यादेबाहेर आहेत; `Unsupported` त्रुटी परत येईल.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: एक-मितीय अ‍ॅरेसाठी टेक्स्ट आणि बायनरी स्वरूप; प्रत्येक घटक त्याच्या घोषित प्रकारानुळे एकाएक एन्कोड केला जातो.
- `encode_record_binary`, `decode_record_binary`: अनामिक संयुक्त प्रकार `record` (OID 2249) चा बायनरी फील्ड क्रम; प्रत्येक फील्डचा प्लोड त्याच्या प्रकारानुसार तसाच राहतो, `text[]` सारखे अ‍ॅरे स्वरूपी असू शकतात.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` अ‍ॅरे (OID 2287) चा बायनरी राउंड-ट्रिप; अ‍ॅरे हेडर आणि प्रत्येक घटकाची लांबी समान स्थिर-आकार स्ट्रक्टद्वारे एकत्रितपणे पार्स केली जाते.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: मोठ्या-अंताच्या (big-endian) `I32`/`U32` वापरणारे `zerocopy` स्थिर-आकार स्ट्रक्ट; अ‍ॅरे आणि संयुक्त रेकॉर्डचे प्रीफिक्स आता बाइट ऑफसेटद्वारे हाताने कापले जात नाहीत.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` आणि `unknown` चे प्रमाणित OID स्थिरांक; `unknown` पॅरामीटर टेक्स्ट आणि बायनरी स्वरूपांमध्ये दोन्ही टेक्स्ट म्हणून बांधला जातो.

### SCRAM आणि MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` चे विश्लेषण, निर्मिती आणि आउटपुट करते.
- क्लायंट आणि सर्व्हर दोघेही PBKDF2 चालवण्यापूर्वी पासवर्डवर SASLprep (RFC 4013) नॉर्मलायझेशन लावतात; नॉर्मलायझेशन शक्य नसेल तर मूळ बायट्सवर परतले जाते, जे PostgreSQL च्या वर्तनाशी जुळते.
- `ServerExchange`: तीन-पायरींची सर्व्हर हँडशेक; `client_first` हे `server-first-message` परत करते, `client_final` हे प्रमाणिकरण तपासून `server-final-message` परत करते.
- `ClientExchange`: क्लायंट-साइड हँडशेक; `first`, `final_message`, `verify_server_final`.
- `md5_password`: जुन्या PostgreSQL साठी `md5(md5(password || user) || salt)` प्रतिसाद निर्माण करते.

### लॉजिकल प्रतिलिपिकरण

- `ReplMsg`: `CopyBoth` प्रवाहावरील `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) आणि `HotStandbyFeedback` (`'h'`); एन्कोडिंगदरम्यान बाह्य `CopyData` चिन्ह वगळले जाते, `parse` हे त्याच प्लोडला स्वीकारते.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, तसेच v2 स्ट्रीमिंग व्यवहार, v3 `BeginPrepare ('b')`/दोन-फेज कमिट आणि v4 विस्तारातील `StreamAbort`; `Prepare` आणि `StreamPrepare` समान लेआउट सामायिक करतात, दोन्ही `flag` ने सुरू होतात. v2 पासून, स्ट्रीमिंग व्यवहार `xid` ला `Message`/`Type`/`Relation` मार्कर बाइटच्या लगेस फोल करून ठेवतात, आणि `parse_in_stream` उपलब्ध आहे.
- `PgOutputVersion`: `V1` ते `V4`; `StreamAbort` v2/v3 मध्ये फक्त `xid` आणि `subxid` धारण करते, v4 मध्ये `abort_lsn` आणि `abort_time` नवीन भरले आहेत; एन्कोडिंग आणि डिकोडिंग प्रति संस्करण लेआउट निवडतात.
- `TupleData`, `TupleValue`, `OldTuple`: चार कॉलम व्हॅल्यू प्रकार `'n'`, `'u'`, `'t'`, `'b'` च्या फ्रेम बायट्सवर शून्य-कॉपी बेरो करत.
- `PgLsn`: `X/YYYYYYYY` चे षोडशइंद्री (hex) प्रदर्शन आणि विश्लेषण; `PG_EPOCH_UNIX_MICRO` आणि `PG_EPOCH_UNIX_DAY` हे 2000-01-01 युगापासूनचे ऑफसेट देतात.
