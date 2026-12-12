# anydb_pg_proto

مُشفِّر/مُفكِّك ترميز بروتوكول خط PostgreSQL v3 مكتوب بلغة Rust بالكامل: حزم الواجهة الأمامية والخلفية، والمصافحة الثنائية الاتجاه باستخدام SCRAM-SHA-256، والتكامل مع التنسيقات النصية والثنائية لـ `anydb_base::Datum`، بالإضافة إلى ترميز وفك ترميز `CopyBoth` و`pgoutput` v1–v4 اللازمة للنسخ المنطقي.

لا يعتمد على بيئة تشغيل غير متزامنة، ولا يحتفظ بمقبس. تستعير الحزم مباشرةً البايتات المستلمة؛ وعند الترميز تُكتب البيانات في `WireBuf` الذي يطبقه المستدعي، ويمكن لطبقة الشبكة الكتابة مباشرةً في كتل الإرسال المجمّعة ثم إعادة ملء طول مكوّن من أربعة بايتات في المكان نفسه. تتولى طبقة الشبكة التجزئة وتجميع الحزم، بينما يقتصر هذا الـ crate على التحقق من عدد بايتات الإطار الواحد وعدد المعلمات.

تُخزَّن معرِّفات OID لمعلمات `Parse` في الاستعلامات الممتدة، وقيم معلمات `Bind`، ورموز التنسيق مباشرةً ضمن الذاكرة المضمَّنة ضمن الأحجام الشائعة (8 معلمات ورمزا تنسيق)، ولا تخصِّص كل رسالة ذاكرة كومة منفصلة لهذه القوائم؛ ولا يُرجع إلى الكومة إلا عند تجاوز السعة المضمَّنة.

تدعم مرحلة بدء التشغيل الإصدارات من v3.0 إلى v3.2: يُحلَّل طول مفتاح `CancelRequest` و`BackendKeyData` وفقًا للطول الفعلي في البنية، ويمكن لإصدار v3.2 حمل مفتاح يتراوح طوله بين 4 و256 بايت. تُرجع `PG19_PARAMETER_STATUS` المعلمات القياسية التي يجب إرسالها بعد اكتمال بدء تشغيل PG 19.

## الاستخدام

### الحزم والإطارات

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // تستعير معلمات بدء التشغيل المُنشئ، لذا يجب أن يظل حيًّا حتى اكتمال الترميز
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query وSync حزمتان متجاورتان، يستخرجهما المُحلِّل بالتتابع من نفس مقطع البايتات
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // تُستخدم الأعداد الصحيحة الممتدة مع OID ثابت وتنسيق ثنائي big-endian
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

للاطلاع على مثال كامل، راجع `examples/wire_round_trip.rs`.

تستعير نتائج فك الترميز بايتات الإدخال، لذا يجب التخلُّص من الرسالة السابقة قبل إجراء التحليل التالي.

### المصادقة

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // في النشر الفعلي، يُستمد verifier من pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // يسهِّل استخدام nonce ثابت إعادة إنتاج الحالة؛ ويمكن للخادم بدلًا من ذلك استخدام ServerExchange::random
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

للاطلاع على مثال كامل، راجع `examples/scram_handshake.rs`.

## الواجهات

### بدء التشغيل والواجهة الأمامية

- `FeStartupPacket`: تشمل `StartupMessage` و`SSLRequest` و`GSSENCRequest` و`CancelRequest`؛ ويكون `secret` الخاص بـ `CancelRequest` شريحة مستعارة، مع قصر طوله بين 4 و256 بايت. توفر معلمات بدء التشغيل مُستقليبات لـ `user` و`database` و`options` و`application_name`.
- `PROTOCOL_VERSION_3` و`PROTOCOL_VERSION_3_2`: إصدارا البروتوكول؛ ويُشير `SslRequest { direct }` إلى اتصال TLS مباشر يكون فيه أول بايت TLS ClientHello مباشرةً.
- `PG19_PARAMETER_STATUS` و`SERVER_VERSION` و`SERVER_VERSION_NUM` و`CLIENT_ENCODING` و`DATE_STYLE` و`TIME_ZONE`: معلمات تفاوض بدء تشغيل PG 19.
- `StartupParamBuilder`: يربط أزواج المعلمات بصيغة `name\0value`؛ ويستعير `StartupParam` مُكرِّرًا لبايتاتها.
- `FeMessage`: تشمل `Query` و`Parse` و`Bind` و`Describe` و`Execute` و`Close` و`Sync` و`Flush` و`Terminate` و`CopyData` و`CopyDone` و`CopyFail` و`PasswordMessage` و`SaslInitialResponse` و`SaslResponse`.
- `AuthKind`: يحدِّد ما إذا كان يجب تحليل علامة `p` المشتركة وفقًا لكلمة مرور نصية عادية/MD5 أو استجابة SASL.

### الواجهة الخلفية

- `BeMessage`: تشمل جميع رسائل `Authentication*` و`ParameterStatus` و`BackendKeyData` و`ReadyForQuery` و`RowDescription` و`DataRow` و`CommandComplete` و`ParseComplete` و`BindComplete` و`CloseComplete` و`NoData` و`ParameterDescription` و`EmptyQueryResponse` و`NegotiateProtocolVersion` و`ErrorResponse` و`NoticeResponse` و`NotificationResponse` و`CopyInResponse` و`CopyOutResponse` و`CopyBothResponse` و`CopyData` و`CopyDone` و`CopyFail`.
- `ErrorResponse`: تشمل جميع الحقول `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: رمز SQLSTATE المكوّن من خمسة بايتات، مع توفير ثوابت مرتبطة للحالات الشائعة؛ وتشمل انتهاء مهلة المعاملة `25P04`، وانتهاء مهلة المعاملة الخاملة `25P03`، وعدم توفُّر القفل `55P03`، وانتهاء مهلة الجلسة الخاملة `57P05`، وفشل المعاملة `25P02`، والجمود `40P01`، وحظر العمليات داخل معاملة نشطة `25001`.
- `FieldDescription`: تشمل اسم العمود، وOID الجدول، ورقم الخاصية، وOID النوع، والعرض، ومعدِّل النوع، والتنسيق؛ وتُنشئ `new_array` عمود مصفوفة أحادي الأبعاد، وتُرجع `None` إذا لم يكن لنوع العناصر OID خاص بالمصفوفة.

### الترميز والقيود

- `WireBuf`: واجهة وجهة الترميز، وتُعدّ `Vec<u8>` هي التنفيذ الافتراضي؛ ويمكن لطبقة الشبكة تطبيقها على كتل الإرسال المجمَّعة، مما يتيح كتابة الحزم مباشرةً في كتل الإرسال.
- `MAX_FRAME_LEN`: الحد الافتراضي لحجم الإطار الواحد هو 64 MiB؛ ويُرفض أي طول مُعلَن يتجاوز هذا الحد.
- `MAX_UNAUTH_FRAME_LEN`: الحد الأقصى لحجم الإطار قبل اكتمال المصادقة هو 16 KiB، لتجنُّب تضخيم المخزن المؤقَّت للاتصالات غير المصادَق عليها.
- `MAX_PARAM_COUNT` و`MAX_FIELD_COUNT` و`MAX_ARRAY_LEN`: الحدود القصوى لعدد المعلمات وأعمدة النتائج وعناصر المصفوفة.
- `MAX_SASL_METHOD`: الحد الأقصى لعدد آليات SASL المُعلَنة في طلب مصادقة واحد.
- `MAX_STARTUP_PACKET_LEN`: الحد الأقصى لحجم حزمة بدء التشغيل، يتوافق مع 10000 بايت في PostgreSQL.

### معرّفات OID للنوع وDatum

- `array_oid` و`element_oid` و`is_array_oid` و`type_len`: توحيد تعيين معرّفات OID للقيم القياسية ومعرّفات OID للمصفوفات، بإعادة استخدام `anydb_pg_err::OidMap` و`SqlType` مباشرةً دون صيانة جدول مكرر لمعرّفات OID للمصفوفات؛ تغطي `typlen` الأنواع ذات العرض الثابت، و`cstring` تساوي `-2`، و`vector` متغيّرة الطول.
- `DynamicOidMap`: تتعلّم معرّفات OID الديناميكية من جهة النشر عبر `Type ('Y')` في تدفق النسخ، وتتيح الاستعلام ثنائي الاتجاه حسب المعرّف أو اسم النوع عن `i8` و`u8` و`u16` و`u32` و`u64` و`i128` و`u128` و`vector`.
- `encode_datum_text` و`encode_datum_binary`: تُكتب الأعداد الصحيحة عبر `itoa` والكسور العشرية عبر `zmij` مباشرةً في مخزن الإخراج المؤقت.
- `encode_datum_typed`: تميّز حسب نوع العمود البادئة النصية لـ`inet` و`cidr` وعلامة `is_cidr` الثنائية؛ وتُضاف إزاحة `+00` إلى نصّ `timestamptz`.
- `DecodeBuf`: فكّ ترميز النصّ والبيانات الثنائية؛ يستعير النصّ وسلاسل البايتات من المدخلات، بينما تستعير `numeric` و`bytea` بعد فكّ الهروب و`vector` و`varbit` الثنائية من مخزن داخلي مؤقت.
- تغطي `bool` وجميع عرضات الأعداد الصحيحة و`float4`/`float8` و`text` و`bytea` و`uuid` و`timestamp` و`timestamptz` و`date` و`time` و`timetz` و`interval` و`vector` و`jsonb` و`pg_lsn` و`bit`/`varbit` و`inet`/`cidr` و`numeric`.
- تُفكّك `pg_lsn` إلى `Uint8`، ويُفكّك نصّ `varbit` إلى `Text`؛ ولا يوجد لأيٍّ منهما متغيّر مستقلّ في `Datum`.
- قيمة `infinity` لـ`timestamp` والمصفوفات متعددة الأبعاد خارج نطاق تمثيل `Datum`، فتُرجع خطأ `Unsupported`.
- `encode_array_text` و`decode_array_text` و`encode_array_binary` و`decode_array_binary`: تنسيقات النصّ والبيانات الثنائية للمصفوفات أحادية البعد، مع ترميز كل عنصر على حدة وفقًا للنوع المُعلن.
- `encode_record_binary` و`decode_record_binary`: تسلسل حقول ثنائي لسجلّ `record` مركّب مجهول (OID 2249)، تُحتفظ فيه بحمولة كل حقل كما هي وفق نوعه، ويمكن تضمين مصفوفات مثل `text[]`.
- `encode_record_array_binary` و`decode_record_array_binary`: ذهاب وإياب ثنائي لمصفوفة `_record` (OID 2287)، حيث تُحلَّل رأس المصفوفة وطول كل عنصر بشكل موحد عبر هياكل ثابتة الطول.
- `ArrayHead` و`ArrayDimHead` و`RecordHead` و`RecordFieldHead`: هياكل ثابتة الطول بتقنية `zerocopy` تستخدم `I32`/`U32` بنظام النهاية الكبيرة، ولم تعد بادئات المصفوفات والسجلات المركّبة تُقطَّع يدويًا حسب إزاحة البايتات.
- `RECORD_OID` و`RECORD_ARRAY_OID` و`UNKNOWN_OID`: ثوابت OID القياسية لـ`record` و`_record` و`unknown`؛ تُربط معاملات `unknown` كنصّ في كلٍّ من تنسيق النصّ والبيانات الثنائية.

### SCRAM وMD5

- `ServerSecret`: تحليل وإنشاء وإخراج `SCRAM-SHA-256$<عدد_التكرارات>:<الملح>$<StoredKey>:<ServerKey>`.
- يطبّق العميل والخادم SASLprep (RFC 4013) على كلمة المرور قبل PBKDF2؛ وعند تعذّر التوحيد القياسي تُستخدَم البايتات الأصلية، تماشيًا مع PostgreSQL.
- `ServerExchange`: مصافحة ثلاثية الخطوات من جهة الخادم؛ تُرجع `client_first` رسالة `server-first-message`، وتتّحقق `client_final` من البرهان وتُرجع `server-final-message`.
- `ClientExchange`: مصافحة العميل؛ `first` و`final_message` و`verify_server_final`.
- `md5_password`: إنشاء استجابة PostgreSQL القديمة بصيغة `md5(md5(password || user) || salt)`.

### النسخ المنطقي

- `ReplMsg`: تشمل على تدفقات `CopyBoth` كلًّا من `XLogData` (`'w'`) و`PrimaryKeepalive` (`'k'`) و`StandbyStatusUpdate` (`'r'`) و`HotStandbyFeedback` (`'h'`)؛ الترميز دون علامة `CopyData` الخارجية، وكذا تستقبل `parse` حمولتها مباشرةً.
- `PgOutputMsg`: تشمل `Begin` و`Commit` و`Origin` و`Message ('M')` و`Type` و`Relation` و`Insert` و`Update` و`Delete` و`Truncate`، إلى جانب معاملات التدفق في v2 و`BeginPrepare ('b')`/مرحلتان في v3 و`StreamAbort` الممتدّة في v4؛ يتطابق تخطيط `Prepare` و`StreamPrepare` حيث يبدأ كلٌّ منهما بـ`flag`. بدءًا من v2، تلي معاملات التدفق بايتات علامات `Message`/`Type`/`Relation` مباشرةً بـ`xid`، مع توفير `parse_in_stream`.
- `PgOutputVersion`: من `V1` إلى `V4`؛ في v2/v3 لا يحمل `StreamAbort` سوى `xid` و`subxid`، بينما يضيف v4 `abort_lsn` و`abort_time`، ويختار الترميز وفكّ الترميز التخطيط بدقة وفق الإصدار.
- `TupleData`، `TupleValue`، `OldTuple`: استعارة بايتات الإطار بدون نسخ لأربعة أنواع من قيم الأعمدة: `'n'`، `'u'`، `'t'`، `'b'`.
- `PgLsn`: العرض والتحليل بالنظام الست عشري بصيغة `X/YYYYYYYY`؛ يحدد كل من `PG_EPOCH_UNIX_MICRO` و`PG_EPOCH_UNIX_DAY` إزاحة حقبة 2000-01-01.
