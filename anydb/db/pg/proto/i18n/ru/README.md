# anydb_pg_proto

Полностью реализованный на Rust декодер/кодировщик линейного протокола PostgreSQL версии 3: поддержка клиентских и серверных сообщений, двустороннего рукопожатия SCRAM-SHA-256, текстового и бинарного форматов для взаимодействия с `anydb_base::Datum`, а также декодеров/кодировщиков `CopyBoth` и `pgoutput` v1–v4 для логического реплицирования.

Без зависимостей от асинхронных рантаймов и без владения сокетом. Сообщения напрямую заимствуют полученные байты; при кодировании данные записываются в реализованный вызывающей стороной `WireBuf`, который сетевой слой может непосредственно записывать в пулированный буфер отправки и на месте заполнять четырёхбайтовое поле длины. Фрейминг и объединение выполняются сетевым слоем; данный crate лишь проверяет число байтов и число параметров в каждом фрейме.

Для расширенных запросов OID параметров `Parse`, значения параметров и коды форматов `Bind` хранятся инлайново в пределах типичных размеров (8 параметров, 2 кода формата); для этих списков не выполняется аллокация на куче при каждом сообщении. Аллокация на куче происходит только при превышении инлайновой ёмкости.

На этапе запуска поддерживаются версии с v3.0 по v3.2: длина ключа в `CancelRequest` и `BackendKeyData` определяется из длины в сообщении; в v3.2 ключ может содержать от 4 до 256 байтов. В `PG19_PARAMETER_STATUS` перечислены стандартные параметры, которые сервер должен сообщить после завершения запуска PG 19.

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
  // Параметры запуска заимствуются у builder; они должны оставаться валидными до завершения кодирования
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query и Sync — два соседних сообщения; парсер последовательно извлекает их из одного и того же среза байтов
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Расширенные целые числа используют фиксированный OID и big-endian бинарный формат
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

См. `examples/wire_round_trip.rs` для полного примера.

Результаты декодирования заимствуются из входных байтов, поэтому предыдущее сообщение необходимо отбросить до следующего разбора.

### Аутентификация

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // В производной среде валидатор берётся из pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Фиксированный nonce обеспечивает воспроизводимость; сервер может переключиться на ServerExchange::random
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

См. `examples/scram_handshake.rs` для полного примера.

## API

### Запуск и клиентская часть

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` в `CancelRequest` представляет собой заимствованный срез длиной от 4 до 256 байтов. Параметры запуска предоставляют доступ к `user`, `database`, `options` и `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: номера версий протокола; `SslRequest { direct }` обозначает прямое TLS-соединение, первый байт которого — TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: параметры согласования запуска PG 19.
- `StartupParamBuilder`: собирает пары параметров вида `name\0value`; `StartupParam` заимствует итератор по их байтам.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: определяет, будет ли общий маркер `p` разобран как пароль в открытом виде/MD5 или как ответ SASL.

### Серверная часть

- `BeMessage`: включает все сообщения `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: полные поля `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: пятибайтовое SQLSTATE; распространённые условия представлены в виде связанных констант; среди них — таймаут транзакции `25P04`, таймаут простой транзакции `25P03`, недоступность блокировки `55P03`, таймаут простой сессии `57P05`, сбой транзакции `25P02`, взаимная блокировка `40P01`, а также операция, запрещённая в активной транзакции `25001`.
- `FieldDescription`: имя столбца, OID таблицы, номер атрибута, OID типа, ширина, модификатор типа и формат; `new_array` создаёт столбец одномерного массива и возвращает `None`, если для типа элементов отсутствует OID массива.

### Кодирование и ограничения

- `WireBuf`: интерфейс для целевого буфера кодирования; по умолчанию используется `Vec<u8>`; сетевой слой может реализовать этот интерфейс для пулированного буфера отправки, записывая сообщения непосредственно в него.
- `MAX_FRAME_LEN`: по умолчанию максимальный размер фрейма — 64 МиБ; сообщения с заявленной длиной свыше этого предела отклоняются.
- `MAX_UNAUTH_FRAME_LEN`: максимальный размер фрейма до завершения аутентификации — 16 КиБ, что предотвращает раздувание буфера у неаутентифицированных подключений.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: предельные значения для количества параметров, столбцов результата и элементов массива.
- `MAX_SASL_METHOD`: максимальное количество механизмов SASL, объявляемых в одном запросе на аутентификацию.
- `MAX_STARTUP_PACKET_LEN`: максимальный размер пакета запуска, соответствующий 10000 байтам в PostgreSQL.

### OID типов и Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: унифицированное сопоставление между OID скаляров и массивов, напрямую использующее `anydb_pg_err::OidMap` и `SqlType` без необходимости поддерживать дублирующуюся таблицу OID массивов; `typlen` переопределяет длину для типов фиксированной длины, `cstring` имеет значение `-2`, а `vector` — переменную длину.
- `DynamicOidMap`: изучает динамические OID из издателя на основе `Type ('Y')` в потоке репликации; поддерживает двунаправленный поиск по OID или имени типа для `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` и `vector`.
- `encode_datum_text`, `encode_datum_binary`: целые числа записываются напрямую в буфер вывода через `itoa`, числа с плавающей точкой — через `zmij`.
- `encode_datum_typed`: в зависимости от типа столбца различает текстовый префикс и бинарный флаг `is_cidr` для `inet` и `cidr`; для текстового `timestamptz` добавляет смещение `+00`.
- `DecodeBuf`: декодирование текста и бинарных данных; текст и строки байтов берутся из входных данных, тогда как `numeric`, экранированный `bytea`, `vector` и бинарный `varbit` берутся из внутреннего буфера.
- Охватывает `bool`, все разрядности целых, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` и `numeric`.
- `pg_lsn` декодируется как `Uint8`, текстовый `varbit` — как `Text`; оба не имеют выделенного варианта в `Datum`.
- Значение `infinity` для `timestamp` и многомерные массивы выходят за пределы выразимого диапазона `Datum`; возвращается ошибка `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: текстовый и бинарный форматы одномерных массивов, каждый элемент кодируется по его объявленному типу.
- `encode_record_binary`、`decode_record_binary`：последовательность бинарных полей анонимного составного типа `record` (OID 2249); нагрузка каждого поля сохраняется без изменений в соответствии с его типом, массивы, такие как `text[]`, допускают вложенность.
- `encode_record_array_binary`、`decode_record_array_binary`: бинарный round-trip массива `_record` (OID 2287); заголовок массива и длина каждого элемента единообразно разбираются через структуру фиксированного размера.
- `ArrayHead`、`ArrayDimHead`、`RecordHead`、`RecordFieldHead`: структуры `zerocopy` фиксированного размера на основе старшего порядка байтов `I32`/`U32`; префиксы массивов и составных записей больше не вырезаются вручную по байтовым смещениям.
- `RECORD_OID`、`RECORD_ARRAY_OID`、`UNKNOWN_OID`: стандартные OID-константы для `record`, `_record` и `unknown`; параметр `unknown` связывается как текст в обоих форматах — текстовом и бинарном.

### SCRAM и MD5

- `ServerSecret`: разбор, генерация и вывод `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Клиент и сервер применяют нормализацию SASLprep (RFC 4013) к паролю перед выполнением PBKDF2; при невозможности нормализации используется исходная последовательность байтов, что соответствует поведению PostgreSQL.
- `ServerExchange`: трёхшаговое серверное рукопожатие; `client_first` возвращает `server-first-message`, `client_final` проверяет доказательство и возвращает `server-final-message`.
- `ClientExchange`: клиентское рукопожатие; `first`, `final_message`, `verify_server_final`.
- `md5_password`: генерирует ответ `md5(md5(password || user) || salt)` для устаревших версий PostgreSQL.

### Логическая репликация

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) и `HotStandbyFeedback` (`'h'`) на потоке `CopyBoth`; при кодировании внешний тег `CopyData` опускается, `parse` также принимает эту нагрузку.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, а также потоковые транзакции v2, `BeginPrepare ('b')`/двухфазное завершение v3 и расширенные `StreamAbort` v4; `Prepare` и `StreamPrepare` имеют одинаковую раскладку, обе начинаются с `flag`. Начиная с v2, потоковые транзакции размещают `xid` непосредственно после байта маркера `Message`/`Type`/`Relation` и предоставляют `parse_in_stream`.
- `PgOutputVersion`: от `V1` до `V4`; `StreamAbort` в v2/v3 содержит только `xid` и `subxid`, в v4 добавлены `abort_lsn` и `abort_time`; кодирование и декодирование строго выбирают раскладку в соответствии с версией.
- `TupleData`, `TupleValue`, `OldTuple`: нулевое копирование (zero-copy) заимствование байтов кадра для четырёх типов значений столбцов `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: шестнадцатеричное отображение и разбор формата `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` и `PG_EPOCH_UNIX_DAY` предоставляют смещения относительно эпохи 2000-01-01.
