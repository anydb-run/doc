# anydb_pg_proto

کۆدی خاوینی ڕاست بۆ ڕۆپۆڵی تەلەی PostgreSQL v3: پەیامەکانی فرۆنت-ئێند و بێک-ئێند، دەستەبەردەمی ڕووبەرڕووی SCRAM-SHA-256، فۆرماتەکانی دەقی و باینەری کە لەگەڵ `anydb_base::Datum` کار دەکەن، و کۆدەکانی `CopyBoth` و `pgoutput` v1–v4 بۆ ڕەپلکاشی لۆجیکی.

بەستەری ڕانتایمە ئەسنکڕۆن نییە، خاوەنداریەتیی سۆکێت نییە. نامەکان بە ڕاستی لە بەیتەکانی وەرگیراوە بەرزی دەکەن؛ کۆدنسین بە `WireBuf`ی جێبەجێکردیی ڕاوێژکار دەنووسێت، کە کارلایەتی تۆڕ دەتوانێت بە ڕاستی لە بووفەرەکانی ناردنی کۆکراو بنووسێت و درێژی چواربەیتەکە لە شوێنەکەدا دووبارە پڕ بکاتەوە. فرەمینگ و یەکگرتنەوە لەلایەن کارلایەتی تۆڕ دەکۆژێنرێنەوە؛ ئەم کرێتە تەنها ژمارەی بەیتەکانی هەر چوارچێوەیەک و ژمارەی پارامەترەکان دەستەڵەق دەکات.

بۆ گەڕانەوە سەرەکییەکان، OID ی پارامەتری `Parse`، بەهای پارامەتری `Bind`، و کۆدەکانی فۆرمات بە شێوەی ئۆنڵاین پاشەکەوت دەکرێن تا قەبارە جێگرتووەکان (8 پارامەتر، 2 کۆدی فۆرمات)؛ هەرگیز جێگیرکردنی هێپ بۆ هەر نامەیەک بۆ ئەم لیستەنانا وەردەگیرێت. جێگیرکردنی هێپ تەنها کاتێک جێی گەورەی ئۆنڵاین تێپەڕێت دەست پێدەکات.

قۆناغی دەستپێککردن لە v3.0 تا v3.2 پشتگیری دەکات: درێژی کلیدی بۆ `CancelRequest` و `BackendKeyData` لە درێژی سەر تۆڕەکە دەشکێردرێتەوە، و v3.2 دەتوانێت کلیدەکانی 4 تا 256 بەیت بگەڕێنێت. `PG19_PARAMETER_STATUS` لیستی پارامەترە کەلەوانەکانی دێت کە سێرڤەر پێویستە دوای تەواوبوونی دەستپێکردنی PG 19 ڕاپۆرت بکات.

## بەکارهێنان

### نامەکان و چوارچێوەکان

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // پارامەترەکانی دەستپێککردن لە بیندەرەوە بەرزی دەکەن؛ دەبێت بگونجێن بێت تا کۆدنسین تەواو بێت
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query و Sync دوو نامەی لادەوری یەکدیەن؛ پاکسەر بە ڕیز لە هەمان پارچەی بەیتەکە دەخەڵێنێتەوە
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // ژمارە گەورەییەکان OID ی چەکی و فۆرماتی دووربەند بگ-ئێندیان بەکار دەهێنن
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

بۆ نموونەیەکی تەواو، سەرەڕای `examples/wire_round_trip.rs` ببینە.

ئەنجامە دیکۆدکراوەکان لە بایتەکانی ناوەوە دەستنکەن، بۆیە پێش پارسیکردنی داهاتوو دەبێت هەڵمەتی پێشوو بخرێتە لا.

### ناسنامە

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // لە پرۆدەکشن، وەریفایەر لە pg_authid دێت
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // نۆنسیسێکی جێگیر ئەنجامەکان دیارە دەکات؛ سێرڤەرەکان دەکرێن بۆ ServerExchange::random بسڕێنەوە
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

بۆ نموونەیەکی تەواو، سەرەڕای `examples/scram_handshake.rs` ببینە.

## API

### دەستپێکردن و ڕووکاری پێشەوە

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; ئەو `secret` یە لە `CancelRequest` دەرکەوتووەکێکە (slice) کە درێژییەکەی لە 4 بۆ 256 بایت سنووردارە. پارامەترەکانی دەستپێکردن `user`, `database`, `options`, و `application_name` وەک ڕاستەوخۆگە پیشاندەدەن.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: ژمارەکانی دەرهێڵی پرۆتۆکۆل؛ `SslRequest { direct }` بەڵگەیەکی بۆ پەیوەندیی TLS ڕاستەوخۆیە کە یەکەم بایتەکەی TLS ClientHelloیە.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: پارامەترەکانی گفتوگۆی دەستپێکردنی PG 19.
- `StartupParamBuilder`: جوتە پارامەترەکانی `name\0value` دەکاتە یەک؛ `StartupParam` لە ئیتەراتۆری بایتەکانی دەستنکێت دەکات.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: دیاری دەکات ئەو `p` ی هەملاو وەک پەسوردی ئاسایی/MD5 یان وەڵامی SASL پارسی دەکرێت.

### بەک-ئێند

- `BeMessage`: هەموو `Authentication*`، `ParameterStatus`، `BackendKeyData`، `ReadyForQuery`، `RowDescription`، `DataRow`، `CommandComplete`، `ParseComplete`، `BindComplete`، `CloseComplete`، `NoData`، `ParameterDescription`، `EmptyQueryResponse`، `NegotiateProtocolVersion`، `ErrorResponse`، `NoticeResponse`، `NotificationResponse`، `CopyInResponse`، `CopyOutResponse`، `CopyBothResponse`، `CopyData`، `CopyDone`، `CopyFail`.
- `ErrorResponse`: هەموو فیلدەکانی `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATEی پێنج‌بایتی؛ حاڵەتە باوەکان وەک نەگۆڕی پەیوەست بەردەستن؛ لەوانە بەسەرچوونی کاتی مامەڵە `25P04`، بەسەرچوونی کاتی بێ‌چالاکی لە مامەڵەدا `25P03`، قوفڵ بەردەست نییە `55P03`، بەسەرچوونی کاتی دانیشتنی بێ‌چالاک `57P05`، مامەڵەی سەرنەکەوتوو `25P02`، قوفڵی مردوو `40P01`، و ڕێگەنەپێدراوی کردار لە مامەڵەیەکی چالاکدا `25001`.
- `FieldDescription`: ناوی ستوون، OIDی خشتە، ژمارەی تایبەتمەندی، OIDی جۆر، پانی، دەستکاریکەری جۆر، و فۆرمات؛ `new_array` ستوونێکی ئارایەی یەک‌ڕەهەندی دروست دەکات و کاتێک جۆری توخمەکان OIDی ئارایەی نییە `None` دەگەڕێنێتەوە.

### کۆدکردن و سنوورەکان

- `WireBuf`: ڕووکاری ئامانجی کۆدکردن؛ `Vec<u8>` جێبەجێکاریی بنەڕەتییە؛ چینەی تۆڕ دەتوانێت ئەمە بۆ بافەرە کۆمەڵکراوەکانی ناردن جێبەجێ بکات تا پەیامەکان ڕاستەوخۆ بۆ ناو بافەرەکە بنووسێت.
- `MAX_FRAME_LEN`: سنووری بنەڕەتی هەر فریمێک 64 MiBە؛ درێژییەکی ڕاگەیەنراو کە لەم سنوورە زیاتر بێت ڕەت دەکرێتەوە.
- `MAX_UNAUTH_FRAME_LEN`: سنووری هەر فریمێک پێش تەواوبوونی پشتڕاستکردنەوە 16 KiBە، بۆ ڕێگریکردن لە پەیوەندییە پشتڕاستنەکراوەکان لە فراوانکردنی بەکارهێنانی بافەر.
- `MAX_PARAM_COUNT`، `MAX_FIELD_COUNT`، `MAX_ARRAY_LEN`: سنووری سەرەوەی ژمارەی پارامەتەر، ژمارەی ستوونی ئەنجام، و ژمارەی توخمی ئارایە.
- `MAX_SASL_METHOD`: سنووری سەرەوەی ژمارەی میکانیزمەکانی SASL کە لە داواکارییەکی تاکەی پشتڕاستکردنەوەدا ڕادەگەیەنرێن.
- `MAX_STARTUP_PACKET_LEN`: زۆرترین قەبارەی پاکێتی دەستپێکردن، هاوتای 10000 بایتی PostgreSQL.

### OIDەکانی جۆر و Datum

- `array_oid`، `element_oid`، `is_array_oid`، `type_len`: نەخشەکردنی یەکگرتوو لەنێوان OIDەکانی سکالەر و ئارایە، کە ڕاستەوخۆ `anydb_pg_err::OidMap` و `SqlType` دووبارە بەکاردەهێنێتەوە بێ پاراستنی خشتەیەکی لێکدراوی OIDی ئارایە؛ `typlen` جۆرە پانی‌جێگیرەکان دەگرێتەوە، `cstring` بریتییە لە `-2`، و `vector` درێژییەکەی گۆڕاوە.
- `DynamicOidMap`: بە پشتبەستن بە `Type ('Y')` لە ڕەوتی دووبارەکردنەوە، OIDە داینامیکییەکان لە بڵاوکەرەوەوە فێر دەبێت؛ پشتگیری گەڕانی دووئاڕاستە بە OID یان ناوی جۆر بۆ `i8`، `u8`، `u16`، `u32`، `u64`، `i128`، `u128`، و `vector` دەکات.
- `encode_datum_text`, `encode_datum_binary`: ژمارە تەواوەکان بە `itoa` و ژمارە دەییمییەکان بە `zmij` ڕاستەوخۆ بۆ بافەری دەرکردن نووسراون.
- `encode_datum_typed`: ڕووی دەستپێکی نوسین و ئاماژەی `is_cidr`ی بایناری لەنێوان `inet` و `cidr` بەپێی جۆری ستوون جیاکراوەتەوە؛ جێی `+00` بۆ نوسینی `timestamptz` زیاد دەکرێت.
- `DecodeBuf`: پەڕینی نوسین و بایناری؛ زنجیرەکانی نوسین و بایت لە داخراو لێ دەگرن، بەڵام `numeric`، `bytea`ی ڕاگیراو، `vector`، و `varbit`ی بایناری لە بافەری ناوەوە لێ دەگرن.
- ناوی `bool`، هەموو قەبارە ژمارە تەواوەکان، `float4`/`float8`، `text`، `bytea`، `uuid`، `timestamp`، `timestamptz`، `date`، `time`، `timetz`، `interval`، `vector`، `jsonb`، `pg_lsn`، `bit`/`varbit`، `inet`/`cidr`، و `numeric` دەکات.
- `pg_lsn` بۆ `Uint8` پەڕێنراوێتەوە و نوسینی `varbit` بۆ `Text` پەڕێنراوێتەوە؛ هیچیان شێوەیەکی تایبەتی لە `Datum` نییە.
- `infinity` بۆ `timestamp` و چرایەچەند-ڕەهەندییەکان لە چوارچێوەی بیانیکردنی `Datum` دەرەن؛ هەڵەی `Unsupported` دەگەڕێتەوە.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: فۆرماتی نوسین و بایناری بۆ چرایە یەک-ڕەهەندییەکان، کوێدانی هەر ئەناسیەک بەپێی جۆری ڕادەخراو.
- `encode_record_binary`, `decode_record_binary`: زنجیرەی دوامە باینارییەکان بۆ `record`ی یەکگرتوو بێ ناو (OID 2249)؛ بارگەی دوامەکان بەپێی جۆرە جیاجیاکانی خۆی دەمێنێنەوە، و چرایەکان وەک `text[]` دەکرێت ناوێکتر بن.
- `encode_record_array_binary`, `decode_record_array_binary`: گەڕانەوەی بایناری بۆ چرای `_record` (OID 2287)؛ سەرپێوی چرای و قەبارەی هەر ئەناسیەک بە شێوەیەکی یەکدەست بە ڕێکخراوێکی قەبارەیەکی دیاریکراو پەڕێنراون.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: ڕێکخراویەکانی قەبارەیەکی دیاریکراوی `zerocopy` بە `I32`/`U32`ی گەورە-کۆتایی؛ سەرپێوەکانی چرای و ڕیکۆدی یەکگرتوو لەمەوەوە بە دەستی بە جێی بایت ناخرکیونەت.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: کۆنستانتە ستانداردەکانی OID بۆ `record`، `_record`، و `unknown`؛ پارامەتەرەکانی `unknown` لە هەردو فۆرماتی نوسین و بایناری وەک نوسین دەبەستێرنەوە.

### SCRAM و MD5

- `ServerSecret`: پەڕین، دروستکردن، و دەرکردنی `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- هەردوو کڵایەنت و سێرڤەر ساسلپریپ (RFC 4013) بۆ وشەی نهێنی پێش PBKDF2 بەکاردهێنن؛ ئەگەر نۆرمالکردن لەسەر مەرجبوو نەبێت، بۆ بایتە خاوێکان بگەڕێنەوە، بگونجاندن لەگەڵ PostgreSQL.
- `ServerExchange`: ڕێوڕەسمی سێ-هەنگاوی لای سێرڤەر؛ `client_first` ڕوویدەدات `server-first-message`، و `client_final` باسوردەکە پشکنێت و `server-final-message` ڕوویدات.
- `ClientExchange`: ڕێوڕەسمی لای کڵایەنت؛ `first`، `final_message`، `verify_server_final`.
- `md5_password`: وەڵامی ڕەسەنی PostgreSQL-ی کۆن `md5(md5(password || user) || salt)` دروست دەکات.

### هەڵگەی لۆژیک

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), و `HotStandbyFeedback` (`'h'`) لەسەر جەریانی `CopyBoth`؛ کۆدکردن نیشانەی دەرەوەی `CopyData`-ی لەدەست دەدات، و `parse` هەروەک ئەوە ناوەڕۆکەکەی دەگرێتەوە.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, هەروەها مامۆڵەکارییە جەریانییەکانی v2, `BeginPrepare ('b')`/دوانە-فازەکانی v3, و `StreamAbort`-ی v4-گەشەپێدراو؛ `Prepare` و `StreamPrepare` هەمان ڕیزۆڕەکیان هەیە، هەردوویان لە `flag` دەستپێدەکەن. لە v2 بەدواوە، مامۆڵەکارییە جەریانییەکان `xid`-یان ڕاستەوخۆ دوای بەیتەی نیشانەی `Message`/`Type`/`Relation` دابنێن، و `parse_in_stream` بۆ ئەم مەبەستە بەردەستە.
- `PgOutputVersion`: لە `V1` تا `V4`؛ `StreamAbort` لە v2/v3 تەنها `xid` و `subxid`-ی بۆ خۆی هەڵدەگرێت، v4 `abort_lsn` و `abort_time`-ی زیاد دەکات؛ کۆدکردن و دیکۆدکردن بە فەرمی ڕیزۆڕەکییەکانیان بەپێی وەشان دیاری دەکەن.
- `TupleData`, `TupleValue`, `OldTuple`: وەرگرتنی بەیتەکانی چوارچێکە بەبێ کۆپیکردن بۆ چوار جۆری ناوەڕۆکی ستوونی `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: پیشاندانی و شیکاریی هێکسەدەسیماڵی `X/YYYYYYYY`؛ `PG_EPOCH_UNIX_MICRO` و `PG_EPOCH_UNIX_DAY` دوورەوەیەکانیان لە ڕۆژی ڕەسەنی 2000-01-01 دابەش دەکەن.
