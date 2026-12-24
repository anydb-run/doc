# anydb_pg_proto

رمزگذار و رمزگشای پروتکل خطی PostgreSQL نسخهٔ v3 که کاملاً با Rust پیاده‌سازی شده است؛ از پیام‌های سمت کلاینت و سرور، دست‌زدن دوطرفهٔ SCRAM-SHA-256، فرمت‌های متنی و باینری قابل تعامل با `anydb_base::Datum` و همچنین رمزگذارها و رمزگشاهای `CopyBoth` و `pgoutput` v1–v4 برای کپی منطقی پشتیبانی می‌کند.

هیچ وابستگی‌ای به زمان‌اجرای غیرهمگام ندارد و مالکیت سوکت را در اختیار نمی‌گیرد. پیام‌ها مستقیماً از بایت‌های دریافتی امانت گرفته می‌شوند؛ هنگام رمزگذاری، داده‌ها به `WireBuf` پیاده‌سازی‌شده توسط فراخواننده نوشته می‌شوند و لایهٔ شبکه می‌تواند آن‌ها را مستقیماً در بافر ارسالِ گروه‌بندی‌شده بنویسد و درجا فیلد طولِ چهاربایتی را بازنویسی کند. قاب‌بندی و ادغام‌سازی بر عهدهٔ لایهٔ شبکه است؛ این crate فقط تعداد بایت‌ها و پارامترهای هر قاب را بررسی می‌کند.

برای پرس‌وجوهای گسترش‌یافته، OIDهای پارامترهای `Parse`، مقادیر پارامتر و کدهای فرمت `Bind` در اندازهٔ متداول به‌صورت درون‌خطی ذخیره می‌شوند (۸ پارامتر و ۲ کد فرمت)؛ این فهرست‌ها برای هر پیام تخصیص هیپ دریافت نمی‌کنند. تخصیص هیپ تنها هنگامی انجام می‌شود که ظرفیت درون‌خطی بیش از حد شود.

مرحلهٔ راه‌اندازی از v3.0 تا v3.2 پشتیبانی می‌کند: طول کلیدهای `CancelRequest` و `BackendKeyData` از طول اعلام‌شده روی خط تحلیل می‌شود؛ v3.2 می‌تواند کلیدهایی با طول ۴ تا ۲۵۶ بایت را حمل کند. `PG19_PARAMETER_STATUS` فهرستی از پارامترهای استانداردی است که سرور باید پس از تکمیل راه‌اندازی PG 19 گزارش دهد.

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
  // پارامترهای راه‌اندازی از builder امانت گرفته می‌شوند؛ تا پایان رمزگذاری باید همچنان معتبر بمانند
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query و Sync دو پیام متوالی‌اند؛ تجزیه‌گر آن‌ها را به‌ترتیب از یک برش بایتی واحد استخراج می‌کند
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // اعداد صحیح گسترش‌یافته از OID ثابت و فرمت باینری big-endian استفاده می‌کنند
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

برای مشاهدهٔ نمونهٔ کامل، به `examples/wire_round_trip.rs` مراجعه کنید.

نتیجهٔ رمزگشایی از بایت‌های ورودی امانت گرفته می‌شود؛ بنابراین باید پیش از تجزیهٔ بعدی، پیام قبلی را رها کرد.

### احراز هویت

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // در محیط تولید، اعتبارسنج از pg_authid دریافت می‌شود
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // nonce ثابت قابلیت تکرارپذیری را تضمین می‌کند؛ سرور می‌تواند به ServerExchange::random تغییر وضعیت دهد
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

برای مشاهدهٔ نمونهٔ کامل، به `examples/scram_handshake.rs` مراجعه کنید.

## API

### راه‌اندازی و فرانت‌اند

- `FeStartupPacket`: شامل `StartupMessage`، `SSLRequest`، `GSSENCRequest` و `CancelRequest` است؛ `secret` درون `CancelRequest` یک برش امانتی است که طول آن باید بین ۴ تا ۲۵۶ بایت باشد. پارامترهای راه‌اندازی دسترسی‌های `user`، `database`، `options` و `application_name` را در دسترس قرار می‌دهند.
- `PROTOCOL_VERSION_3` و `PROTOCOL_VERSION_3_2`: شماره‌های نسخهٔ پروتکل؛ `SslRequest { direct }` اتصال مستقیم TLS را نشان می‌دهد و بایت نخست آن TLS ClientHello است.
- `PG19_PARAMETER_STATUS`، `SERVER_VERSION`، `SERVER_VERSION_NUM`، `CLIENT_ENCODING`، `DATE_STYLE`، `TIME_ZONE`: پارامترهای مذاکره‌ی راه‌اندازی PG 19.
- `StartupParamBuilder`: جفت‌های پارامتر `name\0value` را می‌چسباند؛ `StartupParam` از تکرارگر بایت‌های آن امانت می‌گیرد.
- `FeMessage`: `Query`، `Parse`، `Bind`، `Describe`، `Execute`، `Close`، `Sync`، `Flush`، `Terminate`، `CopyData`، `CopyDone`، `CopyFail`، `PasswordMessage`، `SaslInitialResponse`، `SaslResponse`.
- `AuthKind`: تعیین می‌کند که نشانگر مشترک `p` به‌عنوان رمز عبور متنی/MD5 یا پاسخ SASL تجزیه شود.

### بک‌اند

- `BeMessage`: تمامی پیام‌های `Authentication*`، `ParameterStatus`، `BackendKeyData`، `ReadyForQuery`، `RowDescription`، `DataRow`، `CommandComplete`، `ParseComplete`، `BindComplete`، `CloseComplete`، `NoData`، `ParameterDescription`، `EmptyQueryResponse`، `NegotiateProtocolVersion`، `ErrorResponse`، `NoticeResponse`، `NotificationResponse`، `CopyInResponse`، `CopyOutResponse`، `CopyBothResponse`، `CopyData`، `CopyDone` و `CopyFail` را در بر می‌گیرد.
- `ErrorResponse`: تمام فیلدهای `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` را شامل می‌شود.
- `SqlState`: یک SQLSTATE پنج‌بایتی است؛ شرایط متداول به‌صورت ثابت‌های مرتبط ارائه شده‌اند؛ از جمله مهلت‌زمان معامله `25P04`، مهلت‌زمان معاملهٔ بی‌فعال `25P03`، در دسترس نبودن قفل `55P03`، مهلت‌زمان نشست بی‌فعال `57P05`، شکست معامله `25P02`، بن‌بست `40P01` و عملیات ممنوع در معاملهٔ فعال `25001`.
- `FieldDescription`: شامل نام ستون، OID جدول، شمارهٔ ویژگی، OID نوع، عرض، اصلاح‌کنندهٔ نوع و فرمت است؛ `new_array` یک ستون آرایهٔ یک‌بعدی ایجاد می‌کند و اگر نوع عنصر OID آرایه نداشته باشد، `None` برمی‌گرداند.

### کدگذاری و محدودیت‌ها

- `WireBuf`: رابط مقصد رمزگذاری است؛ `Vec<u8>` پیاده‌سازی پیش‌فرض آن است. لایهٔ شبکه می‌تواند این رابط را برای بافرهای ارسالِ گروه‌بندی‌شده پیاده‌سازی کند تا پیام‌ها مستقیماً در بافر نوشته شوند.
- `MAX_FRAME_LEN`: حد پیش‌فرض هر قاب ۶۴ MiB است؛ اعلام طولی بیش از این مقدار رد خواهد شد.
- `MAX_UNAUTH_FRAME_LEN`: حد هر قاب پیش از تکمیل احراز هویت ۱۶ KiB است تا از افزایش مصرف بافر توسط اتصالات احراز‌نشده جلوگیری شود.
- `MAX_PARAM_COUNT`، `MAX_FIELD_COUNT` و `MAX_ARRAY_LEN`: حداکثر تعداد پارامترها، ستون‌های نتیجه و عناصر آرایه.
- `MAX_SASL_METHOD`: حداکثر تعداد مکانیسم‌های SASل اعلام‌شده در یک درخواست احراز هویت.
- `MAX_STARTUP_PACKET_LEN`: حداکثر اندازهٔ بستهٔ راه‌اندازی که با مقدار ۱۰۰۰۰ بایت PostgreSQL مطابقت دارد.

### OIDهای نوع و Datum

- `array_oid`، `element_oid`، `is_array_oid` و `type_len`: نگاشت یکپارچه‌ای بین OIDهای اسکالر و آرایه ارائه می‌دهند و مستقیماً از `anydb_pg_err::OidMap` و `SqlType` استفاده می‌کنند، بنابراین نیازی به نگهداری جدول تکراری OIDهای آرایه نیست؛ `typlen` برای انواع با طول ثابت جایگزین می‌شود، `cstring` مقدار `-2` دارد و `vector` برای انواع متغیرطول است.
- `DynamicOidMap`: یادگیری OID پویا از ناشر بر اساس `Type ('Y')` در جریان تکثیر؛ پشتیبانی جستجوی دوسویه برای `i8`، `u8`، `u16`، `u32`، `u64`، `i128`، `u128` و `vector` بر اساس OID یا نام نوع.
- `encode_datum_text`، `encode_datum_binary`: اعداد صحیح از طریق `itoa` و اعداد اعشاری از طریق `zmij` مستقیماً در بافر خروجی نوشته می‌شوند.
- `encode_datum_typed`: بر اساس نوع ستون، پیشوند متنی `inet` و `cidr` و نشانهٔ `is_cidr` دودویی را تمایز می‌دهد؛ برای متن `timestamptz` جابه‌جایی `+00` افزوده می‌شود.
- `DecodeBuf`: رمزگشایی متنی و دودویی؛ رشته‌های متنی و بایتی از ورودی قرضی‌گیری می‌شوند، در حالی که `numeric`، `bytea` فرار‌شده، `vector` و `varbit` دودویی از بافر داخلی قرضی‌گیری می‌شوند.
- شامل `bool`، تمام پهنای اعداد صحیح، `float4`/`float8`، `text`، `bytea`، `uuid`، `timestamp`، `timestamptz`، `date`، `time`، `timetz`، `interval`، `vector`، `jsonb`، `pg_lsn`، `bit`/`varbit`، `inet`/`cidr` و `numeric`.
- `pg_lsn` به `Uint8` و `varbit` متنی به `Text` رمزگشایی می‌شوند؛ هر دو در `Datum` متغیر اختصاصی ندارند.
- `infinity` برای `timestamp` و آرایه‌های چندبُعدی فراتر از بردار بیان‌پذیری `Datum` است؛ خطای `Unsupported` بازگشت داده می‌شود.
- `encode_array_text`، `decode_array_text`، `encode_array_binary`، `decode_array_binary`: فرمت متنی و دودویی آرایه‌های یک‌بُعدی، با رمزگذاری تک‌تک عناصر بر اساس نوع اعلام‌شدهٔ هر یک.
- `encode_record_binary`، `decode_record_binary`: دنبالهٔ دودویی فیلدهای نوع ترکیبی نامدار `record` (OID 2249)؛ بار فیلدی هر ستون بر اساس نوع آن بدون تغییر حفظ می‌شود و آرایه‌هایی مانند `text[]` قابل تودرتوبی هستند.
- `encode_record_array_binary`، `decode_record_array_binary`: رفت‌وبرگشت دودویی آرایهٔ `_record` (OID 2287)؛ سر آرایه و طول هر عنصر از طریق ساختارهای اندازهٔ ثابت به‌صورت یکنواخت تحلیل می‌شوند.
- `ArrayHead`، `ArrayDimHead`، `RecordHead`، `RecordFieldHead`: ساختارهای اندازهٔ ثابت `zerocopy` با `I32`/`U32` بزرگ‌رسانه؛ پیشوند آرایه‌ها و رکوردهای ترکیبی دیگر از طریق جابه‌جایی بایتی دستی بریده نمی‌شوند.
- `RECORD_OID`، `RECORD_ARRAY_OID`، `UNKNOWN_OID`: ثابت‌های OID استاندارد برای `record`، `_record` و `unknown`؛ پارامتر `unknown` در هر دو فرمت متنی و دودویی به متن پیوند می‌خورد.

### SCRAM و MD5

- `ServerSecret`: تجزیه، تولید و خروجی `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- هر دو سمت کلاینت و سرور پیش از اجرای PBKDF2، نرمال‌سازی SASLprep (RFC 4013) را بر روی رمز عبور اعمال می‌کنند؛ در صورت عدم امکان نرمال‌سازی، به بایت‌های اصلی بازمی‌گردند، مطابق با رفتار PostgreSQL.
- `ServerExchange`: دست‌دادن سه‌مرحله‌ای سمت سرور؛ `client_first` پیام `server-first-message` را برمی‌گرداند، `client_final` گواهی را تأیید کرده و `server-final-message` را برمی‌گرداند.
- `ClientExchange`: دست‌مسلطی سمت کلاینت؛ `first`، `final_message`، `verify_server_final`.
- `md5_password`: تولید پاسخ `md5(md5(password || user) || salt)` برای نسخه‌های قدیمی PostgreSQL.

### تکراری منطقی

- `ReplMsg`: `XLogData` (`'w'`)، `PrimaryKeepalive` (`'k'`)، `StandbyStatusUpdate` (`'r'`) و `HotStandbyFeedback` (`'h'`) روی جریان `CopyBoth`؛ هنگام رمزگذاری علامت بیرونی `CopyData` حذف می‌شود و `parse` نیز همان بار را می‌پذیرد.
- `PgOutputMsg`: `Begin`، `Commit`، `Origin`، `Message ('M')`، `Type`، `Relation`، `Insert`، `Update`، `Delete`، `Truncate`، به‌علاوهٔ تراکنش‌های جریانی v2، `BeginPrepare ('b')`/دومرحله‌ای v3 و `StreamAbort` گسترش‌یافتهٔ v4؛ `Prepare` و `StreamPrepare` چیدمان یکسانی دارند و هر دو با `flag` آغاز می‌شوند. از v2 به‌بعد، تراکنش‌های جریانی `xid` را بلافاصله پس از بایت علامت `Message`/`Type`/`Relation` قرار می‌دهند و `parse_in_stream` در دسترس است.
- `PgOutputVersion`: از `V1` تا `V4`؛ `StreamAbort` در v2/v3 تنها `xid` و `subxid` را همراه دارد، در v4 `abort_lsn` و `abort_time` افزوده شده‌اند؛ رمزگذاری و رمزگشایی به‌دقت بر اساس نسخه چیدمان را انتخاب می‌کنند.
- `TupleData`، `TupleValue`، `OldTuple`: قرضی‌گیری بدون کپی بایت‌های چارچوب برای چهار نوع مقدار ستونی `'n'`، `'u'`، `'t'`، `'b'`.
- `PgLsn`: نمایش و تجزیهٔ هگزادسیمال `X/YYYYYYYY`؛`PG_EPOCH_UNIX_MICRO` و `PG_EPOCH_UNIX_DAY` جابه‌جایی نسبت به مبدأ 2000-01-01 را ارائه می‌دهند.
