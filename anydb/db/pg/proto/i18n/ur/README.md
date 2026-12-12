# anydb_pg_proto

PostgreSQL v3 وائر پروٹوکول کے لیے خالص Rust کوڈر/ڈیکوڈر: فرنٹ اینڈ اور بیک اینڈ پیغامات، SCRAM-SHA-256 دو طرفہ ہینڈ شیک، `anydb_base::Datum` کے متن اور بائنری فارمیٹس، نیز منطقی نقل کے لیے درکار `CopyBoth` اور `pgoutput` v1–v4 کوڈنگ/ڈیکوڈنگ۔

اس میں کسی ایسنک رن ٹائم کی ضرورت نہیں اور یہ کوئی socket نہیں رکھتا۔ پیغامات وصول شدہ بائٹس کو براہِ راست باوروت کرتے ہیں؛ کوڈنگ کا آؤٹ پٹ کالر کے نفاذ کردہ `WireBuf` میں لکھا جاتا ہے، نیٹ ورک تہہ اسے براہِ راست پول شدہ ارسال بلاکس میں لکھ سکتی ہے اور اسی مقام پر چار بائٹس کی لمبائی واپس بھر سکتی ہے۔ تقسیم اور پیکیٹ چپکنے کا انتظام نیٹ ورک تہہ کرتی ہے؛ یہ crate صرف ہر فریم کے بائٹس کی تعداد اور پیرامیٹرز کی تعداد کی جانچ کرتا ہے۔

توسیقی کیری کے `Parse` پیرامیٹر OID، `Bind` پیرامیٹر اقدار اور فارمیٹ کوڈز عام پیمانے پر براہِ راست ان لائن محفوظ کیے جاتے ہیں (8 پیرامیٹرز، 2 فارمیٹ کوڈز)؛ ہر پیغام ان فہرستوں کے لیے الگ ہیپ میموری مختص نہیں کرتا، بلکہ ان لائن گنجائش سے تجاوز پر ہی ہیپ پر واپس جاتا ہے۔

ابتدائی مرحلے میں v3.0 سے v3.2 تک کی حمایت موجود ہے: `CancelRequest` اور `BackendKeyData` کی کلیدی لمبائی آن لائن درج شدہ لمبائی کے مطابق تحلیل کی جاتی ہے؛ v3.2 میں 4 سے 256 بائٹس تک کی کلید شامل کی جا سکتی ہے۔ `PG19_PARAMETER_STATUS` وہ معیاری پیرامیٹر بتاتا ہے جو PG 19 کے ابتدائی عمل مکمل ہونے کے بعد واپس بھیجنا چاہیے۔

## استعمال

### پیغامات اور فریم

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // ابتدائی پیرامیٹر builder کو باوروت کرتے ہیں؛ کوڈنگ مکمل ہونے تک انہیں زندہ رکھنا ضروری ہے
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // کیری اور Sync دو متصل پیغامات ہیں؛ پارسر انہیں بائٹس کے ایک ہی حصے سے یکے بعد دیگرے نکالتا ہے
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // توسیعی صحیح اعداد مستقل OID اور بڑے آخری بائٹ والے بائنری فارمیٹ کا استعمال کرتے ہیں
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

مکمل مثال `examples/wire_round_trip.rs` میں موجود ہے۔

ڈیکوڈنگ کا نتیجہ ان پٹ بائٹس کو باوروت کرتا ہے، اس لیے اگلی پارسنگ سے پہلے پچھلا پیغام خارج کرنا ضروری ہے۔

### تصدیق

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // حقیقی تعیناتی میں verifier، pg_authid سے حاصل کیا جاتا ہے
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // مستقل nonce دوبارہ تیار کرنے میں آسان بناتا ہے؛ سرور ServerExchange::random استعمال کر سکتا ہے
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

مکمل مثال `examples/scram_handshake.rs` میں موجود ہے۔

## انٹرفیس

### ابتدائی عمل اور فرنٹ اینڈ

- `FeStartupPacket`: `StartupMessage`، `SSLRequest`، `GSSENCRequest`، `CancelRequest`؛ `CancelRequest` کا `secret` باوروت شدہ سلائس ہے، لمبائی کی حد 4 سے 256 بائٹس ہے۔ ابتدائی پیرامیٹر `user`، `database`، `options` اور `application_name` تک رسائی فراہم کرتے ہیں۔
- `PROTOCOL_VERSION_3`، `PROTOCOL_VERSION_3_2`: پروٹوکول ورژن نمبر؛ `SslRequest { direct }` یہ نشان دہی کرتا ہے کہ پہلا بائٹ خود TLS ClientHello ہے، یعنی براہِ راست TLS کنکشن۔
- `PG19_PARAMETER_STATUS`، `SERVER_VERSION`، `SERVER_VERSION_NUM`، `CLIENT_ENCODING`، `DATE_STYLE`، `TIME_ZONE`: PG 19 کے ابتدائی مذاکرات کے پیرامیٹر۔
- `StartupParamBuilder`: `name\0value` پیرامیٹر جوڑے جوڑتا ہے؛ `StartupParam` اس کے بائٹس کو باوروت کرتے ہوئے انہیں تکرار کرتا ہے۔
- `FeMessage`: `Query`، `Parse`، `Bind`، `Describe`، `Execute`، `Close`، `Sync`، `Flush`، `Terminate`، `CopyData`، `CopyDone`، `CopyFail`، `PasswordMessage`، `SaslInitialResponse`، `SaslResponse`۔
- `AuthKind`: یہ طے کرتا ہے کہ مشترکہ `p` نشان کو واضح متن/MD5 پاس ورڈ یا SASL جواب کے طور پر تحلیل کیا جائے۔

### بیک اینڈ

- `BeMessage`: تمام `Authentication*`، `ParameterStatus`، `BackendKeyData`، `ReadyForQuery`، `RowDescription`، `DataRow`، `CommandComplete`، `ParseComplete`، `BindComplete`، `CloseComplete`، `NoData`، `ParameterDescription`، `EmptyQueryResponse`، `NegotiateProtocolVersion`، `ErrorResponse`، `NoticeResponse`، `NotificationResponse`، `CopyInResponse`، `CopyOutResponse`، `CopyBothResponse`، `CopyData`، `CopyDone`، `CopyFail`۔
- `ErrorResponse`: مکمل `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` فیلڈز۔
- `SqlState`: پانچ بائٹس کا SQLSTATE؛ عام حالات سے وابستہ مستقلات فراہم کیے گئے ہیں؛ ان میں لین دین کی مہلت ختم ہونا `25P04`، غیر سرگرم لین دین کی مہلت ختم ہونا `25P03`، قفل دستیاب نہ ہونا `55P03`، غیر سرگرم نشست کی مہلت ختم ہونا `57P05`، ناکام لین دین `25P02`، ڈیڈ لاک `40P01` اور فعال لین دین کے اندر غیر مجاز عمل `25001` شامل ہیں۔
- `FieldDescription`: کالم کا نام، جدول OID، خصوصیت نمبر، نوعیت OID، چوڑائی، نوعیت کی ترمیم اور فارمیٹ؛ `new_array` ایک جہتی صف کالم بناتا ہے، اور جب عنصر کی نوعیت کا کوئی صف OID موجود نہ ہو تو `None` واپس کرتا ہے۔

### کوڈنگ اور حدود

- `WireBuf`: کوڈنگ کا ہدف انٹرفیس؛ `Vec<u8>` اس کا ڈیفالٹ نفاذ ہے؛ نیٹ ورک تہہ اسے پول شدہ ارسال بلاکس کے لیے نفاذ کر سکتی ہے تاکہ پیغامات براہِ راست ارسال بلاکس میں لکھے جا سکیں۔
- `MAX_FRAME_LEN`: ڈیفالٹ طور پر ہر فریم کی زیادہ سے زیادہ حد 64 MiB ہے؛ اعلان کردہ لمبائی اس حد سے تجاوز کرے تو پیغام مسترد کر دیا جاتا ہے۔
- `MAX_UNAUTH_FRAME_LEN`: تصدیق مکمل ہونے سے پہلے ہر فریم کی زیادہ سے زیادہ حد 16 KiB ہے، تاکہ غیر مصدقہ کنکشنز کے ذریعے بفرز کو بڑے پیمانے پر بھرنے سے روکا جا سکے۔
- `MAX_PARAM_COUNT`، `MAX_FIELD_COUNT`، `MAX_ARRAY_LEN`: پیرامیٹرز، نتیجہ کالمنز اور صف کے عناصر کی تعداد کی زیادہ سے زیادہ حدود۔
- `MAX_SASL_METHOD`: ایک تصدیقی درخواست میں اعلام کیے جانے والے SASL میکانزموں کی زیادہ سے زیادہ تعداد۔
- `MAX_STARTUP_PACKET_LEN`: اسٹارٹ اپ پیکیج کی زیادہ سے زیادہ لمبائی، جو PostgreSQL کے 10000 بائٹس کے مساوی ہے۔

### قسم کے OID اور Datum

- `array_oid`، `element_oid`، `is_array_oid`، `type_len`: اسکیلر OID اور ایری OID کی یکساں نقشہ بندی؛ براہِ راست `anydb_pg_err::OidMap` اور `SqlType` دوبارہ استعمال ہوتے ہیں، ایری OID کی الگ جدول برقرار نہیں رکھی جاتی؛ `typlen` مستقل چوڑائی والی اقسام پر لاگو ہوتا ہے، `cstring` کے لیے `-2` اور `vector` کے لیے متغیر چوڑائی۔
- `DynamicOidMap`: کاپی اسٹریم میں موجود `Type ('Y')` کی بنیاد پر پبلِشر کا متحرک OID سیکھتا ہے؛ OID یا قسم کے نام سے دو طرفہ تلاش `i8`، `u8`، `u16`، `u32`، `u64`، `i128`، `u128` اور `vector` کے لیے۔
- `encode_datum_text`، `encode_datum_binary`: صحیح اعداد کے لیے `itoa` اور فلٹ اعداد کے لیے `zmij` استعمال کرتے ہوئے براہِ راست آؤٹ پٹ بفر میں لکھا جاتا ہے۔
- `encode_datum_typed`: کالم کی قسم کے مطابق `inet` اور `cidr` کے متنہائی پیشگی حصے اور بائنری `is_cidr` فلیگ میں فرق؛ `timestamptz` کے متن میں `+00` آف سیٹ شامل کیا جاتا ہے۔
- `DecodeBuf`: متن اور بائنری ڈیکوڈنگ؛ متن اور بائٹ اسٹرنگ ان پٹ سے قرض لیتے ہیں، جبکہ `numeric`، ایسکیپ شدہ `bytea`، `vector` اور بائنری `varbit` اندرونی بفر سے قرض لیتے ہیں۔
- `bool`، تمام صحیح اعداد کی چوڑائیاں، `float4`/`float8`، `text`، `bytea`، `uuid`، `timestamp`، `timestamptz`، `date`، `time`، `timetz`، `interval`، `vector`، `jsonb`، `pg_lsn`، `bit`/`varbit`، `inet`/`cidr` اور `numeric` کا احاطہ۔
- `pg_lsn` کو `Uint8` میں ڈیکوڈ کیا جاتا ہے، `varbit` کے متن کو `Text` میں ڈیکوڈ کیا جاتا ہے؛ دونوں کا `Datum` میں الگ ویریئنٹ موجود نہیں۔
- `timestamp` کا `infinity` اور کثیر جہتی ایریز `Datum` کی اظہاری حدود سے باہر ہیں، اس لیے `Unsupported` ایرر واپس کیا جاتا ہے۔
- `encode_array_text`، `decode_array_text`، `encode_array_binary`، `decode_array_binary`: یک جہتی ایریز کے متن اور بائنری فارمیٹس، ہر عنصر کو اعلان کردہ قسم کے مطابق انکوڈ کیا جاتا ہے۔
- `encode_record_binary`، `decode_record_binary`: نام نہاد کمپوزٹ `record` (OID 2249) کا بائنری فیلڈ سلسلہ؛ فیلڈ پیلوڈ اپنی اپنی قسم کے مطابق جوں کا توں برقرار رہتا ہے، `text[]` جیسے ایریز بھی نیسٹ کیے جا سکتے ہیں۔
- `encode_record_array_binary`، `decode_record_array_binary`: `_record` ایری (OID 2287) کا بائنری آئینہ کاری؛ ایری ہیڈر اور ہر عنصر کی لمبائی مستقل چوڑائی والی اسٹرکچر سے یکجا طور پر تحلیل کی جاتی ہے۔
- `ArrayHead`، `ArrayDimHead`، `RecordHead`، `RecordFieldHead`: `zerocopy` مستقل چوڑائی والی اسٹرکچرز، بڑے انتہائی `I32`/`U32` استعمال کرتے ہیں؛ ایریز اور کمپوزٹ ریکارڈز کے پیشگی حصے اب دستی طور پر بائٹ آف سیٹ کے مطابق سلائس نہیں کیے جاتے۔
- `RECORD_OID`، `RECORD_ARRAY_OID`، `UNKNOWN_OID`: `record`، `_record` اور `unknown` کے معیاری OID مستقلات؛ `unknown` پیرامیٹر متن اور بائنری دونوں فارمیٹس میں متن کے طور پر بائنڈ کیا جاتا ہے۔

### SCRAM اور MD5

- `ServerSecret`: `SCRAM-SHA-256$<تکرار تعداد>:<نمک>$<StoredKey>:<ServerKey>` کی تحلیل، تیاری اور آؤٹ پٹ۔
- کلائنٹ اور سرور PBKDF2 سے پہلے پاس ورڈ پر SASLprep (RFC 4013) لاگو کرتے ہیں؛ جب نارملائزیشن ممکن نہ ہو تو اصل بائٹس پر واپس آتے ہیں، جو PostgreSQL کے مطابقت رکھتا ہے۔
- `ServerExchange`: سرور کا تین مرحلوں والا ہینڈ شیک؛ `client_first`، `server-first-message` واپس کرتا ہے، `client_final` ثبوت کی تصدیق کرتا ہے اور `server-final-message` واپس کرتا ہے۔
- `ClientExchange`: کلائنٹ کا ہینڈ شیک؛ `first`، `final_message`، `verify_server_final`۔
- `md5_password`: PostgreSQL کے پرانے طرز کا `md5(md5(password || user) || salt)` جواب تیار کرتا ہے۔

### منطقی کاپی

- `ReplMsg`: `CopyBoth` اسٹریم پر `XLogData` (`'w'`)، `PrimaryKeepalive` (`'k'`)، `StandbyStatusUpdate` (`'r'`) اور `HotStandbyFeedback` (`'h'`)؛ انکوڈنگ کے دوران بیرونی `CopyData` ٹیگ شامل نہیں کیا جاتا، `parse` بھی اسی طرح ان کا پیلوڈ قبول کرتا ہے۔
- `PgOutputMsg`: `Begin`، `Commit`، `Origin`، `Message ('M')`، `Type`، `Relation`، `Insert`، `Update`، `Delete`، `Truncate`، نیز v2 اسٹریم شدہ ٹرانزیکشنز، v3 `BeginPrepare ('b')`/دو مرحلوں والا اور v4 میں توسیعی `StreamAbort`؛ `Prepare` اور `StreamPrepare` کا لی آؤٹ یکساں ہے، دونوں `flag` سے شروع ہوتے ہیں۔ v2 سے اسٹریم شدہ ٹرانزیکشنز میں `Message`/`Type`/`Relation` ٹیگ بائٹس کے فوراً بعد `xid` آتا ہے، اور `parse_in_stream` بھی فراہم کی گئی ہے۔
- `PgOutputVersion`: `V1` سے `V4` تک؛ `StreamAbort` میں v2/v3 کے دوران صرف `xid` اور `subxid` ہوتے ہیں، v4 میں `abort_lsn` اور `abort_time` شامل کیے گئے ہیں؛ انکوڈنگ اور ڈیکوڈنگ سختی سے ورژن کے مطابق لی آؤٹ منتخب کرتی ہے۔
- `TupleData`، `TupleValue`، `OldTuple`: `'n'`، `'u'`، `'t'`، `'b'` چار اقسام کی کالم اقدار فریم بائٹس کو زیرو کاپی کے ذریعے قرضہ لیتی ہیں۔
- `PgLsn`: `X/YYYYYYYY` ہیکساڈیمل نمائش اور تجزیہ؛ `PG_EPOCH_UNIX_MICRO`، `PG_EPOCH_UNIX_DAY` تاریخ 2000-01-01 کے دورِ آغاز کے آف سیٹ کی فراہمی کرتے ہیں۔
