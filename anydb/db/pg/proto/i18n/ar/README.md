# anydb_pg_proto

مُشفِّر/مُفكِّك ترميز لبروتوكول PostgreSQL الإصدار 3 مكتوب بالكامل بلغة Rust: يدعم رسائل الطرف الأمامي والخلفي، ومصادقة SCRAM-SHA-256 ثنائية الاتجاه، والتنسيقات النصية والثنائية القابلة للتشغيل البيني مع `anydb_base::Datum`، بالإضافة إلى مُشفِّرات `CopyBoth` و`pgoutput` الإصدارات من v1 إلى v4 المستخدمة في النسخ المنطقي.

لا يعتمد على بيئة تشغيل غير متزامنة، ولا يحتفظ بملكية المقبس. تُستعار الرسائل مباشرةً من البايتات المستلمة؛ وعند الترميز، تُكتب البيانات في `WireBuf` الذي يطبقه المستدعي، بحيث تستطيع طبقة الشبكة كتابتها مباشرةً في مخزن الإرسال المجمع وإعادة ملء حقل الطول ذي الأربعة بايتات في مكانه. تتولى طبقة الشبكة تجزئة الإطارات ودمجها؛ أما هذه المكتبة فتكتفي بالتحقق من عدد البايتات وعدد المعلمات في كل إطار.

بالنسبة للاستعلامات الموسعة، تُخزَّن معلمات `Parse` من نوع OID، وقيم معلمات `Bind`، وأكواد التنسيقات بأسلوب مضمَّن ضمن الأحجام الشائعة (8 معلمات ورمزان للتنسيق)؛ ولا تُخصَّص هذه القوائم في الذاكرة المكدسة لكل رسالة. ولا تُطلَب تخصيصات الذاكرة المكدسة إلا عند تجاوز السعة المضمَّنة.

تدعم مرحلة بدء التشغيل الإصدارات من v3.0 إلى v3.2: يُستنتج طول مفتاح `CancelRequest` و`BackendKeyData` من الطول الوارد في البيانات، ويمكن لإصدار v3.2 استيعاب مفاتيح يتراوح طولها بين 4 و256 بايت. تسرد `PG19_PARAMETER_STATUS` المعلمات القياسية التي يجب على الخادم الإبلاغ عنها بعد اكتمال بدء تشغيل PG 19.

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
  // تستعير معلمات بدء التشغيل من المُنشئ؛ ويجب أن تظل حية حتى اكتمال الترميز
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query وSync رسالتان متجاورتان؛ ويستخرجهما المُحلِّل بالتتابع من شريحة البايتات نفسها
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // تُستخدم الأعداد الصحيحة الموسعة مع OID ثابت وتنسيق ثنائي big-endian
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

راجع `examples/wire_round_trip.rs` للاطلاع على مثال كامل.

تستعير نتائج فك الترميز من بايتات الإدخال، ولذلك يجب التخلص من الرسالة السابقة قبل إجراء التحليل التالي.

### المصادقة

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // في بيئات الإنتاج، يأتي المُتحقِّق من pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // يضمن الـ nonce الثابت إمكانية إعادة الإنتاج؛ ويمكن للخادم التبديل إلى ServerExchange::random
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

راجع `examples/scram_handshake.rs` للاطلاع على مثال كامل.

## API

### بدء التشغيل والواجهة الأمامية

- `FeStartupPacket`: تشمل `StartupMessage` و`SSLRequest` و`GSSENCRequest` و`CancelRequest`؛ ويكون الحقل `secret` في `CancelRequest` شريحة مستعارة، مع قصر طوله بين 4 و256 بايت. وتوفر معلمات بدء التشغيل مُتَصَلِّفات للوصول إلى `user` و`database` و`options` و`application_name`.
- `PROTOCOL_VERSION_3` و`PROTOCOL_VERSION_3_2`: أرقام إصدارات البروتوكول؛ ويُشير `SslRequest { direct }` إلى اتصال TLS مباشر، حيث يكون أول بايت فيه هو TLS ClientHello.
- `PG19_PARAMETER_STATUS`، `SERVER_VERSION`، `SERVER_VERSION_NUM`، `CLIENT_ENCODING`، `DATE_STYLE`، `TIME_ZONE`: معلمات التفاوض في بدء التشغيل لإصدار PG 19.
- `StartupParamBuilder`: يُلحِّم أزواج المعلمات على هيئة `name\0value`؛ ويستعير `StartupParam` مُكرِّر البايتات الخاص بها.
- `FeMessage`: `Query`، `Parse`، `Bind`، `Describe`، `Execute`، `Close`، `Sync`، `Flush`، `Terminate`، `CopyData`، `CopyDone`، `CopyFail`، `PasswordMessage`، `SaslInitialResponse`، `SaslResponse`.
- `AuthKind`: يحدد ما إذا كان يجب تحليل علامة `p` المشتركة ككلمة مرور نصية عادية/MD5 أم كاستجابة SASL.

### الواجهة الخلفية

- `BeMessage`: تشمل جميع رسائل `Authentication*` و`ParameterStatus` و`BackendKeyData` و`ReadyForQuery` و`RowDescription` و`DataRow` و`CommandComplete` و`ParseComplete` و`BindComplete` و`CloseComplete` و`NoData` و`ParameterDescription` و`EmptyQueryResponse` و`NegotiateProtocolVersion` و`ErrorResponse` و`NoticeResponse` و`NotificationResponse` و`CopyInResponse` و`CopyOutResponse` و`CopyBothResponse` و`CopyData` و`CopyDone` و`CopyFail`.
- `ErrorResponse`: تشمل جميع الحقول `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: رمز SQLSTATE المكوَّن من خمسة بايتات؛ وتُقدَّم الحالات الشائعة على هيئة ثوابت مرتبطة، منها مهلة انتهاء المعاملة `25P04`، ومهلة انتهاء المعاملة الخاملة `25P03`، وعدم توفر القفل `55P03`، ومهلة انتهاء الجلسة الخاملة `57P05`، وفشل المعاملة `25P02`، والجمود `40P01`، بالإضافة إلى العمليات المحظورة أثناء وجود معاملة نشطة `25001`.
- `FieldDescription`: تشمل اسم العمود، وOID الجدول، ورقم السمة، وOID النوع، والعرض، ومعدِّل النوع، والتنسيق؛ وتُنشئ `new_array` عمودًا صفائحيًا أحادي البعد، وتُرجع `None` إذا لم يكن لنوع العناصر OID خاص بالمصفوفات.

### الترميز والحدود

- `WireBuf`: واجهة وجهة للترميز؛ ويُعد `Vec<u8>` هو التنفيذ الافتراضي؛ ويمكن لطبقة الشبكة تنفيذ هذه الواجهة لمخزن إرسال مجمع، بحيث تُكتب الرسائل مباشرةً في المخزن.
- `MAX_FRAME_LEN`: الحد الأقصى الافتراضي لكل إطار هو 64 MiB؛ وسيُرفض أي طول مُعلَن يتجاوز هذا الحد.
- `MAX_UNAUTH_FRAME_LEN`: الحد الأقصى لكل إطار قبل اكتمال المصادقة هو 16 KiB، وذلك لمنع الاتصالات غير المصادَق عليها من تضخيم استخدام المخزن.
- `MAX_PARAM_COUNT` و`MAX_FIELD_COUNT` و`MAX_ARRAY_LEN`: الحدود القصوى لعدد المعلمات، وعدد أعمدة النتائج، وعدد عناصر المصفوفة.
- `MAX_SASL_METHOD`: الحد الأقصى لعدد آليات SASL المُعلَن عنها في طلب مصادقة واحد.
- `MAX_STARTUP_PACKET_LEN`: الحد الأقصى لحجم حزمة بدء التشغيل، وهو متوافق مع حد PostgreSQL البالغ 10000 بايت.

### معرّفات الأنواع (OID) وDatum

- `array_oid` و`element_oid` و`is_array_oid` و`type_len`: خريطة موحّدة بين OID الخاصة بالأنواع القياسية والمصفوفات، مع إعادة استخدام `anydb_pg_err::OidMap` و`SqlType` مباشرةً دون الحاجة إلى صيانة جداول مكررة لـ OID الخاصة بالمصفوفات؛ وينطبق `typlen` على الأنواع ذات الطول الثابت، بينما تكون قيمة `cstring` هي `-2` وقيمة `vector` متغيرة الطول.
- `DynamicOidMap`: يُعرِف OIDs الديناميكية من الناشر عبر `Type ('Y')` في تدفق النسخ؛ يدعم `i8` و`u8` و`u16` و`u32` و`u64` و`i128` و`u128` و`vector` للبحث ثنائيّ الاتجاه حسب OID أو اسم النوع.
- `encode_datum_text` و`encode_datum_binary`: تُكتَب الأعداد الصحيحة عبر `itoa` والأعداد العشرية عبر `zmij` مباشرةً في مخزن الإخراج.
- `encode_datum_typed`: يميّز بين بادئة النصّ لـ `inet` و`cidr` وعلامة `is_cidr` الثنائية حسب نوع العمود؛ ويضيف إزاحة `+00` إلى نصّ `timestamptz`.
- `DecodeBuf`: فكّ ترميز النصّ والثنائيّ؛ النصّ وسلاسل البايتات مستعارة من الإدخال، بينما `numeric` و`bytea` المُهَرَّسة و`vector` و`varbit` الثنائيّ مستعارة من المخزن الداخليّ.
- يشمل `bool` وجميع عرضيات الأعداد الصحيحة و`float4`/`float8` و`text` و`bytea` و`uuid` و`timestamp` و`timestamptz` و`date` و`time` و`timetz` و`interval` و`vector` و`jsonb` و`pg_lsn` و`bit`/`varbit` و`inet`/`cidr` و`numeric`.
- يُفكَّ ترميز `pg_lsn` إلى `Uint8`، ويُفكَّ ترميز نصّ `varbit` إلى `Text`؛ لا يملك أيّهما متغيّرًا مخصّصًا في `Datum`.
- قيمة `infinity` لـ `timestamp` والمصفوفات متعدّدة الأبعاد تتجاوز المدى القابل للتعبير في `Datum`؛ تُرجع خطأ `Unsupported`.
- `encode_array_text` و`decode_array_text` و`encode_array_binary` و`decode_array_binary`: صيغ النصّ والثنائيّ للمصفوفات أحاديّة البعد، تُرمَّز عنصرًا تلو الآخر حسب النوع المُعلَن لكلّ عنصر.
- `encode_record_binary` و`decode_record_binary`: سلسلة الحقول الثنائيّة لنوع المركّب مجهول الاسم `record` (OID 2249)؛ يُحتفظ بحِمل كلّ حقل كما هو حسب نوعه، وتُدمَج مصفوفات مثل `text[]`.
- `encode_record_array_binary` و`decode_record_array_binary`: ذهابٌ وإيابٌ ثنائيّ لمصفوفة `_record` (OID 2287)؛ يُحلَّل رأس المصفوفة وطول كلّ عنصر عبر هياكل ذات حجم ثابت.
- `ArrayHead` و`ArrayDimHead` و`RecordHead` و`RecordFieldHead`: هياكل `zerocopy` ذات حجم ثابت تستخدم `I32`/`U32` بتنسيق Big-Endian؛ لم تعد بادئات المصفوفات والسجلات المركّبة تُقصّ يدويًا بإزاحة بايت.
- `RECORD_OID` و`RECORD_ARRAY_OID` و`UNKNOWN_OID`: ثوابت OID القياسية لـ `record` و`_record` و`unknown`؛ تُربَط معاملات `unknown` كنصّ في كلّ من صيغة النصّ والثنائيّ.

### SCRAM وMD5

- `ServerSecret`: يحلّل ويُنتج ويخرج `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- يطبّق كلّ من العميل والخادم تطبيع SASLprep (RFC 4013) على كلمة المرور قبل تنفيذ PBKDF2؛ وفي حال تعذُّر التطبيع، يُعتمد على البايتات الأصليّة، بما يتوافق مع سلوك PostgreSQL.
- `ServerExchange`: مصافحة من ثلاث خطوات على الخادم؛ `client_first` تعيد `server-first-message`، و`client_final` تحقّق من الإثبات وتعيد `server-final-message`.
- `ClientExchange`: مصافحة جانب العميل؛ `first`, `final_message`, `verify_server_final`.
- `md5_password`: يُنتج استجابة `md5(md5(password || user) || salt)` لإصدارات PostgreSQL الأقدم.

### النسخ المنطقي

- `ReplMsg`: `XLogData` (`'w'`) و`PrimaryKeepalive` (`'k'`) و`StandbyStatusUpdate` (`'r'`) و`HotStandbyFeedback` (`'h'`) على تدفّق `CopyBoth`؛ يُستثنى وسام `CopyData` الخارجيّ عند الترميز، وتقبل `parse` هذا الحِمل كذلك.
- `PgOutputMsg`: `Begin` و`Commit` و`Origin` و`Message ('M')` و`Type` و`Relation` و`Insert` و`Update` و`Delete` و`Truncate`، إضافةً إلى المعامَلات البثّيّة في v2 و`BeginPrepare ('b')`/التصديق ذو الطورين في v3 و`StreamAbort` الموسَّع في v4؛ تشترك `Prepare` و`StreamPrepare` في تخطيط واحد وتبدأان بـ `flag`. منذ v2، تُلحِق المعامَلات البثّيّة `xid` مباشرةً بعد بايتات وسوم `Message`/`Type`/`Relation`، وتوفّر `parse_in_stream`.
- `PgOutputVersion`: من `V1` إلى `V4`؛ `StreamAbort` في v2/v3 يحمل فقط `xid` و`subxid`، وأُضيف في v4 `abort_lsn` و`abort_time`؛ يُختار التخطيط للترميز والفكّ بشكل صارم حسب الإصدار.
- `TupleData` و`TupleValue` و`OldTuple`: استعارة بدون نسخ لبايتات الإطارات لأنواع قيم الأعمدة الأربعة `'n'` و`'u'` و`'t'` و`'b'`.
- `PgLsn`: العرض والتحليل السداسيّ العشريّ لصيغة `X/YYYYYYYY`؛ توفّر `PG_EPOCH_UNIX_MICRO` و`PG_EPOCH_UNIX_DAY` إزاحةً نسبيّةً لعهد 2000-01-01.
