# anydb_pg_proto

خالص Rust میں تیار کردہ PostgreSQL v3 وائر پروٹوکول انکوڈر/ڈیکوڈر: فرنٹ اینڈ اور بیک اینڈ پیغامات، دو طرفہ SCRAM-SHA-256 ہینڈ شیک، `anydb_base::Datum` کے ساتھ انٹرا آپریشن کے لیے متن اور بائنری فارمیٹس، نیز منطقی نقل کے لیے `CopyBoth` اور `pgoutput` v1–v4 انکوڈر/ڈیکوڈرز کی حمایت کرتا ہے۔

بغیر کسی ایسنک رن ٹائم انحصار کے، اور socket کی ملکیت رکھے بغیر۔ پیغامات وصول شدہ bytes براہِ راست borrow کرتے ہیں؛ انکوڈنگ کالر کے نفاذ کردہ `WireBuf` میں لکھی جاتی ہے، جسے نیٹ ورک لیئر براہِ راست pooled send buffer میں لکھ سکتا ہے اور مقامی طور پر چار بائٹس کا length فیلڈ دوبارہ بھر سکتا ہے۔ فریمنگ اور انضمام نیٹ ورک لیئر سنبھالتا ہے؛ یہ crate صرف ہر فریم کے bytes اور parameters کی تعداد کی تصدیق کرتا ہے۔

توسیعی queries کے لیے، `Parse` کے parameters کے OID، `Bind` کے parameter values اور format codes عام سائز کے اندر inline طور پر محفوظ کیے جاتے ہیں (8 parameters، 2 format codes)؛ یہ lists ہر پیغام کے لیے heap allocation نہیں کرتیں۔ صرف inline capacity سے تجاوز ہونے پر heap allocation ہوتی ہے۔

شروع کے مرحلے میں v3.0 سے v3.2 تک کی حمایت موجود ہے: `CancelRequest` اور `BackendKeyData` کی key lengths online length سے parse کی جاتی ہیں؛ v3.2، 4 سے 256 bytes تک کی keys سنبھال سکتا ہے۔ `PG19_PARAMETER_STATUS` ان معیاری parameters کی فہرست دیتا ہے جو PG 19 کے شروع ہونے کے بعد سرور کو رپورٹ کرنے چاہییں۔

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
  // شروع کے parameters builder سے borrow کیے گئے ہیں؛ انکوڈنگ مکمل ہونے تک انہیں زندہ رکھنا ضروری ہے
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query اور Sync دو متوالی پیغامات ہیں؛ parser انہیں ایک ہی byte slice سے ترتیب سے نکالتا ہے
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // توسیعی اعداد fixed OID اور big-endian بائنری فارمیٹ استعمال کرتے ہیں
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

مکمل مثال کے لیے `examples/wire_round_trip.rs` دیکھیں۔

ڈیکوڈنگ کے نتائج input bytes سے borrow کیے جاتے ہیں، اس لیے اگلی parsing سے پہلے پچھلا پیغام discard کرنا ضروری ہے۔

### تصدیقِ ہویت

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // پروڈکشن ماحول میں validator، pg_authid سے آتا ہے
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // fixed nonce قابلِ تکرار نتائج یقینی بناتا ہے؛ سرور ServerExchange::random پر سوئچ کر سکتا ہے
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

مکمل مثال کے لیے `examples/scram_handshake.rs` دیکھیں۔

## API

### اسٹارٹ اپ اور فرنٹ اینڈ

- `FeStartupPacket`: `StartupMessage`، `SSLRequest`، `GSSENCRequest`، `CancelRequest`؛ `CancelRequest` میں موجود `secret` ایک borrowed slice ہے، جس کی لمبائی 4 سے 256 bytes تک محدود ہے۔ شروع کے parameters `user`، `database`، `options` اور `application_name` accessors فراہم کرتے ہیں۔
- `PROTOCOL_VERSION_3`، `PROTOCOL_VERSION_3_2`: پروٹوکول ورژن نمبر؛ `SslRequest { direct }` براہِ راست TLS کنکشن کو نشان زد کرتا ہے، جس کا پہلا بائٹ TLS ClientHello ہوتا ہے۔
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 اسٹارٹ اپ نیگوسیشن پیرامیٹرز۔
- `StartupParamBuilder`: `name\0value` parameter pairs جوڑتا ہے؛ `StartupParam` اس کے byte iterator کو borrow کرتا ہے۔
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`۔
- `AuthKind`: یہ طے کرتا ہے کہ مشترکہ `p` token کو plain-text/MD5 password کے طور پر parse کیا جائے یا SASL response کے طور پر۔

### بیک اینڈ

- `BeMessage`: تمام `Authentication*`، `ParameterStatus`، `BackendKeyData`، `ReadyForQuery`، `RowDescription`، `DataRow`، `CommandComplete`، `ParseComplete`، `BindComplete`، `CloseComplete`، `NoData`، `ParameterDescription`، `EmptyQueryResponse`، `NegotiateProtocolVersion`، `ErrorResponse`، `NoticeResponse`، `NotificationResponse`، `CopyInResponse`، `CopyOutResponse`، `CopyBothResponse`، `CopyData`، `CopyDone`، `CopyFail` پیغامات پر مشتمل ہے۔
- `ErrorResponse`: مکمل `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` فیلڈز۔
- `SqlState`: پانچ بائٹس کا SQLSTATE؛ عام حالات مربوط constants کی صورت میں فراہم کیے گئے ہیں؛ ان میں transaction timeout `25P04`، idle transaction timeout `25P03`، lock unavailable `55P03`، idle session timeout `57P05`، transaction failure `25P02`، deadlock `40P01`، اور active transaction میں ممنوعہ operations `25001` شامل ہیں۔
- `FieldDescription`: کالم کا نام، table OID، attribute number، type OID، width، type modifier اور format؛ `new_array` ایک single-dimensional array column بناتا ہے، اور جب element type کے لیے array OID موجود نہ ہو تو `None` واپس کرتا ہے۔

### انکوڈنگ اور حدیں

- `WireBuf`: انکوڈنگ کا target interface؛ `Vec<u8>` اس کا default implementation ہے؛ نیٹ ورک لیئر pooled send buffer کے لیے یہ interface نفاذ کر سکتی ہے، تاکہ پیغامات براہِ راست buffer میں لکھے جا سکیں۔
- `MAX_FRAME_LEN`: ہر فریم کی default حد 64 MiB ہے؛ اس حد سے زیادہ declared length والے پیغامات مسترد کر دیے جائیں گے۔
- `MAX_UNAUTH_FRAME_LEN`: authentication مکمل ہونے سے پہلے ہر فریم کی حد 16 KiB ہے، تاکہ غیر مصدقہ کنکشنز کے buffer استعمال میں اضافے کو روکا جا سکے۔
- `MAX_PARAM_COUNT`، `MAX_FIELD_COUNT`، `MAX_ARRAY_LEN`: parameters کی تعداد، result columns اور array elements کی زیادہ سے زیادہ تعداد کی حدود۔
- `MAX_SASL_METHOD`: ایک authentication request میں اعلام کردہ SASL mechanisms کی زیادہ سے زیادہ تعداد۔
- `MAX_STARTUP_PACKET_LEN`: startup packet کا زیادہ سے زیادہ سائز، جو PostgreSQL کے 10000 bytes کے مطابق ہے۔

### ٹائپ OIDs اور ڈیٹم

- `array_oid`، `element_oid`، `is_array_oid`، `type_len`: scalar اور array OID کے درمیان متحدہ mapping، جو براہِ راست `anydb_pg_err::OidMap` اور `SqlType` کو دوبارہ استعمال کرتی ہے، اس لیے array OID کی دہرائی والی tables برقرار رکھنے کی ضرورت نہیں؛ `typlen` fixed-size types کو cover کرتا ہے، `cstring` کی قدر `-2` اور `vector` کی قدر متغیر ہے۔
- `DynamicOidMap`: ریپلیکیشن اسٹریم میں `Type ('Y')` کی بنیاد پر پبلشر سے متحرک OID سیکھتا ہے؛ `i8`، `u8`، `u16`، `u32`، `u64`، `i128`، `u128` اور `vector` کے لیے OID یا ٹائپ نام کے مطابق دو طرفہ تلاش کی سہولت فراہم کرتا ہے۔
- `encode_datum_text`، `encode_datum_binary`: صحیح اعداد کو `itoa` کے ذریعے اور فلٹ اعداد کو `zmij` کے ذریعے براہِ راست آؤٹ پٹ بفر میں لکھا جاتا ہے۔
- `encode_datum_typed`: کالم کے ٹائپ کے مطابق `inet` اور `cidr` کے متن پیشامی اور بائنری `is_cidr` فلیگ میں فرق کرتا ہے؛ `timestamptz` کے متن میں `+00` آف سیٹ شامل کیا جاتا ہے۔
- `DecodeBuf`: متن اور بائنری دونوں کو ڈیکوڈ کرتا ہے؛ متن اور بائٹ اسٹرنگز ان پٹ سے بطور بینف لی جاتی ہیں، جبکہ `numeric`، ایسکیپ شدہ `bytea`، `vector` اور بائنری `varbit` اندرونی بفر سے بطور بینف لی جاتے ہیں۔
- `bool`، تمام صحیح اعداد کی چوڑائی، `float4`/`float8`، `text`، `bytea`، `uuid`، `timestamp`، `timestamptz`، `date`، `time`، `timetz`، `interval`، `vector`، `jsonb`، `pg_lsn`، `bit`/`varbit`، `inet`/`cidr` اور `numeric` کی سہولت فراہم کرتا ہے۔
- `pg_lsn` کو `Uint8` میں ڈیکوڈ کیا جاتا ہے، جبکہ `varbit` کے متن کو `Text` میں ڈیکوڈ کیا جاتا ہے؛ دونوں کے لیے `Datum` میں کوئی مخصوص ویریئنٹ موجود نہیں۔
- `timestamp` کی `infinity` اور کثیر البعدی ایریز `Datum` کی قابلِ اظہار حدود سے باہر ہیں؛ اس صورت میں `Unsupported` ایرر واپس کیا جائے گا۔
- `encode_array_text`، `decode_array_text`، `encode_array_binary`، `decode_array_binary`: یک بُعدی ایریز کے متن اور بائنری فارمیٹس؛ ہر عنصر کو اس کے اعلان کردہ ٹائپ کے مطابق الگ الگ انکوڈ کیا جاتا ہے۔
- `encode_record_binary`، `decode_record_binary`: نام نہاد کمپوزڈ ٹائپ `record` (OID 2249) کے بائنری فیلڈز کا سلسلہ؛ ہر فیلڈ کا پیلوڈ اس کے ٹائپ کے مطابق جوں کا توں رہتا ہے، اور `text[]` جیسے ایریز اندر اندر جڑے جا سکتے ہیں۔
- `encode_record_array_binary`، `decode_record_array_binary`: `_record` ایریز (OID 2287) کا بائنری اینکوڈ-ڈیکوڈ؛ ایریز کا ہیڈر اور ہر عنصر کی لمبائی مستقل سائز والے اسٹرکچرز کے ذریعے یکساں طور پر پارس کی جاتی ہے۔
- `ArrayHead`، `ArrayDimHead`، `RecordHead`، `RecordFieldHead`: بگ اینڈین `I32`/`U32` استعمال کرنے والے `zerocopy` مستقل سائز کے اسٹرکچرز؛ ایریز اور کمپوزڈ ریکارڈز کے پیشامی حصوں کو اب بائٹ آف سیٹ کے ذریعے دستی طور پر نہیں کاٹا جاتا۔
- `RECORD_OID`، `RECORD_ARRAY_OID`، `UNKNOWN_OID`: `record`، `_record` اور `unknown` کے معیاری OID مستقلات؛ `unknown` پیرامیٹر متن اور بائنری دونوں فارمیٹس میں متن کے طور پر منسلک ہوتا ہے۔

### SCRAM اور MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` کو پارس، تیار اور آؤٹ پٹ کرتا ہے۔
- کلائنٹ اور سرور دونوں PBKDF2 کے اطلاق سے پہلے پاس ورڈ پر SASLprep (RFC 4013) نارملائزیشن لاگو کرتے ہیں؛ اگر نارملائزیشن ممکن نہ ہو تو اصل بائٹس پر واپس آ جاتے ہیں، بالکل PostgreSQL کے طرزِ عمل کی طرح۔
- `ServerExchange`: تین مرحلوں پر مشتمل سرور ہینڈ شیک؛ `client_first`، `server-first-message` واپس کرتا ہے، جبکہ `client_final` ثبوت کی تصدیق کرکے `server-final-message` واپس کرتا ہے۔
- `ClientExchange`: کلینٹ سائیڈ ہینڈ شاکیں؛ `first`، `final_message`، `verify_server_final`۔
- `md5_password`: پرانے ورژن PostgreSQL کے مطابق `md5(md5(password || user) || salt)` ریسپانس تیار کرتا ہے۔

### منطقی نقل

- `ReplMsg`: `CopyBoth` اسٹریم پر `XLogData` (`'w'`)، `PrimaryKeepalive` (`'k'`)، `StandbyStatusUpdate` (`'r'`) اور `HotStandbyFeedback` (`'h'`)؛ انکوڈنگ کے دوران بیرونی `CopyData` ٹیگ خارج کر دیا جاتا ہے، اور `parse` بھی اسی پیلوڈ کو قبول کرتا ہے۔
- `PgOutputMsg`: `Begin`، `Commit`، `Origin`، `Message ('M')`، `Type`، `Relation`، `Insert`، `Update`، `Delete`، `Truncate`، نیز v2 اسٹریم شدہ ٹرانزیکشنز، v3 کے `BeginPrepare ('b')`/دو مرحلوں میں کمیٹ اور v4 میں توسیع شدہ `StreamAbort`؛ `Prepare` اور `StreamPrepare` کا لی آؤٹ یکساں ہے اور دونوں `flag` سے شروع ہوتے ہیں۔ v2 سے اسٹریم شدہ ٹرانزیکشنز میں `xid` کو `Message`/`Type`/`Relation` ٹیگ بائٹس کے فوراً بعد رکھا جاتا ہے، اور `parse_in_stream` بھی فراہم کیا جاتا ہے۔
- `PgOutputVersion`: `V1` سے `V4` تک؛ `StreamAbort`، v2/v3 میں صرف `xid` اور `subxid` رکھتا ہے، جبکہ v4 میں `abort_lsn` اور `abort_time` شامل کیے گئے ہیں؛ انکوڈنگ اور ڈیکوڈنگ کے لیے لی آؤٹ سختی سے منتخب شدہ ورژن کے مطابق طے کیا جاتا ہے۔
- `TupleData`، `TupleValue`، `OldTuple`: کالم کی قدر کے چار اقسام `'n'`، `'u'`، `'t'`، `'b'` کے فریم بائٹس کو زیرو کاپی بینف کے طور پر استعمال کرتے ہیں۔
- `PgLsn`: `X/YYYYYYYY` کی ہیکساڈیسمل نمائندگی اور پارسنگ؛ `PG_EPOCH_UNIX_MICRO` اور `PG_EPOCH_UNIX_DAY`، 2000-01-01 کے عہد سے آف سیٹ فراہم کرتے ہیں۔
