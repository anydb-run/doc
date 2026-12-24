# anydb_pg_proto

শুদ্ধ Rust-এ লেখা PostgreSQL v3 ওয়াইর প্রোটোকল কোডার-ডিকোডার: ফ্রন্টএন্ড ও ব্যাকএন্ড মেসেজ, দ্বিমুখী SCRAM-SHA-256 হ্যান্ডশেক, `anydb_base::Datum`-এর সাথে মিথস্ক্রিয়ার জন্য টেক্সট ও বাইনারি ফরম্যাট, এবং লজিক্যাল রিপ্লিকেশনের জন্য `CopyBoth` ও `pgoutput` v1–v4 কোডার-ডিকোডার সহ।

কোনো অসংকলন রানটাইম নির্ভরতা নেই, সকেটের মালিকানা ধারণ করা হয় না। মেসেজ সরাসরি প্রাপ্ত বাইট উদৃত করে; এনকোডিং কলার-এ বাস্তবায়িত `WireBuf`-এ লেখে, নেটওয়ার্ক স্তর এটি সরাসরি পুলিং করা ট্রান্সমিট বাফারে লিখতে পারে এবং চার-বাইট দৈর্ঘ্য ক্ষেত্রকে স্থানেই পূরণ করতে পারে। ফ্রেমিং ও মার্জিং নেটওয়ার্ক স্তর দ্বারা পরিচালিত; এই ক্রেটটি শুধুমাত্র প্রতিটি ফ্রেমের বাইট সংখ্যা ও প্যারামিটার সংখ্যা যাচাই করে।

বিস্তারিত কোয়েরির ক্ষেত্রে, `Parse`-এর প্যারামিটার OID, `Bind`-এর প্যারামিটার মান ও ফরম্যাট কোড সাধারণ আকারে ইনলাইনভাবে সংরক্ষিত থাকে (৮টি প্যারামিটার, ২টি ফরম্যাট কোড); এই তালিকাগুলো প্রতিটি মেসেজের জন্য হিপ অ্যালোকেশন করে না। শুধুমাত্র ইনলাইন ক্ষমতা ছাড়ালে হিপ অ্যালোকেশন সক্রিয় হয়।

স্টার্টআপ ধাপে v3.0 থেকে v3.2 পর্যন্ত সমর্থিত: `CancelRequest` ও `BackendKeyData`-এর কি-দৈর্ঘ্য ওয়াইরের দৈর্ঘ্য থেকে বিশ্লেষণ করা হয়, v3.2-তে ৪ থেকে ২৫৬ বাইটের কি ধারণ করা যায়। `PG19_PARAMETER_STATUS` PG 19 স্টার্টআপ সম্পন্ন হওয়ার পর সার্ভারের রিপোর্ট করার উচিত মানদণ্ড প্যারামিটারগুলো তালিকাভুক্ত করে।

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
  // স্টার্টআপ প্যারামিটার বিল্ডার থেকে উদৃত; এনকোডিং সম্পন্ন হওয়ার আগে এগুলো অবশ্যই সক্রিয় থাকতে হবে
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ও Sync পাশাপাশি দুটি মেসেজ; পার্সার একই বাইট স্লাইস থেকে ক্রমবর্ধমানভাবে সেগুলো টেনে নেয়
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // এক্সটেন্ডেড ইন্টিজার নির্দিষ্ট OID ও বাইগ-এন্ড বাইনারি ফরম্যাট ব্যবহার করে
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

সম্পূর্ণ উদাহরণ দেখতে `examples/wire_round_trip.rs` দেখুন।

ডিকোড করা ফলাফল ইনপুট বাইট থেকে উদৃত, তাই পরবর্তী পার্সিং-এর আগে আগের মেসেজটি অবশ্যই ডিসকার্ড করতে হবে।

### প্রমাণীকরণ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // প্রোডাকশন পরিবেশে, ভেরিফায়ার pg_authid থেকে আসে
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // নির্দিষ্ট ননসে পুনরুত্পাদনশীলতা নিশ্চিত করে; সার্ভার ServerExchange::random-এ পরিবর্তন করতে পারে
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

সম্পূর্ণ উদাহরণ দেখতে `examples/scram_handshake.rs` দেখুন।

## API

### স্টার্টআপ এবং ফ্রন্ট-এন্ড

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-এ `secret` একটি উদৃত স্লাইস, দৈর্ঘ্য সীমা ৪ থেকে ২৫৬ বাইট। স্টার্টআপ প্যারামিটার `user`, `database`, `options` ও `application_name` এক্সেসর উন্মোচন করে।
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: প্রোটোকল সংস্করণ নম্বর; `SslRequest { direct }` সরাসরি TLS সংযোগ চিহ্নিত করে, যার প্রথম বাইট TLS ClientHello।
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 স্টার্টআপ নেগোসিয়েশন প্যারামিটার।
- `StartupParamBuilder`: `name\0value` প্যারামিটার জোড়া সংযোজিত করে; `StartupParam` তার বাইট ইটারেটর উদৃত করে।
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`।
- `AuthKind`: সাংগত `p` ট্যাগকে প্লেইনটেক্সট/MD5 পাসওয়ার্ড নাকি SASL রেসপন্স হিসেবে বিশ্লেষণ করতে হবে তা নির্ধারণ করে।

### ব্যাক-এন্ড

- `BeMessage`: সকল `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` অন্তর্ভুক্ত।
- `ErrorResponse`: সম্পূর্ণ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ক্ষেত্র।
- `SqlState`: পাঁচ-বাইট SQLSTATE; সাধারণ শর্তগুলো সহসম্পর্কী ধ্রুবকের রূপে প্রদত্ত; এর মধ্যে আছে ট্রানজ্যাকশন টাইমআউট `25P04`, নিষ্ক্রিয় ট্রানজ্যাকশন টাইমআউট `25P03`, লক উপলব্ধ নয় `55P03`, নিষ্ক্রিয় সেশন টাইমআউট `57P05`, ট্রানজ্যাকশন ব্যর্থতা `25P02`, ডেডলক `40P01`, এবং কার্যরত ট্রানজ্যাকশনে নিষিদ্ধ কাজ `25001`।
- `FieldDescription`: কলামের নাম, টেবিল OID, অ্যাট্রিবিউট নম্বর, টাইপ OID, প্রস্থ, টাইপ মডিফায়ার ও ফরম্যাট; `new_array` এক-মাত্রিক অ্যারে কলাম তৈরি করে, যখন উপাদান টাইপের কোনো অ্যারে OID নেই তখন `None` ফেরত দেয়।

### এনকোডিং এবং সীমা

- `WireBuf`: এনকোডিং লক্ষ্য ইন্টারফেস; `Vec<u8>` ডিফল্ট বাস্তবায়ন; নেটওয়ার্ক স্তর পুলিং করা ট্রান্সমিট বাফারের জন্য এই ইন্টারফেস বাস্তবায়ন করতে পারে, মেসেজ সরাসরি বাফারে লেখে।
- `MAX_FRAME_LEN`: প্রতি ফ্রেমের ডিফল্ট সীমা ৬৪ MiB; ঘোষিত দৈর্ঘ্য এই সীমা অতিক্রম করলে প্রত্যাখ্যাত হবে।
- `MAX_UNAUTH_FRAME_LEN`: প্রমাণীকরণ সম্পন্ন হওয়ার আগে প্রতি ফ্রেমের সীমা ১৬ KiB, যা অপ্রমাণিত সংযোগের দ্বারা বাফার ব্যবহার বৃদ্ধি প্রতিরোধ করে।
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: প্যারামিটার সংখ্যা, ফলাফল কলাম সংখ্যা ও অ্যারে উপাদান সংখ্যার সীমা।
- `MAX_SASL_METHOD`: একক প্রমাণীকরণ অনুরোধে ঘোষিত SASL মেকানিজম সংখ্যার সীমা।
- `MAX_STARTUP_PACKET_LEN`: স্টার্টআপ প্যাকেটের সর্বোচ্চ আকার, PostgreSQL-এর ১০০০০ বাইটের সাথে সঙ্গতিপূর্ণ।

### টাইপ OID এবং ডেটাম

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: স্কেলার ও অ্যারে OID-এর মধ্যে সংযুক্ত ম্যাপিং, সরাসরি `anydb_pg_err::OidMap` ও `SqlType` পুনরায় ব্যবহার করে, পুনরাবৃত্ত অ্যারে OID টেবিল রক্ষণাবেক্ষণের প্রয়োজন নেই; `typlen` নির্দিষ্ট দৈর্ঘ্যের টাইপ কভার করে, `cstring`-এর মান `-2`, `vector` চলমান দৈর্ঘ্যের।
- `DynamicOidMap`：প্রকাশকের কপি স্ট্রিমের `Type ('Y')`-এর মাধ্যমে গতিশীল OID শেখা হয়; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` এবং `vector`-এর জন্য OID বা টাইপের নাম দ্বারা দ্বিমুখী অনুসন্ধান সমর্থিত।
- `encode_datum_text`, `encode_datum_binary`: পূর্ণসংখ্যা `itoa` এবং ভাসমান-সংখ্যা `zmij` ব্যবহার করে সরাসরি আউটপুট বাফারে লেখা হয়।
- `encode_datum_typed`: কলামের টাইপ অনুযায়ী `inet` ও `cidr`-এর টেক্সট প্রিফিক্স এবং বাইনারি `is_cidr` ফ্ল্যাগ পৃথক করা হয়; `timestamptz` টেক্সটে `+00` অফসেট যোগ করা হয়।
- `DecodeBuf`: টেক্সট ও বাইনারি ডিকোডিং; টেক্সট ও বাইট স্ট্রিং ইনপুট থেকে বোরো করা হয়, অথচ `numeric`, এসকেপ করা `bytea`, `vector` এবং বাইনারি `varbit` অভ্যন্তরীণ বাফার থেকে বোরো করা হয়।
- `bool`, সব পূর্ণসংখ্যা প্রস্থ, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` এবং `numeric` স্পর্শ করে।
- `pg_lsn`-কে `Uint8` হিসেবে ডিকোড করা হয়, `varbit` টেক্সটকে `Text` হিসেবে ডিকোড করা হয়; `Datum`-এ এদের কোনোটিরও নিজস্ব ভ্যারিয়েন্ট নেই।
- `timestamp`-এর `infinity` এবং মাল্টি-ডিমেনশনাল অ্যারে `Datum`-এর প্রকাশযোগ্য সীমার বাইরে; `Unsupported` ত্রুটি ফেরত দেওয়া হবে।
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: একমাত্রিক অ্যারের টেক্সট ও বাইনারি ফরম্যাট, প্রতিটি উপাদানের ঘোষিত টাইপ অনুযায়ী ধাপে ধাপে এনকোড করা হয়।
- `encode_record_binary`, `decode_record_binary`: অ্যানোনিমাস কম্পাউন্ড টাইপ `record` (OID 2249)-এর বাইনারি ফিল্ড ক্রম; প্রতিটি ফিল্ডের পেইলোড তার টাইপ অনুযায়ী অপরিবর্তিত থাকে, `text[]` ইত্যাদি অ্যারে নিস্টেশন করা যায়।
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` অ্যারে (OID 2287)-এর বাইনারি রাউন্ড-ট্রিপ; অ্যারে হেড এবং প্রতিটি উপাদানের দৈর্ঘ্য নির্দিষ্ট সাইজের স্ট্রাকচারের মাধ্যমে একতাবদ্ধভাবে বিশ্লেষণ করা হয়।
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: বড়-এন্ডিয়ান `I32`/`U32` ব্যবহারকারী `zerocopy` নির্দিষ্ট সাইজের স্ট্রাকচার; অ্যারে ও কম্পাউন্ড রেকর্ডের প্রিফিক্স আর ব্যাট অফসেট দিয়ে ম্যানুয়ালি স্লাইস করা হয় না।
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` এবং `unknown`-এর মানদণ্ড OID ধ্রুবক; `unknown` প্যারামিটার টেক্সট ও বাইনারি উভয় ফরম্যাটেই টেক্সট হিসেবে বাইন্ড করা হয়।

### SCRAM ও MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` বিশ্লেষণ, তৈরি ও প্রদান করে।
- ক্লায়েন্ট ও সার্ভ উভয়ই PBKDF2 চালানোর আগে পাসওয়ার্ডে SASLprep (RFC 4013) নরমালাইজেশন প্রয়োগ করে; নরমালাইজ করা সম্ভব না হলে মূল বাইটে ফিরে যায়, যা PostgreSQL-এর আচরণের সাথে সামঞ্জস্যপূর্ণ।
- `ServerExchange`: তিন-ধাপের সার্ভার-সাইড হ্যান্ডশেক; `client_first` `server-first-message` ফেরত দেয়, `client_final` প্রমাণ যাচাই করে `server-final-message` ফেরত দেয়।
- `ClientExchange`: ক্লায়েন্ট-সাইড হ্যান্ডশেক; `first`, `final_message`, `verify_server_final`।
- `md5_password`: পুরনো সংস্করণের PostgreSQL-এর `md5(md5(password || user) || salt)` রেসপন্স তৈরি করে।

### লজিক্যাল রিপ্লিকেশন

- `ReplMsg`: `CopyBoth` স্ট্রিমে `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) এবং `HotStandbyFeedback` (`'h'`); এনকোডিং-এ বাইরের `CopyData` মার্কার বাদ দেওয়া হয়, `parse` একই পেইলোড গ্রহণ করে।
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, পাশাপাশি v2 স্ট্রিমিং ট্রানজ্যাকশন, v3 `BeginPrepare ('b')`/টু-ফেজ কমিট এবং v4 এক্সটেনশনে `StreamAbort`; `Prepare` ও `StreamPrepare` একই লেআউট সাধারণ করে, উভয়ই `flag` দিয়ে শুরু। v2 থেকে স্ট্রিমিং ট্রানজ্যাকশন `xid`-কে `Message`/`Type`/`Relation` মার্কার বাইটের ঠিক পরে রাখে এবং `parse_in_stream` প্রদান করে।
- `PgOutputVersion`: `V1` থেকে `V4`; `StreamAbort` v2/v3-এ শুধু `xid` ও `subxid` বহন করে, v4-এ `abort_lsn` ও `abort_time` নতুন যুক্ত হয়েছে; এনকোডিং ও ডিকোডিং সংস্করণ অনুযায়ী কঠোরভাবে লেআউট বেছে নেয়।
- `TupleData`, `TupleValue`, `OldTuple`: চারটি কলাম-ভ্যালু টাইপ `'n'`, `'u'`, `'t'`, `'b'`-এর ফ্রেম বাইটে জিরো-কপি বোরো।
- `PgLsn`: `X/YYYYYYYY` হেক্সাডেসিমাল প্রদর্শন ও বিশ্লেষণ; `PG_EPOCH_UNIX_MICRO` এবং `PG_EPOCH_UNIX_DAY` 2000-01-01 ইয়ুপক-এর সাপেক্ষে অফসেট প্রদান করে।
