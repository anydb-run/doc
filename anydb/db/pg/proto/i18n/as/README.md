# anydb_pg_proto

PostgreSQL v3 ৰেখা-প্ৰ'ট'কলৰ বাবে সম্পূৰ্ণ Rust-ভিত্তিক এনক'ডাৰ-ডিক'ডাৰ: ফ্ৰণ্টএণ্ড-বেকএণ্ড পে'কেট, SCRAM-SHA-256 দ্বিমুখী হেণ্ডশেক, `anydb_base::Datum`-ৰ সৈতে সংযোগ কৰা টেক্সট আৰু বাইনাৰী ফ'ৰ্মেট, লগতে লজিকেল ৰেপ্লিকেচনৰ বাবে প্ৰয়োজনীয় `CopyBoth` আৰু `pgoutput` v1–v4 এনক'ডিং-ডিক'ডিং।

এছিংক্ৰনাছ ৰাণটাইমৰ ওপৰত নিৰ্ভৰ নকৰে আৰু socket ধাৰণ নকৰে। পে'কেটে প্ৰাপ্ত বাইটসমূহ প্ৰত্যক্ষভাৱে ঋণ লয়; এনক'ডিংৰ আউটপুট কলাৰে বাস্তৱায়ন কৰা `WireBuf`-ত লিখা হয়, নেটৱৰ্ক স্তৰে পুল-কৰা প্ৰেৰণ ব্লকত প্ৰত্যক্ষভাৱে লিখি একে ঠাইতে চাৰি-বাইট দৈৰ্ঘ্য পুনঃলিখি আৰোপ কৰে। ফ্ৰেগমেণ্টেচন আৰু পে'কেট সঞ্চয় নেটৱৰ্ক স্তৰে সামৰি লয়; এই crate-এ কেৱল এটা ফ্ৰেমৰ বাইট সংখ্যা আৰু পেৰামিটাৰৰ সংখ্যা যাচাই কৰে।

এক্সটেণ্ডেড কুৱেৰীৰ `Parse` পেৰামিটাৰ OID, `Bind` পেৰামিটাৰৰ মান আৰু ফ'ৰ্মেট ক'ড সাধাৰণ পৰিসৰৰ ভিতৰত প্ৰত্যক্ষভাৱে ইনলাইনত সংৰক্ষণ কৰা হয় (8টা পেৰামিটাৰ, 2টা ফ'ৰ্মেট ক'ড); প্ৰতিটো মেছেজই এই তালিকাসমূহৰ বাবে পৃথক হিপ মেমৰী বণ্টন নকৰে; ইনলাইন ধাৰণক্ষমতা অতিক্ৰম কৰিলেহে হিপলৈ ফেইলবেক কৰে।

ষ্টাৰ্টআপ পৰ্যায়ত v3.0ৰ পৰা v3.2লৈ সমৰ্থন আছে: `CancelRequest` আৰু `BackendKeyData`-ৰ কীৰ দৈৰ্ঘ্য অনলাইন দৈৰ্ঘ্য অনুসৰি পাৰ্চ কৰা হয়, v3.2ত 4ৰ পৰা 256 বাইটলৈ কী ৰাখিব পাৰি। `PG19_PARAMETER_STATUS`-এ PG 19ৰ ষ্টাৰ্টআপ সম্পূৰ্ণ হোৱাৰ পিছত প্ৰত্যাৱৰ্তন কৰিবলগীয়া মানক পেৰামিটাৰসমূহ দিয়ে।

## ব্যৱহাৰ

### পে'কেট আৰু ফ্ৰেম

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // ষ্টাৰ্টআপ পেৰামিটাৰসমূহে builder-ক ঋণ লয়; এনক'ডিং সম্পূৰ্ণ নোহোৱালৈকে সিহঁতক জীৱিত ৰাখিব লাগিব
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // কুৱেৰী আৰু Sync পৰস্পৰৰ পিছত অহা দুটা পে'কেট; পাৰ্চাৰে একে বাইট ব্লকৰ পৰা সিহঁত ক্ৰমে লয়
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // এক্সটেণ্ডেড পূৰ্ণসংখ্যাই স্থিৰ OID আৰু বৃহৎ-অৱস্থানীয় বাইনাৰী ফ'ৰ্মেট ব্যৱহাৰ কৰে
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

সম্পূৰ্ণ উদাহৰণৰ বাবে `examples/wire_round_trip.rs` চাওক।

ডিক'ডিংৰ ফলাফলে ইনপুট বাইটসমূহক ঋণ লয়, সেয়ে পৰৱৰ্তী পাৰ্চিংৰ আগতে পূৰ্বৱৰ্তী পে'কেটটো পৰিত্যাগ কৰিব লাগিব।

### অনুমোদন

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // বাস্তৱ ডিপ্লয়মেণ্টত verifier-টো pg_authidৰ পৰা আহে
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // পুনৰুৎপাদন সহজ কৰিবলৈ স্থিৰ nonce ব্যৱহাৰ কৰা হৈছে; ছাৰ্ভাৰে ইয়াৰ ঠাইত ServerExchange::random ব্যৱহাৰ কৰিব পাৰে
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

সম্পূৰ্ণ উদাহৰণৰ বাবে `examples/scram_handshake.rs` চাওক।

## ইণ্টাৰফেচ

### ষ্টাৰ্টআপ আৰু ফ্ৰণ্টএণ্ড

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-ৰ `secret` হৈছে এটা ঋণ-লোৱা স্লাইচ, যাৰ দৈৰ্ঘ্য 4ৰ পৰা 256 বাইটলৈ সীমিত। ষ্টাৰ্টআপ পেৰামিটাৰে `user`, `database`, `options`, `application_name` এক্সেছাৰৰ প্ৰদান কৰে।
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: প্ৰ'ট'কল সংস্কৰণৰ নম্বৰ; `SslRequest { direct }`-এ প্ৰথম বাইটেই TLS ClientHello হোৱা প্ৰত্যক্ষ TLS সংযোগ নিৰ্দেশ কৰে।
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19ৰ ষ্টাৰ্টআপ নেগ'চিয়েচন পেৰামিটাৰ।
- `StartupParamBuilder`: `name\0value` পেৰামিটাৰ-জোৰা সংযোজন কৰে; `StartupParam`-এ ইয়াৰ বাইটসমূহ ইটাৰেট কৰিবলৈ ঋণ লয়।
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`।
- `AuthKind`: সাৰ্বজনীন `p` টেগটো প্লেইনটেক্সট/MD5 পাসৱৰ্ড নে SASL ৰেছপন্স হিচাপে পাৰ্চ কৰিব লাগে সেয়া নিৰ্বাচন কৰে।

### বেকএণ্ড

- `BeMessage`: সকলো `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`।
- `ErrorResponse`: সম্পূৰ্ণ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ফিল্ড।
- `SqlState`: পাঁচ-বাইটৰ SQLSTATE; সাধাৰণতে ব্যৱহৃত অৱস্থাসমূহ সংশ্লিষ্ট কনষ্টেণ্ট হিচাপে উপলব্ধ; ইয়াত ট্ৰেন্সেকচন টাইমআউট `25P04`, ইডল ট্ৰেন্সেকচন টাইমআউট `25P03`, লক উপলব্ধ নহয় `55P03`, ইডল ছেশ্যন টাইমআউট `57P05`, ব্যৰ্থ ট্ৰেন্সেকচন `25P02`, ডেডলক `40P01` আৰু সক্ৰিয় ট্ৰেন্সেকচনৰ ভিতৰত নিষিদ্ধ অপাৰেশ্যন `25001` অন্তৰ্ভুক্ত।
- `FieldDescription`: কলামৰ নাম, টেবুল OID, এট্ৰিবিউট নম্বৰ, টাইপ OID, প্ৰস্থ, টাইপ মডিফায়াৰ আৰু ফ'ৰ্মেট; `new_array`-এ একমাত্ৰিক এৰে কলাম সৃষ্টি কৰে, উপাদানৰ টাইপৰ এৰে OID নথকা হলে `None` ঘূৰাই দিয়ে।

### এনক'ডিং আৰু সীমা

- `WireBuf`: এনক'ডিংৰ লক্ষ্য ইণ্টাৰফেচ; `Vec<u8>` হৈছে ডিফ'ল্ট বাস্তৱায়ন; নেটৱৰ্ক স্তৰে পুল-কৰা প্ৰেৰণ ব্লকৰ বাবে ইয়াৰ বাস্তৱায়ন কৰি পে'কেটসমূহ প্ৰত্যক্ষভাৱে প্ৰেৰণ ব্লকত লিখিব পাৰে।
- `MAX_FRAME_LEN`: ডিফ'ল্টভাৱে প্ৰতিটো ফ্ৰেমৰ সৰ্বাধিক আকাৰ 64 MiB; ঘোষিত দৈৰ্ঘ্য এই সীমা অতিক্ৰম কৰিলে সেয়া প্ৰত্যাখ্যান কৰা হয়।
- `MAX_UNAUTH_FRAME_LEN`: অনুমোদন সম্পূৰ্ণ হোৱাৰ আগতে প্ৰতিটো ফ্ৰেমৰ সৰ্বাধিক আকাৰ 16 KiB; ইয়াৰ দ্বাৰা অননুমোদিত সংযোগে বাফাৰ বৃহৎ কৰি পেলোৱাটো ৰোধ কৰা হয়।
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: পেৰামিটাৰ, ফলাফলৰ কলাম আৰু এৰে উপাদানৰ সংখ্যাৰ সৰ্বাধিক সীমা।
- `MAX_SASL_METHOD`: এটা অনুমোদন অনুৰোধত একেবাৰে ঘোষণা কৰিব পৰা SASL মেকানিজমৰ সৰ্বাধিক সংখ্যা।
- `MAX_STARTUP_PACKET_LEN`：স্টাৰ্টআপ পেকেটৰ সৰ্বোচ্চ সীমা, PostgreSQL-ৰ 10000 বাইটৰ সৈতে সামঞ্জস্যপূৰ্ণ।

### টাইপ OID আৰু Datum

- `array_oid`、`element_oid`、`is_array_oid`、`type_len`：স্কেলাৰ OID আৰু এৰে OID-ৰ একীকৃত মেপিং; পোনপটীয়াকৈ `anydb_pg_err::OidMap` আৰু `SqlType` পুনঃব্যৱহাৰ কৰা হয়, পুনৰাবৃত্ত এৰে OID তালিকা ৰক্ষণাবেক্ষণ নকৰা হয়; `typlen`-এ স্থিৰ-আকাৰৰ টাইপ অধ
- `DynamicOidMap`：প্ৰতিলিপি স্ট্ৰীমৰ `Type ('Y')` অনুসৰি প্ৰকাশকৰ ডাইনামিক OID শিকি, OID বা টাইপ নামৰ পৰা `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` আৰু `vector`-ৰ দ্বিমুখী অনুসন্ধান কৰে।
- `encode_datum_text`, `encode_datum_binary`：পূৰ্ণসংখ্যা `itoa`-ৰে আৰু ভাসমান-সংখ্যা `zmij`-ৰে পোনপটীয়াকৈ আউটপুট বাফাৰত লিখা হয়।
- `encode_datum_typed`：কলামৰ টাইপ অনুসৰি `inet` আৰু `cidr`-ৰ টেক্সট উপসৰ্গ আৰু বাইনেৰী `is_cidr` ফ্ল্যাগ পৃথক কৰা হয়; `timestamptz`-ৰ টেক্সটত `+00` অফছেট যোগ কৰা হয়।
- `DecodeBuf`：টেক্সট আৰু বাইনেৰী ডিক'ড; টেক্সট আৰু বাইট-ষ্ট্ৰিং-এ ইনপুটৰ পৰা ব্যৱহাৰ কৰে, `numeric`, এস্কেপ কৰা `bytea`, `vector` আৰু বাইনেৰী `varbit`-এ অভ্যন্তৰীণ বাফাৰৰ পৰা ব্যৱহাৰ কৰে।
- `bool`, সকলো পূৰ্ণসংখ্যা প্ৰস্থ, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` আৰু `numeric`-ক সংপূৰ্ণ কৰে।
- `pg_lsn`-ক `Uint8` হিচাপে আৰু `varbit`-ৰ টেক্সটক `Text` হিচাপে ডিক'ড কৰা হয়; `Datum`-ত এই দুটাৰ স্বতন্ত্ৰ ভেৰিয়েণ্ট নাই।
- `timestamp`-ৰ `infinity` আৰু বহুমাত্ৰিক এৰে `Datum`-ৰ প্ৰকাশ-পৰিসৰৰ বাহিৰত; `Unsupported` ত্ৰুটি ঘূৰাই দিয়া হয়।
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`：একমাত্ৰিক এৰেৰ টেক্সট আৰু বাইনেৰী ৰূপ; প্ৰতিটো উপাদান ঘোষিত টাইপ অনুসৰি এনক'ড কৰা হয়।
- `encode_record_binary`, `decode_record_binary`：অনামিক জটিল `record` (OID 2249)-ৰ বাইনেৰী ফিল্ড ক্ৰম; ফিল্ডৰ পে'ল'ড নিজ নিজ টাইপ অনুসৰি যথাস্থিতিৰে ৰখা হয়, `text[]` আদি এৰে নেষ্ট কৰিব পাৰি।
- `encode_record_array_binary`, `decode_record_array_binary`：`_record` এৰে (OID 2287)-ৰ বাইনেৰী গুৰু-পথ; এৰেৰ হেড আৰু প্ৰতিটো উপাদানৰ দৈৰ্ঘ্য একেদৰে স্থিৰ-দৈৰ্ঘ্য গঠনে বিশ্লেষণ কৰে।
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`：`zerocopy` স্থিৰ-দৈৰ্ঘ্য গঠন; বৃহৎ-অৱস্থান `I32`/`U32` ব্যৱহাৰ কৰে, এৰে আৰু জটিল ৰেকৰ্ডৰ উপসৰ্গ আৰু হাতেৰে বাইট অফছেট অনুসৰি স্লাইচ কৰা নহ
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`：`record`, `_record` আৰু `unknown`-ৰ মানক OID ধ্ৰুৱক; `unknown` পেৰামিটাৰটো পাঠ্য আৰু বাইনেৰী—দুয়োটা ফৰ্মেটতে পাঠ্য হিচাপে বেণ্ড কৰা হয়।

### SCRAM আৰু MD5

- `ServerSecret`：`SCRAM-SHA-256$<পুনৰাবৃত্তি_সংখ্যা>:<লৱণ>$<StoredKey>:<ServerKey>` বিশ্লেষণ, উৎপাদন আৰু আউটপুট কৰা।
- ক্লায়েণ্ট আৰু ছাৰ্ভাৰে PBKDF2-ৰ আগতে পাসৱৰ্ডত SASLprep (RFC 4013) প্ৰয়োগ কৰে; নৰ্মেলাইজ কৰিব নোৱাৰিলে মূল বাইটলৈ ঘূৰি যায়, PostgreSQL-ৰ সৈতে সামঞ্জস্য ৰাখি।
- `ServerExchange`：ছাৰ্ভাৰ-পৰ্যায়ে তিনি-পদক্ষেপী হেণ্ডশেক; `client_first`-এ `server-first-message` ঘূৰাই দিয়ে, `client_final`-এ প্ৰমাণটো যাচাই কৰি `server-final-message` ঘূৰাই দিয়ে।
- `ClientExchange`：ক্লায়েণ্ট হেণ্ডশেক; `first`, `final_message`, `verify_server_final`।
- `md5_password`：PostgreSQL-ৰ পুৰণি `md5(md5(password || user) || salt)` ৰেছপ'ন্স উৎপাদন কৰা।

### লজিকেল প্ৰতিলিপি

- `ReplMsg`：`CopyBoth` স্ট্ৰীমত `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) আৰু `HotStandbyFeedback` (`'h'`); এনক'ড কৰাৰ সময়ত বাহ্যিক `CopyData` চিহ্ন নাথাকে, `parse`-এও ইয়াৰ পেইল'ড গ্ৰহণ কৰে।
- `PgOutputMsg`：`Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, আৰু v2 স্ট্ৰীমিং ট্ৰেন্সেৰেকচন, v3 `BeginPrepare ('b')`/দুই-পৰ্যায় আৰু v4 সম্প্ৰসাৰিত `StreamAbort`; `Prepare` আৰু `StreamPrepare`-ৰ লেআউট একে, দুয়োটা `flag`-ৰে আৰম্ভ হয়। v2-ৰ পৰা স্ট্ৰীমিং ট্ৰেন্সেৰেকচনে `Message`/`Type`/`Relation` চিহ্ন বাইটৰ ঠিক পিছত `xid` দিয়ে, আৰু `parse_in_stream` প্ৰদান কৰে।
- `PgOutputVersion`：`V1` ৰ পৰা `V4`; `StreamAbort` v2/v3-ত কেৱল `xid` আৰু `subxid` থাকে, v4-ত `abort_lsn` আৰু `abort_time` যোগ কৰা হয়, এনক'ডিং/ডিক'ডিংত সংস্কৰণ অনুসৰি লেআউট কঠোৰভাৱে বাছনি কৰা হয়।
- `TupleData`、`TupleValue`、`OldTuple`：`'n'`、`'u'`、`'t'`、`'b'` চাৰি প্ৰকাৰৰ কলাম মান জীৰো-কপিত ফ্ৰেম বাইট বৰা।
- `PgLsn`：`X/YYYYYYYY` হেক্সাডেসিমেল প্ৰদৰ্শন আৰু বিশ্লেষণ；`PG_EPOCH_UNIX_MICRO`、`PG_EPOCH_UNIX_DAY` 2000-01-01 ইপ'ক অফ'চ'ট প্ৰদান কৰে।
