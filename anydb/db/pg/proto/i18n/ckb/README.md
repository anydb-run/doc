# anydb_pg_proto

کۆدەر و دیکۆدەری پرۆتۆکۆلی ڕەیەنی PostgreSQL v3 کە بە Rust خاوووە دروستکراوە: پشتگیری پەیامی پێشەوە و دوایین، دەستڕێژکردنی دووئاراستەیی SCRAM-SHA-256، فۆرماتی دەقی و دووانەری کە هاوکاری لەگەڵ `anydb_base::Datum` دەکەن، و کۆدەر/دیکۆدەری `CopyBoth` و `pgoutput` v1–v4 بۆ کۆپیاکردنی لۆژیک.

هیچ پەیوەندییەکی ڕەنتتایمەی ئاسینکروونی نییە، خاوەنداریی سۆکێت ناکات. پەیامەکان بەتور چەمکی باژنکراو ڕەفتار دەکەن؛ کۆدینکردن نووسین دەکاتە `WireBuf` کە لایەن پێڵاوکەر جێبەجێکراوە، قاتەنی نەتەوە دەتوانێت ڕاستەوخۆ نووسین بکاتە ناو بۆفەرەی ناردنی پوولکراو و لەو شوێنە خۆی دوگمەی درێژی چواردووانەیەکی نووسینەوە. فرەی کردن و یەکگرتن لەلایەن قاتەنی نەتەوە بەڕێوەدەچێت؛ ئەم crate تەنها ژمارەی باژن و ژمارەی پارامێتری هەر فرەیەک دەپشکنێت.

بۆ پرسیاری فراوانتر، OID پارامێتری `Parse`، ئەژمارەی پارامێتری `Bind` و کۆدی فۆرمات بە شێوەی ناوین هەڵدەگیرێن (8 پارامێتر، 2 کۆدی فۆرمات)؛ ئەم لیستانە بۆ هەر پەیامەکە ئامادەکردنی هێپ ناکەون. تەنها کاتێک لە کەمێتی ناوین زووتر دەپەڕێنەوە ئامادەکردنی هێپ ڕادەخرێت.

قۆناغی دەستپێکەری v3.0 هەتا v3.2 پشتگیری دەکات: درێژی کلیل لە `CancelRequest` و `BackendKeyData` لە درێژی ڕاستەوخۆ ڕادەچێت، v3.2 دەتوانێت کلیل لە 4 هەتا 256 باژن هەڵبگرێت. `PG19_PARAMETER_STATUS` لیستی پارامێترە ئاسایەکانی دیاری دەکات کە سیسەم دەبێت دوای تەواوبوونی دەستپێکەری PG 19 ڕاپۆرت بکات.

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
  // پارامێترەکانی دەستپێکەر باژنکراو لە builder وەرگیراوەن؛ تا کۆتایی کۆدینکردن دەبێت لەدەست نەدرێن
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query و Sync دوو پەیامی لوتەن لوتەنن؛ ڕووناسەبەری لە هەمان چەمکی باژن بە ئاراستەیی وەردەگرێت
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // ژمارە فرەیەکان فۆرماتی دووانەری گەورە-لەسەرەوە و OID خاوەن بەکار دەهێنن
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

بۆ نموونەی تەواو، `examples/wire_round_trip.rs` بزانە.

ئەنجامی دیکۆدین باژنکراو لە باژنەکانی پێدراو وەردەگرێت، بۆیە پێش ڕووناسینەوەی داهاتوو پەیامی پێشوو دەبێت لەدەست بدرێت.

### ناسنامە

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // لە ژینگەی بەرهەمھێناندا، ڕوونی کەن لە pg_authid وەردەگرێت
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // نۆنسی خاوەن گەڕانەوە ڕادەچێت؛ سیسەم دەتوانێت بگۆڕێت بۆ ServerExchange::random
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

بۆ نموونەی تەواو، `examples/scram_handshake.rs` بزانە.

## API

### دەستپێکردن و ڕووکاری پێشەوە

- `FeStartupPacket`: `StartupMessage`، `SSLRequest`، `GSSENCRequest`، `CancelRequest`؛ `secret` لەناو `CancelRequest` چەمکی باژنکراوە، درێژی لە 4 هەتا 256 باژن سنووردارە. پارامێترەکانی دەستپێکەر دەربڕدەری `user`، `database`، `options` و `application_name` پیشان دەدەن.
- `PROTOCOL_VERSION_3`، `PROTOCOL_VERSION_3_2`: ژمارەی فەهرەستەی پرۆتۆکۆل؛ `SslRequest { direct }` پەیوەندی ڕاستەوخۆی TLS نیشانە دەکات، یەکەم باژنکەی TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: پارامەترەکانی گفتوگۆی دەستپێکردنی PG 19.
- `StartupParamBuilder`: لیستکردنەوەی جووتە `name\0value`؛ `StartupParam` چەمکی باژنی ڕووناسەبەری خۆی دەبەشێت.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: دیاری دەکات `p` بەشایشتەی هاوبەش وەک وشەی ڕوودەر/MD5 ڕادەچێت یان وەڵامی SASL.

### بەک-ئێند

- `BeMessage`: هەموو `Authentication*`، `ParameterStatus`، `BackendKeyData`، `ReadyForQuery`، `RowDescription`، `DataRow`، `CommandComplete`، `ParseComplete`، `BindComplete`، `CloseComplete`، `NoData`، `ParameterDescription`، `EmptyQueryResponse`، `NegotiateProtocolVersion`، `ErrorResponse`، `NoticeResponse`، `NotificationResponse`، `CopyInResponse`، `CopyOutResponse`، `CopyBothResponse`، `CopyData`، `CopyDone`، `CopyFail` لەخۆدەگرێت.
- `ErrorResponse`: دوگمەی تەواوی `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE پێنج باژنەیی؛ بارودۆخە ئاسایەکان بە شێوەی ثابتی پەیوەست پیشان دەکرێن؛ لەناویدا کۆتایی کردنی کردار `25P04`، کۆتایی کردنی کرداری سەربەخۆ `25P03`، قەرەبووی نییە `55P03`، کۆتایی کردنی کۆگای سەربەخۆ لەناو کردار `57P05`، شکستی کردار `25P02`، قەرەبووی مردوو `40P01`، و کرداری قەرەبوو لەناو کرداری چالاک `25001`.
- `FieldDescription`: ناوی ستوون، OID تەبل، ژمارەی تایبەتمەندی، OID جۆر، پانی، شێوەکەری جۆر و فۆرمات؛ `new_array` ستوونەکی ئامێری یەک‌ڕەهەند دروستدەکات، کاتێک جۆری ئەنچکە هیچ OID ئامێرەکی نییە `None` دەگەڕێتەوە.

### کۆدکردن و سنوورەکان

- `WireBuf`: ڕووناسی ئامانجی کۆدینکردن؛ `Vec<u8>` جێبەجێکری بنەڕەتییە؛ قاتەنی نەتەوە دەتوانێت ئەم ڕووناسییە بۆ بۆفەرەی ناردنی پوولکراو جێبەجێ بکات و پەیامەکان ڕاستەوخۆ نووسین بکاتە ناو بۆفەر.
- `MAX_FRAME_LEN`: سنووری بنەڕەتیی هەر فرە 64 MiB؛ درێژی ڕادەچوو لەم سنوورە ردەدەدرێت.
- `MAX_UNAUTH_FRAME_LEN`: سنووری هەر فرە پێش تەواوبوونی ناسنامەگرتن 16 KiB، بۆ ئەوەی پەیوەندییە نامناسنراوەکان بەکارهێنانی بۆفەرە مەزەندە نەکەن.
- `MAX_PARAM_COUNT`، `MAX_FIELD_COUNT`، `MAX_ARRAY_LEN`: سنووری ژمارەی پارامێتر، ژمارەی ستوونەکانی ئەنجام و ژمارەی ئەنچکەکانی ئامێر.
- `MAX_SASL_METHOD`: سنووری ژمارەی مەکانیزمی SASL ڕادەچوو لە هەر داواکاری ناسنامەگرتنی تادایکدا.
- `MAX_STARTUP_PACKET_LEN`: مەزەندەی گەورەیی پاکێتی دەستپێکەر، لەگەڵ 10000 باژنی PostgreSQL دەگونجێت.

### OIDەکانی جۆر و Datum

- `array_oid`، `element_oid`، `is_array_oid`، `type_len`: نەخشەی بنەنی لەنێوان OID جۆری وایا و ئامێری، ڕاستەوخۆ `anydb_pg_err::OidMap` و `SqlType` بەکاری دەهێنێت، پێویستی بە تەبلی تەواوکردنی ئامێر نییە؛ `typlen` جۆرە درێژی خاوەنەکانی لەبەر گرتووە، `cstring` بۆ `-2`، `vector` بۆ درێژی گۆڕاوە.
- `DynamicOidMap`：بەپێی `Type ('Y')` لە ڕەوتی کۆپیکردنەوە، OIDە دینامیکییەکان لە بڵاوکەرەوە فێر دەبێت؛ پشتگیری لە `i8`، `u8`، `u16`، `u32`، `u64`، `i128`، `u128` و `vector` دەکات بۆ دوگەڕانی دوولایەنە بەپێی OID یان ناوی جۆر.
- `encode_datum_text`، `encode_datum_binary`：ژمارە تەواوەکان بە `itoa` و ژمارە خاڵ‌جووڵاوەکان بە `zmij` ڕاستەوخۆ دەنووسرێنەوە بۆ بافەری دەرچوون.
- `encode_datum_typed`：بەپێی جۆری ستوون، پێشگرە دەقییەکانی `inet` و `cidr` و هێمای `is_cidr`ی باینری جیا دەکاتەوە؛ بۆ دەقی `timestamptz`یش ئۆفرێتی `+00` زیاد دەکات.
- `DecodeBuf`：کۆدشکێنی دەقی و باینری؛ دەق و زنجیرەی بایت لە هاتنەوە وەرگیراون، بەڵام `numeric`، `bytea`ی کۆدکراو، `vector` و `varbit`ی باینری لە بافەری ناوخۆیی وەرگیراون.
- دەگرێتەوە `bool`، هەموو پانییەکانی ژمارە تەواو، `float4`/`float8`، `text`، `bytea`، `uuid`، `timestamp`، `timestamptz`، `date`، `time`، `timetz`، `interval`، `vector`، `jsonb`، `pg_lsn`، `bit`/`varbit`، `inet`/`cidr` و `numeric`.
- `pg_lsn` وەک `Uint8` کۆدشکێن دەکرێت و دەقی `varbit` وەک `Text` کۆدشکێن دەکرێت؛ هەردووکیان لە `Datum`دا هیچ جۆرە تایبەتێکیان نییە.
- `infinity`ی `timestamp` و ئارایە فرەڕەهەندەکان لە سنووری دەربڕینی `Datum` تێپەڕیوون؛ هەڵەی `Unsupported` دەگەڕێندرێتەوە.
- `encode_array_text`، `decode_array_text`، `encode_array_binary`، `decode_array_binary`：شێوەی دەقی و باینریی ئارایەی یەک‌ڕەهەند؛ هەر توخمێک بەپێی جۆری ڕاگەیەنراوی خۆی کۆد دەکرێت.
- `encode_record_binary`، `decode_record_binary`：زنجیرەی مەیدانە باینرییەکانی جۆری تێکەڵی بێ‌ناوی `record` (OID 2249)؛ بارگەی هەر مەیدانێک بەپێی جۆری خۆی بە شێوەی ڕەسەن دەمێنێتەوە و ئارایە وەک `text[]` دەتوانرێت تێکدا بنێردرێت.
- `encode_record_array_binary`، `decode_record_array_binary`：هاتوچۆی باینریی ئارایەی `_record` (OID 2287)؛ سەری ئارایە و درێژیی هەر توخمێک بە پێکهاتەیەکی قەبارەجێگیر یەکسان شیکاری دەکرێن.
- `ArrayHead`، `ArrayDimHead`، `RecordHead`، `RecordFieldHead`：پێکهاتەی قەبارەجێگیری `zerocopy` کە `I32`/`U32`ی مێگای ئەند بەکاردەهێنن؛ پێشگرەکانی ئارایە و تۆمارە تێکەڵەکان چیتر بە لادانی بایت بە دەستی کورت ناکرێنەوە.
- `RECORD_OID`، `RECORD_ARRAY_OID`، `UNKNOWN_OID`：نەگۆڕە ستانداردەکانی OID بۆ `record`، `_record` و `unknown`؛ پارامەتری `unknown` لە هەردوو شێوەی دەقی و باینریدا بە دەق بەستراوەتەوە.

### SCRAM و MD5

- `ServerSecret`：`SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` شیکاری، دروستکردن و دەرچوون دەکات.
- پێش جێبەجێکردنی PBKDF2، هەم کڕیار و هەم لایەنی خزمەتگوزار شیکردنەوەی SASLprep (RFC 4013) لەسەر وشەی نهێنی جێبەجێ دەکەن؛ ئەگەر ڕێکخستنەکە نەکرێت، دەگەڕێنەوە بۆ بایتە ڕەسەنەکان، هاوشێوەی ڕەفتاری PostgreSQL.
- `ServerExchange`：پێکدادانی سێ‌هەنگاوی لایەنی خزمەتگوزار؛ `client_first` وەڵامی `server-first-message` دەگەڕێنێتەوە و `client_final` سەلماندنەکە پشتڕاست دەکاتەوە و `server-final-message` دەگەڕێنێتەوە.
- `ClientExchange`: ڕێوڕەسمی لای کڵایەنت؛ `first`، `final_message`، `verify_server_final`.
- `md5_password`：وەڵامی کۆنی PostgreSQL بە شێوەی `md5(md5(password || user) || salt)` دروست دەکات.

### هەڵگەی لۆژیک

- `ReplMsg`：لە ڕەوتی `CopyBoth`دا `XLogData` (بە `'w'`)، `PrimaryKeepalive` (بە `'k'`)، `StandbyStatusUpdate` (بە `'r'`) و `HotStandbyFeedback` (بە `'h'`)؛ لە کاتی کۆدکردن نیشانەی دەرەکی `CopyData` پشتگوێ دەخرێت و `parse`یش هەمان بارگە قبوڵ دەکات.
- `PgOutputMsg`：`Begin`، `Commit`، `Origin`، `Message ('M')`، `Type`، `Relation`، `Insert`، `Update`، `Delete`، `Truncate`، هەروەها مامەڵەی ڕەوتی v2، `BeginPrepare ('b')` و پێشکەشکردنی دوو-قۆناغی v3 و `StreamAbort`ی فراوانکراوی v4؛ `Prepare` و `StreamPrepare` هەمان ڕێکخستن بەکاردەهێنن و هەردووکیان بە `flag` دەست پێ دەکەن. لە v2ەوە، مامەڵەی ڕەوتی `xid` ڕاست دوای بایتە نیشانەکانی `Message`/`Type`/`Relation` دابنێت و `parse_in_stream`یش دابین دەکات.
- `PgOutputVersion`：لە `V1` تا `V4`؛ `StreamAbort` لە v2/v3 تەنها `xid` و `subxid` هەڵدەگرێت، v4 `abort_lsn` و `abort_time`ی زیاد کردووە؛ کۆدکردن و کۆدشکێن بە تەواوی بەپێی وەشان ڕێکخستنەکە هەڵدەبژێرن.
- `TupleData`، `TupleValue`، `OldTuple`：بایتەکانی چوارچێوە بۆ چوار جۆری بەهای ستوونی `'n'`، `'u'`، `'t'` و `'b'` بە شێوەی بێ‌کۆپی وەرگیراون.
- `PgLsn`：نمایش و شیکاریی شەش‌نیشانیی `X/YYYYYYYY`؛ `PG_EPOCH_UNIX_MICRO` و `PG_EPOCH_UNIX_DAY` ئۆفرێتی بەرامبەر سەردەمی 2000-01-01 دابین دەکەن.
