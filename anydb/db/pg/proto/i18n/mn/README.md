# anydb_pg_proto

Цэвэр Rust-ээр хийсэн PostgreSQL v3 wire protocol код/декодч: фронтэнд ба бэкенд мессежүүд, хоёр талын SCRAM-SHA-256 handshake, `anydb_base::Datum`-тай харьцах текст болон бинар формат, мөн логик репликацид зориулсан `CopyBoth` ба `pgoutput` v1–v4 код/декодчнуудыг дэмждэг.

Асинхрон runtime-ээс хамааралгүй, socket-ийг эзэмшидэггүй. Мессежүүд хүлээн авсан byte-үүдийг шууд борроу хэрэглэнэ; кодлолт дуудлагын талын `WireBuf`-д бичигдэж, сүлжээний давхарга нь түүнийг шууд пулласан илгээлийн буфер рүү бичиж, дөрвөн byte-ын урт талбарыг in-place давтан бичнэ. Фреймжилт болон нэглэгтэл сүлжээний давхаргаар хариуцлагатай; энэ crate зөвхөн фрейм бүрийн byte тоо болон параметрийн тоог шалгадаг.

Өргөтгөсөн асуултын хувьд `Parse`-ийн параметр OID, `Bind`-ийн параметр уурт болон формат кодыг түгээмэл хэмжээгээр inline хэлбэрт хадгална (8 параметр, 2 формат код); эдгээр жагсаалт мессеж бүрт heap-д хуваарилагдахгүй. Зөвхөн inline багтаамжаас хэтэрсэн үед л heap хуваарилт болно.

Хүчлэх үе шат нь v3.0-аас v3.2 хүртэл дэмждэг: `CancelRequest` ба `BackendKeyData`-ийн түлхүүрийн урт нь wire-ийн уртаас тайлбарлагдана, v3.2 нь 4-ээс 256 byte хүртэлх түлхүүр хадгалах боломжтой. `PG19_PARAMETER_STATUS` нь PG 19 хүчлэх үйлдэл дуусахад сервер хянах ёстой стандарт параметрүүдийг жагссан.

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
  // Хүчлэх параметрүүд builder-ээс борроу хэрэглэгдэнэ; кодлолтын өмнө амьд байх шаардлагатай
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ба Sync нь хоёр зэргэлдээ мессеж; тайлбарлагч ижил byte slice-ээс дарааллаар авна
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Өргөтгөсөн integer нь тогтмол OID болон big-endian бинар форматаар хэрэглэгдэнэ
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

Бүрэн жишээг `examples/wire_round_trip.rs`-д хараарай.

Декодлын үр дүн оролтын byte-үүдээс борроу хэрэглэгдэх тул дараагийн тайлбарлалтаас өмнө өмнөх мессежийг хасах ёстой.

### Нөлөөлөлд

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Үйл ажиллагааны орчинд шалгагч pg_authid-аас ирнэ
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Тогтмол nonce нь давтагдах чанарыг хангана; сервер нь ServerExchange::random-д шилжих боломжтой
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

Бүрэн жишээг `examples/scram_handshake.rs`-д хараарай.

## API

### Эхлэл ба Өмнөний хэсэг

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-д байх `secret` нь борроу хэлбэрээр slice, урт нь 4-ээс 256 byte хүртэлх хязгаартай. Хүчлэх параметрүүд `user`, `database`, `options`, `application_name` хандагчдыг нээж харуулна.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: протоколын хувийн тоо; `SslRequest { direct }` нь шууд TLS холболтыг тэмдэглэнэ, анхны byte нь TLS ClientHello байна.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 эхлэлийн ярилцлагын параметрүүд.
- `StartupParamBuilder`: `name\0value` параметр пүүдийг нэгтгэнэ; `StartupParam` нь түүний byte итераторыг борроу хэрэглэнэ.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: хуваасан `p` тэмдэг нь хууран бичлэг/MD5 нэвтрүүлэг үү, эсвэл SASL хариу вэ гэхийг шийднэ.

### Хойх хэсэг

- `BeMessage`: бүх `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`-ийг агуулна.
- `ErrorResponse`: бүрэн `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` талбарууд.
- `SqlState`: таван byte SQLSTATE; түгээмэл нөхцлүүд холбогч тогтмол хэлбэрээр өгөгдөнө; үүнд транзакцийн хугацаа хэтэрлэгээ `25P04`, идлэх транзакцийн хугацаа хэтэрлэгээ `25P03`, зангаар хүртэх боломжгүй `55P03`, идлэх хугацааны хэтэрлийн `57P05`, транзакцийн алдагдал `25P02`, dead lock `40P01`, болон идэвхтэй транзакцийн дотор хориглосон үйлдэл `25001`-ийг багтаана.
- `FieldDescription`: баганаас нэр, хүснэгтийн OID, атрибутын дугаар, төрлийн OID, өргөн, төрлийн зөвчилж бичлэг болон формат; `new_array` нь нэг хэмжээст массив багана хийнэ, хэсгийн төрөл массив OID-той байхгүй үед `None`-ийг буцаана.

### Кодеци ба хязгаарлалтууд

- `WireBuf`: кодлолтын зоригт хайрлаа; `Vec<u8>` нь төлөвлөгөөд тохируулсан хэрэгжүүлэг; сүлжээний давхарга нь пулласан илгээлийн буферийн хувьд уг хайрлааг хэрэгжүүлж мессежийг шууд буфер рүү бичих боломжтой.
- `MAX_FRAME_LEN`: фрейм бүрт тохируулсан дээд хязгаар 64 MiB; заригдсан урт энэ хязгаараас хэтэрсэн үед үрхэнэ.
- `MAX_UNAUTH_FRAME_LEN`: баталгаажуулалт дуусахын өмнө фрейм бүрт хамгийн их 16 KiB, баталгаажуулаагүй холболтоос буферын хэрэглээг томруулаагүйгээр хамгаална.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: параметрийн тоо, үр дүнгийн баганаас тоо болон массив элементийн тоогийн дээд хязгаар.
- `MAX_SASL_METHOD`: нэг баталгаажуулалтын хүсэлтэд заригдсон SASL механикийн тоогийн дээд хязгаар.
- `MAX_STARTUP_PACKET_LEN`: хүчлэх цэгийг хамгийн их хэмжээ, PostgreSQL-ийн 10000 byte-тай зөвхөн.

### Тийп OID болон Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: скаляр ба массив OID хоорондын нэгдсэн зэрэг; `anydb_pg_err::OidMap` ба `SqlType`-ыг шууд дахин хэрэглэнэ, давтагдан хэвтсэн массив OID хүснэгтээр тавьх шаардлагагүй; `typlen` нь тогтмол урттай төрлүүдийг хамарна, `cstring` нь `-2`, `vector` нь хувьсах урттай.
- `DynamicOidMap`: хуулбарлах урсгал дахь `Type ('Y')`-д үндэслэн нийтлэгчээс динамик OID сурах; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` болон `vector`-ийг OID эсвэл төрлийн нэрээр хоёр чиглэлт хайлт хийхийг дэмжинэ.
- `encode_datum_text`, `encode_datum_binary`: бүхэл тоог `itoa`-аар, хөвөгч цэгт тоог `zmij`-ээр шууд гаралтын буфер руу бичнэ.
- `encode_datum_typed`: баганын төрлөөс хамааран `inet` ба `cidr`-ийн текстийн угтвар болон хоёртын `is_cidr` тугийг ялгана; `timestamptz` текстэд `+00` офсетыг нэмнэ.
- `DecodeBuf`: текст болон хоёртын декодлох; текст ба байтын цуваа оролтоос зээлсэн бол `numeric`, escape хийсэн `bytea`, `vector` болон хоёртын `varbit` дотоод буферээс зээлсэн байна.
- `bool`, бүх бүхэл тооны өргөн, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` болон `numeric`-ийг хамруулна.
- `pg_lsn`-ийг `Uint8` болгон, `varbit` текстийг `Text` болгон декодлоно; хоёулаа `Datum`-д тусгай вариантгүй.
- `timestamp`-ийн `infinity` болон олон хэмжээст массив нь `Datum`-ийн илэрхийлэх хүрээнээс давсан; `Unsupported` алдаа буцаана.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: нэг хэмжээст массивын текст болон хоёртын формат, элемент бүрийн зарласан төрлөөр тус бүр кодлоно.
- `encode_record_binary`, `decode_record_binary`: нэргүй нийлмэл төрөл `record` (OID 2249)-ийн хоёртын талбарын дараалал; талбар бүрийн ачааллыг төрлөөр нь хэвээр хадгална, `text[]` зэрэг массив үүрлэж болно.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` массив (OID 2287)-ийн хоёртын хэлбэрийн очих-буцах; массивын толгой болон элемент бүрийн уртыг тогтмол хэмжээтэй бүтцээр нэгдмэл байдлаар задална.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: big-endian `I32`/`U32` бүхий `zerocopy` тогтмол хэмжээтэй бүтэц; массив болон нийлмэл бичлэгийн угтварыг байтын шилжилтээр гараар хэсэглэхээ больсон.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` болон `unknown`-ийн стандарт OID тогтмолууд; `unknown` параметрийг текст болон хоёртын формат хоёуланд нь текстээр холбоно.

### SCRAM ба MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`-ийг задлан шинжилж, үүсгэж, гаргана.
- Клиент болон сервер нь PBKDF2 гүйцэтгэхийн өмнө нууц үгэнд SASLprep (RFC 4013) хэвийн болгохыг хэрэглэнэ; хэрэв хэвийн болгож чадахгүй бол PostgreSQL-ийн зан төлөвтэй нийцүүлэн анхны байтууд руу буцна.
- `ServerExchange`: гурван алхамт серверийн гар барилт; `client_first` нь `server-first-message`-ийг буцааж, `client_final` нь нотолгоог баталгаажуулж `server-final-message`-ийг буцаана.
- `ClientExchange`: клиентийн хоол хөөлцөх; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Хуучин хувилбарын PostgreSQL-ийн `md5(md5(password || user) || salt)` хариу үүсгэнэ.

### Логик хуваалт

- `ReplMsg`: `CopyBoth` урсгал дээрх `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) болон `HotStandbyFeedback` (`'h'`); кодлох үед гадаад `CopyData` тэмдэглэгээг орхиж, `parse` мөн энэ ачааллыг хүлээн авна.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, болон v2 урсгалт гүйлгээ, v3 `BeginPrepare ('b')`/хоёр үе шаттай коммит болон v4 өргөтгөсөн `StreamAbort`; `Prepare` болон `StreamPrepare` ижил бүтэцтэй, хоёулаа `flag`-аар эхэлдэг. v2-оос эхлэн урсгалт гүйлгээ нь `xid`-ийг `Message`/`Type`/`Relation` тэмдэглэгээний байтны дараа шууд байрлуулж, `parse_in_stream`-ийг өгдөг.
- `PgOutputVersion`: `V1`-ээс `V4` хүртэл; `StreamAbort` нь v2/v3-д зөвхөн `xid` болон `subxid`-ийг агуулж, v4-д `abort_lsn` болон `abort_time`-ийг нэмсэн; кодлох болон тайлах нь хувилбараар хатуу бүтцийг сонгоно.
- `TupleData`, `TupleValue`, `OldTuple`: дөрвөн баганын утгын төрөл `'n'`, `'u'`, `'t'`, `'b'`-ийн фрэймийн байтуудыг тэг хуулбараар зээлнэ.
- `PgLsn`: `X/YYYYYYYY`-ийн арван зургаатын харуулалт ба тайлалт; `PG_EPOCH_UNIX_MICRO` болон `PG_EPOCH_UNIX_DAY` нь 2000-01-01 эриний харьцангуй шилжилтийг өгнө.
