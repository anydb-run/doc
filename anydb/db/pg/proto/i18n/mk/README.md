# anydb_pg_proto

Чисто Rust кодирање и декодирање на протоколот PostgreSQL v3: пораки на преден и заден крај, двонасочна SCRAM-SHA-256 здравница, текстуален и бинарен формат поврзан со `anydb_base::Datum`, како и кодирање и декодирање на `CopyBoth` и `pgoutput` v1–v4 за логичка репликација.

Не зависи од асинхрон runtime и не држи socket. Пораките директно позајмуваат прифатени бајти; при кодирање пишува во `WireBuf` имплементиран од повикувачот, а мрежниот слој може директно да пишува во пулсирани блокади за испраќање и на самото место да ги пополнува четирите бајти должина. Фрагментацијата и спојувањето на пораки е одговорност на мрежниот слој; овој crate само ги проверува бројот на бајти во една рамка и бројот на параметри.

OID-овите на параметрите од `Parse` при проширено прашање, вредностите на параметрите од `Bind` и форматските кодови се чуваат директно inline за вообичаени размери (8 параметри, 2 форматски кодови); секоја порака не алоцира посебна heap меморија за овие листи;

Фаза на стартување ги поддржува верзиите од v3.0 до v3.2: должината на клучот кај `CancelRequest` и `BackendKeyData` се толкува според должината на линијата, v3.2 може да носи клуч од 4 до 256 бајти. `PG19_PARAMETER_STATUS` ги наведува стандардните параметри што треба да се вратат по завршувањето на стартувањето на PG 19.

## Употреба

### Пораки и рамки

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Параметрите за стартување го позајмуваат builder-от и мора да останат активни до завршувањето на кодирањето
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query и Sync се две соседни пораки, а парсерот ги извлекува последователно од истиот сегмент од бајти
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Проширените цели броеви користат фиксен OID и big-endian бинарен формат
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

Полн пример погледнете во `examples/wire_round_trip.rs`.

Резултатот од декодирањето ги позајмува влезните бајти, па претходната порака мора да се отфрли пред следното толкување.

### Автентикација

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Во реална имплементација verifier-от доаѓа од pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Фиксниот nonce овозможува повторлива репродукција; серверот може да користи ServerExchange::random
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

Полн пример погледнете во `examples/scram_handshake.rs`.

## Интерфејс

### Стартување и фронтенд

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` кај `CancelRequest` е позајмен срез, со должината ограничена на 4 до 256 бајти. Параметрите за стартување обезбедуваат пристапници за `user`, `database`, `options` и `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: верзии на протоколот; `SslRequest { direct }` означува директна TLS-врска кај која првиот бајт е TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: параметри за преговарање при стартувањето на PG 19.
- `StartupParamBuilder`: ги спојува паровите `name\0value`; `StartupParam` позајмува итератор врз неговите бајти.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: одредува дали заедничката ознака `p` да се толкува како обична/MD5-лозинка или како SASL-одговор.

### Бекенд

- `BeMessage`: сите `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: сите полња `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: петбајтен SQLSTATE; чести услови се дадени преку асоцирани константи; вклучува временски рок на трансакција `25P04`, временски рок на неактивна трансакција `25P03`, недостапно заклучување `55P03`, временски рок на неактивна сесија `57P05`, неуспешна трансакција `25P02`, заглавување `40P01` и забранета операција во активна трансакција `25001`.
- `FieldDescription`: име на колона, OID на табела, број на атрибут, OID на тип, ширина, модификатор на тип и формат; `new_array` создава еднодимензионална колона-низа, а кога типот на елементите нема OID на низа, враќа `None`.

### Кодиране и ограничувања

- `WireBuf`: интерфејс за цел на кодирањето, `Vec<u8>` е поддржаната имплементација; мрежниот слој може да го имплементира преку пул од блокови за испраќање, со што пораките директно се запишуваат во блоковите за испраќање.
- `MAX_FRAME_LEN`: стандардна горна граница за една рамка од 64 MiB; наведената должина што ја надминува границата се одбива.
- `MAX_UNAUTH_FRAME_LEN`: горна граница за една рамка пред завршувањето на автентикацијата од 16 KiB, за да се спречи зголемување на баферот кај неавтентификувани врски.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: горни граници за бројот на параметри, резултатни колони и елементи во низа.
- `MAX_SASL_METHOD`: горна граница за бројот на SASL-механизми што се објавуваат во едно барање за автентикација.
- `MAX_STARTUP_PACKET_LEN`: горна граница за стартниот пакет, усогласено со 10000 бајти кај PostgreSQL.

### Типови OID и Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: унифицирано мапирање на скаларните и низинските OID-ови, при што директно се реупотребуваат `anydb_pg_err::OidMap` и `SqlType`, без одржување на дуплирана табела на низински OID-ови; `typlen` ги прекупира типовите со фиксна должина, `cstring` има вредност `-2`, а `vector` е со променлива должина.
- `DynamicOidMap`: ги дознава динамичните OID-ови на страната што објавува според `Type ('Y')` во текот на преносот на копијата и овозможува двонасочно пребарување по OID или име на тип за `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` и `vector`.
- `encode_datum_text`, `encode_datum_binary`: целите броеви директно се запишуваат во излезниот бафер со `itoa`, а плукачковите со `zmij`.
- `encode_datum_typed`: според типот на колоната ги разликува текстуалните префикси и бинарниот флаг `is_cidr` за `inet` и `cidr`; кај `timestamptz` кон текстот се додава поместувањето `+00`.
- `DecodeBuf`: декодирање текст и бинарни податоци; текстот и низите од бајтови се позајмуваат од влезот, а `numeric`, екранираниот `bytea`, `vector` и бинарниот `varbit` се позајмуваат од внатрешниот бафер.
- Ги покрива `bool`, сите ширини на цели броеви, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` и `numeric`.
- `pg_lsn` се декодира во `Uint8`, `varbit` текст се декодира во `Text`, двете немаат независна варијанта во `Datum`.
- `infinity` кај `timestamp` и повеќедимензионалните низи не се опфатени во опсегот на изразување на `Datum`, се враќа грешка `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: текстуален и бинарен формат за еднодимензионални низи, секој елемент се кодира според декларираниот тип.
- `encode_record_binary`, `decode_record_binary`: бинарна низа на полиња за анонимен составен `record` (OID 2249), товарот на секое поле се задржува непроменет според сопствениот тип, може да се вгнездуваат низи како `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: бинарен пренос во двата правци за низа од `_record` (OID 2287), заглавјето на низата и должината на секој елемент се анализираат со единствена фиксна-должина структура.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` структури со фиксна должина, користат велик крај `I32`/`U32`, префиксите на низи и составни записи повеќе не се сечат рачно по бајтови поместувања.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: стандардни OID константи за `record`, `_record` и `unknown`; параметарот `unknown` се врзува како текст и во текстуалниот и во бинарниот формат.

### SCRAM и MD5

- `ServerSecret`: парсирање, генерирање и излез `SCRAM-SHA-256$<број итерации>:<сол>$<StoredKey>:<ServerKey>`.
- Клиентот и серверот ја применуваат SASLprep (RFC 4013) на лозинката пред PBKDF2; ако нормализацијата не е возможна, се враќаат изворните бајтови, во согласност со PostgreSQL.
- `ServerExchange`: тричекорно ракување од страна на серверот; `client_first` враќа `server-first-message`, `client_final` го валидира доказот и враќа `server-final-message`.
- `ClientExchange`: ракување од страна на клиентот; `first`, `final_message`, `verify_server_final`.
- `md5_password`: генерира постар PostgreSQL одговор `md5(md5(password || user) || salt)`.

### Логичка репликација

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) и `HotStandbyFeedback` (`'h'`) на текот `CopyBoth`; при кодирање не се користи надворешната ознака `CopyData`, `parse` исто така го прима неговото товарно податче.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, како и стримирани трансакции од v2, `BeginPrepare ('b')`/двофазно подготвување од v3 и проширен `StreamAbort` од v4; `Prepare` и `StreamPrepare` имаат иста поставеност, двете започнуваат со `flag`. Од v2 наваму стримираната трансакција по бајтот на ознаката `Message`/`Type`/`Relation` следи `xid`, и се обезбедува `parse_in_stream`.
- `PgOutputVersion`: од `V1` до `V4`; `StreamAbort` во v2/v3 содржи само `xid` и `subxid`, v4 додава `abort_lsn` и `abort_time`, кодирањето и декодирањето строго ја избираат поставеноста според верзијата.
- `TupleData`, `TupleValue`, `OldTuple`: четири типа вредности на колони `'n'`, `'u'`, `'t'`, `'b'` нулто-копирисно позајмуваат байтови од рамката.
- `PgLsn`: `X/YYYYYYYY` хексадецимален приказ и парсирање; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` обезбедуваат поместување на епохата за 2000-01-01.
