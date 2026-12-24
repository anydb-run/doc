# anydb_pg_proto

Кодер/декодер за PostgreSQL v3 wire protocol целосно имплементиран во Rust: поддржува пораки од страната на клиентот и серверот, двонасочен SCRAM-SHA-256 handshake, текстуални и бинарни формати што интерагираат со `anydb_base::Datum`, како и кодер/декодер за логичко реплицирање `CopyBoth` и `pgoutput` v1–v4.

Нема зависности од асинхрон runtime и не презема сопствениство над socket-от. Пораките директно позајмуваат од примените бајти; кодирањето пишува во `WireBuf` имплементиран од повикувачот, па мрежниот слој може директно да ги запише во пулсиран буфер за испраќање и на самото место да ги пополни четирите бајти за должина. Фрејмирањето и спојувањето ги обработува мрежниот слој; овој crate само го проверува бројот на бајти и бројот на параметри кај секој фрејм.

Кај проширените барања, OID-овите на параметрите од `Parse`, вредностите на параметрите и кодовите на форматот од `Bind` се чуваат inline до вообичаените димензии (8 параметри, 2 кодови на формат); овие листи не извршуваат heap-алокација за секоја порака. Heap-алокација се активира само кога ќе се надмине inline-капацитетот.

Фазата на старт поддржува од v3.0 до v3.2: должината на клучот во `CancelRequest` и `BackendKeyData` се извлекува од должината пренесена на мрежата; v3.2 може да содржи клучеви од 4 до 256 бајти. `PG19_PARAMETER_STATUS` ги наведува стандардните параметри што серверот треба да ги пријави по завршувањето на стартот на PG 19.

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
  // Параметрите за старт позајмуваат од builder; мора да останат во живот до завршувањето на кодирањето
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query и Sync се две соседни пораки; парсерот ги извлекува последователно од истиот бајтен срез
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

За целосен пример, погледнете го `examples/wire_round_trip.rs`.

Резултатите од декодирање позајмуваат од влезните бајти, па претходната порака мора да се отфрли пред следното парсирање.

### Автентикација

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Во производна средина, верификаторот доаѓа од pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Фиксниот nonce гарантира репродуцибилност; серверот може да префрли на ServerExchange::random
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

За целосен пример, погледнете го `examples/scram_handshake.rs`.

## API

### Старт и преден дел

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` во `CancelRequest` е позајмен срез со должина ограничена на 4 до 256 бајти. Параметрите за старт изложуваат пристапници за `user`, `database`, `options` и `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: верзии на протоколот; `SslRequest { direct }` означува директна TLS-врска, чиј прв бајт е TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: параметри за преговори при старт за PG 19.
- `StartupParamBuilder`: ги спојува параметарските парови во формат `name\0value`; `StartupParam` позајмува од негов бајтен итератор.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: одредува дали заедничката ознака `p` ќе се парсира како шифра во обичен текст/MD5 или како SASL-одговор.

### Заден дел

- `BeMessage`: ги опфаќа сите `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone` и `CopyFail`.
- `ErrorResponse`: ги содржи сите полиња `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: петбајтен SQLSTATE; вообичаените услови се достапни како поврзани константи, вклучувајќи истек на време за трансакција `25P04`, истек на време за неактивна трансакција `25P03`, недостапна заклучувања `55P03`, истек на време за неактивна сесија `57P05`, неуспешна трансакција `25P02`, deadlock `40P01` и операции забранети во активна трансакција `25001`.
- `FieldDescription`: име на колоната, OID на табелата, број на атрибутот, OID на типот, ширина, модификатор на типот и формат; `new_array` создава еднодимензионална колона со низа и враќа `None` кога типот на елементот нема OID за низа.

### Кодирање и граници

- `WireBuf`: интерфејс за целта на кодирање; `Vec<u8>` е стандардната имплементација; мрежниот слој може да го имплементира овој интерфејс за пулсиран буфер за испраќање и директно да ги запишува пораките во буферот.
- `MAX_FRAME_LEN`: стандардна горна граница по фрејм од 64 MiB; должините што ја надминуваат оваа граница ќе бидат одбиени.
- `MAX_UNAUTH_FRAME_LEN`: горна граница по фрејм од 16 KiB пред завршувањето на автентикацијата, за да се спречи зголемување на употребата на буферот кај неавтентификувани врски.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: горни граници за бројот на параметри, бројот на резултатни колони и бројот на елементи во низа.
- `MAX_SASL_METHOD`: горна граница за бројот на SASL-механизми што се објавуваат во едно барање за автентикација.
- `MAX_STARTUP_PACKET_LEN`: максимална големина на старт-пакетот, усогласена со 10000 бајти кај PostgreSQL.

### OID на типови и Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: унифицирано мапирање меѓу OID-овите на скаларите и низите, директно го користи `anydb_pg_err::OidMap` и `SqlType` без одржување дуплирани таблици на OID-ови за низи; `typlen` ги покрива типовите со фиксна должина, `cstring` е `-2`, а `vector` е променлива должина.
- `DynamicOidMap`: Динамично ги учи OID-овите од издавачот врз основа на `Type ('Y')` во текот на преносот на репликација; поддржува двонасочна пребарувачка по OID или име на тип за `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` и `vector`.
- `encode_datum_text`, `encode_datum_binary`: Целите броеви се запишуваат директно во излезниот бафер преку `itoa`, а плукачките броеви преку `zmij`.
- `encode_datum_typed`: Според типот на колоната ги разликува текстуалните префикси за `inet` и `cidr`, како и бинарниот флаг `is_cidr`; кон текстот на `timestamptz` го додава поместувањето `+00`.
- `DecodeBuf`: Декодирање во текстуален и бинарен облик; текстот и низите од бајти се позајмуваат од влезот, додека `numeric`, екранираниот `bytea`, `vector` и бинарниот `varbit` се позајмуваат од внатрешниот бафер.
- Ги опфаќа `bool`, сите ширини на целите броеви, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` и `numeric`.
- `pg_lsn` се декодира во `Uint8`, а текстуалниот `varbit` во `Text`; ниту еден од нив нема посебна варијанта во `Datum`.
- `infinity` кај `timestamp`, како и повеќедимензионалните низи, ги надминуваат можностите за претставување на `Datum`; ќе се врати грешка `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Текстуални и бинарни формати за еднодимензионални низи, при што секој елемент се кодира според неговиот прогласен тип.
- `encode_record_binary`, `decode_record_binary`: Бинарна низа од полиња за анонимниот сложен тип `record` (OID 2249); товарот на секое поле се задржува непроменет според неговиот тип, а низи како `text[]` можат да бидат вгнездени.
- `encode_record_array_binary`, `decode_record_array_binary`: Бинарни операции во двата правци за низата `_record` (OID 2287); заглавјето на низата и должината на секој елемент се анализираат униформирано преку структури со фиксна големина.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` структури со фиксна големина што користат big-endian `I32`/`U32`; префиксите на низите и сложените записи повеќе не се отсекуваат рачно со бајтови поместувања.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Стандардни константи за OID на `record`, `_record` и `unknown`; параметарот `unknown` е врзан за текст и во текстуалниот и во бинарниот формат.

### SCRAM и MD5

- `ServerSecret`: Го анализира, генерира и испишува `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- И клиентот и серверот ја нормализираат лозинката со SASLprep (RFC 4013) пред да го извршат PBKDF2; ако нормализацијата не е можна, се враќаат на изворните бајти, во согласност со однесувањето на PostgreSQL.
- `ServerExchange`: Тростепено ракување на серверот; `client_first` враќа `server-first-message`, а `client_final` го потврдува доказот и враќа `server-final-message`.
- `ClientExchange`: клиентска ракувајќа; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Го генерира стариот PostgreSQL-одговор `md5(md5(password || user) || salt)`.

### Логичка репликација

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) и `HotStandbyFeedback` (`'h'`) во текот `CopyBoth`; при кодирањето се изоставува надворешната ознака `CopyData`, а `parse` исто така го прифаќа овој товар.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, како и v2-тековите на трансакции, v3 `BeginPrepare ('b')`/двофазното потврдување и v4-проширувањето `StreamAbort`; `Prepare` и `StreamPrepare` го делат истиот распоред и двата започнуваат со `flag`. Од v2 натаму, тековите на трансакции го сместуваат `xid` веднаш по бајтовите со ознаките `Message`/`Type`/`Relation` и нуди `parse_in_stream`.
- `PgOutputVersion`: Од `V1` до `V4`; `StreamAbort` во v2/v3 носи само `xid` и `subxid`, додека v4 додава `abort_lsn` и `abort_time`; кодирањето и декодирањето строго го избираат распоредот според верзијата.
- `TupleData`, `TupleValue`, `OldTuple`: Нула-копирачко позајмување на бајтовите на рамките за четирите типа вредности на колони `'n'`, `'u'`, `'t'` и `'b'`.
- `PgLsn`: Хексадецимално прикажување и анализирање во облик `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` и `PG_EPOCH_UNIX_DAY` ги даваат поместувањата во однос на ерата 2000-01-01.
