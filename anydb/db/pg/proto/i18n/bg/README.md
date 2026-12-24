# anydb_pg_proto

Изцяло реализиран на Rust кодировач/декодировач за линiйния протокол на PostgreSQL v3: поддържа съобщения от страна на клиента и сървъра, двупосочно ръкостискане SCRAM-SHA-256, текстови и двоични формати за взаимодействие с `anydb_base::Datum`, както и кодировачи/декодировачи за логическо репликиране `CopyBoth` и `pgoutput` v1–v4.

Няма зависимости от асинхронна изпълнителна среда и не притежава socket. Съобщенията директно заемат получените байтове; при кодиране данните се записват в `WireBuf`, реализиран от повикващата страна, а мрежовият слой може да ги записва директно в пулани буфери за изпращане и на място да попълва четирибайтовото поле за дължина. Кадрирането и обединяването се правят от мрежовия слой; настоящият crate проверява единствено броя байтове и броя параметри във всеки кадър.

При разширени запитвания OID-овете на параметрите в `Parse`, стойностите на параметрите и кодовете на формата в `Bind` се съхраняват инлайн за обичайни размери (8 параметъра и 2 кода на формата); тези списъци не се разпределят в купчината за всяко съобщение. Разпределение в купчината се извършва само при надхвърляне на капацитета на инлайн съхранението.

Фаза на стартиране поддържа v3.0 до v3.2: дължината на ключовете в `CancelRequest` и `BackendKeyData` се извлича от дължината, посочена в протокa; при v3.2 ключовете могат да бъдат с дължина от 4 до 256 байта. `PG19_PARAMETER_STATUS` изброява стандартните параметри, които сървърът трябва да докладва след завършване на стартирането на PG 19.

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
  // Параметрите за стартиране заемат живота си от builder; трябва да останат валидни до завършване на кодирането
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query и Sync са две съседни съобщения; парсерът ги извлича последователно от един и същ байтов срез
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Разширените цели числа използват фиксиран OID и big-endian двоичен формат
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

Вижте `examples/wire_round_trip.rs` за пълен пример.

Резултатите от декодирането заемат живота си от входните байтове, затова преди следващото парсиране предишното съобщение трябва да бъде изхвърлено.

### Автентикация

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // В производствена среда валидаторът се получава от pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Фиксираният nonce гарантира възпроизводимост; сървърът може да премине към ServerExchange::random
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

Вижте `examples/scram_handshake.rs` за пълен пример.

## API

### Стартиране и преден край

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` в `CancelRequest` е заеман срез с дължина между 4 и 256 байта. Параметрите за стартиране излагат достъп до `user`, `database`, `options` и `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: номера на протокола; `SslRequest { direct }` обозначава директна TLS връзка, чиито първи байт е TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: параметри за преговор при стартиране в PG 19.
- `StartupParamBuilder`: обединява двойки параметри `name\0value`; `StartupParam` заема итератора им върху байтовете.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: определя дали общият маркер `p` да бъде разбран като парола в открит текст/MD5 или като SASL отговор.

### Заден край

- `BeMessage`: включва всички `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: пълните полета `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: петбайтов SQLSTATE; често срещаните условия са предоставени като асоциирани константи; сред тях са изтичане на време за транзакция `25P04`, изтичане на време за бездействаща транзакция `25P03`, недостъпно заключване `55P03`, изтичане на време за бездействаща сесия `57P05`, неуспех на транзакция `25P02`, задръстване `40P01` и забранени операции при активна транзакция `25001`.
- `FieldDescription`: име на колона, OID на таблица, номер на атрибут, OID на тип, ширина, модификатор на типа и формат; `new_array` създава едномерна колона от масив и връща `None`, когато типът на елементите няма OID за масив.

### Кодироване и ограничения

- `WireBuf`: интерфейс за целта на кодирането; `Vec<u8>` е реализацията по подразбиране; мрежовият слой може да реализира този интерфейс за пулани буфери за изпращане и да записва съобщенията директно в буфера.
- `MAX_FRAME_LEN`: горната граница по подразбиране за кадър е 64 MiB; дължини, превишаващи тази граница, се отхвърлят.
- `MAX_UNAUTH_FRAME_LEN`: горна граница за кадър преди завършване на удостоверяването – 16 KiB, за да се предотврати увеличаване на използването на буфери от неудостоверени връзки.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: горни граници за броя параметри, броя резултатни колони и броя елементи в масив.
- `MAX_SASL_METHOD`: максимален брой SASL механизми, обявени в едно искане за удостоверяване.
- `MAX_STARTUP_PACKET_LEN`: максимален размер на пакета за стартиране, съответстващ на 10000 байта в PostgreSQL.

### OID-ове на типове и Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: единообразно съответствие между OID-овете на скаларни типове и масиви, което директно повторно използва `anydb_pg_err::OidMap` и `SqlType` без да изисква поддържане на дублираща се таблица с OID-ове на масиви; `typlen` покрива типове с фиксирана дължина, `cstring` е `-2`, а `vector` е с променлива дължина.
- `DynamicOidMap`: Научава динамични OID-ове от създателя въз основа на `Type ('Y')` в репликационния поток; поддържа `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` и `vector` за двунаправлено търсене по OID или име на тип.
- `encode_datum_text`, `encode_datum_binary`: Целите се записват директно в изходния буфер чрез `itoa`, плаващите числа – чрез `zmij`.
- `encode_datum_typed`: Разграничава текстовия префикс и двоичния флаг `is_cidr` между `inet` и `cidr` според типа на колонката; добавя офсета `+00` към текста на `timestamptz`.
- `DecodeBuf`: Текстово и двоично декодиране; текстът и байтовите вериги се заемат от входа, докато `numeric`, ескапиран `bytea`, `vector` и двоичен `varbit` се заемат от вътрешен буфер.
- Обхваща `bool`, всички ширини на цели, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` и `numeric`.
- `pg_lsn` се декодира като `Uint8`, `varbit` текст се декодира като `Text`; и двете нямат собствен вариант в `Datum`.
- `infinity` за `timestamp` и многомерните масиви излизат извън изразимия обхват на `Datum`; ще се върне грешка `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Текстов и двоичен формат за едномерни масиви, кодиране елемент по елемент според декларирания тип на всеки елемент.
- `encode_record_binary`, `decode_record_binary`: Двоична поредица полета на анонимния композитен тип `record` (OID 2249); натоварването на всяко поле се запазва съгласно типа му, масиви като `text[]` могат да се вграждат.
- `encode_record_array_binary`, `decode_record_array_binary`: Двоичен преход за масиви `_record` (OID 2287); заглавието на масива и дължината на всеки елемент се анализират еднородно чрез структури с фиксиран размер.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: Фиксирани по размер `zerocopy` структури, използващи big-endian `I32`/`U32`; префиксите на масивите и композитните записи вече не се разрезват ръчно чрез байтови офсета.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Стандартни OID константи за `record`, `_record` и `unknown`; параметърът `unknown` се свързва като текст и в текстовия, и в двоичния формат.

### SCRAM и MD5

- `ServerSecret`: Разбира, генерира и изразява `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- И клиентът, и сървърът прилагат SASLprep (RFC 4013) нормализация на паролата преди изпълнение на PBKDF2; ако нормализацията е невъзможна, се връща към суровите байтове, в съответствие с поведението на PostgreSQL.
- `ServerExchange`: Трикратен сървърен ръкостискане; `client_first` връща `server-first-message`, `client_final` валидира доказателството и връща `server-final-message`.
- `ClientExchange`: ръкостискане от страна на клиента; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Генерира отговор `md5(md5(password || user) || salt)` за по-старите версии на PostgreSQL.

### Логическа репликация

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) и `HotStandbyFeedback` (`'h'`) върху потоци `CopyBoth`; външният маркер `CopyData` се пропуска при кодиране, а `parse` също приема това натоварване.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, както и стрийминг транзакции v2, v3 `BeginPrepare ('b')`/двуетапен commit и разширеното v4 `StreamAbort`; `Prepare` и `StreamPrepare` споделят една и съща подредба, и двете започват с `flag`. От v2 нататък стрийминг транзакциите поставят `xid` непосредствено след маркерните байтове на `Message`/`Type`/`Relation` и осигуряват `parse_in_stream`.
- `PgOutputVersion`: `V1` до `V4`; `StreamAbort` в v2/v3 носи само `xid` и `subxid`, v4 добавя `abort_lsn` и `abort_time`; кодирането и декодирането строго избират подредбата според версията.
- `TupleData`, `TupleValue`, `OldTuple`: Нулево копиране и заемане на кадрови байтове за четирите типа на стойности в колони `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: Шестнадесетичен показ и анализ на `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` и `PG_EPOCH_UNIX_DAY` предоставят офсети спрямо епохата 2000-01-01.
