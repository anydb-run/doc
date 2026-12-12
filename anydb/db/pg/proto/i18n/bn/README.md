# anydb_pg_proto

PostgreSQL v3 লাইন প্রোটোকলের বিশুদ্ধ Rust এনকোডার-ডিকোডার: ফ্রন্ট-এন্ড ও ব্যাক-এন্ড প্যাকেট, SCRAM-SHA-256 দ্বিমুখী হ্যান্ডশেক, `anydb_base::Datum`-এর সঙ্গে সামঞ্জস্যপূর্ণ টেক্সট ও বাইনারি ফরম্যাট, এবং লজিক্যাল রেপ্লিকেশনের জন্য প্রয়োজনীয় `CopyBoth` ও `pgoutput` v1–v4 এনকোডিং-ডিকোডিং।

এসিঙ্ক্রোনাস রানটাইমের ওপর নির্ভর করে না এবং কোনো socket ধারণ করে না। প্যাকেটগুলো প্রাপ্ত বাইটগুলো সরাসরি বোরো করে; এনকোডিংয়ের আউটপুট কলারের বাস্তবায়নকৃত `WireBuf`-এ লেখা হয়, আর নেটওয়ার্ক স্তর সরাসরি পুলকৃত সেন্ড ব্লকে লিখে সেখানেই চার-বাইটের দৈর্ঘ্য পুনর্লিখন করতে পারে। শিয়ারিং ও প্যাকেট আটকে যাওয়ার ব্যবস্থা নেটওয়ার্ক স্তরের দায়িত্ব; এই crate শুধু প্রতিটি ফ্রেমের বাইটসংখ্যা ও প্যারামিটারের সংখ্যা যাচাই করে।

এক্সটেনশন কোয়েরির `Parse` প্যারামিটারের OID, `Bind` প্যারামিটারের মান ও ফরম্যাট কোড সাধারণ পরিসরে সরাসরি ইনলাইনে সংরক্ষিত থাকে (৮টি প্যারামিটার, ২টি ফরম্যাট কোড); প্রতিটি মেসেজের জন্য এসব তালিকা আলাদাভাবে হিপ মেমোরি বরাদ্দ করা হয় না। ইনলাইন ধারণক্ষমতা অতিক্রম হলেই হিপে ফিরে যাওয়া হয়।

স্টার্টআপ পর্যায়ে v3.0 থেকে v3.2 সমর্থিত: `CancelRequest` ও `BackendKeyData`-এর কী-র দৈর্ঘ্য অনলাইনে প্রেরিত দৈর্ঘ্য অনুযায়ী বিশ্লেষণ করা হয়; v3.2-এ ৪ থেকে ২৫৬ বাইটের কী রাখা যায়। `PG19_PARAMETER_STATUS` PG 19 স্টার্টআপ সম্পন্ন হওয়ার পর ফেরত পাঠানোর মানক প্যারামিটারগুলো নির্দেশ করে।

## ব্যবহার

### প্যাকেট ও ফ্রেম

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // স্টার্টআপ প্যারামিটারগুলো builder-কে বোরো করে; এনকোডিং সম্পন্ন না হওয়া পর্যন্ত সেগুলো জীবিত রাখতে হবে
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ও Sync পরপর দুটি প্যাকেট; পার্সার একই বাইট ব্লক থেকে সেগুলো পর্যায়ক্রমে নেয়
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // এক্সটেনশন পূর্ণসংখ্যাগুলো স্থির OID ও বিগ-এন্ডিয়ান বাইনারি ফরম্যাট ব্যবহার করে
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

সম্পূর্ণ উদাহরণের জন্য `examples/wire_round_trip.rs` দেখুন।

ডিকোডিংয়ের ফলাফল ইনপুট বাইটকে বোরো করে, তাই পরবর্তী পার্সিংয়ের আগে আগের প্যাকেটটি ফেলে দিতে হবে।

### সনাক্তীকরণ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // বাস্তব পরিবেশে verifier-টি pg_authid থেকে আসে
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // পুনরুৎপাদন সহজ করতে স্থির nonce ব্যবহার করা হয়েছে; সার্ভার পক্ষে ServerExchange::random ব্যবহার করা যেতে পারে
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

সম্পূর্ণ উদাহরণের জন্য `examples/scram_handshake.rs` দেখুন।

## ইন্টারফেস

### স্টার্টআপ ও ফ্রন্ট-এন্ড

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-এর `secret` একটি বোরো করা স্লাইস, যার দৈর্ঘ্য ৪ থেকে ২৫৬ বাইটের মধ্যে সীমাবদ্ধ। স্টার্টআপ প্যারামিটারের জন্য `user`, `database`, `options` ও `application_name` অ্যাক্সেসর প্রদান করা হয়।
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: প্রোটোকল সংস্করণের নম্বর; `SslRequest { direct }` নির্দেশ করে যে প্রথম বাইটই TLS ClientHello—এটি একটি সরাসরি TLS সংযোগ।
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 স্টার্টআপ নেগোশিয়েশনের প্যারামিটার।
- `StartupParamBuilder`: `name\0value` প্যারামিটার জোড়াগুলো সংযোজন করে; `StartupParam` এর বাইটগুলো ইটারেট করতে বোরো করে।
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`।
- `AuthKind`: সাধারণ `p` ট্যাগটি প্লেইনটেক্সট/MD5 পাসওয়ার্ড নাকি SASL রেসপন্স হিসেবে বিশ্লেষণ করতে হবে তা নির্বাচন করে।

### ব্যাক-এন্ড

- `BeMessage`: সব `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`।
- `ErrorResponse`: পূর্ণাঙ্গ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ফিল্ড।
- `SqlState`: পাঁচ-বাইটের SQLSTATE; সাধারণত ব্যবহৃত শর্তগুলো সংশ্লিষ্ট কনস্ট্যান্ট হিসেবে প্রদান করা হয়। এর মধ্যে রয়েছে ট্রানজেকশন টাইমআউট `25P04`, নিষ্ক্রিয় ট্রানজেকশন টাইমআউট `25P03`, লক অলভ্য `55P03`, নিষ্ক্রিয় সেশন টাইমআউট `57P05`, ব্যর্থ ট্রানজেকশন `25P02`, ডেডলক `40P01` এবং সক্রিয় ট্রানজেকশনের মধ্যে নিষিদ্ধ অপারেশন `25001`।
- `FieldDescription`: কলামের নাম, টেবিল OID, অ্যাট্রিবিউট নম্বর, টাইপ OID, প্রস্থ, টাইপ মডিফায়ার ও ফরম্যাট; `new_array` একমাত্রিক অ্যারে কলাম তৈরি করে, আর উপাদানের টাইপের অ্যারে OID না থাকলে `None` ফেরত দেয়।

### এনকোডিং ও সীমা

- `WireBuf`: এনকোডিংয়ের লক্ষ্য ইন্টারফেস; `Vec<u8>` হলো ডিফল্ট বাস্তবায়ন। নেটওয়ার্ক স্তর পুলকৃত সেন্ড ব্লকের জন্য এটি বাস্তবায়ন করতে পারে, ফলে প্যাকেটগুলো সরাসরি সেন্ড ব্লকে লেখা যায়।
- `MAX_FRAME_LEN`: ডিফল্টভাবে প্রতিটি ফ্রেমের সর্বোচ্চ আকার ৬৪ MiB; ঘোষিত দৈর্ঘ্য এই সীমা অতিক্রম করলে সেটি প্রত্যাখ্যান করা হয়।
- `MAX_UNAUTH_FRAME_LEN`: সনাক্তীকরণ সম্পন্ন হওয়ার আগে প্রতিটি ফ্রেমের সর্বোচ্চ আকার ১৬ KiB; এতে অনসনাক্ত সংযোগের মাধ্যমে বাফার বৃহৎ আকারে বিস্তার রোধ করা যায়।
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: প্যারামিটার, ফলাফলের কলাম ও অ্যারে উপাদানের সংখ্যার সর্বোচ্চ সীমা।
- `MAX_SASL_METHOD`: একটি সনাক্তীকরণ অনুরোধে প্রকাশ করা SASL মেকানিজমের সর্বোচ্চ সংখ্যা।
- `MAX_STARTUP_PACKET_LEN`：স্টার্টআপ প্যাকেটের সর্বোচ্চ আকার, যা PostgreSQL-এর 10000 বাইটের সমতুল্য।

### টাইপ OID ও Datum

- `array_oid`、`element_oid`、`is_array_oid`、`type_len`：স্কেলার OID ও অ্যারে OID-এর একীভূত ম্যাপিং; সরাসরি `anydb_pg_err::OidMap` ও `SqlType` পুনঃব্যবহার করা হয়, পুনরাবৃত্ত অ্যারে OID
- `DynamicOidMap`：কপি স্ট্রিমের `Type ('Y')` অনুসারে পাবলিশারের ডাইনামিক OID শেখে এবং OID বা টাইপের নাম অনুসারে `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128` ও `vector`-কে দ্বিমুখীভাবে খোঁজে।
- `encode_datum_text`、`encode_datum_binary`：পূর্ণসংখ্যা `itoa` এবং ফ্লোটিং-পয়েন্ট `zmij` ব্যবহার করে সরাসরি আউটপুট বাফারে লেখে।
- `encode_datum_typed`: কলামের টাইপ অনুযায়ী `inet` ও `cidr`-এর টেক্সট প্রিফিক্স এবং বাইনারি `is_cidr` ফ্ল্যাগ আলাদা করা হয়; `timestamptz` টেক্সটে `+00` অফসেট যোগ করা হয়।
- `DecodeBuf`: টেক্সট ও বাইনারি ডিকোডিং; টেক্সট ও বাইট স্ট্রিং ইনপুট থেকে বোরো করে, `numeric`, এস্কেপ করা `bytea`, `vector` ও বাইনারি `varbit` অভ্যন্তরীণ বাফার থেকে বোরো করে।
- `bool`, সব ইন্টিজার ওয়াইথ, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ও `numeric` কভার করা।
- `pg_lsn`-কে `Uint8` হিসেবে ডিকোড করা হয়, `varbit` টেক্সট-কে `Text` হিসেবে ডিকোড করা হয়; `Datum`-এ এই দুটির স্বতন্ত্র ভ্যারিয়েন্ট নেই।
- `timestamp`-এর `infinity` ও মাল্টিডাইমেনশনাল অ্যারে `Datum`-এর প্রকাশের পরিসরের বাইরে; `Unsupported` এরর ফেরত দেয়।
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: একমাত্রিক অ্যারের টেক্সট ও বাইনারি ফরম্যাট, প্রতিটি উপাদান ঘোষিত টাইপ অনুযায়ী এনকোড করা হয়।
- `encode_record_binary`, `decode_record_binary`: অ্যাননাইম কম্পোজিট `record` (OID 2249)-এর বাইনারি ফিল্ড সিকোয়েন্স; ফিল্ড পেলোড নিজ নিজ টাইপ অনুযায়ী অপরিবর্তিত থাকে, `text[]`-এর মতো অ্যারে নেস্ট করা যায়।
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` অ্যারে (OID 2287)-এর বাইনারি রাউন্ড-ট্রিপ; অ্যারে হেড ও প্রতিটি উপাদানের দৈর্ঘ্য স্থির-দৈর্ঘ্যের স্ট্রাকচার দ্বারা পার্স করা হয়।
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` স্থির-দৈর্ঘ্যের স্ট্রাকচার, বৃহৎ-এন্ডিয়ান `I32`/`U32` ব্যবহার করে; অ্যারে ও কম্পোজিট রেকর্ডের প্রিফিক্স আর হাতে বাইট অফসেট অনুযায়ী স্লাইস করা হয় না।
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` ও `unknown`-এর মানক OID কনস্ট্যান্ট; `unknown` প্যারামিটার টেক্সট ও বাইনারি—উভয় ফরম্যাটেই টেক্সট হিসেবে বাইন্ড করা হয়।

### SCRAM ও MD5

- `ServerSecret`: `SCRAM-SHA-256$<ইটারেশন_সংখ্যা>:<লবণ>$<StoredKey>:<ServerKey>` পার্স, জেনারেট ও আউটপুট।
- ক্লায়েন্ট ও সার্ভার PBKDF2-এর আগে পাসওয়ার্ডে SASLprep (RFC 4013) প্রয়োগ করে; নরমালাইজ করা সম্ভব না হলে মূল বাইটে ফিরে যায়, যা PostgreSQL-এর সাথে সামঞ্জস্যপূর্ণ।
- `ServerExchange`: সার্ভারের তিন-ধাপের হ্যান্ডশেক; `client_first` থেকে `server-first-message` ফেরত দেয়, `client_final` প্রমাণ যাচাই করে `server-final-message` ফেরত দেয়।
- `ClientExchange`: ক্লায়েন্টের হ্যান্ডশেক; `first`, `final_message`, `verify_server_final`।
- `md5_password`: PostgreSQL-এর পুরোনো `md5(md5(password || user) || salt)` রেসপন্স জেনারেট করে।

### লজিক্যাল রিপ্লিকেশন

- `ReplMsg`: `CopyBoth` স্ট্রিমে `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ও `HotStandbyFeedback` (`'h'`); এনকোড করার সময় বাইরের `CopyData` মার্কার থাকে না, `parse`-ও একইভাবে তার পেলোড গ্রহণ করে।
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, পাশাপাশি v2 স্ট্রিমিং ট্রানজ্যাকশন, v3 `BeginPrepare ('b')`/দ্বি-ধাপ ও v4 সম্প্রসারিত `StreamAbort`; `Prepare` ও `StreamPrepare`-এর লেআউট একই, উভয়ই `flag` দিয়ে শুরু হয়। v2 থেকে স্ট্রিমিং ট্রানজ্যাকশনে `Message`/`Type`/`Relation` মার্কার বাইটের ঠিক পরেই `xid` থাকে, এবং `parse_in_stream` প্রদান করা হয়।
- `PgOutputVersion`: `V1` থেকে `V4` পর্যন্ত; `StreamAbort` v2/v3-এ শুধু `xid` ও `subxid` থাকে, v4-এ `abort_lsn` ও `abort_time` যোগ হয়; এনকোডিং-ডিকোডিং কঠোরভাবে সংস্করণ অনুযায়ী লেআউট নির্বাচন করে।
- `TupleData`、`TupleValue`、`OldTuple`：`'n'`、`'u'`、`'t'`、`'b'` — এই চার ধরনের কলামের মান শূন্য-কপিভাবে ধার করা ফ্রেমের বাইট।
- `PgLsn`：`X/YYYYYYYY` হেক্সাডেসিম্যাল প্রদর্শন ও বিশ্লেষণ; `PG_EPOCH_UNIX_MICRO`、`PG_EPOCH_UNIX_DAY` 2000-01-01 ইপোকের অফসেট প্রদান করে।
