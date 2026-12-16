# anydb_pg_proto

ترميز نقي بلغة روست لبنية برتوكول الاتصال v3 في PostgreSQL: رسائل الواجهة الأمامية والخلفية، ومصافحة ثنائية الاتجاه عبر SCRAM-SHA-256، وصيغ نصية وثنائية تتكامل مع `anydb_base::Datum`، بالإضافة إلى ترميزات `CopyBoth` و`pgoutput` من الإصدار 1 إلى 4 للتكرار المنطقي.

لا اعتماد على بيئة تشغيل غير متزامنة، ولا امتلاك للمقبس. تستعير الرسائل البايتات المستلمة مباشرةً؛ الترميز يكتب إلى `WireBuf` الذي أنجزه المتصل، ويمكن لطبقة الشبكة أن تكتب فيه مباشرةً داخل مخازن الإرسال المشتركة وتعيد ملء حقل الطول المكوّن من أربعة بايتات في موضعه. تُعالَج الإطارات والدمج بواسطة طبقة الشبكة؛ هذه الحزمة تتحقق فقط من عدد البايتات لكل إطار وعدد المعاملات.

في الاستعلامات الموسعة، تُخزَّن معرفات OIDs لمعاملات `Parse` وقيم معاملات `Bind` وبرامج الترميز بشكل مضمن حتى الأحجام الشائعة (8 معاملات، وبرميغي ترميزتان)؛ لا يُخصص أي تخزين كدي لكل رسالة لهذه القوائم. يبدأ تخصيص الذاكرة الكدية فقط عند تجاوز السعة المضمنة.

تدعم مرحلة الإقلاع من الإصدار 3.0 حتى 3.2: يُستخرج طول المفتاح الخاص بـ`CancelRequest` و`BackendKeyData` من الطول الفعلي على البروتوكول، ويمكن للإصدار 3.2 حمل مفاتيح بطول يتراوح بين 4 و256 بايتًا. يحدّد `PG19_PARAMETER_STATUS` المعاملات القياسية التي يجب على الخادم إبلاغها بعد اكتمال إقلاع PostgreSQL 19.

## الاستخدام

### الرسائل والإطارات

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // معاملات الإقلاع تستعير من المنشئ؛ يجب أن تبقى حية حتى اكتمال الترميز
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query وSync رسالتان متجاورتان؛ يستخرجها المُفسِّر تباعًا من نفس شريحة البايتات
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // الأعداد الصحيحة الموسعة تستخدم OID ثابتة وصيغة ثنائية كبيرة النهاية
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

راجع `examples/wire_round_trip.rs` للحصول على مثال كامل.

نتائج فكّ الترميز تستعير من بايتات الإدخال، لذا يجب التخلص من الرسالة السابقة قبل التحليل التالي.

### المصادقة

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // في بيئة الإنتاج، يأتي المُتحقِّق من pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // يضمن nonce ثابت قابلية إعادة الإنتاج؛ يمكن للخوادم التحويل إلى ServerExchange::random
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

راجع `examples/scram_handshake.rs` للحصول على مثال كامل.

## واجهة برمجة التطبيقات

### بدء التشغيل والواجهة الأمامية

- `FeStartupPacket`: `StartupMessage`، `SSLRequest`، `GSSENCRequest`، `CancelRequest`؛ الحقل `secret` في `CancelRequest` هو شريحة مستعارة بحدّ طول يتراوح بين 4 و256 بايت. تعرّض معلمات بدء التشغيل مُستَرِدَّات `user` و`database` و`options` و`application_name`.
- `PROTOCOL_VERSION_3`، `PROTOCOL_VERSION_3_2`: أرقام إصدارات البروتوكول؛ يحدِّد `SslRequest { direct }` اتصال TLS مباشر حيث يكون البايت الأول هو TLS ClientHello.
- `PG19_PARAMETER_STATUS`، `SERVER_VERSION`، `SERVER_VERSION_NUM`، `CLIENT_ENCODING`، `DATE_STYLE`، `TIME_ZONE`: معلمات التفاوض في بدء التشغيل لإصدار PG 19.
- `StartupParamBuilder`: يدمج أزواج المعلمات `name\0value`؛ يستعير `StartupParam` مُتِيِّرَ بايتاته.
- `FeMessage`: `Query`، `Parse`، `Bind`، `Describe`، `Execute`، `Close`، `Sync`، `Flush`، `Terminate`، `CopyData`، `CopyDone`، `CopyFail`، `PasswordMessage`، `SaslInitialResponse`، `SaslResponse`.
- `AuthKind`: يحدِّد ما إذا كان يُفسَّر المُعَلِّم المشترك `p` على أنه كلمة مرور عادي/MD5 أم استجابة SASL.

### الواجهة الخلفية

- `BeMessage`: كل من `Authentication*`، `ParameterStatus`، `BackendKeyData`، `ReadyForQuery`، `RowDescription`، `DataRow`، `CommandComplete`، `ParseComplete`، `BindComplete`، `CloseComplete`، `NoData`، `ParameterDescription`، `EmptyQueryResponse`، `NegotiateProtocolVersion`، `ErrorResponse`، `NoticeResponse`، `NotificationResponse`، `CopyInResponse`، `CopyOutResponse`، `CopyBothResponse`، `CopyData`، `CopyDone`، و`CopyFail`.
- `ErrorResponse`: الحقول الكاملة `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: رمز SQLSTATE المكوّن من خمسة أحرف؛ الحالات الشائعة متاحة كثوابت مرتبطة؛ تشمل مهلة المعاملة `25P04`، مهلة الخمول داخل المعاملة `25P03`، عدم توفّر القفل `55P03`، مهلة الجلسة الخاملة `57P05`، فشل المعاملة `25P02`، الاحتباس المتبادل `40P01`، وعدم السماح بالعملية داخل معاملة نشطة `25001`.
- `FieldDescription`: اسم العمود، معرّف الجدول (OID)، رقم السمة، معرّف النوع (OID)، العرض، مُعدِّل النوع، والصيغة؛ دالة `new_array` تُنتج عمود مصفوفة أحادي البُعد، وتُرجع `None` عندما لا يتوفّر معرّف مصفوفة لنوع العنصر.

### الترميز والحدود

- `WireBuf`: واجهة الهدف للترميز؛ `Vec<u8>` هو التنفيذ الافتراضي؛ يمكن لطبقة الشبكة تنفيذه لمخازن الإرسال المجمّعة لكتابة الرسائل مباشرةً في المخزن.
- `MAX_FRAME_LEN`: حدّ الإطار الافتراضي بـ 64 ميغابايت؛ يُرفَض أيّ طول مُعلَن يتجاوز هذا الحدّ.
- `MAX_UNAUTH_FRAME_LEN`: حدّ الإطار بـ 16 كيلوبايت قبل اكتمال المصادقة، لمُنعِ الاتصالات غير المصادَق عليها من تضخيم استهلاك المخزن.
- `MAX_PARAM_COUNT`، `MAX_FIELD_COUNT`، `MAX_ARRAY_LEN`: حدود قصوى لعدد المعامِلات، عدد أعمّدة النتائج، وعدد عناصر المصفوفة.
- `MAX_SASL_METHOD`: حدّ أقصى لعدد آليّات SASL المُعلَنة في طلب مصادقة واحد.
- `MAX_STARTUP_PACKET_LEN`: الحدّ الأقصى لحجم حزمة الإقلاع، مطابقًا لـ 10000 بايت في PostgreSQL.

### معرّفات الأنواع (OID) وDatum

- `array_oid`، `element_oid`، `is_array_oid`، `type_len`: توحيد الترميز بين معرّفات OID للأنواع القياسية والأنواع المصفوفية، مع إعادة الاستخدام المباشر لـ `anydb_pg_err::OidMap` و`SqlType` دون صيانة جدول معرّفات المصفوفات المكرَّر؛ يغطي `typlen` الأنواع ذات العرض الثابت، و`cstring` يساوي `-2`، و`vector` متغيّر الطول.
- `DynamicOidMap`: يتعرّف على المعرّفات الديناميكية (OID) من الناشر بناءً على `Type ('Y')` في تيار التكرار؛ يدعم البحث ثنائيّ الاتجاه بالمعرّف (OID) أو اسم النوع لـ `i8`، `u8`، `u16`، `u32`، `u64`، `i128`، `u128`، و`vector`.
- `encode_datum_text`, `encode_datum_binary`: تُكتب الأعداد الصحيحة عبر `itoa` والأعداد العشرية عبر `zmij` مباشرةً في مخزن الإخراج.
- `encode_datum_typed`: يُميَّز بادئة النصّ وعلامة `is_cidr` الثنائية بين `inet` و`cidr` بناءً على نوع العمود؛ ويُضاف إزاحة `+00` إلى نصّ `timestamptz`.
- `DecodeBuf`: فكّ ترميز نصّي وثنائي؛ تسْتلف السلاسل النصّية والبايتية من المدخل، بينما `numeric`, `bytea` المُهرَّبة, `vector`, و`varbit` الثنائية تسْتلف من مخزن داخلي.
- تغطي `bool`, جميع عرضات الأعداد الصحيحة, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, و`numeric`.
- `pg_lsn` يُفكّ ترميزه إلى `Uint8` ونصّ `varbit` يُفكّ إلى `Text`؛ ولا يملك أيٌّ منهما متغيّرًا مخصَّصًا في `Datum`.
- `infinity` لـ`timestamp` والمصفوفات متعددة الأبعاد تتجاوز مدى التعبير الذي يدعمه `Datum`؛ ويُعاد خطأ `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: صيغ نصّية وثنائية لمصفوفات أحادية البُعد، ترميز كل عنصر وفق نوعه المُعلَن.
- `encode_record_binary`, `decode_record_binary`: تسلسل حقول ثنائي لـ`record` مركَّب مجهول (OID 2249)؛ تُحافظ حمولات الحقول على شكلها الأصلي وفق نوع كلٍّ منها، وقد تكون مصفوفات مثل `text[]` متداخلة.
- `encode_record_array_binary`, `decode_record_array_binary`: دورة ثنائية كاملة لمصفوفات `_record` (OID 2287)؛ تُحلَّل ترويسة المصفوفة وطول كل عنصر بشكل موحَّد عبر بنية ذات حجم ثابت.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: بنى `zerocopy` ذات حجم ثابت تستخدم `I32`/`U32` بتنسيق البت الكبير؛ لم تعد باديتا المصفوفة والسجل المركَّب تُقصّ يدويًا بإزاحة بايت.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: ثوابت OID قياسية لـ`record` و`_record` و`unknown`؛ تُربَط معامِل `unknown` كنصّ في كلا الصيغتين النصّية والثنائية.

### SCRAM وMD5

- `ServerSecret`: تحليل وتوليد وإصدار `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- يطبّق كلٌّ من العميل والخادم SASLprep (RFC 4013) على كلمة المرور قبل PBKDF2؛ إن تعذَّر التطبيع، يُرجع إلى البايتات الخام، بما يتّسق مع PostgreSQL.
- `ServerExchange`: مصافحة جانب الخادم في ثلاث خطوات؛ يعيد `client_first` رسالة `server-first-message`, و`client_final` يتحقَّق من البرهان ويعيد `server-final-message`.
- `ClientExchange`: مصافحة جانب العميل؛ `first`, `final_message`, `verify_server_final`.
- `md5_password`: يُنتج استجابة `md5(md5(password || user) || salt)` الخاصة بنسخة PostgreSQL القديمة.

### النسخ المنطقي

- `ReplMsg`: `XLogData` (`'w'`)، `PrimaryKeepalive` (`'k'`)، `StandbyStatusUpdate` (`'r'`)، و`HotStandbyFeedback` (`'h'`) على بث `CopyBoth`؛ يتجاهل الترميز علامة `CopyData` الخارجية، ويقبل `parse` حمولة البيانات على النحو ذاته.
- `PgOutputMsg`: `Begin`، `Commit`، `Origin`، `Message ('M')`، `Type`، `Relation`، `Insert`، `Update`، `Delete`، `Truncate`، إلى جانب معاملات البث في الإصدار 2، و`BeginPrepare ('b')`/مرحلتان في الإصدار 3، و`StreamAbort` الممتد في الإصدار 4؛ يتشارك `Prepare` و`StreamPrepare` الترتيب ذاته، وكلاهما يبدأ بـ`flag`. بدءًا من الإصدار 2، تضع معاملات البث `xid` مباشرةً بعد بايت المميّز الخاص بـ`Message`/`Type`/`Relation`، ويتم توفير `parse_in_stream`.
- `PgOutputVersion`: من `V1` إلى `V4`؛ يحمل `StreamAbort` فقط `xid` و`subxid` في الإصدار 2/3، ويضيف الإصدار 4 حقلَي `abort_lsn` و`abort_time`؛ يختار الترميز والفكّ الترتيب بدقة حسب الإصدار.
- `TupleData`، `TupleValue`، `OldTuple`: استعارة بايتات الإطار دون نسخ لأصناف قيم الأعمدة الأربعة `'n'`، `'u'`، `'t'`، `'b'`.
- `PgLsn`: عرض وتحليل `X/YYYYYYYY` بالصيغة السداسية العشرية؛ توفّر `PG_EPOCH_UNIX_MICRO` و`PG_EPOCH_UNIX_DAY` إزاحات من الحقبة المرجعية 2000-01-01.
