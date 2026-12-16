# anydb_pg_proto

یک کدک خالص Rust برای پروتکل سیم‌بندی نسخه‌ی ۳ PostgreSQL: پیام‌های front-end و back-end، دستشک (handshake) دوسویه‌ی SCRAM-SHA-256، قالب‌های متنی و باینری که با `anydb_base::Datum` هم‌افزاری می‌کنند، و کدک‌های `CopyBoth` و `pgoutput` نسخه‌های ۱ تا ۴ برای تکثیر منطقی.

وابستگی به رن‌تایم async ندارد و مالکیت سوکتی هم ایجاد نمی‌کند. پیام‌ها مستقیماً بایت‌های دریافتی را ارجاع می‌دهند؛ کدگذاری روی `WireBuf` تعریف‌شده‌ی فراخوان نوشته می‌شود که لایه‌ی شبکه می‌تواند آن را مستقیماً در بافرهای ارسالِ استخری (pooled) بنویسد و مقدار چهاربایتی طول را درجا تکمیل کند. فریمینگ و ادغام (coalescing) توسط لایه‌ی شبکه انجام می‌شود؛ این کریت فقط تعداد بایت‌ها و تعداد پارامترهای هر فریم را اعتبارسنجی می‌کند.

برای پرس‌وجوهای گسترش‌یافته، شناسه‌های OID پارامترهای `Parse`، مقادیر پارامترهای `Bind` و کدهای قالب تا ابعاد رایج (۸ پارامتر، ۲ کد قالب) به‌صورت inline نگهداری می‌شوند؛ برای این فهرست‌ها تخصیص هپ (heap) به ازای هر پیام انجام نمی‌شود. تخصیص هپ تنها زمانی آغاز می‌شود که ظرفیت inline فراتر رفته باشد.

مرحله‌ی راه‌اندازی از نسخه‌ی ۳.۰ تا ۳.۲ را پشتیبانی می‌کند: طول کلید `CancelRequest` و `BackendKeyData` از طول روی سیم (on-wire) تحلیل می‌شود و نسخه‌ی ۳.۲ می‌تواند کلیدهایی با اندازه‌ی ۴ تا ۲۵۶ بایت را جابه‌جا کند. `PG19_PARAMETER_STATUS` فهرست پارامترهای استاندارد است که یک سرور پس از اتمام راه‌اندازی PG 19 باید گزارش دهد.

## استفاده

### پیام‌ها و فریم‌ها

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // پارامترهای راه‌اندازی ارجاعی از builder گرفته می‌شوند؛ باید تا تکمیل کدگذاری زنده باقی بمانند
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query و Sync دو پیام مجاور هستند؛ پارسر آن‌ها را به‌توالی از همان برش بایتی استخراج می‌کند
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // اعداد صحیح گسترش‌یافته از یک OID ثابت و قالب باینری big-endian استفاده می‌کنند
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

برای یک مثال کامل، به `examples/wire_round_trip.rs` مراجعه کنید.

نتایج کدگشایی‌شده از بایت‌های ورودی به‌صورت امانی استفاده می‌کنند، بنابراین پیام قبلی باید قبل از تجزیه‌ی بعدی آزاد شود.

### احراز هویت

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // در محیط تولید، تأییدکننده از pg_authid گرفته می‌شود
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // یک nonce ثابت بازتولیدپذیری را تضمین می‌کند؛ سرورها می‌توانند به ServerExchange::random تغییر وضعیت دهند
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

برای یک مثال کامل، به `examples/scram_handshake.rs` مراجعه کنید.

## رابط برنامه‌نویسی

### راه‌اندازی و فرانت‌اند

- `FeStartupPacket`: `StartupMessage`، `SSLRequest`، `GSSENCRequest`، `CancelRequest`؛ `secret` در `CancelRequest` یک قطعه‌ی امانی با محدودیت طول ۴ تا ۲۵۶ بایت است. پارامترهای راه‌اندازی دسترسی‌دهنده‌هایی برای `user`، `database`، `options` و `application_name` دارند.
- `PROTOCOL_VERSION_3`، `PROTOCOL_VERSION_3_2`: شماره‌های نسخه‌ی پروتکل؛ `SslRequest { direct }` یک اتصال مستقیم TLS را علامت‌گذاری می‌کند که بایت اول آن TLS ClientHello است.
- `PG19_PARAMETER_STATUS`، `SERVER_VERSION`، `SERVER_VERSION_NUM`، `CLIENT_ENCODING`، `DATE_STYLE`، `TIME_ZONE`: پارامترهای مذاکره‌ی راه‌اندازی PG 19.
- `StartupParamBuilder`: جفت‌های پارامتر `name\0value` را به هم می‌چسبانند؛ `StartupParam` از iterator بایت‌های خود به‌صورت امانی استفاده می‌کند.
- `FeMessage`: `Query`، `Parse`، `Bind`، `Describe`، `Execute`، `Close`، `Sync`، `Flush`، `Terminate`، `CopyData`، `CopyDone`، `CopyFail`، `PasswordMessage`، `SaslInitialResponse`، `SaslResponse`.
- `AuthKind`: تعیین می‌کند که نشان‌دهنده‌ی مشترک `p` به‌عنوان رمز عبور ساده/MD5 یا پاسخ SASL تفسیر شود.

### بک‌اند

- `BeMessage`: همهٔ `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: تمامی فیلدهای `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE پنج‌بایتی؛ شرایط رایج به‌صورت ثابت‌های وابسته در دسترس هستند؛ شامل مهلت پایان تراکنش `25P04`, مهلت پایان راکددرتراکنش `25P03`, در دست نبودن قفل `55P03`, مهلت پایان جلسهٔ راکد `57P05`, تراکنش ناموفق `25P02`, گره‌میر `40P01`, و ممنوعیت عملیات در تراکنش فعال `25001`.
- `FieldDescription`: نام ستون، OID جدول، شمارهٔ ویژگی، OID نوع، عرض، بازساز نوع، و فرمت؛ `new_array` یک ستون آرایهٔ یک‌بُعدی تولید می‌کند و در صورتی که نوع عنصر OID آرایهٔ معینی نداشته باشد، مقدار `None` برمی‌گرداند.

### کدگذاری و محدودیت‌ها

- `WireBuf`: رابط هدف کدگذاری؛ `Vec<u8>` پیاده‌سازی پیش‌فرض است؛ لایهٔ شبکه می‌تواند آن را برای بافرهای گروهی ارسال پیاده‌سازی کند تا پیام‌ها مستقیماً در بافر نوشته شوند.
- `MAX_FRAME_LEN`: محدودیت پیش‌فرض هر فریم برابر 64 MiB؛ طول اعلام‌شده‌ای که از این حد فراتر رود، رد می‌شود.
- `MAX_UNAUTH_FRAME_LEN`: محدودیت هر فریم برابر 16 KiB پیش از تکمیل احراز هویت، به‌منع افزایش مصرف بافر توسط اتصالات بدون احراز هویت.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: سقف تعداد پارامترها، تعداد ستون‌های نتیجه، و تعداد عناصر آرایه.
- `MAX_SASL_METHOD`: سقف تعداد سازوکارهای SASL اعلان‌شده در یک درخواست احراز هویت.
- `MAX_STARTUP_PACKET_LEN`: حداکثر اندازهٔ بستهٔ راه‌اندازی، مطابق 10000 بایت PostgreSQL.

### OIDهای نوع و Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: نگاشت یکپارچه میان OIDهای اسکالر و آرایه، با استفاده مستقیم از `anydb_pg_err::OidMap` و `SqlType` بدون حفظ جدول جداگانه‌ای از OIDهای آرایه؛ `typlen` انواع پهنای ثابت را پوشش می‌دهد، `cstring` مقدار `-2` دارد و `vector` متغیر‌طول است.
- `DynamicOidMap`: OIDهای پویا را بر اساس `Type ('Y')` در جریان تکثیر از ناشر فرا می‌گیرد؛ جستجوی دوسویه بر اساس OID یا نام نوع برای `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` و `vector` را پشتیبانی می‌کند.
- `encode_datum_text` و `encode_datum_binary`: اعداد صحیح از طریق `itoa` و اعداد اعشاری از طریق `zmij` مستقیماً در بافر خروجی نوشته می‌شوند.
- `encode_datum_typed`: پیشوند متنی و پرچم `is_cidr` باینری را بر اساس نوع ستون، بین `inet` و `cidr` تمایز می‌دهد؛ یک آفست `+00` را به متن `timestamptz` افزودن می‌کند.
- `DecodeBuf`: کدگذاری معکوس متنی و باینری؛ رشته‌های متنی و بایتی از ورودی قرض می‌گیرند، در حالی که `numeric`، `bytea` فرار-شده، `vector` و `varbit` باینری از یک بافر داخلی قرض می‌گیرند.
- پوشش `bool`، تمام عرض‌های عدد صحیح، `float4`/`float8`، `text`، `bytea`، `uuid`، `timestamp`، `timestamptz`، `date`، `time`، `timetz`، `interval`، `vector`، `jsonb`، `pg_lsn`، `bit`/`varbit`، `inet`/`cidr` و `numeric`.
- `pg_lsn` به `Uint8` و متن `varbit` به `Text` کدگذاری معکوس می‌شوند؛ هیچ‌کدام واریانت اختصاصی در `Datum` ندارند.
- `infinity` برای `timestamp` و آرایه‌های چندبعدی فراتر از محدوده قابل بیان `Datum` هستند؛ خطای `Unsupported` برمی‌گردد.
- `encode_array_text`، `decode_array_text`، `encode_array_binary`، `decode_array_binary`: فرمت‌های متنی و باینری برای آرایه‌های یک‌بُعدی؛ هر عنصر بر اساس نوع اعلام‌شده آن کدگذاری می‌شود.
- `encode_record_binary` و `decode_record_binary`: دنباله باینری میدان‌ها برای `record` ترکیبی ناشناس (OID 2249)؛ بدنه میدان‌ها بر اساس نوع مربوطه بدون تغییر نگه داشته می‌شود و آرایه‌هایی مانند `text[]` قابل تودرتوب‌سازی هستند.
- `encode_record_array_binary` و `decode_record_array_binary`: دور-مسیر باینری برای آرایه‌های `_record` (OID 2287)؛ سرتاسل آرایه و طول هر عنصر به‌طور یکنواخت از طریق یک struct با اندازه ثابت تفسیر می‌شود.
- `ArrayHead`، `ArrayDimHead`، `RecordHead`، `RecordFieldHead`: ساختارهای ثابت-اندازه `zerocopy` با `I32`/`U32` big-endian؛ پیشوند آرایه و ریکارد ترکیبی دیگر به‌صورت دستی با جابه‌جایی بایتی برش نمی‌خورند.
- `RECORD_OID`، `RECORD_ARRAY_OID`، `UNKNOWN_OID`: ثابت‌های استاندارد OID برای `record`، `_record` و `unknown`؛ پارامترهای `unknown` در هر دو فرمت متنی و باینری به‌عنوان متن بایند می‌شوند.

### SCRAM و MD5

- `ServerSecret`: تجزیه، تولید و خروجی‌دهی `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- هر دو کلاینت و سرور پیش از PBKDF2، SASLprep (RFC 4013) را روی گذرواژه اعمال می‌کنند؛ اگر نرمال‌سازی ممکن نباشد، به بایت‌های خام بازمی‌گردند، مطابق با PostgreSQL.
- `ServerExchange`: دست‌مسلطی سه‌مرحله‌ای سمت سرور؛ `client_first` مقدار `server-first-message` را برمی‌گرداند و `client_final` اثبات را بررسی و `server-final-message` را برمی‌گرداند.
- `ClientExchange`: دست‌مسلطی سمت کلاینت؛ `first`، `final_message`، `verify_server_final`.
- `md5_password`: پاسخ قدیمی PostgreSQL با فرمت `md5(md5(password || user) || salt)` را تولید می‌کند.

### تکراری منطقی

- `ReplMsg`: `XLogData` (`'w'`)، `PrimaryKeepalive` (`'k'`)، `StandbyStatusUpdate` (`'r'`) و `HotStandbyFeedback` (`'h'`) در جریان `CopyBoth`؛ رمزنگاری علامت بیرونی `CopyData` را حذف می‌کند و `parse` نیز بدنه‌ی پیام را می‌پذیرد.
- `PgOutputMsg`: `Begin`، `Commit`، `Origin`، `Message ('M')`، `Type`، `Relation`، `Insert`، `Update`، `Delete`، `Truncate`، به‌علاوه تراکنش‌های جریان‌دار نسخه ۲، `BeginPrepare ('b')`/دوفازی نسخه ۳ و `StreamAbort` گسترش‌یافته در نسخه ۴؛ `Prepare` و `StreamPrepare` چیدمان یکسانی دارند و هر دو با `flag` آغاز می‌شوند. از نسخه ۲ به بعد، تراکنش‌های جریان‌دار `xid` را بلافاصله پس از بایت نشانگر `Message`/`Type`/`Relation` قرار می‌دهند و `parse_in_stream` در دسترس است.
- `PgOutputVersion`: از `V1` تا `V4`؛ `StreamAbort` در نسخه‌های ۲/۳ تنها `xid` و `subxid` را حمل می‌کند و نسخه ۴ `abort_lsn` و `abort_time` را اضافه می‌کند؛ رمزنگاری و رمزگشایی دقیقاً چیدمان را بر اساس نسخه انتخاب می‌کنند.
- `TupleData`، `TupleValue`، `OldTuple`: استفاده بدون کپی از بایت‌های فریم برای چهار نوع مقدار ستونی `'n'`، `'u'`، `'t'`، `'b'`.
- `PgLsn`: نمایش و تجزیه‌ی بیس ۱۶ `X/YYYYYYYY`؛ `PG_EPOCH_UNIX_MICRO` و `PG_EPOCH_UNIX_DAY` مقادیر جابه‌جایی از مبدأ ۲۰۰۰-۰۱-۰۱ را ارائه می‌دهند.
