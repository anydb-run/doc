# anydb_pg_proto

পূৰ্ণ Rust-ত বাস্তৱায়িত PostgreSQL v3 ৱায়াৰ প্ৰ'ট'ক'ল এনক'ডাৰ-ডিক'ডাৰ: ই ফ্ৰণ্টএণ্ড আৰু বেকএণ্ড সংদেশ, দ্বিমুখী SCRAM-SHA-256 হেণ্ডশেক, `anydb_base::Datum`-ৰ সৈতে পাৰস্পৰিক ক্ৰিয়াৰ বাবে টেক্সট আৰু বাইনাৰি ফৰ্মেট, লগতে লজিকেল ৰেপ্লিকেচনৰ বাবে `CopyBoth` আৰু `pgoutput` v1–v4 এনক'ডাৰ-ডিক'ডাৰক সমৰ্থন কৰে।

এচিংক্ৰনাছ ৰানটাইমৰ নিৰ্ভৰতা নাই, socket-ৰ মালিকানা ধৰা নহয়। সংদেশসমূহ প্ৰাপ্ত বাইটৰ পৰা পোনপটীয়াকৈ ব'ৰ' কৰা হয়; এনক'ডিং কলাৰ-সাইডে বাস্তৱায়িত কৰা `WireBuf`-ত লিখা হয়, নেটৱৰ্ক স্তৰে ইয়াক পোনপটীয়াকৈ পুল-কৰা প্ৰেৰণ বাফাৰত লিখি সেই ঠাইতে চাৰি-বাইটৰ দৈৰ্ঘ্য ক্ষেত্ৰটো পুনৰ ভৰাব পাৰে। ফ্ৰেমিং আৰু মিলোৱাৰ কাম নেটৱৰ্ক স্তৰে কৰে; এই crate-এ কেৱল প্ৰতিটো ফ্ৰেমৰ বাইট সংখ্যা আৰু পেৰামিটাৰৰ সংখ্যা যাচাই কৰে।

এক্সটেণ্ডেড কুৱেৰীৰ ক্ষেত্ৰত, `Parse`-ৰ পেৰামিটাৰ OID, `Bind`-ৰ পেৰামিটাৰ মান আৰু ফৰ্মেট ক'ড সাধাৰণ আকাৰৰ সীমাৰ ভিতৰত ইনলাইনভাৱে সঞ্চয় কৰা হয় (8টা পেৰামিটাৰ, 2টা ফৰ্মেট ক'ড); প্ৰতিটো সংদেশৰ বাবে এই তালিকাসমূহৰ বাবে হিপ এল'কেচন কৰা নহয়। ইনলাইন ধাৰণক্ষমতা অতিক্ৰম কৰিলেহে হিপ এল'কেচন সংঘটিত হয়।

আৰম্ভণি পৰ্যায়ত v3.0ৰ পৰা v3.2লৈকে সমৰ্থন কৰা হয়: `CancelRequest` আৰু `BackendKeyData`-ৰ কীৰ দৈৰ্ঘ্য ৱায়াৰ-দৈৰ্ঘ্যৰ পৰা পাৰ্স কৰা হয়, v3.2-এ 4ৰ পৰা 256 বাইটলৈকে কী ধাৰণ কৰিব পাৰে। `PG19_PARAMETER_STATUS`-ত PG 19-ৰ আৰম্ভণি সম্পূৰ্ণ হোৱাৰ পিছত ছাৰ্ভাৰে ৰিপ'ৰ্ট কৰিবলগীয়া মানক পেৰামিটাৰসমূহ তালিকাভুক্ত কৰা হৈছে।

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
  // আৰম্ভণিৰ পেৰামিটাৰসমূহ builder-ৰ পৰা ব'ৰ' কৰা হৈছে; এনক'ডিং সম্পূৰ্ণ নোহোৱালৈকে ইয়াক জীৱিত ৰাখিব লাগিব
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query আৰু Sync হৈছে ক্ৰমাগত দুটা সংদেশ; পাৰ্সাৰে একে বাইট স্লাইচৰ পৰা ক্ৰমানুসৰি নিষ্কাশন কৰে
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // এক্সটেণ্ডেড পূৰ্ণসংখ্যাসমূহ স্থিৰ OID আৰু বৃহৎ-অৱস্থানীয় বাইনাৰি ফৰ্মেট ব্যৱহাৰ কৰে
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

ডিক'ডিংৰ ফলাফল ইনপুট বাইটৰ পৰা ব'ৰ' কৰা হয়, সেয়েহে পৰৱৰ্তী পাৰ্সিংৰ আগতে পূৰ্বৰ সংদেশটো পৰিত্যাগ কৰিব লাগিব।

### প্ৰমাণীকৰণ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // উৎপাদন পৰিৱেশত ভেৰিফায়াৰটো pg_authid-ৰ পৰা আহে
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // স্থিৰ nonce-এ পুনৰুৎপাদনযোগ্যতা নিশ্চিত কৰে; ছাৰ্ভাৰে ServerExchange::random-লৈ সলনি কৰিব পাৰে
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

## API

### স্টাৰ্টআপ আৰু ফ্ৰন্ট-এণ্ড

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-ৰ `secret` হৈছে এটা ব'ৰ' কৰা স্লাইচ, যাৰ দৈৰ্ঘ্য 4ৰ পৰা 256 বাইটলৈকে সীমাবদ্ধ। আৰম্ভণিৰ পেৰামিটাৰসমূহে `user`, `database`, `options` আৰু `application_name` অ্যাক্সেছৰ প্ৰদান কৰে।
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: প্ৰ'ট'ক'ল সংস্কৰণৰ নম্বৰ; `SslRequest { direct }`-এ পোনপটীয়া TLS সংযোগ সূচায়, আৰু ইয়াৰ প্ৰথম বাইট হৈছে TLS ClientHello।
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 স্টাৰ্টআপ ন'গ'শিয়েচন প্যৰামিটাৰসমূহ।
- `StartupParamBuilder`: `name\0value` পেৰামিটাৰ-যোৰসমূহ জোৰা দিয়ে; `StartupParam`-এ ইয়াৰ বাইট ইটাৰেটৰ ব'ৰ' কৰে।
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`।
- `AuthKind`: ই নিৰ্ধাৰণ কৰে যে উমৈহতীয়া `p` টোক প্লেইনটেক্সট/MD5 পাসৱৰ্ড হিচাপে পাৰ্স কৰিব লাগিব নে SASL ৰেছপন্স হিচাপে।

### ব্যাক-এণ্ড

- `BeMessage`: ইয়াত সকলো `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` অন্তৰ্ভুক্ত।
- `ErrorResponse`: সম্পূৰ্ণ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ক্ষেত্ৰ।
- `SqlState`: পাঁচ-বাইটৰ SQLSTATE; সাধাৰণ পৰিস্থিতিসমূহ সংশ্লিষ্ট কনষ্টেণ্ট হিচাপে উপলব্ধ; ইয়াত লেনদেনৰ টাইমআউট `25P04`, নিষ্ক্ৰিয় লেনদেনৰ টাইমআউট `25P03`, লক উপলব্ধ নোহোৱা `55P03`, নিষ্ক্ৰিয় ছেশ্যনৰ টাইমআউট `57P05`, লেনদেন বিফলতা `25P02`, ডেডলক `40P01`, আৰু সক্ৰিয় লেনদেনৰ ভিতৰত নিষিদ্ধ অপাৰেচন `25001` অন্তৰ্ভুক্ত।
- `FieldDescription`: কলামৰ নাম, টেবুল OID, অট্ৰিবিউট নম্বৰ, টাইপ OID, প্ৰস্থ, টাইপ মডিফায়াৰ আৰু ফৰ্মেট; `new_array`-এ একমাত্ৰিক এৰে কলাম সৃষ্টি কৰে, আৰু এলিমেণ্ট টাইপৰ এৰে OID নথকা হলে `None` ঘূৰাই দিয়ে।

### Encoding আৰু সীমা

- `WireBuf`: এনক'ডিংৰ লক্ষ্য ইণ্টাৰফেচ; `Vec<u8>` হৈছে ডিফ'ল্ট বাস্তৱায়ন; নেটৱৰ্ক স্তৰে পুল-কৰা প্ৰেৰণ বাফাৰৰ বাবে এই ইণ্টাৰফেচ বাস্তৱায়ন কৰি সংদেশসমূহ পোনপটীয়াকৈ বাফাৰত লিখিব পাৰে।
- `MAX_FRAME_LEN`: প্ৰতিটো ফ্ৰেমৰ ডিফ'ল্ট সৰ্বোচ্চ সীমা 64 MiB; ইয়াতকৈ বেছি ঘোষণা কৰা দৈৰ্ঘ্য প্ৰত্যাখ্যান কৰা হ'ব।
- `MAX_UNAUTH_FRAME_LEN`: অনুমোদন সম্পূৰ্ণ হোৱাৰ আগতে প্ৰতিটো ফ্ৰেমৰ সৰ্বোচ্চ সীমা 16 KiB, যাতে অননুমোদিত সংযোগে বাফাৰ ব্যৱহাৰ বৃদ্ধি কৰিব নোৱাৰে।
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: পেৰামিটাৰৰ সংখ্যা, ফলাফলৰ কলামৰ সংখ্যা আৰু এৰে এলিমেণ্টৰ সংখ্যাৰ সৰ্বোচ্চ সীমা।
- `MAX_SASL_METHOD`: এটা অনুমোদন অনুৰোধত প্ৰকাশ কৰিব পৰা SASL মেকানিজমৰ সৰ্বোচ্চ সংখ্যা।
- `MAX_STARTUP_PACKET_LEN`: আৰম্ভণি পেকেটৰ সৰ্বাধিক আকাৰ, যি PostgreSQL-ৰ 10000 বাইটৰ সৈতে সামঞ্জস্যপূৰ্ণ।

### Type OIDs আৰু Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: স্কেলাৰ আৰু এৰে OID-ৰ মাজত একীকৃত মেপিং; `anydb_pg_err::OidMap` আৰু `SqlType` পোনপটীয়াকৈ পুনৰ ব্যৱহাৰ কৰা হয়, ফলত পুনৰাবৃত্ত এৰে OID তালিকা ৰক্ষণাবেক্ষণ কৰাৰ প্ৰয়োজন নহয়; `typlen`-এ স্থিৰ-দৈৰ্ঘ্যৰ টাইপ অতিক্ৰম কৰে, `cstring` হৈছে `-2`, আৰু `vector` হৈছে চলন্ত-দৈৰ্ঘ্য।
- `DynamicOidMap`：ৰিপ্লিকেচন ষ্ট্ৰিমৰ `Type ('Y')` ৰ জৰিয়তে প্ৰকাশকৰ পৰা ডাইনামিক OID শিকা হয়; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` আৰু `vector` ৰ OID বা টাইপৰ নামৰ দ্বাৰা দ্বিমুখী সন্ধানৰ সমৰ্থন।
- `encode_datum_text`, `encode_datum_binary`: পূৰ্ণসংখ্যা `itoa` ৰ জৰিয়তে আৰু ভাসমান সংখ্যা `zmij` ৰ জৰিয়তে প্ৰত্যক্ষভাৱে নিৰ্গম বুলফাৰত লিখা হয়।
- `encode_datum_typed`: কলা টাইপ অনুসৰি `inet` আৰু `cidr` ৰ টেক্স্ট প্ৰিফিক্স আৰু বাইনাৰী `is_cidr` চিহ্ন পৃথক কৰা হয়; `timestamptz` টেক্স্টত `+00` অফছেট যোগ কৰা হয়।
- `DecodeBuf`: টেক্স্ট আৰু বাইনাৰী ডিক'ডিং; টেক্স্ট আৰু বাইট-চত্ৰ ইনপুটৰ পৰা উপবৃত্তি লোৱা হয়, আনহাতে `numeric`, এছকেপ কৰা `bytea`, `vector` আৰু বাইনাৰী `varbit` ভিতৰৰ বুলফাৰৰ পৰা উপবৃত্তি লোৱা হয়।
- `bool`, সকলো পূৰ্ণসংখ্যা প্ৰস্থ, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` আৰু `numeric` অন্তৰ্ভুক্ত।
- `pg_lsn` ক `Uint8` ৰূপে ডিক'ড কৰা হয়, `varbit` টেক্স্ট `Text` ৰূপে ডিক'ড কৰা হয়; দুয়োটাই `Datum` ত নিৰ্দিষ্ট ভেৰিয়েণ্ট নাই।
- `timestamp` ৰ `infinity` আৰু বহু-মাত্ৰিক অৰেয়া `Datum` ৰ প্ৰকাশযোগ্য সীমাৰ বাহিৰত; `Unsupported` ত্ৰুটি প্ৰত্যাবৰ্তন হ'ব।
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: একক-মাত্ৰিক অৰেয়াৰ টেক্স্ট আৰু বাইনাৰী ৰূপ, প্ৰতিটো উপাদানৰ ঘোষণাকৃত টাইপ অনুসৰি ক্ৰমান্বয়ে এনক'ড কৰা হয়।
- `encode_record_binary`, `decode_record_binary`: অৱিৱাহিত যৌগিক টাইপ `record` (OID 2249) ৰ বাইনাৰী ফিল্ড ক্ৰম; প্ৰতিটো ফিল্ডৰ পেলোৱা তাৰ টাইপ অনুসৰি যেনে আছে তেনেকৈ ৰখা হয়, `text[]` আদি অৰেয়া বৃত্তাৱৃত্তি কৰিব পাৰি।
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` অৰেয়া (OID 2287) ৰ বাইনাৰী ৰাউণ্ড-ট্ৰিপ; অৰেয়া হেড আৰু প্ৰতিটো উপাদানৰ দৈৰ্ঘ্য স্থিৰ-আকাৰ স্ট্ৰাকচাৰৰ জৰিয়তে একলিখিতভাৱে পাৰ্চ কৰা হয়।
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: ডী-এণ্ড `I32`/`U32` ব্যৱহাৰ কৰা `zerocopy` স্থিৰ-আকাৰ স্ট্ৰাকচাৰ; অৰেয়া আৰু যৌগিক ৰেকৰ্ডৰ প্ৰিফিক্স এইবাৰ বাইট অফছেটৰ জৰিয়তে ম্যানুৱেল স্লাইচিং কৰা নহয়।
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` আৰু `unknown` ৰ প্ৰমিত OID ধ্ৰুৱক; `unknown` প্যামেটাৰ টেক্স্ট আৰু বাইনাৰী ৰূপ দুয়োটাই টেক্স্টৰ সৈতে ব'ন্ড কৰা হয়।

### SCRAM আৰু MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` পাৰ্চ, জেনাৰেট আৰু আউটপুট কৰা হয়।
- ক্লায়েণ্ট আৰু চাৰ্ভাৰ দুয়োটাই PBKDF2 চলাৰ আগতে পাসৱ'ৰ্ডত SASLprep (RFC 4013) নৰমালাইজেচন প্ৰয়োগ কৰে; নৰমালাইজ কৰিব নোৱাৰিলে প্ৰকৃত বাইটলৈ ফিৰি যোৱা হয়, PostgreSQL ৰ আচৰণৰ সৈতে মিলে।
- `ServerExchange`: ত্ৰি-ধাপ চাৰ্ভাৰ-পক্ষৰ হেণ্ডশেক; `client_first` ৰ পৰা `server-first-message` প্ৰত্যাবৰ্তন হয়, `client_final` ৰ প্ৰমাণা নথি পৰীক্ষা কৰি `server-final-message` প্ৰত্যাবৰ্তন কৰে।
- `ClientExchange`: ক্লেণ্ট-পাৰ্ৰ হ্যান্ডশেক; `first`, `final_message`, `verify_server_final`।
- `md5_password`: পুৰণি PostgreSQL ৰ `md5(md5(password || user) || salt)` উত্তৰ উৎপন্ন কৰা হয়।

### লজিকেল প্ৰতিলিপি

- `ReplMsg`: `CopyBoth` ষ্ট্ৰিমত `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) আৰু `HotStandbyFeedback` (`'h'`); এনক'ড কৰাৰ সময়ত বাহিৰাৰ `CopyData` টেগ বাদ দিয়া হয়, `parse` ৰে সমানভাৱে এই পেলোৱা গ্ৰহণ কৰে।
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, তদুপৰি v2 ষ্ট্ৰিমিং ট্ৰেন্জেকচন, v3 `BeginPrepare ('b')`/দুই-টাপ পীচ কমিট আৰু v4 প্ৰসাৰিত `StreamAbort`; `Prepare` আৰু `StreamPrepare` একে ৰেখা-চিৰা শ্বেৰ কৰে, দুয়ো `flag` ৰ পৰা আৰম্ভ হয়। v2 ৰ পৰা, ষ্ট্ৰিমিং ট্ৰেন্জেকচনে `xid` ক `Message`/`Type`/`Relation` টেগ বাইটৰ পিছত ৰাখে, আৰু `parse_in_stream` প্ৰদান কৰে।
- `PgOutputVersion`: `V1` ৰ পৰা `V4`; `StreamAbort` v2/v3 ত কেৱল `xid` আৰু `subxid` বহন কৰে, v4 ত `abort_lsn` আৰু `abort_time` যোগ কৰা হয়; এনক'ড আৰু ডিক'ড কৰাৰ সময়ত সংস্কৰণ অনুসৰি কেৱল নিৰ্দিষ্ট ৰেখা-চিৰা নিৰ্বাচন কৰা হয়।
- `TupleData`, `TupleValue`, `OldTuple`: চাৰি প্ৰকাৰৰ কলা-মূল টাইপ `'n'`, `'u'`, `'t'`, `'b'` ৰ ফ্ৰেম বাইটৰ জাৰো-কপী উপবৃত্তি।
- `PgLsn`: `X/YYYYYYYY` ৰ হেক্সাডেসিমেল প্ৰদৰ্শন আৰু পাৰ্চিং; `PG_EPOCH_UNIX_MICRO` আৰু `PG_EPOCH_UNIX_DAY` 2000-01-01 প্ৰাৰম্ভৰ তুলনামূলক অফছেট প্ৰদান কৰে।
