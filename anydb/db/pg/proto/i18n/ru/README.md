# anydb_pg_proto

Чистый Rust-кодировщик/декодировщик для протокола PostgreSQL v3: сообщения переднего и заднего планов, двустороннее согласование SCRAM-SHA-256, работа с текстовыми и бинарными форматами `anydb_base::Datum`, а также кодирование/декодирование `CopyBoth` и `pgoutput` v1–v4, необходимые для логического реплицирования.

Не зависит от асинхронного рантайма и не удерживает сокет. Сообщения напрямую заимствуют полученные байты; при кодировании данные записываются в реализованный вызывающей стороной `WireBuf`, а сетевой слой может записывать их непосредственно в пулированные блоки отправки и на месте заполнять четырёхбайтовую длину. Фрагментация и склеивание пакетов остаются на сетевом слое; этот crate проверяет только число байтов в кадре и количество параметров.

OID параметров `Parse` для расширенных запросов, значения параметров и коды формата `Bind` при типичных объёмах хранятся непосредственно внутри структуры (8 параметров и 2 кода формата); для каждого сообщения под эти списки не выделяется отдельная память в куче. К выделению в куче прибегают только при превышении встроенного объёма.

На этапе запуска поддерживаются версии с v3.0 по v3.2: длина ключа в `CancelRequest` и `BackendKeyData` разбирается в соответствии с фактической длиной в потоке; в v3.2 ключ может занимать от 4 до 256 байтов. `PG19_PARAMETER_STATUS` перечисляет стандартные параметры, которые следует вернуть после завершения запуска PG 19.

## Использование

### Сообщения и кадры

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Параметры запуска заимствуются у builder и должны оставаться валидными до завершения кодирования
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query и Sync — два соседних сообщения; парсер последовательно извлекает их из одного и того же участка байтов
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Расширяемые целые числа используют фиксированный OID и big-endian бинарный формат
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

Полный пример см. в `examples/wire_round_trip.rs`.

Результат декодирования заимствует входные байты, поэтому предыдущее сообщение следует отбросить до следующего разбора.

### Аутентификация

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // В реальной среде verifier берётся из pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Фиксированный nonce упрощает воспроизведение; сервер может вместо него использовать ServerExchange::random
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

Полный пример см. в `examples/scram_handshake.rs`.

## Интерфейсы

### Запуск и передний план

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` в `CancelRequest` представляет собой заимствованный срез длиной от 4 до 256 байтов. Параметры запуска предоставляют доступ к `user`, `database`, `options` и `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: номера версий протокола; `SslRequest { direct }` указывает, что первый байт уже является TLS ClientHello для прямого TLS-соединения.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: параметры согласования при запуске PG 19.
- `StartupParamBuilder`: собирает пары параметров вида `name\0value`; `StartupParam` заимствует итератор по их байтам.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: определяет, как разбирать общий флаг `p` — как открытый/MD5-пароль или как ответ SASL.

### Задний план

- `BeMessage`: все `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: все поля `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: пятибайтовый SQLSTATE; часто встречающиеся условия представлены связанными константами. Среди них — таймаут транзакции `25P04`, таймаут бездействия транзакции `25P03`, недоступность блокировки `55P03`, таймаут бездействия сессии `57P05`, неудачная транзакция `25P02`, взаимная блокировка `40P01` и запрет операции в рамках активной транзакции `25001`.
- `FieldDescription`: имя столбца, OID таблицы, номер атрибута, OID типа, длина, модификатор типа и формат; `new_array` создаёт одномерный столбец-массив и возвращает `None`, если для элемента типа отсутствует OID массива.

### Кодирование и ограничения

- `WireBuf`: интерфейс для кодирования; по умолчанию используется `Vec<u8>`. Сетевой слой может реализовать его для пулированных блоков отправки, чтобы записывать сообщения непосредственно в них.
- `MAX_FRAME_LEN`: по умолчанию максимальный размер кадра — 64 МиБ; кадры с заявленной длиной свыше этого предела отклоняются.
- `MAX_UNAUTH_FRAME_LEN`: максимальный размер кадра до завершения аутентификации — 16 КиБ, чтобы предотвратить раздувание буфера у неаутентифицированных соединений.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: предельные значения для числа параметров, столбцов результатов и элементов массива.
- `MAX_SASL_METHOD`: максимальное число механизмов SASL, объявляемых в одном запросе на аутентификацию.
- `MAX_STARTUP_PACKET_LEN`: максимальная длина пакета запуска, соответствует значению 10000 байт в PostgreSQL.

### Типы, OID и Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: единое сопоставление скалярных и массивных OID, напрямую использующее `anydb_pg_err::OidMap` и `SqlType` без дублирующей таблицы массивных OID; `typlen` охватывает типы фиксированной длины, `cstring` имеет значение `-2`, а `vector` — переменную длину.
- `DynamicOidMap`: изучает динамические OID издателя по сообщениям `Type ('Y')` в потоке копирования и обеспечивает двусторонний поиск по OID или имени типа для `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` и `vector`.
- `encode_datum_text`, `encode_datum_binary`: целые числа записываются в выходной буфер с помощью `itoa`, а числа с плавающей точкой — с помощью `zmij`.
- `encode_datum_typed`: в зависимости от типа столбца различает текстовые префиксы для `inet` и `cidr`, а также двоичный флаг `is_cidr`; к тексту `timestamptz` добавляется смещение `+00`.
- `DecodeBuf`: декодирование текста и двоичных данных; для текста и байтовых строк заимствуется входной буфер, а для `numeric`, экранированного `bytea`, `vector` и двоичного `varbit` — внутренний буфер.
- Охватывает `bool`, все целочисленные разрядности, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` и `numeric`.
- `pg_lsn` декодируется в `Uint8`, а текст `varbit` — в `Text`; в `Datum` для этих типов нет отдельных представлений.
- Значение `infinity` для `timestamp` и многомерные массивы не входят в диапазон представлений `Datum`, возвращается ошибка `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: текстовый и двоичный форматы для одномерных массивов, где каждый элемент кодируется в соответствии с объявленным типом.
- `encode_record_binary`, `decode_record_binary`: бинарная последовательность полей анонимного составного типа `record` (OID 2249), полезная нагрузка полей сохраняется в неизменном виде согласно их типам, допускается вложенность массивов, например `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: бинарный round-trip массива `_record` (OID 2287), заголовок массива и длина каждого элемента разбираются единообразно через фиксированные структуры.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: фиксированные структуры `zerocopy`, использующие big-endian `I32`/`U32`; префиксы массивов и составных записей больше не вырезаются вручную по байтовым смещениям.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: стандартные OID-константы для `record`, `_record` и `unknown`; параметр `unknown` привязывается как текстовый и в текстовом, и в бинарном формате.

### SCRAM и MD5

- `ServerSecret`: разбор, генерация и вывод строки `SCRAM-SHA-256$<итерации>:<соль>$<StoredKey>:<ServerKey>`.
- Клиент и сервер применяют SASLprep (RFC 4013) к паролю перед PBKDF2; при невозможности нормализации используется исходная байтовая строка, что соответствует поведению PostgreSQL.
- `ServerExchange`: серверный трёхшаговый handshake; `client_first` возвращает `server-first-message`, `client_final` проверяет доказательство и возвращает `server-final-message`.
- `ClientExchange`: клиентский handshake; `first`, `final_message`, `verify_server_final`.
- `md5_password`: формирование ответа в устаревшем формате PostgreSQL `md5(md5(password || user) || salt)`.

### Логическая репликация

- `ReplMsg`: сообщения `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) и `HotStandbyFeedback` (`'h'`) на потоке `CopyBoth`; при кодировании внешний маркер `CopyData` не добавляется, `parse` также принимает его полезную нагрузку.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, а также потоковые транзакции v2, `BeginPrepare ('b')`/двухфазные v3 и расширенное `StreamAbort` v4; раскладка `Prepare` и `StreamPrepare` совпадает, обе начинаются с `flag`. Начиная с v2 потоковые транзакции: после байта-маркера `Message`/`Type`/`Relation` следует `xid`, предусмотрен `parse_in_stream`.
- `PgOutputVersion`: от `V1` до `V4`; в v2/v3 `StreamAbort` содержит лишь `xid` и `subxid`, в v4 добавлены `abort_lsn` и `abort_time`, кодирование и декодирование строго выбирают раскладку по версии.
- `TupleData`, `TupleValue`, `OldTuple`: нулевое копирование и заимствование байтов кадров для четырёх типов значений столбцов — `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: шестнадцатеричное отображение и разбор в формате `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` и `PG_EPOCH_UNIX_DAY` задают смещение от эпохи 2000-01-01.
