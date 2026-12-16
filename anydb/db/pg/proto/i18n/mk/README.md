# anydb_pg_proto

Чист Rust кодек за PostgreSQL v3 wire протоколот: front-end и back-end пораки, двонасочен SCRAM-SHA-256 handshake, текстуални и бинарни формати во интероперабилност со `anydb_base::Datum`, и `CopyBoth` и `pgoutput` v1–v4 кодеци за логиска репликација.

Без зависност од async runtime, без сопственост над socket. Пораките директно позајмуваат прифатени бајтови; кодирањето пишува во caller-имплементиран `WireBuf`, кој мрежниот слој може директно да го запише во пулирани праќачки буфери и in place да ја пополни четирибајтната должина. Фрамирањето и спојувањето се обработуваат од мрежниот слој; овој крејт само ги валидира бројките на бајтови по фрове и бројките на параметри.

За проширени прашувања, OID-овите на параметрите во `Parse`, вредностите на параметрите во `Bind` и кодите на формат се чуваат inline до заеднички размери (8 параметри, 2 кодови на формат); нема heap алокација по порака за овие листи. Heap алокацијата се активира само кога inline капацитетот ќе биде надминат.

Фазата на стартување поддржува од v3.0 до v3.2: должината на клучот за `CancelRequest` и `BackendKeyData` се парсира од должината на wire-от, а v3.2 може да носи клучеви од 4 до 256 бајти. `PG19_PARAMETER_STATUS` ги наведува стандардните параметри што серверот треба да ги пријави по завршувањето на стартувањето во PG 19.

## Користење

### Пораки и фрове

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Параметрите за стартување се позајмуваат од builder-от; тие мора да останат живи до довршувањето на кодирањето
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query и Sync се две соседни пораки; парсерот ги извлекува секвенцијално од истиот slice од бајтови
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Проширените целки користат фиксиран OID и big-endian бинарен формат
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

Погледнете `examples/wire_round_trip.rs` за целосен пример.

Декодираните резултати позајмуваат од влезните бајтови, па претходната порака мора да се отфрли пред следниот парсинг.

### Автентикација

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Во продукцијата, верификаторот доаѓа од pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Фиксен неонс овозможува репродуктивност; серверите можат да преминат на ServerExchange::random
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

Погледнете `examples/scram_handshake.rs` за целосен пример.

## API

### Старт и преден дел

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` во `CancelRequest` е позајмен срез со должина од 4 до 256 бајти. Параметрите за старт нудат `user`, `database`, `options` и `application_name` асеркори.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: верзии на протоколот; `SslRequest { direct }` означува директна TLS врска каде првиот бајт е TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: параметри за преговори при старт за PG 19.
- `StartupParamBuilder`: конкатенира парови на параметри `name\0value`; `StartupParam` позајмува свој бајтов итератор.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: избира дали заедничкиот маркер `p` се парсира како обична/MD5 лозинка или SASL одговор.

### Заден дел

- `BeMessage`: сите `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: цели `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` полиња.
- `SqlState`: пет-бајтен SQLSTATE; чести услови се достапни како асоцирани константи; вклучува истечен рок за трансакција `25P04`, истечен рок за мировање во трансакција `25P03`, локот не е достапен `55P03`, истечен рок за мировање на сесија `57P05`, неуспешна трансакција `25P02`, мртов заглав `40P01`, и операцијата не е дозволена во активна трансакција `25001`.
- `FieldDescription`: име на колона, OID на табелата, број на атрибут, OID на типот, ширина, модификатор на типот и формат; `new_array` создава едодимензионална колона на масив, враќајќи `None` кога елементниот тип нема OID на масив.

### Кодирање и граници

- `WireBuf`: интерфејс за цел на кодирање; `Vec<u8>` е имплементацијата по дефолт; мрежниот слој може да го имплементира за пулирани буфери за испраќање со директно пишување пораки во буферот.
- `MAX_FRAME_LEN`: дефансна граница по кадар од 64 MiB; изјавена должина која ја надминува оваа граница се одбива.
- `MAX_UNAUTH_FRAME_LEN`: граница по кадар од 16 KiB пред автентикацијата да се заврши, спречувајќи неавтентифицирани конекции да го зголемат употребата на буферот.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: горни граници за број на параметри, број на колони во резултатот и број на елементи во масив.
- `MAX_SASL_METHOD`: горна граница за број на SASL механизми огласувани во едно барање за автентикација.
- `MAX_STARTUP_PACKET_LEN`: Максимална големина на старт-ап пакет, усогласена со 10000 бајти на PostgreSQL.

### OID на типови и Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: унифицирано мапирање помеѓу скаларни и OID на масив, директно користејќи `anydb_pg_err::OidMap` и `SqlType` без одржување дуплирана табела на OID на масив; `typlen` ги покрива типовите со фиксна ширина, `cstring` е `-2`, `vector` е променлива ширина.
- `DynamicOidMap`: учи динамички OID-и од издавачот врз основа на `Type ('Y')` во потокот на репликација; поддржува двонасочно пребарување по OID или име на тип за `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` и `vector`.
- `encode_datum_text`, `encode_datum_binary`: целите броеви се запишуваат преку `itoa`, а содржинските броеви преку `zmij`, директно во излезниот бафер.
- `encode_datum_typed`: ги разликува текстуалниот префикс и бинарниот флаг `is_cidr` меѓу `inet` и `cidr` врз основа на типот на колоната; кон текстот на `timestamptz` додава поместување `+00`.
- `DecodeBuf`: декодирање на текст и бинарни податоци; текстовните и бајтовите низи се преземаат од влезот, додека `numeric`, екранираниот `bytea`, `vector` и бинарниот `varbit` се преземаат од внатрешен бафер.
- Ги опфаќа `bool`, сите ширини на цели броеви, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` и `numeric`.
- `pg_lsn` се декодира во `Uint8`, а текстот на `varbit` се декодира во `Text`; ниту еден од нив нема посветена варијанта во `Datum`.
- `infinity` за `timestamp` и повеќедимензионалните низи се над опсегот што `Datum` може да го изрази; се враќа грешка `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: текстуални и бинарни формати за еднодимензионални низи, при што секој елемент се кодира според неговиот деклариран тип.
- `encode_record_binary`, `decode_record_binary`: бинарен редослед на полиња за анонимен составен `record` (OID 2249); содржините на полињата се задржуваат непроменети според нивните соодветни типови, а низи како `text[]` може да бидат вгнездени.
- `encode_record_array_binary`, `decode_record_array_binary`: бинарен двонасочен пренос за низи од типот `_record` (OID 2287); заглавјето на низата и должината на секој елемент се парсираат единствено преку структура со фиксна големина.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` структури со фиксна големина кои користат big-endian `I32`/`U32`; префиксите на низите и составните записи повеќе не се ресечеат рачно по бајтовско поместување.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: стандардни OID константи за `record`, `_record` и `unknown`; параметрите од типот `unknown` се врзуваат како текст и во текстуалниот и во бинарниот формат.

### SCRAM и MD5

- `ServerSecret`: парсира, генерира и издава `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- И клиентот и серверот го применуваат SASLprep (RFC 4013) врз лозинката пред PBKDF2; ако нормализацијата не е возможна, се преминува на суровите бајтови, во согласност со PostgreSQL.
- `ServerExchange`: тростепена серверска ракувајќа; `client_first` враќа `server-first-message`, а `client_final` ја проверува потврдата и враќа `server-final-message`.
- `ClientExchange`: клиентска ракувајќа; `first`, `final_message`, `verify_server_final`.
- `md5_password`: произведува постварен PostgreSQL `md5(md5(password || user) || salt)` одговор.

### Логичка репликација

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) и `HotStandbyFeedback` (`'h'`) на `CopyBoth` поток; кодирањето ја пропуснува надворешната `CopyData` ознака, а `parse` исто така го прифаќа товарот.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, плус v2 стриминг трансакции, v3 `BeginPrepare ('b')`/двостепен, и v4-проширено `StreamAbort`; `Prepare` и `StreamPrepare` делат иста распоредоба, и двете започнуваат со `flag`. Од v2 натаму, стриминг трансакциите го поставуваат `xid` веднаш по ознакниот бајт на `Message`/`Type`/`Relation`, а `parse_in_stream` е обезбеден.
- `PgOutputVersion`: `V1` до `V4`; `StreamAbort` во v2/v3 носи само `xid` и `subxid`, v4 додава `abort_lsn` и `abort_time`; кодирањето и декодирањето стриктно избираат распоредоба според верзијата.
- `TupleData`, `TupleValue`, `OldTuple`: заеток со нула копии на бајтовите од рамката за четири типови на вредности на колони `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: хексадецимален приказ и парсирање на `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` и `PG_EPOCH_UNIX_DAY` обезбедуваат отстапки од епохата 2000-01-01.
