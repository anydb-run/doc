# anydb_pg_proto

PostgreSQL v3 ওয়াইয়ার প্রোটোকলের জন্য পিউর রাস্ট কোডেক: ফ্রন্ট-এন্ড ও বেক-এন্ড মেসেজ, দ্বিমুখী SCRAM-SHA-256 হ্যান্ডশেক, `anydb_base::Datum`-এর সাথে ইন্টারঅ্যাক্টিভ টেক্সট ও বাইনারি ফরম্যাট, এবং লজিক্যাল রিপ্লিকেশনের জন্য `CopyBoth` ও `pgoutput` v1–v4 কোডেক।

কোনো async রানটাইম নির্ভরতা নেই, কোনো সকেট মালিকানা নেই। মেসেজগুলো গ্রহণকৃত বাইটগুলো সরাসরি উদ্বৃত্ত করে; এনকোডিং কলার-ইমপ্লিমেন্টেড `WireBuf`-এ লেখে, যা নেটওয়ার্ক লেয়ার সরাসরি পুল করা সেন্ড বাফারে লেখতে পারে এবং চার-বাইট লেংথ ইন-প্লেসে পূরণ করতে পারে। ফ্রেমিং ও কোয়েলেশিং নেটওয়ার্ক লেয়ারের দ্বারা সামলানো হয়; এই ক্রেট শুধুমাত্র প্রতি-ফ্রেম বাইট সংখ্যা ও প্যারামিটার সংখ্যার সত্যায়ন করে।

এক্সটেন্ডেড ক্যারিগুলির ক্ষেত্রে, `Parse` প্যারামিটার OIDs, `Bind` প্যারামিটার মান এবং ফরম্যাট কোডগুলো সাধারণ সাইজ পর্যন্ত (৮ প্যারামিটার, ২ ফরম্যাট কোড) ইনলাইন সংরক্ষিত হয়; এই তালিকার জন্য কোনো প্রতি-মেসেজ হিপ অ্যালোকেশন করা হয় না। হিপ অ্যালোকেশন শুধুমাত্র তখনই সক্রিয় হয় যখন ইনলাইন ধারণক্ষমতা অতিক্রম করা হয়।

স্টার্টআপ পর্ব v3.0 থেকে v3.2 পর্যন্ত সমর্থন করে: `CancelRequest` এবং `BackendKeyData`-এর কী লেংথ ওয়ার-অন লেংথ থেকে পার্স করা হয়, এবং v3.2 ৪ থেকে ২৫৬ বাইট পর্যন্ত কী বহন করতে পারে। `PG19_PARAMETER_STATUS`-এ সেই স্ট্যান্ডার্ড প্যারামিটারগুলোর তালিকা দেওয়া আছে যা সার্ভার PG 19 স্টার্টআপ সম্পন্ন হওয়ার পর রিপোর্ট করা উচিত।

## ব্যবহার

### মেসেজ ও ফ্রেম

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // স্টার্টআপ প্যারামিটারগুলো বিল্ডার থেকে উদ্বৃত্ত হয়; এনকোডিং সম্পন্ন হওয়ার পর্যন্ত তাদের জীবিত থাকতে হবে
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ও Sync দুটি পাশাপাশি মেসেজ; পার্সার একই বাইট স্লাইস থেকে ধারাবাহিকভাবে সেগুলোকে আলাদা করে
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // এক্সটেন্ডেড ইন্টিজার একটি নির্দিষ্ট OID ও বিগ-এন্ডিয়ান বাইনারি ফরম্যাট ব্যবহার করে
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

ডিকোড করা ফলাফল ইনপুট বাইট থেকে ভায়ার করে, তাই পরের প্যার্সের আগে আগের মেসেজটি ড্রপ করতে হবে।

### প্রমাণীকরণ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // প্রোডাকশনে ভেরিফায়ারটি pg_authid থেকে আসে
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // একটি নির্দিষ্ট ননস জিনিসগুলো রিপ্রোডিউসিবল রাখে; সার্ভারগুলো ServerExchange::random-এ সোয়াইচ করতে পারে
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

## API

### স্টার্টআপ এবং ফ্রন্ট-এন্ড

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-এর `secret` একটি ভায়ার্ড স্লাইস, যার দৈর্ঘ্য সীমা ৪ থেকে ২৫৬ বাইট। স্টার্টআপ প্যারামিটারগুলো `user`, `database`, `options`, এবং `application_name` এক্সেসর প্রকাশ করে।
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: প্রোটোকল ভার্সন নম্বর; `SslRequest { direct }` সরাসরি TLS সংযোগ চিহ্নিত করে, যেখানে প্রথম বাইটটি TLS ClientHello।
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 স্টার্টআপ নেগোসিয়েশন প্যারামিটার।
- `StartupParamBuilder`: `name\0value` প্যারামিটার জোড়া সংযোগ করে; `StartupParam` তার বাইট ইটারেটর ভায়ার করে।
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`।
- `AuthKind`: নির্ধারণ করে যে শেয়ার করা `p` মার্কারটি একটি প্লেইন/MD5 পাসওয়ার্ড হিসেবে নাকি SASL রেসপন্স হিসেবে প্যার্স হবে।

### ব্যাক-এন্ড

- `BeMessage`: সকল `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`।
- `ErrorResponse`: সম্পূর্ণ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ফিল্ড।
- `SqlState`: পাঁচ-বাইট SQLSTATE; সাধারণ অবস্থাগুলো সম্পর্কিত ধ্রুবক হিসেবে উপলব্ধ; এর মধ্যে রয়েছে ট্রানজেকশন টাইমআউট `25P04`, আইডল-ইন-ট্রানজেকশন টাইমআউট `25P03`, লক না পাওয়া `55P03`, আইডল সেশন টাইমআউট `57P05`, ব্যর্থ ট্রানজেকশন `25P02`, ডেডলক `40P01`, এবং সক্রিয় ট্রানজেকশনে অপারেশন নিষিদ্ধ `25001`।
- `FieldDescription`: কলামের নাম, টেবিল OID, অ্যাট্রিবিউট নম্বর, টাইপ OID, প্রস্থ, টাইপ মডিফায়ার, এবং ফরম্যাট; `new_array` একমাত্রিক অ্যারাই কলাম তৈরি করে, যেখানে এলিমেন্ট টাইপের কোনো অ্যারাই OID না থাকলে `None` রিটার্ন করে।

### এনকোডিং এবং সীমা

- `WireBuf`: এনকোডিং টার্গেট ইন্টারফেস; `Vec<u8>` হলো ডিফল্ট ইমপ্লিমেন্টেশন; নেটওয়ার্ক লেয়ার পুলড সেন্ড বফারের জন্য এটি ইমপ্লিমেন্ট করতে পারে যাতে মেসেজ সরাসরি বফারে লেখা যায়।
- `MAX_FRAME_LEN`: প্রতি-ফ্রেম ডিফল্ট সীমা ৬৪ MiB; এই সীমা অতিক্রম করে ঘোষিত লেংথ প্রত্যাখ্যান করা হয়।
- `MAX_UNAUTH_FRAME_LEN`: প্রমাণীকরণ সম্পন্ন হওয়ার আগে প্রতি-ফ্রেম সীমা ১৬ KiB, যাতে প্রমাণীকরণবিহীন সংযোগগুলো বফার ব্যবহার বৃদ্ধি করতে না পারে।
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: প্যারামিটার সংখ্যা, ফলাফল কলাম সংখ্যা, এবং অ্যারাই এলিমেন্ট সংখ্যার সর্বোচ্চ সীমা।
- `MAX_SASL_METHOD`: একটি প্রমাণীকরণ অনুরোধে ঘোষণাকৃত SASL মেকানিজম সংখ্যার সর্বোচ্চ সীমা।
- `MAX_STARTUP_PACKET_LEN`: সর্বোচ্চ স্টার্টআপ প্যাকেট সাইজ, যা PostgreSQL-এর ১০০০০ বাইটের সাথে মেলে।

### টাইপ OID এবং ডেটাম

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: স্কেলার ও অ্যারাই OID-এর মধ্যে একীভূত ম্যাপিং, `anydb_pg_err::OidMap` ও `SqlType` সরাসরি পুনঃব্যবহার করে কোনো ডুপ্লিকেট অ্যারাই OID টেবিল রক্ষণাবেক্ষণ ছাড়া; `typlen` ফিক্সড-উইথ টাইপ কভার করে, `cstring` হলো `-2`, `vector` ভেরিয়েবল-লেংথ।
- `DynamicOidMap`: রেপ্লিকেশন স্ট্রিমে `Type ('Y')`-এর ভিত্তিতে পাবলিশার থেকে ডাইনামিক OID শিখে নেয়; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, এবং `vector`-এর ক্ষেত্রে OID বা টাইপ নাম দ্বারা দ্বিমুখী লুকাপ সাপোর্ট করে।
- `encode_datum_text`, `encode_datum_binary`: পূর্ণসংখ্যা `itoa` এবং ভগ্নাংশ `zmij`-এর মাধ্যমে সরাসরি আউটপুট বাফারে লেখা হয়।
- `encode_datum_typed`: কলামের ধরন অনুযায়ী `inet` এবং `cidr`-এর মধ্যে টেক্সট প্রিফিক্স ও বাইনারি `is_cidr` ফ্ল্যাগের পার্থক্য চিহ্নিত করা হয়; `timestamptz` টেক্সটে `+00` অফসেট যোগ করা হয়।
- `DecodeBuf`: টেক্সট ও বাইনারি ডিকোডিং; টেক্সট এবং বাইট স্ট্রিং ইনপুট থেকে ভরর করা হয়, যেখানে `numeric`, এসকেপড `bytea`, `vector`, এবং বাইনারি `varbit` একটি অভ্যন্তরীণ বাফার থেকে ভরর করা হয়।
- `bool`, সব পূর্ণসংখ্যা উইথ, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, এবং `numeric` অন্তর্ভুক্ত।
- `pg_lsn` `Uint8`-এ ডিকোড হয় এবং `varbit` টেক্সট `Text`-এ ডিকোড হয়; `Datum`-এ এদের কোনো নির্দিষ্ট ভেরিয়েন্ট নেই।
- `timestamp`-এর জন্য `infinity` এবং মাল্টিডিমেনশনাল অ্যারে `Datum`-এর প্রকাশযোগ্য পরিসরের বাইরে; একটি `Unsupported` এরর রিটার্ন করা হয়।
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: একমাত্রিক অ্যারের জন্য টেক্সট ও বাইনারি ফরম্যাট, প্রতিটি উপাদান তার ঘোষিত ধরন অনুযায়ী এনকোড করা হয়।
- `encode_record_binary`, `decode_record_binary`: অ্যানোনাইমাস কম্পোজিট `record`-এর (OID 2249) জন্য বাইনারি ফিল্ড সিকোয়েন্স; ফিল্ড পেইলোডস তাদের নিজ নিজ ধরন অনুযায়ী অপরিবর্তিত রাখা হয়, এবং `text[]`-এর মতো অ্যারে নিস্তেজ করা যেতে পারে।
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` অ্যারের (OID 2287) জন্য বাইনারি রাউন্ড-ট্রিপ; অ্যারের হেডার এবং প্রতিটি উপাদানের দৈর্ঘ্য একটি ফিক্সড-সাইজ স্ট্রাক্টের মাধ্যমে সর্বত্র একইভাবে পার্স করা হয়।
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: বিগ-এন্ডিয়ান `I32`/`U32` ব্যবহারকারী `zerocopy` ফিক্সড-সাইজ স্ট্রাক্ট; অ্যারে ও কম্পোজিট-রেকর্ড প্রিফিক্স আর বাইট অফসেট দিয়ে ম্যানুয়ালি স্লাইস করা হয় না।
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record`, এবং `unknown`-এর জন্য স্ট্যান্ডার্ড OID ধ্রুবক; `unknown` প্যারামিটার টেক্সট ও বাইনারি উভয় ফরম্যাটে টেক্সট হিসেবে বাউন্ড করা হয়।

### SCRAM ও MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` পার্স, জেনারেট এবং আউটপুট করা।
- ক্লায়েন্ট ও সার্ভার উভয়েই PBKDF2-এর আগে পাসওয়ার্ডে SASLprep (RFC 4013) প্রয়োগ করে; যদি নর্মালাইজেশন সম্ভব না হয়, তবে PostgreSQL-এর সাথে সামঞ্জস্য রেখে ক্রু রায়ট বাইটে ফলব্যাক করা হয়।
- `ServerExchange`: তিন ধাপের সার্ভার-সাইড হ্যান্ডশেক; `client_first` থেকে `server-first-message` রিটার্ন হয়, `client_final` প্রুফ যাচাই করে `server-final-message` রিটার্ন করে।
- `ClientExchange`: ক্লায়েন্ট-সাইড হ্যান্ডশেক; `first`, `final_message`, `verify_server_final`।
- `md5_password`: পুরাতন PostgreSQL `md5(md5(password || user) || salt)` উত্তর উৎপন্ন করে।

### লজিক্যাল রিপ্লিকেশন

- `ReplMsg`: `CopyBoth` স্ট্রিমে `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), এবং `HotStandbyFeedback` (`'h'`); এনকোডিং বহিঃস্থ `CopyData` মার্কারটি বাদ দেয়, এবং `parse` একইভাবে পেলোড গ্রহণ করে।
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, এরপর v2 স্ট্রিমিং ট্রানজেকশন, v3 `BeginPrepare ('b')`/দ্বি-ফেজ, এবং v4-প্রসারিত `StreamAbort`; `Prepare` ও `StreamPrepare` একই লেআউট ভাগ করে, দুটোই `flag` দিয়ে শুরু। v2-এর পর থেকে, স্ট্রিমিং ট্রানজেকশন `Message`/`Type`/`Relation` মার্কার বাইটের পরপরই `xid` স্থাপন করে, এবং `parse_in_stream` প্রদান করা হয়েছে।
- `PgOutputVersion`: `V1` থেকে `V4`; v2/v3-এ `StreamAbort` শুধুমাত্র `xid` এবং `subxid` বহন করে, v4-এ `abort_lsn` ও `abort_time` যোগ করা হয়েছে; এনকোডিং ও ডিকোডিং কঠোরভাবে সংস্করণ অনুযায়ী লেআউট নির্বাচন করে।
- `TupleData`, `TupleValue`, `OldTuple`: চারটি কলাম মান ধরন `'n'`, `'u'`, `'t'`, `'b'`-এর জন্য ফ্রেম বাইটের জিরো-কপি বরোয়িং।
- `PgLsn`: `X/YYYYYYYY`-এর ষড়তমশ দর্শন ও পার্সিং; `PG_EPOCH_UNIX_MICRO` এবং `PG_EPOCH_UNIX_DAY` 2000-01-01 ইপকের থেকে অফসেট প্রদান করে।
