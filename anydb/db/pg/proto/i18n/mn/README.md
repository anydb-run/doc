# anydb_pg_proto

PostgreSQL v3 сүлгээ протоколын цэцэрхэлтэй Rust кодик: холбоосны хэсэг болон арын хэсгийн мессеж, хоёр талын SCRAM-SHA-256 галаглах процесс, `anydb_base::Datum`-тай харилцан үйлчлэх текст болон хоёртын формат, мөн логик репликацийн `CopyBoth` болон `pgoutput` v1–v4 кодик.

Асинхрон runtime-тэй хамааралгүй, socket-ийн эзэмшлийн асуудалгүй. Мессежууд хүлээн авсан баятуудыг шууд зааг болгон ашиглах; кодлолт нь дуудагчдын хэрэгжүүлсэн `WireBuf`-д бичдэг, сүлжээний давхарлага нь пуллагдсан илгээгч буферуудад шууд бичиж, дөрвөн байтын уртын өгөгдлийг газар дээр нь буцааж бөглөх боломжтой. Frame-ийн хэв маяг болон нэглэлтийг сүлжээний давхарлага хариуцна; энэ crate зөвхөн frame бүрийн баятын тоо болон параметрийн тоог баталгаажуулдаг.

Оргилоотой асуултын хувьд `Parse` параметрийн OID, `Bind` параметрийн утгууд, форматын кодуудыг ерөнхий хэмжээнд (8 параметр, 2 формат код) дотоодой хадгалдаг; эдгээр жагсаалтуудад мессеж бүрт heap хуваарилгаа явагдахгүй. Heap хуваарилгаа нь зөвхөн дотоодын хүчин чадлыг хэтэрсэн үед л нээлттэй болно.

Эхлүүлэх үе шат v3.0–v3.2-ийг дэмждэг: `CancelRequest` болон `BackendKeyData`-ын түлхүүрийн урт нь сүлгээн дээрх уртаас заагддаг, v3.2 нь 4–256 байтын түлхүүрийг дамжуулж чадна. `PG19_PARAMETER_STATUS` нь PG 19-ийн эхлүүлэлт дууссаны дараа сервер хэзээ тайлбарлах ёстой стандарт параметрүүдийг жагсаасан.

## Хэрэглээ

### Мессеж болон Frame

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Эхлүүлэх параметрууд нь builder-оос зээлдэг; кодлолт дуусах хүртэл идэвхтэй байх ёстой
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query болон Sync нь хоёр дараалсан мессеж; parser нь ижил баятын хэсгээс дараалж ялгах
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Оргилоотой бүхэл тоонууд нь тогтмол OID болон big-endian хоёртын форматаа ашиглах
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

Гүйцсэн жишээг `examples/wire_round_trip.rs`-д харах боломжтой.

Зайлж гүйцэсэн үр дүн оролтын хойруудыг зээлдэг тул дараах зэрлэгээс өмнөх мессежийг ухаж хасах шаардлагатай.

### Нөлөөлөлд

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Үйл ажиллагааны орчинд шалгагч pg_authid-ээс ирдэг
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Тогтсон nonce нь дахин бүтээх боломжийг хадгална; серверүүд ServerExchange::random- руу шилжих боломжтой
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

Гүйцсэн жишээг `examples/scram_handshake.rs`-д харах боломжтой.

## API

### Эхлэл ба Өмнөний хэсэг

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-ийн `secret` нь 4-256 байдлын урттай зээлсэн хэсэг юм. Эхлэлийн параметрүүд `user`, `database`, `options`, `application_name` хандагчдыг нээж өгнө.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: протоколын хувийн дүнгүүд; `SslRequest { direct }` нь эхний байдал TLS ClientHello байх шууд TLS холболтыг тэмдэглэдэг.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 эхлэлийн ярилцлагын параметрүүд.
- `StartupParamBuilder`: `name\0value` параметрийн хосуудыг холбодог; `StartupParam` нь өөрийн байдал дахин зээлдэг.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: хуваалцсан `p` тэмдгийг жинхэнэ/MD5 нууц үгээр эсвэл SASL хариулахаар шийднэ.

### Хойх хэсэг

- `BeMessage`: бүх `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` талааруудын бүрэн дэлгэрэнгүй мэдээлэл.
- `SqlState`: таав бит SQLSTATE; эрэлт нөхцөлүүд холбоотой тогтмолуудаар нээлттэй; транзакц хугацаа дууссан `25P04`, транзакц доторх бүрэлдэхгүй `25P03`, зэрэг хязгааргүй `55P03`, сесс хугацаа дууссан `57P05`, транзакц амжилтгүй болсон `25P01`, deadlock `40P01`, идэвхтэй транзакц доторх үйлдэл хориглосон `25001` -ийг агуулна.
- `FieldDescription`: баганын нэр, хүсгийн OID, атрибутын дугаар, тийпийн OID, өргөн, тийпийн засагч, формат; `new_array` нэг хэмжээст массив багана бүрдүүлдэг, элементийн тийпд массив OID байхгүй үед `None` буцаадаг.

### Кодеци ба хязгаарлалтууд

- `WireBuf`: кодецийн зорилтот интерфейс; `Vec<u8>` нь дефолт хэрэгжүүлэлт; сүлжээний давхарга пуллагдсан илгээлийн буферуудын хувьд хэрэгжүүлж мэдээллийг шууд буфер руу бичих боломжтой.
- `MAX_FRAME_LEN`: фрейм бүрийн дефолт хязгаар 64 МиБ; энэ хязгаараас хэтэрсэн заагдсан урт байдгаар утга хураагдана.
- `MAX_UNAUTH_FRAME_LEN`: нэвтрэлт бүрэн дууссаны хүртэл фрейм бүрийн 16 КиБ хязгаар; нэвтрэлтгүй холболтууд буферын хэрэглээг ихэслэхийг сэргийлнэ.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: параметрийн тоо, үр дүн баганын тоо, массивын элементийн тооны дээд хязгаарууд.
- `MAX_SASL_METHOD`: нэг нэвтрэлтийн хүсэлтэд зарладаг SASL механизмуудын тооны дээд хязгаар.
- `MAX_STARTUP_PACKET_LEN`: Эхлүүлэх пакетийн хэмжээний дээд тал, PostgreSQL-ын 10000 багтай тохирсон.

### Тийп OID болон Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: скаляр ба массив OID-уудын хооронд нэгдсэн дараалал; давхардсан массив OID хүснэгт хадглахгүй, `anydb_pg_err::OidMap` ба `SqlType`-ийг шууд дахин хэрэглэнэ; `typlen` нь тогтмол өргөн тийпүүдийг хамарна, `cstring` нь `-2`, `vector` нь хувьсагч уртын тийп.
- `DynamicOidMap`: дупликации урсгалд `Type ('Y')`-ээр суурилж дууллагдагчдаас динамик OID-уудыг сурдаг; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`-ын хувьд OID эсвэл тийпийн нэрээр хоёр талын хайлгагч дэмждэг.
- `encode_datum_text`, `encode_datum_binary`: бүхэл тоонуудыг `itoa`, бутархай тоонуудыг `zmij`-ийг ашиглан шууд гаргасан буферт бичнэ.
- `encode_datum_typed`: баганасны төрлөөр `inet` ба `cidr`-ийн хооронд текстийн өмнө хэсэг болон бинар `is_cidr` тэмдэглэлийг ялгадаг; `timestamptz` текст рүү `+00` зай нэмнэ.
- `DecodeBuf`: текст ба бинар задлага; текст болон байт зэргүүд оролцоос зээлж, харин `numeric`, зөөлсөн `bytea`, `vector`, бинар `varbit` нь дотоод буферээс зээлнэ.
- `bool`, бүх бүхэл тооны өргөнүүд, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, болон `numeric`-ийг хамарна.
- `pg_lsn` нь `Uint8` рүү задлагагдана, `varbit` текст нь `Text` рүү задлагагдана; алинг нь `Datum`-д тусгай хувилбаргүй.
- `timestamp`-д зориулсан `infinity` ба олон хэмжээст массивууд нь `Datum`-ийн илэрхийлэх хүрээлэлээс гадуур; `Unsupported` алдааг буцаана.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: нэг хэмжээст массивын текст ба бинар формат, хэсэг бүрийг мэдэгдсэн төрлөөр кодлож бичнэ.
- `encode_record_binary`, `decode_record_binary`: аноним нийгмийн `record` (OID 2249)-ын бинар орон зайн дараалал; орон зайн агуулгыг тус тусын төрлөөр үндсэн хэлбэрээр хадгална, `text[]` зэрэг массивуудыг хослуулж болно.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` массивуудын (OID 2287) бинар налуу хувиргалт; массивын толгой болон хэсэг бүрийн урт тогтсон хэмжээтэй бүтцээр нэгтгэн задалгадана.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` тогтсон хэмжээтэй бүтцүүд, big-endian `I32`/`U32` ашиглах; массив болон нийгмийн `record`-ын өмнө нь битийн шилжилтээр гарахаар хуваахыг тасалсан.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record`, `unknown`-д зориулсан стандарт OID тогтмолууд; `unknown` параметрүүд нь текст ба бинар формат хоёрт текстээр холбогдоно.

### SCRAM ба MD5

- `ServerSecret`: задалга, үүсгэлт, дүрслэл `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Клиент ба сервер хоёулаа PBKDF2-ын өмнө логинд SASLprep (RFC 4013)-ийг хэрэглэнэ; нормализаци боломжгүй үед хувьсгалаагүй байтуудад буцж, PostgreSQL-тэй нийцэнэ.
- `ServerExchange`: гурван алхамтай серверийн хоол хөөлцөх; `client_first` нь `server-first-message`-ийг буцаана, `client_final` нь баталгаажлалыг шалгаж `server-final-message`-ийг буцаана.
- `ClientExchange`: клиентийн хоол хөөлцөх; `first`, `final_message`, `verify_server_final`.
- `md5_password`: PostgreSQL-ийн хуучин `md5(md5(password || user) || salt)` хариуг үүсгэдэг.

### Логик хуваалт

- `ReplMsg`: `CopyBoth` урсгал дээрх `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), болон `HotStandbyFeedback` (`'h'`); кодлолт гадаад `CopyData` маркерийг үл тооцож, `parse` мөн адил биеийг хүлээж авна.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, мөн v2 урсгалын хэрэглээ, v3 `BeginPrepare ('b')`/хоёр үе шат, болон v4-д өргөтгөсөн `StreamAbort`; `Prepare` болон `StreamPrepare` ижил бүтэцтэй, хоёулаа `flag`-аас эхэлнэ. v2-ээс хойш урсгалын хэрэглээ `Message`/`Type`/`Relation` маркерийн хоонцруу яг `xid`-ийг байрлуулдаг, мөн `parse_in_stream`-ийг олгодог.
- `PgOutputVersion`: `V1`-ээс `V4` хүртэл; `StreamAbort` v2/v3-д зөвхөн `xid` болон `subxid`-ийг тээдэг, v4-д `abort_lsn` болон `abort_time` нэмэгдэнэ; кодлолт болон задлал хувилбар бүрээр бүтцийг хатуу сонгоно.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` дөрвөн баганаан утгын төрлийн хувьд хүснэгтийн байт-уудыг хуулалтгүй зээлэх.
- `PgLsn`: `X/YYYYYYYY`-ийн аравны нэгэн үсэгтэй хэлбэрээр харах болон задлах; `PG_EPOCH_UNIX_MICRO` болон `PG_EPOCH_UNIX_DAY` нь 2000-01-01 эхлэлээс хойшх хазайлтыг өгнө.
