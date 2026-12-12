# anydb_pg_proto

PostgreSQL v3 шугамын протоколын цэвэр Rust кодчлол/декодчлол модуль: урд болон арын талын мессеж, SCRAM-SHA-256-ын хоёр талт гар зээл, `anydb_base::Datum`-тай холбогдох текст болон хоёртын формат, мөн логик хуулалтад шаардлагатай `CopyBoth` болон `pgoutput` v1–v4-ийн кодчлол/декодчлол.

Асинхрон гүйцэтгэх орчинд хамаарахгүй, socket-ыг барьж хэвтрүүлэхгүй. Мессежийг хүлээн авсан байтуудаас шууд зээлдэнэ; кодчлол нь дуусагчийн хэрэгжүүлсэн `WireBuf`-д бичигдэх бөгөөд сүлжээний давхарга нь шууд пуулсан илгээх блокт бичиж, тухайн газар нь дөрвөн байтын уртыг буцаан бичиж болно. Хэсэгчлэн хуваах болон хураан цуглуулах асуудлыг сүлжээний давхарга хариуцна; энэ crate нь зөвхөн нэг фреймийн байтын тоо болон параметрийн тоог шалгана.

Өргөтгөсөн асуулгын `Parse` параметрийн OID, `Bind` параметрийн утга болон форматын кодыг түгээмэл хэмжээний хүрээнд шууд дотоод хадгалалтад хадгална (8 параметр, 2 форматын код). Мессеж бүр эдгээр жагсаалтын хувьд хайрцагт дээр тусад нь санах ойн зай хуваарилахгүй; дотоод хадгалалтын багтаамжаас хэтэрсэн үед л хайрцаг руу буцна.

Эхлэх үед v3.0-ээс v3.2 хүртэлх хувилбарыг дэмжинэ: `CancelRequest` болон `BackendKeyData`-ийн нууц үгийн уртыг оролтын уртын дагуу тайлбарлана; v3.2 нь 4–256 байтын нууц үг агуулж болно. `PG19_PARAMETER_STATUS` нь PG 19-ийн эхлэлт дууссаны дараа буцааж илгээх ёстой стандарт параметрүүдийг өгнө.

## Хэрэглээ

### Мессеж ба фрейм

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Эхлэлтийн параметрүүд нь builder-ээс зээлддэг тул кодчлол дуусах хүртэл амьд байлгах шаардлагатай
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Асуулга болон Sync нь дараалсан хоёр мессеж бөгөөд тайлбарлагч тэдгээрийг нэгэн байтын хэсгээс дараалан авна
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Өргөтгөсөн тоонууд тогтмол OID болон их эцэг хоёртын форматыг ашиглана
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

Бүрэн жишээг `examples/wire_round_trip.rs`-ээс үзнэ үү.

Декодчлолын үр дүн нь оролтын байтуудаас зээлддэг тул дараагийн тайлбарлалтаас өмнө өмнөх мессежийг хаях хэрэгтэй.

### Нотлох

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Бодит байршуулалтад verifier нь pg_authid-аас ирдэг
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Тогтмол nonce нь дахин үүсгэхэд хялбар болгоно; сервер түүний оронд ServerExchange::random ашиглаж болно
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

Бүрэн жишээг `examples/scram_handshake.rs`-ээс үзнэ үү.

## Интерфейс

### Эхлэлт болон урд тал

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-ийн `secret` нь зээлдсэн хэрчм бөгөөд урт нь 4–256 байтаар хязгаарлагдана. Эхлэлтийн параметрүүд `user`, `database`, `options`, `application_name` хандалтуудыг өгнө.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: протоколын хувилбарын дугаар; `SslRequest { direct }` нь эхний байт нь шууд TLS ClientHello байх шууд TLS холболтыг тэмдэглэнэ.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19-ийн эхлэлтийн тохиролцооны параметрүүд.
- `StartupParamBuilder`: `name\0value` параметрийн хослолыг холбон бүтээнэ; `StartupParam` нь түүний байтуудын итератороос зээлдэнэ.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: хамтран хэрэглэгддэг `p` тэмдэглэгээг тодорхой текст/MD5 нууц үг эсвэл SASL хариу гэж ямар байдлаар тайлбарлахыг сонгоно.

### Арын тал

- `BeMessage`: бүх `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` талбаруудын бүрэн багц.
- `SqlState`: таван байтын SQLSTATE; түгээмэл нөхцөлүүдийг холбогдох тогтмолуудаар өгнө; үүнд транзакцийн хугацаа дууссан `25P04`, идэвхгүй транзакцийн хугацаа дууссан `25P03`, түгжээ ашиглах боломжгүй `55P03`, идэвхгүй хуралдааны хугацаа дууссан `57P05`, бүтэлгүйтсэн транзакц `25P02`, түгжрэл `40P01`, мөн идэвхтэй транзакцын дотор хориглосон үйлдэл `25001` багтана.
- `FieldDescription`: баганын нэр, хүснэгтийн OID, шинж чанарын дугаар, төрлийн OID, өргөн, төрлийн тодотгол болон формат; `new_array` нь нэг хэмжээст массив баганыг үүсгэх бөгөөд элементийн төрөлд массив OID байхгүй бол `None` буцаана.

### Кодчлол болон хязгаарлалт

- `WireBuf`: кодчлолын зорилтын интерфейс; `Vec<u8>` нь анхдагч хэрэгжилт; сүлжээний давхарга нь пуулсан илгээх блокийн хувьд үүнийг хэрэгжүүлж, мессежийг шууд илгээх блокт бичиж болно.
- `MAX_FRAME_LEN`: анхдагч нэг фреймийн дээд хязгаар 64 MiB; зарлагдсан урт дээд хязгаараас хэтэрсэн бол татгалзана.
- `MAX_UNAUTH_FRAME_LEN`: нотлолт дуусахаас өмнөх нэг фреймийн дээд хязгаар 16 KiB; нотлоогүй холболтыг буферийг хэт өргөтгөхөөс сэргийлнэ.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: параметр, үр дүнгийн багана болон массивын элементийн тооны дээд хязгаар.
- `MAX_SASL_METHOD`: нэг нотлолтын хүсэлтээр мэдэгдэх SASL механизмын тооны дээд хязгаар.
- `MAX_STARTUP_PACKET_LEN` - эхлүүлэх багцын дээд хэмжээ, PostgreSQL-ийн 10000 байттай таарна.

### Төрөл, OID болон Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: скаляр болон массивын OID-уудыг нэгдсэн замаар тодруулах бөгөөд `anydb_pg_err::OidMap` болон `SqlType`-ийг шууд ашиглаж, давхар массивын OID-ын хүснэгтийг хадгалахгүй; `typlen` нь тогтмол өргөнтэй төрлүүдийг хамарна, `cstring` нь `-2`, `vector` нь хувьсах өргөнтэй.
- `DynamicOidMap`: хуулбарлах урсгал дахь `Type ('Y')`-ээр нийлүүлэгч талын динамик OID-уудыг сурч, OID эсвэл төрлийн нэрээр `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` болон `vector`-ийг хоёр чиглэлээр хайна.
- `encode_datum_text`, `encode_datum_binary`: тоог `itoa`, хувьсах цэгийг `zmij` ашиглан гаралтын буферт шууд бичнэ.
- `encode_datum_typed`: багцын төрлөөр `inet` болон `cidr`-ийн текстийн урд нэр, мөн бинарын `is_cidr` тэмдэглэгээг ялгана; `timestamptz`-ийн текстэд `+00` шилжилтийг нэмнэ.
- `DecodeBuf`: текст болон бинарын декодлох; текст болон байтын цувааг оролтоос зээлдэнэ, `numeric`, дүрслэл хамгаасалт хийсэн `bytea`, `vector` болон бинарын `varbit`-ийг дотоод буфераас зээлдэнэ.
- `bool`, бүх тооны өргөн, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` болон `numeric`-ийг нөхөн бөглөнө.
- `pg_lsn`-ийг `Uint8` болгон, `varbit`-ийн текстыг `Text` болгон декодлох; эдгээр хоёрын `Datum` дотор тусгай хувилбар байхгүй.
- `timestamp`-ийн `infinity` болон олон хэмжээст массив нь `Datum`-ийн илэрхийлэлд багтахгүй тул `Unsupported` алдаа буцаана.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: нэг хэмжээст массивын текст болон бинар формат; элемент бүрийг зарлагдсан төрлөөр кодчилно.
- `encode_record_binary`, `decode_record_binary`: нэрээгүй нийлмэл `record` (OID 2249)-ийн бинар талбарын дараалал; талбарын ачааллыг тухайн төрлөөр хэвээр үлдээх бөгөөд `text[]` зэрэг массивыг дотор нь шигтгэж болно.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` массив (OID 2287)-ийн бинар илгээлт; массивын толгой болон элемент бүрийн уртыг тогтмол хэмжээтэй бүтцээр задлана.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` тогтмол хэмжээтэй бүтцүүд; их эцэг `I32`/`U32` ашиглана, массив болон нийлмэл бүртгэлийн урд нэрийг байтын шилжилтээр гар аргаар таслах шаардлагагүй.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` болон `unknown`-ийн стандарт OID тогтмолууд; `unknown` параметрийг текст болон бинар форматаар текстээр холбон оруулна.

### SCRAM болон MD5

- `ServerSecret`: `SCRAM-SHA-256$<давталтын тоо>:<дав>$<StoredKey>:<ServerKey>`-ийг задлан, үүсгэн гаргана.
- Үйлчлүүлэгч болон сервер PBKDF2-оос өмнө нууц үгэнд SASLprep (RFC 4013) хэрэглэнэ; хэвийнжүүлэх боломжгүй бол анхны байтын цуваа руу буцна, PostgreSQL-той ижил.
- `ServerExchange`: серверийн гурван алхмын гар барилт; `client_first` нь `server-first-message` буцаахад `client_final` нь нотолгоог шалгаж `server-final-message` буцаана.
- `ClientExchange`: үйлчлүүлэгчийн гар барилт; `first`, `final_message`, `verify_server_final`.
- `md5_password`: PostgreSQL-ийн хуучин хэлбэрийн `md5(md5(password || user) || salt)` хариуг үүсгэнэ.

### Логик хуулбарлалт

- `ReplMsg`: `CopyBoth` урсгал дээрх `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) болон `HotStandbyFeedback` (`'h'`); кодлохдоо гаднах `CopyData` тэмдэглэгээ оруулахгүй, `parse` мөн түүний ачааллыг хүлээн авна.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, мөн v2-ын урсгал транзакц, v3-ын `BeginPrepare ('b')`/хоёр үе шат болон v4-ийн өргөтгөсөн `StreamAbort`; `Prepare` болон `StreamPrepare`-ийн байрлал ижил бөгөөд хоёулаа `flag`-аар эхэлнэ. v2-оос эхлэн урсгал транзакцын `Message`/`Type`/`Relation` тэмдэглэгээний байтын дараа `xid` шууд орж, `parse_in_stream`-ийг хангана.
- `PgOutputVersion`: `V1`-ээс `V4` хүртэл; `StreamAbort` нь v2/v3-д зөвхөн `xid` болон `subxid`-тэй, v4-д `abort_lsn` болон `abort_time` нэмэгдэнэ; кодлох, декодлохдоо хувилбараас шалтгаалан байрлалыг нарийн сонгоно.
- `TupleData`、`TupleValue`、`OldTuple`：`'n'`、`'u'`、`'t'`、`'b'` дөрвөн баганын утга тэг хуулалтаар фреймийн байтыг зээлэн ашигладаг.
- `PgLsn`：`X/YYYYYYYY` арван зургаан жингийн үзүүлэн бичлэг болон задлага; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` нь 2000-01-01 эхэлийн шилжилтийг өгнө.
