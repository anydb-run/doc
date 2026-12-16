# anydb_pg_proto

پوسٹگریوول v3 وائر پروٹوکول کے لیے خالص Rust کوڈیک: فرنٹ اینڈ اور بیک اینڈ میسجز، بائی ڈائریکشنل SCRAM-SHA-256 ہینڈشییک، ٹیکسٹ اور بائنری فارمیٹس جو `anydb_base::Datum` کے ساتھ آسان عمل کرتے ہیں، اور جیوگکیل ریپی لیکیشن کے لیے `CopyBoth` اور `pgoutput` v1–v4 کوڈیکس۔

کوئی ایسینک رن ٹائم ڈپینڈنسی نہیں، کوئی سکیٹ اوورن شپ نہیں۔ میسجز موصول ہونے والے بائیٹس کو براہِ راست باور کرتے ہیں؛ انکوڈنگ کالر کے نافذ کردہ `WireBuf` میں لکھتی ہے، جسے نیٹ ورک لیول براہِ راست پولڈ سینڈ بفرز میں لکھ سکتا ہے اور چار بائیٹ کی لمبائی کو جگہ پر بھربھا کر سکتا ہے۔ فریمنگ اور کوئلیشنگ کو نیٹ ورک لیول سنبھالتا ہے؛ یہ کریٹ صرف فی فریم بائیٹ گنتی اور پیرامیٹر گنتی کی تصدیق کرتا ہے۔

ایکسٹینڈڈ کوئریز کے لیے، `Parse` پیرامیٹر OIDs، `Bind` پیرامیٹر ویلیوز، اور فارمیٹ کوڈز عام سائز تک (8 پیرامیٹرز، 2 فارمیٹ کوڈز) ان لائن محفوظ کیے جاتے ہیں؛ ان لسٹس کے لیے فی میسج ہیپ الائیکیشن نہیں کی جاتی۔ ہیپ الائیکیشن صرف اس وقت شروع ہوتی ہے جب ان لائن صلاحیت سے زائد ہو جائے۔

اسٹارٹ اپ فیز v3.0 سے v3.2 تک سپورٹ کرتا ہے: `CancelRequest` اور `BackendKeyData` کے لیے کی لمبائی وائر پر موجود لمبائی سے پارس کی جاتی ہے، اور v3.2 چار سے 256 بائیٹس کے کیز لا سکتا ہے۔ `PG19_PARAMETER_STATUS` اسٹینڈرڈ پیرامیٹرز کی فہرست ہے جو سرور کو PG 19 اسٹارٹ اپ مکمل ہونے کے بعد رپورٹ کرنا چاہیے۔

## استعمال

### میسجز اور فریمز

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // اسٹارٹ اپ پیرامیٹرز بلڈر سے باور کرتے ہیں؛ ان کو انکوڈنگ مکمل ہونے تک زندہ رہنا چاہیے
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query اور Sync دو لگتے لگتے میسجز ہیں؛ پارسر انہیں ایک ہی بائیٹ سلائیس سے ترتیب سے اخذ کرتا ہے
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // ایکسٹینڈڈ انٹijرز ایک مقررہ OID اور بیگ اینڈیان بائنری فارمیٹ استعمال کرتے ہیں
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

ڈیکوڈ شدہ نتائج ان پٹ بائٹس سے برو کا استعمال کرتے ہیں، اس لیے اگلے پارس سے پہلے پچھلے پیغام کو ڈراپ کرنا ضروری ہے۔

### تصدیقِ ہویت

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // پروڈکشن میں، مصدقہ کن pg_authid سے آتا ہے
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // ایک مقررہ nonce چیزوں کو قابلِ تجدید رکھتا ہے؛ سرورز ServerExchange::random پر سوئچ کر سکتے ہیں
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

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` میں `secret` ایک برو ایڈ سلائس ہے جس کی لمبائی کی حد 4 سے 256 بائٹس ہے۔ اسٹارٹ اپ پیرامیٹرز `user`, `database`, `options`, اور `application_name` ایسیسرز فراہم کرتے ہیں۔
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: پروٹوکول ورژن نمبر; `SslRequest { direct }` براہِ راست TLS کنکشن کی علامت لگاتا ہے جہاں پہلا بائٹ TLS ClientHello ہے۔
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 اسٹارٹ اپ نیگوسیشن پیرامیٹرز۔
- `StartupParamBuilder`: `name\0value` پیرامیٹر جوڑے کو جوڑتا ہے; `StartupParam` اپنے بائٹ آئٹیریٹر کو برو کرتا ہے۔
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`۔
- `AuthKind`: منتخب کرتا ہے کہ شیئرڈ `p` مارکر کو پلین/MD5 پاسورڈ کے طور پر یا SASL جواب کے طور پر پارس کیا جائے۔

### بیک اینڈ

- `BeMessage`: تمام `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`۔
- `ErrorResponse`: مکمل `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` فیلڈز۔
- `SqlState`: پانچ-بائٹ SQLSTATE؛ عام شرائط متعلقہ کونسٹنٹس کے طور پر دستیاب ہیں؛ شامل ہیں: ٹرانزیکشن ٹائم آؤٹ `25P04`، آئیڈل-ان-ٹرانزیکشن ٹائم آؤٹ `25P03`، لوک دستیاب نہ ہونا `55P03`، آئیڈل سیشن ٹائم آؤٹ `57P05`، ناکام ٹرانزیکشن `25P02`، ڈیڈلوک `40P01`، اور ایکٹو ٹرانزیکشن میں ممنوعہ آپریشن `25001`۔
- `FieldDescription`: کالوم کا نام، ٹیبل کا OID، اٹریبیوت نمبر، ٹائپ کا OID، ویڈتھ، ٹائپ موڈیفائر، اور فارمیٹ؛ `new_array` ایک-ایمرجنشنل آرایے کالوم تخلیق کرتا ہے، جب عنصر ٹائپ کا کوئی آرایے OID نہ ہو تو `None` واپس کرتا ہے۔

### انکوڈنگ اور حدیں

- `WireBuf`: انکوڈنگ ٹارگٹ انٹرفیس؛ `Vec<u8>` ڈیفالٹ اِملیمنٹیشن ہے؛ نیٹ ورک لے ایس پولڈ سینڈ بفرز کے لیے اسے اِملیمنٹ کر سکتا ہے تاکہ پیغامات براہِ راست بفر میں لکھے جائیں۔
- `MAX_FRAME_LEN`: فی فریم ڈیفالٹ حد 64 MiB؛ اعلان کردہ لمبائی اس حد سے تجاوز کرے تو مسترد کر دی جاتی ہے۔
- `MAX_UNAUTH_FRAME_LEN`: اوتھنٹیکیشن مکمل ہونے سے پہلے فی فریم حد 16 KiB، تاکہ غیر اوتھنٹیکڈ کنکشنز بفر کے استعمال میں اضافہ نہ کر سکیں۔
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: پیرامیٹر گنتی، نتیجے کی کالوم گنتی، اور آرایے عنصر گنتی کی زیادہ سے زیادہ حدیں۔
- `MAX_SASL_METHOD`: اکلے اوتھنٹیکیشن درخواست میں اعلان کردہ SASL میکانزمز کی تعداد کی زیادہ سے زیادہ حد۔
- `MAX_STARTUP_PACKET_LEN`: سٹرٹ اپ پیکیٹ کا زیادہ سے زیادہ سائز، PostgreSQL کے 10000 بائیٹ سے مطابقت رکھتا ہے۔

### ٹائپ OIDs اور ڈیٹم

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: اسکیلر اور آرایے OIDs کے درمیان یکجا نقشہ، براہِ راست `anydb_pg_err::OidMap` اور `SqlType` کی دوبارہ استعمال کرتا ہے بغیر الگ آرایے OID ٹیبل کی دہرانی برقرار رکھے؛ `typlen` فکسڈ-ویڈتھ ٹائپز کو کور کرتا ہے، `cstring` `-2` ہے، `vector` متغیر لمبائی والا ہے۔
- `DynamicOidMap`: ریپلیکیشن اسٹریم میں `Type ('Y')` کی بنیاد پر پبلشر سے ڈائنامک OIDs سیکھتا ہے؛ `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, اور `vector` کے لیے OID یا ٹائپ نام سے دو سمتوں کی تلاش کو سپورٹ کرتا ہے۔
- `encode_datum_text` اور `encode_datum_binary`: انٹیجرز `itoa` کے ذریعے اور فلٹس `zmij` کے ذریعے براہِ راست آؤٹ پٹ بفر میں لکھے جاتے ہیں۔
- `encode_datum_typed`: کالم کی قسم کے أساساً `inet` اور `cidr` کے درمیان ٹیکسٹ پریفکس اور بائنری `is_cidr` فلگ میں تمیز کرتا ہے؛ `timestamptz` ٹیکسٹ میں `+00` آفسیٹ شامل کرتا ہے۔
- `DecodeBuf`: ٹیکسٹ اور بائنری ڈیکوڈنگ؛ ٹیکسٹ اور بائٹ اسٹرنگز انپٹ سے قرض لیتی ہیں، جبکہ `numeric`، اسکیپڈ `bytea`، `vector`، اور بائنری `varbit` اندرونی بفر سے قرض لیتے ہیں۔
- `bool`، تمام انٹیجر وائڈتھس، `float4`/`float8`، `text`، `bytea`، `uuid`، `timestamp`، `timestamptz`، `date`، `time`، `timetz`، `interval`، `vector`، `jsonb`، `pg_lsn`، `bit`/`varbit`، `inet`/`cidr`، اور `numeric` پر محیط ہے۔
- `pg_lsn` کا ڈیکوڈ `Uint8` میں ہوتا ہے اور `varbit` ٹیکسٹ کا ڈیکوڈ `Text` میں؛ دونوں میں `Datum` کا کوئی مخصوص ویریئنٹ موجود نہیں ہے۔
- `timestamp` کے لیے `infinity` اور ملٹی ڈائمنیشنل ایریز `Datum` کی اظہاری حد سے باہر ہیں؛ `Unsupported` ایرر واپس کیا جاتا ہے۔
- `encode_array_text`، `decode_array_text`، `encode_array_binary`، `decode_array_binary`: ایک جہتی ایریز کے لیے ٹیکسٹ اور بائنری فارمیٹس، ہر عنصر کو اس کی اعلان کردہ قسم کے مطابق انکوڈ کرتے ہیں۔
- `encode_record_binary`، `decode_record_binary`: اننامکوم کمپوزٹ `record` (OID 2249) کے لیے بائنری فیلڈ سیکوئنس؛ فیلڈ پی لوڈز ان کی اپنی اپنی قسم کے مطابق باقی رکھے جاتے ہیں، اور `text[]` جیسے ایریز نیسٹڈ ہو سکتے ہیں۔
- `encode_record_array_binary`، `decode_record_array_binary`: `_record` ایریز کے لیے بائنری راؤنڈ ٹرپ (OID 2287)؛ ایرا ہیڈر اور ہر عنصر کی لمبائی مقررہ سائز ڈھانچے کے ذریعے یکساں طور پر پارس کی جاتی ہے۔
- `ArrayHead`، `ArrayDimHead`، `RecordHead`، `RecordFieldHead`: `zerocopy` مقررہ سائز ڈھانچے جو بگ اینڈین `I32`/`U32` استعمال کرتے ہیں؛ ایرا اور کمپوزٹ ریکارڈ پریفکسز اب دیگر بائٹ آفسیٹ سے دستی طور پر سلائس نہیں کیے جاتے۔
- `RECORD_OID`، `RECORD_ARRAY_OID`، `UNKNOWN_OID`: `record`، `_record`، اور `unknown` کے لیے معیاری OID کونسٹنٹس؛ `unknown` پیرامیٹرز ٹیکسٹ اور بائنری دونوں فارمیٹس میں ٹیکسٹ کے طور پر بائنڈ ہوتے ہیں۔

### SCRAM اور MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` کو پارس، جنریٹ اور آؤٹ پٹ کرنا۔
- کلینٹ اور سرور دونوں PBKDF2 سے پہلے پاس ورڈ پر SASLprep (RFC 4013) لاگو کرتے ہیں؛ اگر نارملائزیشن ممکن نہ ہو تو خام بائٹس پر واپسی کی جاتی ہے، جو PostgreSQL کے ساتھ مطابقت رکھتی ہے۔
- `ServerExchange`: تین مراحل والا سرور سائیڈ ہینڈ شاکیں؛ `client_first` `server-first-message` واپس کرتا ہے، `client_final` پروف کی تصدیق کرکے `server-final-message` واپس کرتا ہے۔
- `ClientExchange`: کلینٹ سائیڈ ہینڈ شاکیں؛ `first`، `final_message`، `verify_server_final`۔
- `md5_password`: legacy PostgreSQL کا `md5(md5(password || user) || salt)` response پیدا کرتا ہے۔

### منطقی نقل

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), اور `HotStandbyFeedback` (`'h'`) ایک `CopyBoth` stream پر؛ encoding بیرونی `CopyData` marker کو چھوڑ دیتی ہے، اور `parse` اسی طرح payload کو قبول کرتا ہے۔
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ساتھ ہی v2 streaming transactions، v3 `BeginPrepare ('b')`/two-phase، اور v4-extended `StreamAbort`؛ `Prepare` اور `StreamPrepare` ایک ہی layout شیئر کرتے ہیں، دونوں `flag` سے شروع ہوتے ہیں۔ v2 کے بعد، streaming transactions میں `xid` فوری طور پر `Message`/`Type`/`Relation` marker byte کے بعد آتا ہے، اور `parse_in_stream` فراہم کیا گیا ہے۔
- `PgOutputVersion`: `V1` سے `V4` تک؛ `StreamAbort` v2/v3 میں صرف `xid` اور `subxid` رکھتا ہے، v4 میں `abort_lsn` اور `abort_time` شامل ہو جاتے ہیں؛ encoding اور decoding ہر version کے مطابق layout کو سختی سے منتخب کرتے ہیں۔
- `TupleData`, `TupleValue`, `OldTuple`: چار column value types `'n'`, `'u'`, `'t'`, `'b'` کے لیے frame bytes کا zero-copy borrowing۔
- `PgLsn`: `X/YYYYYYYY` کی hexadecimal display اور parsing؛ `PG_EPOCH_UNIX_MICRO` اور `PG_EPOCH_UNIX_DAY` 2000-01-01 epoch سے offsets فراہم کرتے ہیں۔
