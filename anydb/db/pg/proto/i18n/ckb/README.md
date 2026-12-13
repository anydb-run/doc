# anydb_pg_proto

کۆدکەر و کۆدشکێنەری تەواو Rust بۆ پرۆتۆکۆڵی هێڵی PostgreSQL v3: پەیامەکانی پێشەوە و دواوە، دەستپێکردنی دوولایەنەی SCRAM-SHA-256، فۆرماتە دەقەیی و دووانەییەکانی پەیوەست بە `anydb_base::Datum`، هەروەها کۆدکردن و کۆدشکانانی `CopyBoth` و `pgoutput` v1–v4 بۆ کۆپیکردنی لۆجیکی.

ڕەفتاری ناهەماهەنگ و هەڵگرتنی socket نییە. پەیامەکان ڕاستەوخۆ لە بایتە وەرگیراوەکان قەرز دەکەن؛ کۆدکردن بۆ `WireBuf`ێک دەنووسرێت کە لایەنی بانکار پێکدەهێنێت، و لایەنی تۆڕ دەتوانێت ڕاستەوخۆ بۆ بلۆکی ناردنی پۆڵکردوو بنووسێت و لە شوێنی خۆیدا درێژیی چوار بایتی پڕ بکاتەوە. پارچەکردن و یەکخستنی پاکێتەکان بەرپرسیارێتیی لایەنی تۆڕە؛ ئەم crate تەنها ژمارەی بایت و ژمارەی پارامەتەرەکانی هەر فریمێک دەپشکنێت.

OIDـەکانی پارامەتەری `Parse` لە پرسیاری فراوانکراو، هەروەها بەها و کۆدی فۆرماتی پارامەتەرەکانی `Bind`، لە قەبارە باوەکاندا ڕاستەوخۆ بە شێوەی ناوخۆیی هەڵدەگیرێن (8 پارامەتەر، 2 کۆدی فۆرمات)؛ هەر پەیامێک بۆ ئەم لیستانە بیرگەی heap بە تەنیا تەرخان ناکات؛ تەنها کاتێک لە توانای ناوخۆیی تێپەڕن، بۆ heap دەگەڕێتەوە.

لە قۆناغی دەستپێکردندا پشتگیری لە v3.0 تا v3.2 دەکرێت: درێژیی کلیلی `CancelRequest` و `BackendKeyData` بەپێی درێژیی ڕاستەقینەی هێڵ شیکاری دەکرێت؛ v3.2 دەتوانێت کلیلی 4 تا 256 بایت هەڵبگرێت. `PG19_PARAMETER_STATUS` ئەو پارامەتەرە ستانداردانە دەخەڕێتەوە کە دوای تەواوبوونی دەستپێکردنی PG 19 دەبێت بنێردرێن.

## بەکارهێنان

### پەیام و فریم

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // پارامەتەرەکانی دەستپێکردن لە builder قەرز دەکەن و پێویستە تا تەواوبوونی کۆدکردن بەردەوام بن
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query و Sync دوو پەیامی لەگەڵ یەکترن و شیکەرەوەکە بە ڕیز لە هەمان پارچە بایتەوەیان دەردەهێنێت
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // ژمارە تەواوە فراوانکراوەکان OIDـی جێگیر و فۆرماتی دووانەی big-endian بەکاردەهێنن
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

نموونەی تەواو لە `examples/wire_round_trip.rs` ببینە.

ئەنجامی کۆدشکاندن لە بایتەکانی هاتوو قەرز دەکات، بۆیە پێش شیکردنەوەی داهاتوو دەبێت پەیامی پێشوو فڕێ بدرێت.

### پشتڕاستکردنەوە

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // لە جێبەجێکردنی ڕاستەقینەدا verifier لە pg_authid دێت
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // nonceـی جێگیر بۆ دووبارە دروستکردنەوەی دۆخ گونجاوە؛ لایەنی سێرڤەر دەتوانێت ServerExchange::random بەکاربهێنێت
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

نموونەی تەواو لە `examples/scram_handshake.rs` ببینە.

## ڕووکارەکان

### دەستپێکردن و لایەنی پێشەوە

- `FeStartupPacket`: `StartupMessage`، `SSLRequest`، `GSSENCRequest`، `CancelRequest`؛ `secret`ـی `CancelRequest` sliceـێکی قەرزکراوە و درێژییەکەی لە 4 تا 256 بایت سنووردارە. پارامەتەرەکانی دەستپێکردن accessorsـەکانی `user`، `database`، `options` و `application_name` پێشکەش دەکەن.
- `PROTOCOL_VERSION_3`، `PROTOCOL_VERSION_3_2`: ژمارەی وەشانی پرۆتۆکۆڵ؛ `SslRequest { direct }` نیشانەی ئەوەیە کە یەکەم بایت هەر TLS ClientHelloـیە و پەیوەندیی TLSـی ڕاستەوخۆیە.
- `PG19_PARAMETER_STATUS`، `SERVER_VERSION`، `SERVER_VERSION_NUM`، `CLIENT_ENCODING`، `DATE_STYLE`، `TIME_ZONE`: پارامەتەرەکانی گفتوگۆی دەستپێکردنی PG 19.
- `StartupParamBuilder`: جووتە پارامەتەرەکانی `name\0value` پێکدەهێنێت؛ `StartupParam` لە iteratorـی بایتەکانی قەرز دەکات.
- `FeMessage`: `Query`، `Parse`، `Bind`، `Describe`، `Execute`، `Close`، `Sync`، `Flush`، `Terminate`، `CopyData`، `CopyDone`، `CopyFail`، `PasswordMessage`، `SaslInitialResponse`، `SaslResponse`.
- `AuthKind`: هەڵبژاردنی ئەوەی کە نیشانەی هاوبەشی `p` بەپێی وشەی نهێنیی دەقەیی/MD5 یان وەڵامی SASL شیکاری بکرێتەوە.

### لایەنی دواوە

- `BeMessage`: هەموو `Authentication*`، `ParameterStatus`، `BackendKeyData`، `ReadyForQuery`، `RowDescription`، `DataRow`، `CommandComplete`، `ParseComplete`، `BindComplete`، `CloseComplete`، `NoData`، `ParameterDescription`، `EmptyQueryResponse`، `NegotiateProtocolVersion`، `ErrorResponse`، `NoticeResponse`، `NotificationResponse`، `CopyInResponse`، `CopyOutResponse`، `CopyBothResponse`، `CopyData`، `CopyDone`، `CopyFail`.
- `ErrorResponse`: هەموو مەیدانەکانی `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` بە تەواوی.
- `SqlState`: SQLSTATEـی پێنج‌بایتی؛ مەرجە باوەکان بە نیشانە پەیوەستەکان پێشکەش دەکرێن: تێپەڕبوونی کاتی تراکنز `25P04`، تێپەڕبوونی کاتی تراکنزی بێکار `25P03`، بەردەستنەبوونی قوفڵ `55P03`، تێپەڕبوونی کاتی دانیشینی بێکار `57P05`، تراکنزی شکستخواردوو `25P02`، قوفڵی مردوو `40P01` و کردارە قەدەغەکراوەکان لەناو تراکنزی چالاک `25001`.
- `FieldDescription`: ناوی ستوون، OIDـی جدول، ژمارەی تایبەتمەندی، OIDـی جۆر، پانی، مۆدیفایەری جۆر و فۆرمات؛ `new_array` ستوونێکی ئارایەی یەک‌ڕەهەندی دروست دەکات، کاتێک جۆری توخمەکان OIDـی ئارایە نەبێت `None` دەگەڕێنێتەوە.

### کۆدکردن و سنوورەکان

- `WireBuf`: ڕووکاری ئامانجی کۆدکردنە؛ `Vec<u8>` جێبەجێکردنی بنەڕەتییە. لایەنی تۆڕ دەتوانێت ئەمە بۆ بلۆکی ناردنی پۆڵکردوو جێبەجێ بکات، تا پەیامەکان ڕاستەوخۆ بۆ بلۆکی ناردن بنووسێت.
- `MAX_FRAME_LEN`: سنووری بنەڕەتیی هەر فریمێک 64 MiBـە؛ هەر درێژییەک کە لەم سنوورە زیاتر بێت ڕەت دەکرێتەوە.
- `MAX_UNAUTH_FRAME_LEN`: سنووری هەر فریمێک پێش تەواوبوونی پشتڕاستکردنەوە 16 KiBـە، بۆ ئەوەی پەیوەندییە پشتڕاستنەکراوەکان ناتوانای گەورەکردنی buffer نەبێت.
- `MAX_PARAM_COUNT`، `MAX_FIELD_COUNT`، `MAX_ARRAY_LEN`: سنووری ژمارەی پارامەتەر، ستوونی ئەنجام و توخمی ئارایە.
- `MAX_SASL_METHOD`: زۆرترین ژمارەی ڕێکارەکانی SASL کە لە داواکارییەکی پشتڕاستکردنەوەدا ڕادەگەیەنرێن.
- `MAX_STARTUP_PACKET_LEN`: سنووری سەرەوەی پاکێتی دەستپێکردن، هاوتای 10000 بایتی PostgreSQL.

### جۆر، OID و Datum

- `array_oid`، `element_oid`، `is_array_oid`، `type_len`: نەخشاندنی یەکگرتووی OIDی اسکالەر و OIDی ئارایە؛ ڕاستەوخۆ `anydb_pg_err::OidMap` و `SqlType` دووبارە بەکاربهێنن و هیچ خشتەیەکی دووبارەی OIDی ئارایە بەڕێوە نابرێت؛ `typlen` جۆرە پانی-جێگیرەکان دەپۆشێت، `cstring` بریتییە لە `-2`، `vector` پانی گۆڕاوە.
- `DynamicOidMap`: بە پشتبەستن بە `Type ('Y')` لە ڕەوتی کۆپیکردندا، OIDە دینامیکییەکانی لای بڵاوکەرەوە فێر دەبێت و بە OID یان ناوی جۆر، بە شێوەی دوولایەنە `i8`، `u8`، `u16`، `u32`، `u64`، `i128`، `u128` و `vector` دەدۆزێتەوە.
- `encode_datum_text`، `encode_datum_binary`: ژمارە تەواوەکان بە `itoa` و ژمارە خاڵ‌لێوانەکان بە `zmij` ڕاستەوخۆ دەنووسرێنەوە بۆ بافەری دەرچوون.
- `encode_datum_typed`: بەپێی جۆری ستوون، پێشگرە دەقییەکانی `inet` و `cidr` و ئاڵای باینری `is_cidr` جیا دەکاتەوە؛ بۆ دەقی `timestamptz`یش ئۆفرستی `+00` زیاد دەکات.
- `DecodeBuf`: کۆدشکاندنەوەی دەقی و باینری؛ دەق و زنجیرەی بایت قەرز لە داهاتن دەگرن، بەڵام `numeric`، `bytea`ی کۆدکراو، `vector` و باینری `varbit` قەرز لە بافەری ناوخۆیی دەگرن.
- `bool`، هەموو پانییەکانی ژمارە تەواو، `float4`/`float8`، `text`، `bytea`، `uuid`، `timestamp`، `timestamptz`، `date`، `time`، `timetz`، `interval`، `vector`، `jsonb`، `pg_lsn`، `bit`/`varbit`، `inet`/`cidr` و `numeric` دەپۆشێت.
- `pg_lsn` بە `Uint8` کۆدشکێنرێتەوە و دەقی `varbit` بە `Text` کۆدشکێنرێتەوە؛ هەردووکیان لە `Datum`دا هیچ جۆرێکی سەربەخۆیان نییە.
- `infinity`ی `timestamp` و ئارایە فرەڕەهەندەکان لە مەودای نوێنەرایەتیی `Datum`دا نین و هەڵەی `Unsupported` دەگەڕێنەوە.
- `encode_array_text`، `decode_array_text`، `encode_array_binary`، `decode_array_binary`: فۆرماتی دەقی و باینری ئارایەی یەک‌ڕەهەند؛ هەر توخمێک بەپێی جۆری ڕاگەیەنراو کۆد دەکرێت.
- `encode_record_binary`، `decode_record_binary`: زنجیرەی مەیدانی باینری `record`ی پێکەوە-پێکهاتاوی نادیار (OID 2249)؛ باری مەیدانەکان بە جۆری خۆیان وەک خۆی دەمێنێتەوە و دەتوانێت ئارایەی وەک `text[]` ناوچین بکات.
- `encode_record_array_binary`، `decode_record_array_binary`: هاتوچۆی باینری ئارایەی `_record` (OID 2287)؛ سەری ئارایە و درێژی هەر توخمێک بە شێوەی یەکگرتوو لەلایەن پێکهاتەی پانی-جێگیرەوە شیکردنەوە دەکرێت.
- `ArrayHead`، `ArrayDimHead`، `RecordHead`، `RecordFieldHead`: پێکهاتە پانی-جێگیرەکانی `zerocopy` کە `I32`/`U32`ی مێگەندە بەکاربهێنن؛ پێشگرەکانی ئارایە و تۆمارە پێکەوە-پێکهاتووەکان چیتر بە دەست و بەپێی ئۆفرستی بایتی دابەش ناکرێن.
- `RECORD_OID`، `RECORD_ARRAY_OID`، `UNKNOWN_OID`: نەگۆڕە ستانداردەکانی OID بۆ `record`، `_record` و `unknown`؛ پارامەتری `unknown` لە هەردوو فۆرماتی دەقی و باینریدا بەپێی دەق بەستەڵەک دەکرێت.

### SCRAM و MD5

- `ServerSecret`: شیکردنەوە، دروستکردن و دەرچوونی `SCRAM-SHA-256$<ژمارەی دووبارەکردنەوە>:<نمە>$<StoredKey>:<ServerKey>`.
- کڕیار و سێرڤەر پێش PBKDF2، وشەی نهێنی بە SASLprep (RFC 4013) دەخەنە سەر؛ ئەگەر نەزمکردن بەسن نەبێت، دەگەڕێنەوە بۆ بایتە ڕەسەنەکان، هاوتای PostgreSQL.
- `ServerExchange`: پێکدادانی سێ‌هەنگاویی سێرڤەر؛ `client_first` وەڵامی `server-first-message` دەگەڕێنێتەوە و `client_final` سەلماندنەکە پشتڕاست دەکاتەوە و `server-final-message` دەگەڕێنێتەوە.
- `ClientExchange`: پێکدادانی کڕیار؛ `first`، `final_message`، `verify_server_final`.
- `md5_password`: وەڵامی کۆنی PostgreSQL بە شێوەی `md5(md5(password || user) || salt)` دروست دەکات.

### کۆپیی لۆجیکی

- `ReplMsg`: لە ڕەوتی `CopyBoth`دا `XLogData` (`'w'`)، `PrimaryKeepalive` (`'k'`)، `StandbyStatusUpdate` (`'r'`) و `HotStandbyFeedback` (`'h'`)؛ لە کاتی کۆدکردندا نیشانەی دەرەکی `CopyData` لەگەڵ نایەنێت و `parse`یش تەنها باریان وەردەگرێت.
- `PgOutputMsg`: `Begin`، `Commit`، `Origin`، `Message ('M')`، `Type`، `Relation`، `Insert`، `Update`، `Delete`، `Truncate`، هەروەها مامەڵەی ڕەوتی وەشانی v2، `BeginPrepare ('b')`ی وەشانی v3 و پرۆسەی دوو-قۆناغی و `StreamAbort`ی فراوانکراوی وەشانی v4؛ پێکهاتەی `Prepare` و `StreamPrepare` یەکسانە و هەردووکیان بە `flag` دەست پێ دەکەن. لە وەشانی v2ەوە، مامەڵەی ڕەوتی دوای بایتەکانی نیشانەی `Message`/`Type`/`Relation` ڕاستەوخۆ `xid` دەهێنێت و `parse_in_stream`یش دابین دەکات.
- `PgOutputVersion`: لە `V1` تا `V4`؛ `StreamAbort` لە v2/v3 تەنها `xid` و `subxid`ی هەیە، بەڵام v4 `abort_lsn` و `abort_time`یش زیاد دەکات؛ کۆدکردن و کۆدشکاندنەوە بە تەواوی بەپێی وەشان پێکهاتەکە هەڵدەبژێرێت.
- `TupleData`، `TupleValue`، `OldTuple`: بەکارهێنانی فریمە باایتەکان بە «نۆ-کۆپی» بۆ چوار جۆری بەهای ستوونی `'n'`، `'u'`، `'t'`، `'b'`.
- `PgLsn`: پیشاندان و شیکردنەوەی `X/YYYYYYYY` بە بنەما-١٦؛ `PG_EPOCH_UNIX_MICRO` و `PG_EPOCH_UNIX_DAY` لادانی سەردەمی 2000-01-01 دەدەن.
