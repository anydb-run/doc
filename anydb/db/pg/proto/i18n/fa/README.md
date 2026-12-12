# anydb_pg_proto

رمزگذار و رمزگشای خالص Rust برای پروتکل خطی PostgreSQL v3: پیام‌های سمت پیش‌رو و پس‌رو، دست‌دادن دوطرفه SCRAM-SHA-256، فرمت‌های متنی و باینری سازگار با `anydb_base::Datum`، و همچنین رمزگذاری و رمزگشایی `CopyBoth` و `pgoutput` v1–v4 مورد نیاز برای کپی منطقی.

بدون وابستگی به زمان‌باز اجرای غیرهمگام و بدون نگه‌داشتن socket. پیام‌ها مستقیماً بایت‌های دریافتی را وام می‌گیرند؛ کدگذاری در `WireBuf` پیاده‌سازی‌شده توسط فراخواننده نوشته می‌شود و لایه شبکه می‌تواند مستقیماً در بلوک‌های ارسالِ تخصیص‌یافته از پُل بنویسد و طول چهاربایتی را درجا بازپس‌گیری کند. تکه‌بندی و چسبیدن بسته‌ها بر عهده لایه شبکه است و این crate فقط تعداد بایت‌های تک‌فریمی و تعداد پارامترها را کنترل می‌کند.

OIDهای پارامتر `Parse`، مقادیر پارامتر و کدهای فرمت `Bind` در مقیاس‌های متداول مستقیماً درون‌خطی ذخیره می‌شوند (8 پارامتر، 2 کد فرمت) و برای هر پیام حافظه توده‌ای جداگانه برای این فهرست‌ها تخصیص داده نمی‌شود؛ تنها هنگام فراتر رفتن از ظرفیت درون‌خطی به حافظه توده‌ای برمی‌گردد.

مرحله راه‌اندازی از v3.0 تا v3.2 را پشتیبانی می‌کند: طول کلیدهای `CancelRequest` و `BackendKeyData` بر اساس طول سیمی تحلیل می‌شود و v3.2 می‌تواند کلیدهایی با 4 تا 256 بایت حمل کند. `PG19_PARAMETER_STATUS` پارامترهای استانداردی را که پس از تکمیل راه‌اندازی PG 19 باید بازگردانده شوند، ارائه می‌دهد.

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
  // پارامترهای راه‌اندازی از builder وام گرفته می‌شوند و تا پیش از تکمیل کدگذاری باید زنده بمانند
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query و Sync دو پیام مجاور هستند و تجزیه‌گر آن‌ها را به‌ترتیب از یک بخش بایتی واحد استخراج می‌کند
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

نمونه کامل را در `examples/wire_round_trip.rs` ببینید.

نتیجه رمزگشایی بایت‌های ورودی را وام می‌گیرد؛ بنابراین پیش از تجزیه بعدی باید پیام قبلی رها شود.

### احراز هویت

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // در استقرار واقعی، verifier از pg_authid دریافت می‌شود
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // nonce ثابت امکان بازتولید را فراهم می‌کند؛ سمت سرور می‌تواند به‌جای آن از ServerExchange::random استفاده کند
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

نمونه کامل را در `examples/scram_handshake.rs` ببینید.

## رابط‌ها

### راه‌اندازی و سمت پیش‌رو

- `FeStartupPacket`: شامل `StartupMessage`، `SSLRequest`، `GSSENCRequest` و `CancelRequest` است؛ `secret` در `CancelRequest` یک برش وام‌گرفته‌شده با محدودیت طول 4 تا 256 بایت است. پارامترهای راه‌اندازی دسترسی‌های `user`، `database`، `options` و `application_name` را فراهم می‌کنند.
- `PROTOCOL_VERSION_3` و `PROTOCOL_VERSION_3_2`: شماره نسخه پروتکل؛ `SslRequest { direct }` نشان‌دهنده اتصال TLS مستقیم است که در آن اولین بایت همان TLS ClientHello باشد.
- `PG19_PARAMETER_STATUS`، `SERVER_VERSION`، `SERVER_VERSION_NUM`، `CLIENT_ENCODING`، `DATE_STYLE` و `TIME_ZONE`: پارامترهای مذاکره راه‌اندازی PG 19.
- `StartupParamBuilder`: جفت‌های پارامتر `name\0value` را می‌چسباند؛ `StartupParam` بایت‌های آن را به‌صورت تکرارکننده وام می‌گیرد.
- `FeMessage`: شامل `Query`، `Parse`، `Bind`، `Describe`، `Execute`، `Close`، `Sync`، `Flush`، `Terminate`، `CopyData`، `CopyDone`، `CopyFail`، `PasswordMessage`، `SaslInitialResponse` و `SaslResponse` است.
- `AuthKind`: تعیین می‌کند که نشانگر مشترک `p` باید به‌عنوان رمز عبور متنی/MD5 یا پاسخ SASL تجزیه شود.

### سمت پس‌رو

- `BeMessage`: شامل تمام پیام‌های `Authentication*`، `ParameterStatus`، `BackendKeyData`، `ReadyForQuery`، `RowDescription`، `DataRow`، `CommandComplete`، `ParseComplete`، `BindComplete`، `CloseComplete`، `NoData`، `ParameterDescription`، `EmptyQueryResponse`، `NegotiateProtocolVersion`، `ErrorResponse`، `NoticeResponse`، `NotificationResponse`، `CopyInResponse`، `CopyOutResponse`، `CopyBothResponse`، `CopyData`، `CopyDone` و `CopyFail` است.
- `ErrorResponse`: تمام فیلدهای `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: یک SQLSTATE پنج‌بایتی که شرایط متداول آن به‌صورت ثابت‌های مرتبط ارائه شده‌اند؛ شامل زمان‌اتمام تراکنش `25P04`، زمان‌اتمام تراکنش خالی `25P03`، در دسترس‌نبودن قفل `55P03`، زمان‌اتمام نشست خالی `57P05`، تراکنش شکست‌خورده `25P02`، قفل‌زدگی `40P01` و عملیات غیرمجاز درون تراکنش فعال `25001`.
- `FieldDescription`: نام ستون، OID جدول، شماره ویژگی، OID نوع، عرض، توضیحات نوع و فرمت؛ `new_array` یک ستون آرایه یک‌بعدی ایجاد می‌کند و اگر نوع عنصر OID آرایه نداشته باشد، `None` بازگردانده می‌شود.

### کدگذاری و محدودیت‌ها

- `WireBuf`: رابط مقصد کدگذاری است و `Vec<u8>` پیاده‌سازی پیش‌فرض آن است؛ لایه شبکه می‌تواند این رابط را روی بلوک‌های ارسالِ تخصیص‌یافته از پُل پیاده‌سازی کند تا پیام‌ها مستقیماً در بلوک‌های ارسال نوشته شوند.
- `MAX_FRAME_LEN`: حداکثر پیش‌فرض تک‌فریم 64 MiB است؛ طول اعلام‌شده‌ای که از این حد فراتر رود، رد می‌شود.
- `MAX_UNAUTH_FRAME_LEN`: حداکثر تک‌فریم پیش از تکمیل احراز هویت 16 KiB است تا از بزرگ‌نمایی بافر در اتصال‌های احراز‌نشده جلوگیری شود.
- `MAX_PARAM_COUNT`، `MAX_FIELD_COUNT` و `MAX_ARRAY_LEN`: حداکثر شمار پارامترها، ستون‌های نتیجه و عناصر آرایه.
- `MAX_SASL_METHOD`: حداکثر تعداد سازوکارهای SASL اعلام‌شده در یک درخواست احراز هویت.
- `MAX_STARTUP_PACKET_LEN`: حداکثر طول بسته راه‌اندازی، منطبق با 10000 بایت در PostgreSQL.

### شناسه OID نوع و Datum

- `array_oid`، `element_oid`، `is_array_oid`، `type_len`: نگاشت یکپارچه OID اسکالر و OID آرایه؛ مستقیماً از `anydb_pg_err::OidMap` و `SqlType` استفاده می‌شود و جدول تکراری OID آرایه نگهداری نمی‌شود؛ `typlen` انواع با عرض ثابت را پوشش می‌دهد، `cstring` برابر با `-2` و `vector` متغیرطول است.
- `DynamicOidMap`: بر اساس `Type ('Y')` در جریان کپی، OIDهای پویای سمت انتشار را یاد می‌گیرد و بر اساس OID یا نام نوع، جست‌وجوی دوطرفه‌ای برای `i8`، `u8`، `u16`، `u32`، `u64`، `i128`، `u128` و `vector` انجام می‌دهد.
- `encode_datum_text`، `encode_datum_binary`: اعداد صحیح با `itoa` و اعداد شناور با `zmij` مستقیماً در بافر خروجی نوشته می‌شوند.
- `encode_datum_typed`: بر اساس نوع ستون، پیشوند متنی و پرچم باینری `is_cidr` را برای `inet` و `cidr` متمایز می‌کند؛ به متن `timestamptz` جابه‌جایی `+00` افزوده می‌شود.
- `DecodeBuf`: رمزگشایی متنی و باینری؛ رشته‌های متنی و بایتی از ورودی استفاده می‌کنند، درحالی‌که `numeric`، `bytea` با خروجی escape‌شده، `vector` و `varbit` باینری از بافر داخلی استفاده می‌کنند.
- پوشش `bool`، تمام عرض‌های عدد صحیح، `float4`/`float8`، `text`، `bytea`، `uuid`، `timestamp`، `timestamptz`، `date`، `time`، `timetz`، `interval`، `vector`، `jsonb`، `pg_lsn`، `bit`/`varbit`، `inet`/`cidr` و `numeric` را دارد.
- `pg_lsn` به‌صورت `Uint8` رمزگشایی می‌شود و متن `varbit` به‌صورت `Text`؛ هیچ‌کدام در `Datum` گونهٔ مستقلی ندارند.
- `infinity` در `timestamp` و آرایه‌های چندبعدی خارج از محدودهٔ نمایش‌پذیر `Datum` هستند و خطای `Unsupported` برمی‌گردانند.
- `encode_array_text`، `decode_array_text`، `encode_array_binary`، `decode_array_binary`: قالب‌های متنی و باینری آرایهٔ یک‌بعدی؛ کدگذاری تک‌تک عناصر بر اساس نوع اعلام‌شده.
- `encode_record_binary`، `decode_record_binary`: توالی باینری فیلدهای `record` مرکب گمنام (OID 2249)؛ بار مفید هر فیلد مطابق نوع خود دست‌نخورده باقی می‌ماند و آرایه‌هایی مانند `text[]` را می‌توان به‌صورت تو در تو دربر گرفت.
- `encode_record_array_binary`، `decode_record_array_binary`: رفت‌وبرگشت باینری آرایهٔ `_record` (OID 2287)؛ سرآغاز آرایه و طول هر عنصر به‌طور یکپارچه با ساختار با طول ثابت تجزیه می‌شود.
- `ArrayHead`، `ArrayDimHead`، `RecordHead`، `RecordFieldHead`: ساختارهای با طول ثابت `zerocopy` با استفاده از بزرگ‌انداز `I32`/`U32`؛ پیشوندهای آرایه و رکورد مرکب دیگر به‌دست بر اساس جابه‌جایی بایتی برش داده نمی‌شوند.
- `RECORD_OID`، `RECORD_ARRAY_OID`، `UNKNOWN_OID`: ثابت‌های OID استاندارد برای `record`، `_record` و `unknown`؛ پارامتر `unknown` در هر دو قالب متنی و باینری به‌صورت متنی متصل می‌شود.

### SCRAM و MD5

- `ServerSecret`: تجزیه، تولید و خروجی `SCRAM-SHA-256$<تعداد تکرار>:<نمک>$<StoredKey>:<ServerKey>` را انجام می‌دهد.
- مشتری و سرور پیش از PBKDF2، SASLprep (RFC 4013) را بر رمز عبور اعمال می‌کنند؛ اگر نرمال‌سازی ممکن نباشد، به بایت‌های اصلی بازمی‌گردند، مطابق با PostgreSQL.
- `ServerExchange`: دست‌دادن سه‌مرحله‌ای سمت سرور؛ `client_first` پیام `server-first-message` را برمی‌گرداند و `client_final` اثبات را تأیید کرده و `server-final-message` را بازمی‌گرداند.
- `ClientExchange`: دست‌دادن سمت مشتری؛ `first`، `final_message`، `verify_server_final`.
- `md5_password`: پاسخ قدیمی PostgreSQL به‌شکل `md5(md5(password || user) || salt)` را تولید می‌کند.

### کپی منطقی

- `ReplMsg`: `XLogData` (`'w'`)، `PrimaryKeepalive` (`'k'`)، `StandbyStatusUpdate` (`'r'`) و `HotStandbyFeedback` (`'h'`) در جریان `CopyBoth`؛ هنگام کدگذاری برچسب بیرونی `CopyData` درج نمی‌شود و `parse` نیز بار مفید آن را دریافت می‌کند.
- `PgOutputMsg`: `Begin`، `Commit`، `Origin`، `Message ('M')`، `Type`، `Relation`، `Insert`، `Update`، `Delete`، `Truncate`، به‌علاوهٔ تراکنش‌های جریان‌ای v2، `BeginPrepare ('b')`/دومرحله‌ای v3 و `StreamAbort` افزوده‌شده در v4؛ چیدمان `Prepare` و `StreamPrepare` یکسان است و هر دو با `flag` آغاز می‌شوند. از v2 به بعد، در تراکنش‌های جریان‌ای `xid` بلافاصله پس از بایت برچسب `Message`/`Type`/`Relation` قرار می‌گیرد و `parse_in_stream` در دسترس است.
- `PgOutputVersion`: از `V1` تا `V4`؛ `StreamAbort` در v2/v3 فقط `xid` و `subxid` دارد، در v4 `abort_lsn` و `abort_time` افزوده شده‌اند؛ کدگذاری و رمزگشایی چیدمان را دقیقاً بر اساس نسخه انتخاب می‌کنند.
- `TupleData`، `TupleValue`، `OldTuple`: چهار نوع مقدار ستون (`'n'`، `'u'`، `'t'`، `'b'`) بایت‌های فریم را بدون کپی (صفرکپی) به‌طور امانی به‌کار می‌برند.
- `PgLsn`: نمایش و تحلیل شش‌ده‌گانه در قالب `X/YYYYYYYY`؛ `PG_EPOCH_UNIX_MICRO` و `PG_EPOCH_UNIX_DAY` جابجاییِ اپوک نسبت به 2000-01-01 را مشخص می‌کنند.
