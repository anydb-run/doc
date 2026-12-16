# anydb_pg_proto

PostgreSQL v3 wire protocol-ৰ বাবে বিশুদ্ধ Rust codec: front-end আৰু back-end বাৰ্তা, দ্বিমুখী SCRAM-SHA-256 handshake, `anydb_base::Datum`-ৰ সৈতে সংযোগ পাই থকা text আৰু binary ফৰ্মাট, আৰু logical replication-ৰ বাবে `CopyBoth` আৰু `pgoutput` v1–v4 codec।

কোনো async runtime dependency নাই, কোনো socket ownership নাই। বাৰ্তাসমূহে পোৱা bytes-ক প্ৰত্যক্ষভাৱে borrow কৰে; encoding-এ caller-এ implement কৰা `WireBuf`-ত লিখে, যাক network layer-এ পোহলি send buffer-ত প্ৰত্যক্ষভাৱে লিখিব আৰু চাৰি-byte length-ক in place backfill কৰিব পাৰে। Framing আৰু coalescing network layer-এ handle কৰে; এই crate-এ কেৱল প্ৰতি-ফ্ৰেম byte count আৰু parameter count validate কৰে।

extended query-ৰ বাবে, `Parse` parameter OIDs, `Bind` parameter values, আৰু format code-সমূহক সাধাৰণ saize (8 parameter, 2 format code)লৈকে inline ৰূপে store কৰা হয়; এই list-বোৰৰ বাবে প্ৰতি-বাৰ্তা heap allocation কৰা নহয়। কেৱল inline capacity-ক পৰিচ্যুত কৰিলেহে heap allocation কৰা হয়।

startup phase-ত v3.0 ৰ পৰা v3.2 লৈকে support আছে: `CancelRequest` আৰু `BackendKeyData` ৰ key length on-wire length-ৰ পৰা parse কৰা হয়, আৰু v3.2-ত 4 ৰ পৰা 256 byte-লৈকে key বহন কৰিব পাৰি। `PG19_PARAMETER_STATUS`-ত PG 19 startup সম্পূৰ্ণ হোৱাৰ পিছত server-এ report কৰা উচিত standard parameter-বোৰৰ তালিকা দিয়া আছে।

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
  // Startup param-সমূহ builder-ৰ পৰা borrow কৰে; encoding সম্পূৰ্ণ নোহোৱালৈকে সিহঁত জীৱিত হৈ থাকিব লাগিব
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query আৰু Sync দুটা পাৰ্শ্ববৰ্তী বাৰ্তা; parser-এ একেটা byte slice-ৰ পৰা সিহঁতক ক্ৰমৱিৱে extract কৰে
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Extended integer-সমূহ fixed OID আৰু big-endian binary format ব্যৱহাৰ কৰে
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

পূৰ্ণ উদাহৰণৰ বাবে `examples/wire_round_trip.rs` চাওক।

ডিক'ড কৰা ফলাফলবোৰ ইনপুট বাইটসমূহৰ পৰা ধৰি থাকে, সেয়ে পৰৱৰ্তী পাৰ্ছ কৰোঁতে আগৰ মেছেজটো আঁতৰাই পেলাব পাৰি।

### প্ৰমাণীকৰণ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // প্ৰ'ডাকশ্যনত, ভাৰিফায়াৰ pg_authid ৰ পৰা আহে
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // এটা নিৰ্ধাৰিত ন'নসে গৰাকৈ বহুবাৰ একেদৰে পুনৰ্বৰ্তন কৰিব পৰা হয়; ছাৰ্ভাৰসমূহে ServerExchange::random লৈ সলনি কৰিব পাৰে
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

পূৰ্ণ উদাহৰণৰ বাবে `examples/scram_handshake.rs` চাওক।

## API

### স্টাৰ্টআপ আৰু ফ্ৰন্ট-এণ্ড

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-ত থকা `secret` হ'ল এটা ধৰা (borrowed) স্লাইচ, যাৰ দৈৰ্ঘ্যৰ সীমা 4 ৰ পৰা 256 বাইট। স্টাৰ্টআপ প্যৰামিটাৰসমূহে `user`, `database`, `options`, আৰু `application_name` অ্যাক্সেছৰ প্ৰদান কৰে।
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: প্ৰ'ট'ক'ল ভাৰ্শন নম্বৰসমূহ; `SslRequest { direct }`-এ প্ৰত্যক্ষ TLS সংযোগ চিহ্নিত কৰে, য'ত প্ৰথম বাইটটো TLS ClientHello।
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 স্টাৰ্টআপ ন'গ'শিয়েচন প্যৰামিটাৰসমূহ।
- `StartupParamBuilder`: `name\0value` প্যৰামিটাৰ যোৰাসমূহ সংযোগ কৰে; `StartupParam`-এ নিজৰ বাইট ইটাৰেটৰ ধৰি ৰাখে।
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`।
- `AuthKind`: নিৰ্ধাৰিত কৰে যে সমপ্ৰচলিত `p` মাকাৰ্কটো প্লেইন/MD5 পাইৱ্ড বুলি পাৰ্ছ কৰা হ'ব নেকি SASL উত্তৰ বুলি পাৰ্ছ কৰা হ'ব।

### ব্যাক-এণ্ড

- `BeMessage`: সকলো `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`।
- `ErrorResponse`: সম্পূৰ্ণ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ক্ষেত্ৰ।
- `SqlState`: পাঁচ-বাইট SQLSTATE; সাধাৰণ চৰ্তসমূহ associated constant হিচাপে উপলব্ধ; লেন্ধন টাইমআউট `25P04`, নিষ্ক্ৰিয়-লেন্ধন টাইমআউট `25P03`, তালক অ উপলব্ধ নহা `55P03`, নিষ্ক্ৰিয় সেশন টাইমআউট `57P05`, ব্যৰ্থ লেন্ধন `25P02`, ডেডলক `40P01`, আৰু সক্ৰিয় লেন্ধনত অনুমোদন নপৰা কাৰ্য `25001` অন্তৰ্ভুক্ত।
- `FieldDescription`: কলামৰ নাম, তেজুল OID, attribute number, type OID, width, type modifier, আৰু format; `new_array`-এ এটা এক-মাত্ৰিক array column সৃষ্টি কৰে, element type-ৰ কোনো array OID নথকা পৰিস্থিতিত `None` প্ৰত্যাহাৰ কৰে।

### Encoding আৰু সীমা

- `WireBuf`: encoding target interface; `Vec<u8>` হৈছে নিৰ্ধাৰিত implementation; network layer-এ pool কৰা send buffer-ৰ বাবে ইয়াক implement কৰি পাৰে, যাতে message ৰুতিয়াই buffer-ত লিখি দিয়া হয়।
- `MAX_FRAME_LEN`: প্ৰতি-frame-ৰ নিৰ্ধাৰিত সীমা 64 MiB; এই সীমাৰ তকৈ বেছি ঘোষণাকৃত দীঘলতা ত্যাৰ্জিত হয়।
- `MAX_UNAUTH_FRAME_LEN`: authentication সম্পূৰ্ণ হোৱাৰ আগত প্ৰতি-frame-ৰ সীমা 16 KiB, যাতে authentication নকৰা connection-ই buffer ব্যৱহাৰ বৃদ্ধি কৰিব নোৱাৰে।
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parameter সংখ্যা, ফলাফল কলামৰ সংখ্যা, আৰু array element সংখ্যাৰ সৰ্বোচ্চ সীমা।
- `MAX_SASL_METHOD`: এটা authentication অনুৰোধত ঘোষণা কৰা SASL mechanism-ৰ সৰ্বোচ্চ সংখ্যাৰ সীমা।
- `MAX_STARTUP_PACKET_LEN`: সৰ্বোচ্চ startup packet আকাৰ, PostgreSQL-ৰ 10000 bytes-ৰ সৈতে মিলি।

### Type OIDs আৰু Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: scalar আৰু array OID ৰ মাজত একক mapping, `anydb_pg_err::OidMap` আৰু `SqlType` পোনপটীয়াকৈ পুনৰ্ব্যৱহাৰ কৰি duplicate array OID table ৰাহি নাই; `typlen` fixed-width type-ৰ বাবে, `cstring` হৈছে `-2`, `vector` হৈছে variable-length।
- `DynamicOidMap`: replication stream-ৰ `Type ('Y')` ৰ ভিত্তিত publisher-ৰ পৰা dynamic OID শিকি লয়; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, আৰু `vector` ৰ বাবে OID অথবা type name দ্বাৰা দ্বিমুখী lookup সমৰ্থন কৰে।
- `encode_datum_text`, `encode_datum_binary`: অগণত সংখ্যাবোৰ `itoa`ৰ জৰিয়তে আৰু ভাসমান সংখ্যাবোৰ `zmij`ৰ জৰিয়তে প্ৰত্যক্ষভাৱে আউটপুট বাফাৰত লিখা হয়।
- `encode_datum_typed`: খণ্ডৰ ধৰ্মৰ ওপৰত ভিত্তি কৰি `inet` আৰু `cidr`-ৰ মাজত টেক্স্ট প্ৰিফিক্স আৰু বাইনাৰী `is_cidr` ফ্ল্যাগক পৃথক কৰা হয়; `timestamptz` টেক্স্টত এটা `+00` অফছেট যোগ কৰা হয়।
- `DecodeBuf`: টেক্স্ট আৰু বাইনাৰী ডিক'ডিং; টেক্স্ট আৰু বাইট স্ট্ৰিংবোৰ ইনপুটৰ পৰা উদহৃত হয়, আনহাতে `numeric`, এ'কেপড `bytea`, `vector`, আৰু বাইনাৰী `varbit` অভ্যন্তৰীণ বাফাৰৰ পৰা উদহৃত হয়।
- `bool`, সকলো integer width, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, আৰু `numeric` চমৰি ৰাখা হৈছে।
- `pg_lsn` `Uint8`লৈ ডিক'ড হয় আৰু `varbit` টেক্স্ট `Text`লৈ ডিক'ড হয়; `Datum`-ত দুয়োটাৰে কোনো নিৰ্দিষ্ট ভ্যেৰিয়েণ্ট নাই।
- `timestamp`ৰ বাবে `infinity` আৰু মাল্টিডাইমেঞ্চনাল এৰে টেবোৰ `Datum`-ৰ প্ৰকাশযোগ্য পৰিসৰৰ বাহিৰত; এটা `Unsupported` ত্ৰুটি ঘূৰাই দিয়া হয়।
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: এক-মাত্ৰিক এৰে টেবোৰৰ বাবে টেক্স্ট আৰু বাইনাৰী ৰূপ; প্ৰতিটো উপাদানক ইয়াৰ ঘোষণা কৰা ধৰ্ম অনুসৰি এনক'ড কৰা হয়।
- `encode_record_binary`, `decode_record_binary`: এটা অবিজ্ঞাত সমন্বয় `record` (OID 2249)-ৰ বাবে বাইনাৰী ফিল্ড ক্ৰম; ফিল্ড পেইল'ডবোৰ সিহঁতৰ নিজা ধৰ্ম অনুসৰি য'তেখ'তে ৰখা হয়, আৰু `text[]` যেনেকৈ এৰে টেবোৰ নিজেছভাৱে থাকিব পাৰে।
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` এৰে টেবোৰৰ (OID 2287) বাইনাৰী ৰাউণ্ড-ট্ৰিপ; এৰে টে হেডাৰ আৰু প্ৰতিটো উপাদানৰ দৈৰ্ঘ্য এটা নিৰ্ধাৰিত-পৰিমাপৰ স্ট্ৰাক্টৰে পৰীক্ষিতভাৱে বিশ্লেষণ কৰা হয়।
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: বিগ-এণ্ডিয়ান `I32`/`U32` ব্যৱহাৰ কৰা `zerocopy` নিৰ্ধাৰিত-পৰিমাপৰ স্ট্ৰাক্ট; এৰে টে আৰু সমন্বয়-ৰেৰ্ডৰ প্ৰিফিক্সবোৰ আকৌ বাইট অফছেটৰ দ্বাৰা হাতেৰে কাটি নল'কা হয়।
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record`, আৰু `unknown`-ৰ বাবে মানানসই OID স্থিৰাংক; `unknown` পাৰামিটাৰবোৰ টেক্স্ট আৰু বাইনাৰী ৰূপ দুয়োটাই টেক্স্ট হিচাপে বান্ধা হয়।

### SCRAM আৰু MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` বিশ্লেষণ, সৃষ্টি, আৰু নিৰ্গত কৰা।
- ক্লেণ্ট আৰু চাৰা দুয়োটা PBKDF2-ৰ আগতে পাসৱ'ডলৈ SASLprep (RFC 4013) প্ৰয়োগ কৰে; নৰ্মালাইজেচন সম্ভাৱ্য নহ'লে, মূল বাইটলৈ পশ্চাৎগত হয়, PostgreSQL-ৰ সৈতে সমন্বিতভাৱে।
- `ServerExchange`: তিনি-চামেৰীয়া চাৰা-পাৰ্ৰ হ্যান্ডশেক; `client_first`-এ `server-first-message` ঘূৰাই দিয়ে, `client_final`-এ প্ৰমাণ পৰীক্ষা কৰি `server-final-message` ঘূৰাই দিয়ে।
- `ClientExchange`: ক্লেণ্ট-পাৰ্ৰ হ্যান্ডশেক; `first`, `final_message`, `verify_server_final`।
- `md5_password`: গতীয় PostgreSQL `md5(md5(password || user) || salt)` response উৎপন্ন কৰে।

### লজিকেল প্ৰতিলিপি

- `ReplMsg`: `CopyBoth` stream-ত `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) আৰু `HotStandbyFeedback` (`'h'`); encoding-ত বাহ্যিক `CopyData` marker বাদ দিয়া হয়, আৰু `parse`-এও একদৰে payload গ্ৰহণ কৰে।
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, তেতিয়া v2 streaming transactions, v3 `BeginPrepare ('b')`/two-phase, আৰু v4-extended `StreamAbort`; `Prepare` আৰু `StreamPrepare`-এ একেই layout ভাগ কৰে, দুয়োটা `flag`-ৰ পৰা আৰম্ভ কৰে। v2 ৰ পৰা streaming transactions-ত `Message`/`Type`/`Relation` marker byte-ৰ পিছত পোনকজি `xid` স্থাপন কৰা হয়, আৰু `parse_in_stream` প্ৰদান কৰা হৈছে।
- `PgOutputVersion`: `V1` ৰ পৰা `V4`; `StreamAbort`-ত v2/v3-ত কেৱল `xid` আৰু `subxid` থাকে, v4-ত `abort_lsn` আৰু `abort_time` যোজা হয়; encoding আৰু decoding-এ প্ৰতিটো version অনুসৰি layout কঠোৰভাৱে নিৰ্বাচন কৰে।
- `TupleData`, `TupleValue`, `OldTuple`: চাৰিটো column value type `'n'`, `'u'`, `'t'`, `'b'` ৰ বাবে frame bytes-ৰ zero-copy borrowing।
- `PgLsn`: `X/YYYYYYYY`-ৰ hexadecimal display আৰু parsing; `PG_EPOCH_UNIX_MICRO` আৰু `PG_EPOCH_UNIX_DAY`-এ 2000-01-01 epoch-ৰ পৰা offsets প্ৰদান কৰে।
